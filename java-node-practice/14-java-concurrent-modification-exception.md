# [Java 트러블슈팅] ConcurrentModificationException 원인과 해결: fail-fast 반복자, modCount, removeIf와 CopyOnWriteArrayList

운영 중인 Java 서비스에서 목록을 정리하던 배치가 `java.util.ConcurrentModificationException`을 남기고 멈추는 일이 있습니다. 코드를 열어 보면 다른 스레드는커녕 같은 스레드에서 한 줄로 끝나는 삭제 코드뿐이라 원인을 짐작하기 어렵습니다. 반대로 같은 코드가 테스트에서는 통과하고 운영의 특정 데이터에서만 터지기도 합니다.

본 아티클에서는 `ConcurrentModificationException`이 발생하는 정확한 조건을 `modCount`와 fail-fast 반복자 구현에서 출발해 설명하고, `ArrayList`·`HashMap`·`subList`·스트림·`removeIf`·`computeIfAbsent`에서 나타나는 패턴별 해결법과 `CopyOnWriteArrayList`·`ConcurrentHashMap`·`Collections.synchronizedList`로 옮기는 기준, 스택 트레이스에서 원인 지점을 좁히는 절차를 분석합니다.

이 글의 근거는 Java SE 21 API 문서(`ArrayList`, `HashMap`, `AbstractList`, `Iterator`, `Collection`, `List`, `Collections`, `CopyOnWriteArrayList`, `ConcurrentHashMap`, `ImmutableCollections`)와 OpenJDK 21u 소스(`ArrayList.java`, `AbstractList.java`, `HashMap.java`, `Collections.java`, `CopyOnWriteArrayList.java`, `ConcurrentHashMap.java`, `ImmutableCollections.java`, `Arrays.java`, `Iterator.java`, `Collection.java`)이며 2027-01-02 기준으로 확인했습니다. 필자가 별도 서버에서 부하 실험이나 벤치마크를 돌려 수치를 측정한 것은 아니며, 본문의 스택 트레이스와 코드 출력은 형식을 설명하기 위한 예시입니다. 줄 번호는 JDK 업데이트 릴리스에 따라 달라질 수 있습니다.

---

## 1. ConcurrentModificationException은 언제, 어디서 터지는가

### 1.1 스택 트레이스에서 보이는 모양

`ArrayList`를 for-each로 돌다가 터지면 보통 다음 모양의 스택 트레이스가 남습니다.

```text
java.util.ConcurrentModificationException
    at java.base/java.util.ArrayList$Itr.checkForComodification(ArrayList.java:1095)
    at java.base/java.util.ArrayList$Itr.next(ArrayList.java:1049)
    at com.example.order.OrderService.cancelExpired(OrderService.java:58)
    at java.base/java.lang.Iterable.forEach(Iterable.java:75)
```

첫 두 프레임은 JDK 내부 반복자의 검사 지점이고, 세 번째 프레임이 필자 코드에서 다음 요소를 꺼내는 지점입니다. **예외를 던진 곳은 "검사한 곳"이지 "컬렉션을 수정한 곳"이 아닙니다.** `ArrayList$Itr`는 `ArrayList`의 내부 반복자 클래스 이름이고, `checkForComodification`은 기대한 수정 횟수와 실제 수정 횟수가 다른지 비교하는 메서드입니다.

`HashMap`이면 프레임 모양이 달라집니다.

```text
java.util.ConcurrentModificationException
    at java.base/java.util.HashMap$HashIterator.nextNode(HashMap.java:1605)
    at java.base/java.util.HashMap$KeyIterator.next(HashMap.java:1628)
    at com.example.session.SessionStore.removeExpired(SessionStore.java:41)
```

`HashMap$KeyIterator`는 `map.keySet()`을 for-each로 돌 때, `HashMap$ValueIterator`는 `values()`, `HashMap$EntryIterator`는 `entrySet()`을 돌 때 사용됩니다. 스택 트레이스의 프레임 이름만 봐도 어떤 컬렉션의 어떤 뷰를 순회하다 터졌는지 좁힐 수 있습니다.

**표 1.1 자주 보는 반복자 프레임과 순회 대상**

| 스택 프레임 | 순회 대상 | 비고 |
|---|---|---|
| `ArrayList$Itr.next` | `ArrayList`의 for-each, `iterator()` | `checkForComodification`이 바로 아래 프레임 |
| `ArrayList$SubList` 관련 프레임 | `list.subList(from, to)` | 원본 리스트를 공유하는 뷰 |
| `HashMap$KeyIterator.next` | `map.keySet()` | `HashIterator.nextNode`가 먼저 보인다 |
| `HashMap$ValueIterator.next` | `map.values()` | 같은 `HashIterator`를 상속 |
| `HashMap$EntryIterator.next` | `map.entrySet()` | `Map.Entry` 단위 순회 |
| `TreeMap$KeyIterator.next` | `TreeMap`, `TreeSet` | `PrivateEntryIterator` 계열 |
| `LinkedList$ListItr.next` | `LinkedList` | 양방향 반복자 |
| `Vector$Itr.next` | `Vector` | 메서드가 동기화돼 있어도 반복자는 fail-fast |
| `ArrayList$ArrayListSpliterator` | `stream()`, `parallelStream()` | 스트림 파이프라인의 분할 반복자 |

`ConcurrentModificationException`은 기본 생성자로 던져지므로 **예외 메시지가 비어 있습니다.** 어느 컬렉션인지, 몇 개였는지 알려 주지 않으므로 스택 트레이스와 코드를 함께 봐야 합니다.

### 1.2 이름과 달리 단일 스레드에서도 발생한다

예외 이름에 `Concurrent`가 들어 있어 멀티스레드 경쟁으로만 생긴다고 오해하기 쉽습니다. 실제 운영에서 가장 흔한 원인은 **같은 스레드의 for-each 안에서 컬렉션을 직접 수정하는 코드**입니다. 한 스레드가 `list.remove(x)`로 구조를 바꾸고, 같은 스레드가 들고 있던 반복자가 다음 요소를 읽으려는 순간 검사가 실패합니다.

반대로 멀티스레드에서 동기화 없이 같은 `ArrayList`나 `HashMap`을 수정하면 `ConcurrentModificationException`이 나지 않고도 내부 크기나 연결이 어긋나 데이터가 유실되거나 잘못된 값이 남을 수 있습니다. 예외가 났다는 것은 적어도 변경을 감지했다는 뜻이고, **예외가 나지 않았다는 것이 안전하다는 뜻은 아닙니다.**

### 1.3 fail-fast는 버그를 빨리 드러내는 장치일 뿐이다

`ArrayList` API 문서는 반복자의 동작을 이렇게 설명합니다.

> The iterators returned by this class's iterator and listIterator methods are fail-fast: if the list is structurally modified at any time after the iterator is created, in any way except through the iterator's own remove or add methods, the iterator will throw a ConcurrentModificationException.

이어서 다음 문장이 더 중요합니다.

> Fail-fast iterators throw ConcurrentModificationException on a best-effort basis. Therefore, it would be wrong to write a program that depended on this exception for its correctness: the fail-fast behavior of iterators should be used only to detect bugs.

즉 fail-fast는 **최선 노력(best-effort) 탐지**입니다. 구조 변경을 놓치는 경우도 있고, 탐지 시점이 코드 작성자의 예상과 다른 위치일 수도 있습니다. 그래서 `ConcurrentModificationException`을 `catch`로 삼키고 계속 진행하거나, 예외가 나지 않는다는 사실을 근거로 정합성을 판단하면 안 됩니다. 이 예외는 "순회 중에 구조를 바꾸는 버그가 있다"는 신호로만 다룹니다.

### 1.4 함께 헷갈리는 예외 구분

순회 중 삭제하다 보면 비슷한 이름의 다른 예외를 만납니다. 원인이 다르므로 구분해서 읽어야 합니다.

**표 1.2 비슷한 이름의 예외 비교**

| 예외 | 전형적인 상황 | 코드 예 |
|---|---|---|
| `ConcurrentModificationException` | for-each 안에서 원본 컬렉션의 구조 변경 | `for (X x : list) list.remove(x);` |
| `UnsupportedOperationException` | 불변·고정 크기 컬렉션에 추가·삭제 | `List.of("a").remove(0)`, `Arrays.asList(...).add("b")` |
| `IllegalStateException` | `Iterator.remove()`를 `next()` 전에 또는 연속으로 두 번 호출 | 반복자 상태 위반 |
| `NoSuchElementException` | `hasNext()` 없이 끝을 넘어 `next()` 호출 | while 조건 누락 |
| `IllegalStateException("Recursive update")` | `ConcurrentHashMap.computeIfAbsent` 계산 중 같은 맵 재귀 수정 | 동시성 맵 전용 메시지 |

> `ConcurrentModificationException`은 잡아서 넘기는 예외가 아니라 순회 중 구조 변경이 있다는 신호입니다. 해결의 출발은 예외 처리 코드가 아니라 반복문과 컬렉션 소유 범위를 고치는 것입니다.

---

## 2. 내부 동작: modCount, 반복자, for-each

### 2.1 AbstractList.modCount의 정의

`ArrayList`, `LinkedList`, `Vector` 같은 리스트 계열은 `AbstractList`의 `protected transient int modCount` 필드를 사용합니다. Javadoc은 이 필드를 "리스트가 구조적으로 수정된 횟수"로 설명합니다. 구조적 수정(structural modification)이란 **리스트 크기를 바꾸거나, 진행 중인 순회가 잘못된 결과를 낼 수 있도록 리스트를 교란하는 변경**입니다.

`modCount`는 `iterator()`와 `listIterator()`가 돌려주는 반복자가 사용합니다. 값이 예상과 다르면 반복자는 `next`, `remove`, `previous`, `set`, `add`에서 `ConcurrentModificationException`을 던집니다. `HashMap`도 같은 이름의 `modCount` 필드를 두고 키·값·엔트리 뷰의 반복자에서 같은 방식으로 검사합니다.

### 2.2 ArrayList.Itr: expectedModCount와 checkForComodification

OpenJDK 21u `ArrayList.java`의 내부 반복자 `Itr`은 다음과 같습니다. 주석을 일부 줄였습니다.

```java
private class Itr implements Iterator<E> {
    int cursor;                        // 다음에 반환할 인덱스
    int lastRet = -1;                  // 마지막으로 반환한 인덱스
    int expectedModCount = modCount;   // 반복자 생성 시점의 수정 횟수

    public boolean hasNext() {
        return cursor != size;
    }

    public E next() {
        checkForComodification();
        int i = cursor;
        if (i >= size)
            throw new NoSuchElementException();
        Object[] elementData = ArrayList.this.elementData;
        if (i >= elementData.length)
            throw new ConcurrentModificationException();
        cursor = i + 1;
        return (E) elementData[lastRet = i];
    }

    public void remove() {
        if (lastRet < 0)
            throw new IllegalStateException();
        checkForComodification();
        try {
            ArrayList.this.remove(lastRet);
            cursor = lastRet;
            lastRet = -1;
            expectedModCount = modCount;   // 반복자를 통한 삭제는 기대값을 다시 맞춘다
        } catch (IndexOutOfBoundsException ex) {
            throw new ConcurrentModificationException();
        }
    }

    final void checkForComodification() {
        if (modCount != expectedModCount)
            throw new ConcurrentModificationException();
    }
}
```

핵심은 세 가지입니다.

- 반복자는 만들어지는 순간 `modCount`를 `expectedModCount`에 복사합니다.
- `next()`는 호출될 때마다 `modCount`와 `expectedModCount`를 비교합니다.
- `iterator.remove()`는 리스트에서 삭제한 뒤 `expectedModCount`를 현재 `modCount`로 다시 맞춥니다. 그래서 **반복자의 `remove()`를 쓰면 다음 `next()`에서 예외가 나지 않습니다.**

반대로 반복자가 들고 있는 동안 `list.remove(x)`를 직접 호출하면 `modCount`만 올라가고 `expectedModCount`는 그대로 남습니다. 다음 `next()`에서 두 값이 달라져 예외가 납니다.

`hasNext()`에는 `modCount` 검사가 없다는 점도 기억해야 합니다. `hasNext()`는 단순히 `cursor != size`만 봅니다. 이 차이가 3.2절에서 설명할 "예외 없이 지나가는 삭제"를 만듭니다.

### 2.3 HashMap의 반복자: HashIterator와 modCount

`HashMap`의 `keySet()`, `values()`, `entrySet()` 반복자는 모두 `HashIterator`를 상속합니다. 아래는 소스 일부를 줄인 요약입니다.

```java
abstract class HashIterator {
    Node<K,V> next;
    Node<K,V> current;
    int expectedModCount;
    int index;

    HashIterator() {
        expectedModCount = modCount;
        // 첫 엔트리를 찾아 next에 둔다
    }

    final Node<K,V> nextNode() {
        Node<K,V>[] t;
        Node<K,V> e = next;
        if (modCount != expectedModCount)
            throw new ConcurrentModificationException();
        if (e == null)
            throw new NoSuchElementException();
        // 다음 노드로 이동
        return e;
    }

    public final void remove() {
        Node<K,V> p = current;
        if (p == null)
            throw new IllegalStateException();
        if (modCount != expectedModCount)
            throw new ConcurrentModificationException();
        current = null;
        removeNode(p.hash, p.key, null, false, false);
        expectedModCount = modCount;   // 반복자를 통한 삭제는 기대값을 다시 맞춘다
    }
}
```

`HashMap`도 `ArrayList`와 같은 구조입니다. 반복자를 통해 삭제하면 `expectedModCount`를 다시 맞추고, `map.remove(key)`를 직접 호출하면 `modCount`만 올라가 다음 `nextNode()`에서 예외가 납니다.

### 2.4 어떤 연산이 modCount를 올리는가

컬렉션마다 구조 변경으로 보는 연산이 다릅니다. `ArrayList`부터 보면 다음과 같습니다.

**표 2.1 ArrayList 연산별 modCount 변화와 순회 중 영향**

| 연산 | modCount | 비고 |
|---|---|---|
| `add(E)`, `add(int, E)`, `addFirst`, `addLast` | 증가 | 구조 변경 |
| `addAll(...)` | 증가 | 추가할 요소가 0개여도 먼저 증가한다 |
| `remove(int)`, `remove(Object)` | 증가 | 구조 변경 |
| `clear()` | 증가 | 이미 비어 있어도 증가 |
| `removeAll`, `retainAll` | 증가 | 실제 삭제가 있을 때 내부 배치 삭제에서 증가 |
| `removeIf`, `replaceAll`, `sort` | 검사 후 증가 | 람다 실행 중 구조 변경이 감지되면 CME |
| `set(int, E)` | 변화 없음 | 값 교체는 구조 변경이 아니다 |
| `trimToSize()`, `ensureCapacity()` | 조정 시 증가 | `trimToSize`는 항상, `ensureCapacity`는 실제 확장 시 증가한다 |
| `get`, `contains`, `indexOf` | 변화 없음 | 읽기 전용 |

`HashMap`은 다음과 같습니다.

**표 2.2 HashMap 연산별 modCount 변화와 순회 중 영향**

| 연산 | modCount | 비고 |
|---|---|---|
| `put(새 키, 값)`, `putIfAbsent`로 새 키 추가 | 증가 | 새 매핑 삽입 |
| `remove(key)`, `clear()` | 증가 | 구조 변경 |
| `put(기존 키, 새 값)` | 변화 없음 | 기존 노드의 값만 교체 |
| `entry.setValue(값)` | 변화 없음 | 값 교체, 순회 중에도 허용된다 |
| `get`, `containsKey`, `size` | 변화 없음 | 읽기 전용 |
| `computeIfAbsent`, `computeIfPresent`, `compute`, `merge` | 람다 실행 중 변경 감지 시 CME, 새 매핑 추가 시 증가 | 함수가 순수해야 한다 |
| `forEach`, `replaceAll` | 끝에서 비교 후 변경 시 CME | 콜백 실행 중 구조 변경 감지 |

표를 외우기보다 기준 하나를 기억하면 됩니다. **"요소의 개수나 연결 구조를 바꾸는가"가 기준이고, 기존 요소의 값만 바꾸는 것은 구조 변경이 아닙니다.** 다만 값 교체도 동시성 문제와 별개이므로 멀티스레드에서는 여전히 동기화가 필요합니다.

### 2.5 for-each는 Iterator 호출로 컴파일된다

다음 코드는 문법적으로는 컬렉션을 직접 다루는 것처럼 보입니다.

```java
for (String name : names) {
    if (name.startsWith("tmp-")) {
        names.remove(name);
    }
}
```

컴파일러는 `Iterable`을 for-each로 돌릴 때 반복자를 명시적으로 꺼내는 루프로 바꿉니다. 위 코드는 다음 코드와 같은 일을 합니다.

```java
for (Iterator<String> iterator = names.iterator(); iterator.hasNext(); ) {
    String name = iterator.next();
    if (name.startsWith("tmp-")) {
        names.remove(name);   // 반복자가 아닌 리스트를 직접 수정한다
    }
}
```

그래서 for-each 안에서 `names.remove(name)`을 호출하면 리스트의 `modCount`가 올라가고, 반복자는 다음 `next()`에서 예외를 던집니다. 배열을 for-each로 도는 경우에는 반복자가 없으므로 같은 방식의 예외는 나지 않지만, 배열 길이는 바뀌지 않으므로 삭제 자체가 불가능합니다.

### 2.6 스트림과 Spliterator도 같은 검사를 한다

`list.stream()`은 `ArrayList$ArrayListSpliterator`를 사용합니다. 이 클래스는 `tryAdvance`와 `forEachRemaining`에서 `modCount`를 확인하고, 값이 달라지면 `ConcurrentModificationException`을 던집니다. `List` API 문서는 기본 `spliterator`에 대해서도 "리스트가 `AbstractList`이면 `modCount`로 추가적인 fail-fast 동작을 제공한다"고 설명합니다.

따라서 스트림 파이프라인 안에서 원본 리스트를 바꾸면 예외가 날 수 있습니다.

```java
orders.stream().forEach(order -> {
    if (order.isExpired()) {
        orders.remove(order);   // 원본 리스트 구조 변경
    }
});
```

스트림은 필터링과 수집을 분리해 쓰는 것이 안전합니다.

```java
List<Order> active = orders.stream()
        .filter(order -> !order.isExpired())
        .toList();   // 새 리스트를 만든다
```

`Stream.toList()`가 돌려주는 리스트는 수정할 수 없는 리스트입니다. 결과를 다시 수정해야 하면 `new ArrayList<>(...)`나 `collect(Collectors.toCollection(ArrayList::new))`를 사용합니다.

---

## 3. 원인별 패턴과 해결

### 3.1 for-each 안의 remove: 가장 흔한 패턴

가장 많이 만나는 코드는 다음과 같습니다.

```java
public void cancelExpired(List<Order> orders) {
    for (Order order : orders) {
        if (order.isExpired()) {
            orders.remove(order);
        }
    }
}
```

삭제한 뒤 다음 `next()`가 호출되는 상황이면 예외가 납니다. 다만 바로 뒤에서 설명하는 것처럼 `hasNext()`가 거짓이 되어 예외 없이 끝나는 경우도 있으므로, 이 코드를 "운이 좋으면 통과하는 코드"로 남기면 안 됩니다. 해결 방법은 세 가지가 있습니다.

첫째, **`removeIf`를 사용합니다.** 의도가 가장 분명하고 코드도 짧습니다.

```java
public void cancelExpired(List<Order> orders) {
    orders.removeIf(Order::isExpired);
}
```

`ArrayList.removeIf`는 JDK 21 소스에서 삭제 대상을 비트셋(deathRow)으로 한 번 표시한 뒤 한 번에 압축합니다. `modCount`는 삭제가 있을 때 한 번만 올라가고, 필터가 실행되는 동안 리스트를 수정하면 마지막 검사에서 `ConcurrentModificationException`을 던집니다.

둘째, **`Iterator.remove()`를 사용합니다.**

```java
public void cancelExpired(List<Order> orders) {
    Iterator<Order> iterator = orders.iterator();
    while (iterator.hasNext()) {
        Order order = iterator.next();
        if (order.isExpired()) {
            iterator.remove();
        }
    }
}
```

셋째, **새 컬렉션을 만들어 교체합니다.** 원본을 유지해야 하거나 불변 결과가 필요할 때 좋습니다.

```java
public List<Order> withoutExpired(List<Order> orders) {
    return orders.stream()
            .filter(order -> !order.isExpired())
            .toList();
}
```

세 방법 모두 "순회 중 원본 구조를 바꾸지 않는다"는 원칙을 지킵니다. `removeIf`는 `Collection`의 기본 메서드로도 존재하며, 기본 구현은 반복자의 `remove()`를 호출합니다. `ArrayList`, `HashMap`의 뷰 같은 구현체는 이를 자기 구조에 맞게 재정의합니다.

### 3.2 예외가 나지 않을 수도 있다: hasNext의 허점

fail-fast가 항상 예외를 던지는 것은 아닙니다. `ArrayList.Itr.hasNext()`는 `cursor != size`만 확인하고 `modCount`는 보지 않습니다. 그래서 구조 변경이 일어났는데도 `hasNext()`가 `false`를 반환하면 루프가 조용히 끝납니다.

```java
List<String> names = new ArrayList<>(List.of("a", "b", "c"));
for (String name : names) {
    if (name.equals("b")) {
        names.remove("c");   // 아직 방문하지 않은 마지막 요소를 직접 삭제
    }
}
// 예외 없이 끝난다. names는 [a, b]가 된다.
```

이 코드는 `next()`가 "b"를 반환한 뒤 `cursor`가 2가 되고, "c"를 삭제하면서 `size`가 2가 됩니다. 다음 `hasNext()`에서 `cursor != size`가 `2 != 2`로 거짓이 되어 루프가 끝납니다. `next()`가 호출되지 않았으므로 `checkForComodification()`도 실행되지 않았습니다.

이런 코드는 테스트 데이터에 따라 예외가 나기도 하고 안 나기도 하므로 더 위험합니다. **예외가 나지 않는다고 올바른 코드라고 판단하면 안 되는 이유입니다.** 해결은 3.1절과 같습니다. 삭제가 필요하면 `removeIf`, `Iterator.remove`, 새 컬렉션 생성 중 하나로 작성합니다.

### 3.3 인덱스 for 루프에서 remove(i): CME는 안 나지만 요소를 건너뛴다

인덱스 루프에서 삭제하면 `ConcurrentModificationException`은 나지 않지만 논리 버그가 생깁니다.

```java
for (int i = 0; i < orders.size(); i++) {
    if (orders.get(i).isExpired()) {
        orders.remove(i);   // 삭제 후 다음 요소가 i 자리로 밀려온다
    }
}
```

`remove(i)` 뒤에는 뒤의 요소가 한 칸씩 앞으로 당겨집니다. 그런데 루프는 `i++`를 하므로 바로 다음 요소를 건너뜁니다. 예를 들어 `[만료, 만료, 정상]`이면 첫 번째를 삭제한 뒤 인덱스 1에 있던 두 번째 만료 요소가 인덱스 0으로 오고, `i`는 1이 되어 정상 요소를 검사합니다. 두 번째 만료 요소가 남습니다.

수정하는 방법은 세 가지입니다.

```java
// 방법 1: 뒤에서 앞으로 순회한다
for (int i = orders.size() - 1; i >= 0; i--) {
    if (orders.get(i).isExpired()) {
        orders.remove(i);
    }
}

// 방법 2: 삭제했을 때 인덱스를 증가시키지 않는다
for (int i = 0; i < orders.size(); ) {
    if (orders.get(i).isExpired()) {
        orders.remove(i);
    } else {
        i++;
    }
}

// 방법 3: removeIf를 사용한다
orders.removeIf(Order::isExpired);
```

인덱스 루프에서는 **뒤에서 앞으로** 또는 **삭제 시 인덱스 유지**가 기본입니다. 다만 의도가 "조건에 맞는 요소 삭제"라면 `removeIf`가 가장 읽기 쉽습니다.

### 3.4 List.remove(int)와 remove(Object)의 함정

`List<Integer>`나 `List<Long>`에서 `remove`를 호출할 때 인자를 잘못 고르면 엉뚱한 요소가 지워집니다. 이 함정은 예외 메시지 없이 데이터만 틀어지게 만듭니다.

```java
List<Integer> ids = new ArrayList<>(List.of(10, 20, 30));

ids.remove(1);                    // remove(int index): 인덱스 1 제거, 결과 [10, 30]
ids.remove(Integer.valueOf(1));   // remove(Object): 값 1을 찾아 제거, 없으면 false
```

자바는 기본형 `int` 인자가 오면 `remove(int index)`를, `Integer` 인자가 오면 `remove(Object)`를 고릅니다. 변수 타입이 `int`이면 인덱스로, `Integer`이면 값으로 해석됩니다. 값으로 삭제할 일이 많다면 `removeIf(id -> id.equals(target))`처럼 의도를 코드로 드러내는 편이 안전합니다.

### 3.5 Map 순회 중 put과 remove

`HashMap`도 같은 패턴이 나옵니다.

```java
for (String key : sessions.keySet()) {
    if (sessions.get(key).isExpired()) {
        sessions.remove(key);   // 다음 순회에서 CME
    }
}
```

수정 방법은 세 가지입니다.

```java
// 방법 1: entrySet의 removeIf
sessions.entrySet().removeIf(entry -> entry.getValue().isExpired());

// 방법 2: 반복자의 remove
Iterator<Map.Entry<String, Session>> iterator = sessions.entrySet().iterator();
while (iterator.hasNext()) {
    Map.Entry<String, Session> entry = iterator.next();
    if (entry.getValue().isExpired()) {
        iterator.remove();
    }
}

// 방법 3: 삭제할 키를 먼저 모아 일괄 삭제
List<String> expiredKeys = sessions.keySet().stream()
        .filter(key -> sessions.get(key).isExpired())
        .toList();
expiredKeys.forEach(sessions::remove);
```

`HashMap`에서 순회 중 어떤 연산이 예외를 일으키는지 표로 정리하면 다음과 같습니다.

**표 3.1 HashMap 순회 중 연산별 결과**

| 연산 | 구조 변경 | 순회 중 결과 |
|---|---|---|
| `put(새 키, 값)` | 예 | 다음 `next()`에서 CME |
| `put(기존 키, 새 값)` | 아니오 | CME 없음, 기존 노드의 값만 바뀐다 |
| `remove(key)` | 예 | 다음 `next()`에서 CME |
| `clear()` | 예 | 다음 `next()`에서 CME |
| `entry.setValue(값)` | 아니오 | 허용, CME 없음 |
| `computeIfAbsent`로 새 키 추가 | 예 | 다음 `next()`에서 CME |
| `keySet().remove(key)` | 예 | 다음 `next()`에서 CME |

표의 "CME 없음"은 값 교체에 한정된 이야기입니다. 순회 중 값 교체를 코드로 유도하기보다, 수정이 필요하면 반복자나 `removeIf`, 별도 키 목록 같은 명시적인 구조를 쓰는 편이 읽기 쉽습니다.

### 3.6 computeIfAbsent와 merge 람다 안에서 같은 map을 수정하면

`Map.computeIfAbsent`, `computeIfPresent`, `compute`, `merge`는 매핑 함수나 리매핑 함수를 실행하는 동안 맵의 `modCount`가 바뀌지 않았는지 확인합니다. `HashMap.computeIfAbsent` Javadoc은 "매핑 함수는 계산 중에 이 맵을 수정하면 안 되며, 감지되면 best-effort로 `ConcurrentModificationException`을 던진다"고 설명합니다. 소스에서는 다음과 같습니다.

```java
int mc = modCount;
V v = mappingFunction.apply(key);
if (mc != modCount) { throw new ConcurrentModificationException(); }
```

다음 코드는 람다 안에서 같은 맵에 다른 키를 넣기 때문에 예외가 납니다.

```java
Map<String, List<String>> index = new HashMap<>();
for (String tag : tags) {
    index.computeIfAbsent(tag, key -> {
        index.put("seen", new ArrayList<>());   // 람다 안에서 같은 맵 수정
        return new ArrayList<>();
    });
}
```

고치는 방법은 **계산 함수를 순수하게 유지하는 것**입니다. 맵 수정은 `computeIfAbsent`가 끝난 뒤로 분리합니다.

```java
List<String> bucket = index.computeIfAbsent(tag, key -> new ArrayList<>());
bucket.add(value);
```

`ConcurrentHashMap`은 같은 실수에 대해 조금 다른 예외를 냅니다. 소스에서 재귀 갱신을 감지하면 `IllegalStateException("Recursive update")`를 던집니다. 즉 `ConcurrentHashMap`이라고 해서 람다 안에서 같은 맵을 수정해도 되는 것은 아닙니다.

**표 3.2 computeIfAbsent 계산 중 같은 맵을 수정한 결과**

| 맵 구현 | 예외 | 성격 |
|---|---|---|
| `HashMap`, `TreeMap`, `LinkedHashMap` | `ConcurrentModificationException` | modCount 변화 감지, best-effort |
| `ConcurrentHashMap` | `IllegalStateException("Recursive update")` | 재귀 갱신 감지 |

`computeIfAbsent`는 "키가 없을 때만 값을 만들고 한 번에 넣는" 용도로만 쓰고, 함수 안에서는 다른 맵이나 외부 상태를 건드리지 않는 것이 안전합니다.

### 3.7 forEach, replaceAll, sort, removeIf의 내부 검사

람다를 받는 메서드들도 내부적으로 `modCount`를 비교합니다. `HashMap.forEach`는 소스에서 루프가 끝난 뒤 `modCount`가 달라졌으면 `ConcurrentModificationException`을 던집니다.

```java
Map<String, Session> sessions = new HashMap<>();
sessions.forEach((key, session) -> {
    if (session.isExpired()) {
        sessions.remove(key);   // forEach 끝에서 modCount를 비교해 CME
    }
});
```

수정은 `values()`나 `entrySet()`의 `removeIf`로 합니다.

```java
sessions.values().removeIf(Session::isExpired);
```

같은 원리가 다음 메서드에도 적용됩니다.

**표 3.3 콜백 실행 중 원본 컬렉션을 수정했을 때**

| 호출 | 검사 지점 | 결과 |
|---|---|---|
| `ArrayList.forEach(action)` | 루프 조건과 루프 종료 후 | CME |
| `ArrayList.replaceAll(operator)` | 반복 중과 종료 후 | CME |
| `ArrayList.sort(comparator)` | 정렬 종료 후 | CME |
| `ArrayList.removeIf(predicate)` | 필터 실행 후 | CME |
| `HashMap.forEach(action)` | 루프 종료 후 | CME |
| `HashMap.replaceAll(function)` | 루프 종료 후 | CME |
| `Collection.removeIf(predicate)` 기본 구현 | 필터가 `list.remove`를 호출하면 다음 `next()` | CME |

주의할 점은 예외가 **작업이 끝난 뒤에** 발생할 수 있다는 것입니다. `HashMap.forEach`에서 일부 엔트리를 콜백으로 처리한 뒤 예외가 나면, 이미 실행된 외부 부수 효과(예: 외부 API 호출, 로그, 다른 저장소 쓰기)는 남습니다. 순회 중 구조 변경을 하는 콜백은 예외 여부와 관계없이 피해야 합니다.

### 3.8 subList는 복사본이 아니라 뷰다

`list.subList(from, to)`는 새 리스트를 만드는 것이 아니라 원본 리스트를 공유하는 뷰를 돌려줍니다. API 문서는 "돌려주는 리스트는 이 리스트가 뒷받침(backed)하므로, 뷰의 비구조적 변경은 원본에 반영되고 그 반대도 마찬가지"라고 설명합니다. 그리고 "뷰가 아닌 다른 경로로 원본이 구조적으로 수정되면 뷰의 의미가 정의되지 않는다(undefined)"고 적습니다.

실제 `ArrayList.SubList`는 생성 시점의 `modCount`를 기억하고, `get`, `set`, `size`, `add`, `remove`, `removeIf` 같은 메서드에서 `checkForComodification()`을 호출합니다.

```java
List<String> names = new ArrayList<>(List.of("a", "b", "c", "d"));
List<String> head = names.subList(0, 2);

names.add("e");                     // 원본 리스트의 구조 변경
System.out.println(head.get(0));    // ConcurrentModificationException
```

이 문제를 피하는 방법은 다음과 같습니다.

```java
// 1. 스냅샷이 필요하면 복사한다
List<String> head = List.copyOf(names.subList(0, 2));

// 2. 범위 삭제는 subList 뷰로 바로 한다 (API 문서에 소개된 관용구)
names.subList(0, 2).clear();   // 원본에서 인덱스 0, 1을 삭제하고 뷰의 modCount도 갱신된다

// 3. 뷰를 필드나 캐시에 오래 저장하지 않는다
```

`subList`는 짧게 쓰고 버리는 것이 원칙입니다. `names.subList(0, 2).clear()`처럼 뷰를 통한 삭제는 뷰 자신이 `updateSizeAndModCount`로 상태를 맞추므로 안전합니다. 문제는 원본을 **다른 경로로** 수정한 뒤 뷰를 계속 쓰는 경우입니다.

### 3.9 멀티스레드에서 같은 컬렉션을 공유할 때

`ArrayList`와 `HashMap`은 스레드 안전하지 않습니다. 한 스레드가 for-each로 도는 동안 다른 스레드가 `add`나 `remove`를 호출하면 `ConcurrentModificationException`이 날 수 있고, 예외가 나지 않더라도 내부 배열과 크기가 어긋나는 손상이 생길 수 있습니다.

`Collections.synchronizedList`로 감싸도 순회는 자동으로 동기화되지 않습니다. API 문서는 "반환된 리스트를 `Iterator`, `Spliterator`, `Stream`으로 순회할 때는 반환된 리스트에 수동으로 동기화해야 한다"고 명시합니다. OpenJDK 소스에서도 `iterator()` 옆에 "Must be manually synched by user!" 주석이 붙어 있습니다.

```java
List<String> names = Collections.synchronizedList(new ArrayList<>());

synchronized (names) {
    Iterator<String> iterator = names.iterator();
    while (iterator.hasNext()) {
        if (iterator.next().startsWith("tmp-")) {
            iterator.remove();
        }
    }
}
```

`synchronized (names)` 블록은 다른 스레드의 개입을 막아 줄 뿐, 같은 스레드가 리스트를 직접 수정하면서 생기는 CME는 막지 못합니다. 위 코드처럼 `iterator.remove()`나 `removeIf`를 함께 써야 합니다. `Collections.synchronizedCollection.removeIf`는 소스에서 `synchronized (mutex)`로 감싸져 있지만, `for-each`와 `forEach`는 여전히 직접 동기화해야 합니다.

멀티스레드에서 공유하는 컬렉션은 목적에 따라 선택지가 다릅니다.

- 읽기 다수, 쓰기 소수이고 순회 중 예외를 허용하지 않아야 하면 `CopyOnWriteArrayList`
- 여러 스레드가 읽고 쓰는 맵이면 `ConcurrentHashMap`
- 기존 `ArrayList` 계약을 유지해야 하고 복합 연산이 적으면 `Collections.synchronizedList`와 `synchronized` 블록
- 수정 자체가 필요 없으면 `List.of`, `List.copyOf`, `Collections.unmodifiableList`로 불변으로 노출

Java 21의 가상 스레드나 Java 24의 `synchronized` 피닝 완화(JEP 491)도 공유 컬렉션의 동시 수정 문제를 없애 주지 않습니다. 스레드가 늘어날수록 같은 컬렉션에 접근하는 경우가 늘어날 뿐입니다. 자세한 내용은 [Java 24 Virtual Thread(JEP 491)](https://find-marshmello.tistory.com/304) 글과 [CPU 100%와 스레드 deadlock 해결](https://find-marshmello.tistory.com/320) 글을 함께 보면 좋습니다.

### 3.10 불변 컬렉션과 Arrays.asList에서의 remove

`List.of`, `List.copyOf`, `Collections.unmodifiableList`, `Arrays.asList`에서 요소를 삭제하면 `ConcurrentModificationException`이 아니라 `UnsupportedOperationException`이 납니다. 예외 이름이 다르지만 "이 컬렉션에는 삭제 연산이 허용되지 않는다"는 점을 먼저 확인해야 합니다.

**표 3.4 컬렉션 종류별 순회 중 삭제 동작**

| 컬렉션 | for-each 중 `list.remove(x)` | `iterator.remove()` | 특징 |
|---|---|---|---|
| `new ArrayList<>()` | CME | 성공 | 수정 가능, fail-fast |
| `Collections.synchronizedList(new ArrayList<>())` | CME | 성공, 단 수동 동기화 필요 | 개별 메서드만 동기화 |
| `Arrays.asList(...)` | UOE | UOE | 고정 크기, `set`은 가능, 원본 배열과 연결 |
| `List.of(...)`, `List.copyOf(...)` | UOE | UOE | 불변, null 불가 |
| `Collections.unmodifiableList(list)` | UOE | UOE | 뷰, 원본 참조로는 수정 가능 |
| `CopyOnWriteArrayList` | CME 없음 | UOE | 스냅샷 반복자, 쓰기 시 배열 복사 |
| `ConcurrentHashMap` | CME 없음 | 성공 | weakly consistent 반복자 |
| `Vector` | CME | 성공 | 메서드 동기화, 반복자는 fail-fast |

`Arrays.asList`는 배열을 리스트처럼 쓰게 해 주는 고정 크기 뷰입니다. `set(int, E)`는 되지만 `add`와 `remove`는 `UnsupportedOperationException`을 던집니다. 수정 가능한 리스트가 필요하면 `new ArrayList<>(Arrays.asList(...))`로 복사합니다.

---

## 4. 동시성 컬렉션으로 옮기는 기준

### 4.1 CopyOnWriteArrayList: 스냅샷 반복자

`CopyOnWriteArrayList`는 이름 그대로 쓰기(copy-on-write) 때 내부 배열을 통째로 복사합니다. 소스에서 `add`는 `synchronized (lock)` 안에서 `Arrays.copyOf(es, len + 1)`로 새 배열을 만들고, `remove`도 새 배열을 만들어 교체합니다.

API 문서는 반복자의 동작을 이렇게 설명합니다.

> The iterator is guaranteed not to throw ConcurrentModificationException. The iterator will not reflect additions, removals, or changes to the list since the iterator was created. Element-changing operations on iterators themselves (remove, set, and add) are not supported. These methods throw UnsupportedOperationException.

즉 반복자는 생성 시점의 배열 스냅샷을 들고 돌기 때문에, 다른 스레드가 리스트를 수정해도 `ConcurrentModificationException`이 나지 않습니다. 대신 반복자 도중의 추가·삭제는 보이지 않습니다.

```java
private final List<EventListener> listeners = new CopyOnWriteArrayList<>();

public void publish(Event event) {
    for (EventListener listener : listeners) {   // 스냅샷을 순회한다
        listener.onEvent(event);
    }
}
```

이 컬렉션은 **읽기(순회)가 쓰기보다 훨씬 많고, 리스트 크기가 크지 않을 때** 적합합니다. 예를 들어 리스너 목록, 설정 스냅샷, 거의 바뀌지 않는 라우팅 표입니다. 쓰기가 잦거나 요소가 많으면 쓰기마다 배열 전체를 복사하므로 메모리와 GC 부담이 커집니다. 또한 `iterator.remove()`는 `UnsupportedOperationException`이므로 삭제는 `list.remove(...)`나 `list.removeIf(...)`처럼 리스트 자체의 메서드로 해야 합니다.

### 4.2 ConcurrentHashMap: weakly consistent 반복자

`ConcurrentHashMap`의 API 문서는 반복자에 대해 다음처럼 설명합니다.

> Similarly, Iterators, Spliterators and Enumerations return elements reflecting the state of the hash table at some point at or since the creation of the iterator/enumeration. They do not throw ConcurrentModificationException. However, iterators are designed to be used by only one thread at a time.

키 뷰, 값 뷰, 엔트리 뷰의 반복자와 spliterator는 weakly consistent입니다. 순회 중 다른 스레드가 맵을 수정해도 예외를 던지지 않고, 대략 그 시점의 상태를 보여 줍니다. 뷰는 `Iterator.remove`, `Set.remove`, `removeAll`, `retainAll`, `clear`를 지원하지만 `add`와 `addAll`은 지원하지 않습니다.

```java
ConcurrentHashMap<String, Session> sessions = new ConcurrentHashMap<>();

sessions.computeIfAbsent(id, key -> new Session(key));

for (Map.Entry<String, Session> entry : sessions.entrySet()) {
    if (entry.getValue().isExpired()) {
        sessions.remove(entry.getKey(), entry.getValue());   // 조건부 원자 삭제
    }
}
```

`remove(key, value)`는 현재 값이 인자와 같을 때만 삭제하는 원자적 메서드입니다. 다른 스레드가 먼저 값을 바꿨다면 삭제하지 않습니다.

주의할 점도 있습니다. `ConcurrentHashMap`이 `ConcurrentModificationException`을 던지지 않는다고 해서 "확인 후 쓰기"가 원자적이 되는 것은 아닙니다.

```java
// 원자적이지 않다
if (!cache.containsKey(key)) {
    cache.put(key, load(key));
}

// 원자적이다
cache.computeIfAbsent(key, this::load);
```

또한 `ConcurrentHashMap`은 null 키와 null 값을 허용하지 않습니다. 계산 결과가 null일 수 있는 `computeIfAbsent`는 그 자체로는 아무것도 저장하지 않습니다.

### 4.3 Collections.synchronizedList와 synchronizedMap

`synchronizedList`와 `synchronizedMap`은 모든 개별 메서드를 하나의 뮤텍스로 감싼 래퍼입니다. 리스트의 `add`, `remove`, `get` 하나하나는 안전하지만, 두 개 이상의 호출을 묶은 복합 연산은 안전하지 않습니다.

```java
List<String> names = Collections.synchronizedList(new ArrayList<>());

// 복합 연산: 다른 스레드가 그 사이에 끼어들 수 있다
if (!names.contains("admin")) {
    names.add("admin");
}

// 복합 연산도 한 번에: 래퍼의 synchronized 블록 안에서 실행한다
synchronized (names) {
    if (!names.contains("admin")) {
        names.add("admin");
    }
}
```

순회와 스트림도 마찬가지로 `synchronized (names) { ... }` 블록 안에서 해야 합니다. API 문서가 직접 안내하는 내용입니다. 새 코드라면 `CopyOnWriteArrayList`나 `ConcurrentHashMap`처럼 목적에 맞는 동시성 컬렉션을 먼저 검토하고, 기존 코드의 계약을 유지해야 할 때 `Collections.synchronized*`를 유지합니다.

### 4.4 어떤 컬렉션을 고를까

**표 4.1 요구사항별 선택 기준**

| 요구사항 | 권장 | CME 가능성 | 주의 |
|---|---|---|---|
| 단일 스레드에서 조건에 맞는 요소 삭제 | `ArrayList` + `removeIf` | 없음 | 필터 안에서 리스트 수정 금지 |
| 단일 스레드에서 Map 정리 | `HashMap` + `entrySet().removeIf` 또는 `computeIfPresent` | 없음 | 함수·필터는 순수하게 |
| 읽기 다수, 쓰기 소수, 리스너·설정 | `CopyOnWriteArrayList` | 없음(스냅샷) | 쓰기마다 배열 복사, 반복자 `remove` 불가 |
| 여러 스레드가 읽고 쓰는 키-값 저장소 | `ConcurrentHashMap` | 없음(weakly consistent) | 복합 연산은 `compute*`, null 불가 |
| 여러 스레드가 쓰는 리스트, 복합 연산 필요 | `synchronizedList` + `synchronized` 블록, 또는 불변 스냅샷 교체 | 수동 동기화 누락 시 가능 | 순회·스트림도 블록 안에서 |
| 응답·설정처럼 바뀌면 안 되는 목록 | `List.of`, `List.copyOf` | 없음(변경 자체 불가) | 변경 시 `UnsupportedOperationException` |
| 정렬된 Map을 여러 스레드에서 | `ConcurrentSkipListMap` | 없음 | `TreeMap`은 동시성 보장 없음 |

---

## 5. 진단 절차: 스택 트레이스에서 원인 지점 찾기

### 5.1 스택 트레이스에서 반복자 종류 읽기

1.1절의 표처럼 스택 트레이스의 JDK 프레임 이름으로 컬렉션과 순회 방식을 먼저 판별합니다. 그다음 그 아래에 있는 내 코드 프레임(예: `OrderService.cancelExpired(OrderService.java:58)`)을 찾아 어느 for-each나 스트림, `forEach` 호출인지 확인합니다.

예외가 `HashMap$KeyIterator`에서 났다면 `keySet()`을 for-each로 돌린 곳을 찾고, `HashMap$HashIterator.nextNode`만 보이고 그 아래가 `HashMap.forEach`라면 `forEach` 콜백 안에서 `remove`나 `put`을 호출한 곳을 찾습니다. `ArrayList$ArrayListSpliterator`가 보이면 `stream()`이나 `parallelStream()` 파이프라인 안에서 원본 컬렉션을 수정한 곳을 찾습니다.

### 5.2 원인 지점을 좁히는 순서

1. 예외 스택의 첫 JDK 프레임으로 컬렉션과 반복자 종류를 확인합니다.
2. 그 반복자를 만든 내 코드 프레임을 찾습니다.
3. 그 블록 안에서 원본 컬렉션에 대한 구조 변경 호출(`add`, `remove`, `put`, `clear`, `addAll`, `removeAll`, `replaceAll`, `sort`)을 찾습니다.
4. 직접 보이지 않으면 호출한 메서드, 콜백, 리스너, 람다 내부까지 따라갑니다. 구조 변경이 다른 서비스 메서드 안에 숨어 있는 경우가 많습니다.
5. 값 교체(`set`, `put(기존 키)`, `entry.setValue`)인지 구조 변경인지 구분합니다.
6. 멀티스레드라면 같은 컬렉션 필드에 접근하는 모든 스레드와 동기화 범위를 확인합니다. 스레드 간 대기나 교착이 의심되면 `jstack` 스레드 덤프로 이어서 봅니다.

### 5.3 재현 테스트 만들기

운영에서 간헐적으로 난다면, 가장 작은 입력으로 재현 테스트를 만듭니다. JUnit 5 예시는 다음과 같습니다.

```java
@Test
void cancelExpired_removesOnlyExpiredOrders() {
    List<Order> orders = new ArrayList<>(List.of(
            new Order("A", true),
            new Order("B", false),
            new Order("C", true)
    ));

    assertDoesNotThrow(() -> service.cancelExpired(orders));

    List<String> remainingIds = orders.stream().map(Order::id).toList();
    assertEquals(List.of("B"), remainingIds);
}
```

고치기 전 코드라면 `cancelExpired(orders)`에서 `ConcurrentModificationException`이 납니다. 고친 뒤에는 예외가 나지 않는 것뿐 아니라 **남은 요소가 정확히 `B` 하나인지**까지 검증해야 합니다. 3.3절의 인덱스 루프 버그나 3.2절의 조용한 삭제는 예외가 나지 않으므로, "예외 없음"만 검증하면 통과해 버립니다.

### 5.4 실제 수정 지점 찾기

`ConcurrentModificationException`은 수정 지점이 아니라 검사 지점에서 발생하므로, 스택 트레이스에는 "무엇이 컬렉션을 바꿨는지"가 나오지 않습니다. 다음과 같은 방법으로 수정 지점을 좁힙니다.

- IDE의 예외 중단점(breakpoint on `ConcurrentModificationException`)을 켜고 디버그 모드에서 재현합니다. `next()` 직전의 `cursor`, `modCount`, `expectedModCount`를 확인할 수 있습니다.
- `AbstractList.modCount` 필드에 필드 감시점(watchpoint)을 걸면 `modCount`를 바꾼 스택을 잡을 수 있습니다. 다만 실행이 느려지므로 재현 테스트에서만 사용합니다.
- 운영 코드라면 의심되는 변경 지점에 임시 로그를 넣어 스택 트레이스(`Thread.currentThread().getStackTrace()`)를 남기는 방법도 있습니다. 로그량이 커지지 않도록 임시 진단 빌드에서만 사용하고 바로 제거합니다.
- 값 교체인지 구조 변경인지 표 2.1, 표 2.2로 확인합니다.

운영 로그에서 CME가 반복되면 같은 시각대의 요청 ID나 트레이스 ID로 묶어, 그 순간 같은 컬렉션을 만진 다른 요청이 있는지 확인합니다. 단일 스레드 버그라면 요청이 몰릴 때가 아니라 특정 조건의 데이터가 들어올 때만 나타나는 경향이 있습니다. 멀티스레드 버그라면 같은 컬렉션 필드를 공유하는 스레드 풀의 동시성이 높을 때 자주 나타납니다.

---

## 6. 재발 방지 설계 규칙과 체크리스트

### 6.1 설계 규칙

- for-each, 스트림, `forEach` 콜백 안에서 순회 중인 컬렉션의 구조를 바꾸지 않습니다. 삭제는 `removeIf`, `Iterator.remove`, 새 컬렉션 생성 중 하나로 합니다.
- 인덱스 루프에서 삭제할 때는 뒤에서 앞으로 돌거나, 삭제한 경우 인덱스를 증가시키지 않습니다. 조건 삭제라면 `removeIf`를 우선합니다.
- Map을 정리할 때는 `entrySet().removeIf(...)`, `values().removeIf(...)`, `computeIfPresent`, 반복자 `remove`, 삭제할 키 목록 수집 중 하나를 사용합니다.
- `computeIfAbsent`, `compute`, `merge`, `removeIf`에 넘기는 람다·함수는 순수하게 유지하고, 같은 컬렉션이나 외부 상태를 수정하지 않습니다.
- `subList`는 짧게 쓰고 버립니다. 오래 보관해야 하면 `List.copyOf`나 `new ArrayList<>(...)`로 복사합니다.
- 컬렉션 필드를 여러 스레드가 공유하면 `CopyOnWriteArrayList`, `ConcurrentHashMap`, `Collections.synchronized*` + 수동 동기화, 불변 스냅샷 중 하나를 명시적으로 선택합니다.
- `Collections.synchronizedList`와 `synchronizedMap`은 순회, 스트림, 복합 연산까지 `synchronized` 블록으로 감쌉니다.
- 내부 컬렉션을 그대로 반환하지 말고 `List.copyOf`, `Collections.unmodifiableList`, `Map.copyOf`로 불변 뷰를 반환합니다. 구조 변경 자체를 막아 두면 CME가 날 코드가 줄어듭니다.
- `ConcurrentModificationException`을 `try-catch`로 삼키거나 재시도 루프로 감싸지 않습니다.

### 6.2 코드 리뷰 체크리스트

- for-each, `stream()`, `forEach` 블록 안에서 원본 컬렉션의 `add`, `remove`, `put`, `clear`, `removeAll`을 호출하지 않는가.
- 호출한 서비스 메서드나 콜백 안에서 원본 컬렉션을 수정하지 않는가.
- `remove(int)`와 `remove(Object)` 중 어떤 오버로드가 선택되는지 명확한가. `List<Integer>`나 `List<Long>`에서 `remove(1)` 같은 리터럴을 쓰지 않았는가.
- `subList`를 필드나 캐시에 저장하지 않았는가.
- 멀티스레드에서 공유하는 컬렉션인가. 그렇다면 동기화 범위 안에 순회와 복합 연산이 모두 들어가는가.
- 반환 타입이 내부의 수정 가능한 컬렉션을 그대로 노출하지 않는가.
- 삭제 로직 테스트가 "예외 없음"뿐 아니라 남은 요소까지 검증하는가.

### 6.3 안티패턴과 권장 코드

**표 6.1 자주 보는 안티패턴과 수정 방향**

| 안티패턴 | 증상 | 권장 |
|---|---|---|
| `for (X x : list) list.remove(x);` | CME, 또는 `size == cursor`가 되면 조용히 종료 | `list.removeIf(...)` 또는 `Iterator.remove()` |
| `for (int i = 0; i < list.size(); i++) list.remove(i);` | 요소 건너뜀 | 역방향 루프 또는 `removeIf` |
| `for (String k : map.keySet()) map.remove(k);` | CME | `entrySet().removeIf(...)`, 반복자 `remove`, 키 목록 수집 |
| `map.forEach((k, v) -> map.remove(k));` | 루프 종료 후 CME, 앞선 부수 효과 남음 | `values().removeIf(...)` |
| `map.computeIfAbsent(k, key -> { map.put(...); return ...; });` | HashMap은 CME, ConcurrentHashMap은 `Recursive update` | 계산 함수는 순수하게, 쓰기는 호출 후에 |
| `List<String> head = list.subList(0, 3);`를 오래 보관 | 원본 수정 후 CME | `List.copyOf(list.subList(0, 3))` |
| `Collections.synchronizedList`를 for-each로 순회 | 다른 스레드 개입 시 CME나 잘못된 값 | `synchronized (list) { ... }` 또는 `CopyOnWriteArrayList` |
| `return internalList;` | 호출자가 내부 컬렉션을 수정 | `List.copyOf(internalList)` |

### 6.4 예외를 다루는 올바른 자세

> `ConcurrentModificationException`은 고장이 아니라 탐지 신호입니다. 예외를 잡아서 넘기거나 반복문을 다시 돌리는 방식은 이미 실행된 부수 효과를 다시 실행하거나 숨길 뿐입니다. 대신 순회와 구조 변경을 분리하고, 공유 범위를 줄이고, 불변 스냅샷이나 동시성 컬렉션으로 소유권을 명확히 합니다.

필요하면 읽기 전용 계산에서 예외를 감지해 재시도하는 코드를 둘 수는 있지만, 그 경우에도 다시 실행할 작업이 순수한지 확인해야 합니다. 일반적으로는 구조 자체를 고치는 것이 먼저입니다.

---

## 7. 정리

`ConcurrentModificationException`은 `ArrayList`와 `HashMap` 같은 컬렉션의 fail-fast 반복자가 `modCount`와 `expectedModCount`를 비교해 던지는 신호입니다. 반복자를 만든 뒤 컬렉션을 구조적으로 수정하면 다음 `next()`에서 검사가 실패합니다. 가장 흔한 원인은 같은 스레드의 for-each 안에서 `list.remove`나 `map.remove`를 직접 호출하는 코드입니다.

진단 순서를 한 줄로 줄이면 이렇습니다.

1. 스택 트레이스의 JDK 프레임으로 컬렉션과 반복자 종류를 확인합니다.
2. 그 반복자를 만든 for-each, 스트림, `forEach` 호출을 찾습니다.
3. 그 안에서 원본 컬렉션의 구조 변경 호출을 찾고, 값 교체와 구분합니다.
4. 단일 스레드라면 `removeIf`, `Iterator.remove`, 새 컬렉션 생성으로 바꿉니다.
5. Map이면 `entrySet().removeIf`, `values().removeIf`, 반복자 `remove`, 키 목록 수집을 사용합니다.
6. `compute*`, `removeIf` 람다 안에서 같은 컬렉션을 수정하지 않았는지 확인합니다.
7. 멀티스레드라면 `CopyOnWriteArrayList`, `ConcurrentHashMap`, `Collections.synchronized*`와 동기화 범위를 점검합니다.
8. 최소 재현 테스트로 예외가 사라졌는지와 남은 요소가 정확한지 함께 검증합니다.

> CME를 없애는 가장 좋은 방법은 예외를 잡는 코드를 추가하는 것이 아니라, 순회하는 동안 구조가 바뀌지 않도록 설계하는 것입니다. 조회와 변경을 분리하고, 불변 스냅샷과 동시성 컬렉션을 목적에 맞게 고르면 이 예외는 다시 만나기 어려워집니다.

### 참고 문서

- [Java SE 21 `ArrayList` API 문서](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html)
- [Java SE 21 `HashMap` API 문서](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html)
- [Java SE 21 `AbstractList` API 문서(modCount)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/AbstractList.html)
- [Java SE 21 `Iterator` API 문서](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Iterator.html)
- [Java SE 21 `Collection` API 문서(removeIf)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collection.html)
- [Java SE 21 `List` API 문서(subList, spliterator, List.of)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html)
- [Java SE 21 `Collections` API 문서(synchronizedList, unmodifiableList)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html)
- [Java SE 21 `CopyOnWriteArrayList` API 문서](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CopyOnWriteArrayList.html)
- [Java SE 21 `ConcurrentHashMap` API 문서](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)
- [Java SE 21 `ImmutableCollections` API 문서](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ImmutableCollections.html)
- [OpenJDK 21u `ArrayList.java`](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/ArrayList.java)
- [OpenJDK 21u `AbstractList.java`](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/AbstractList.java)
- [OpenJDK 21u `HashMap.java`](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/HashMap.java)
- [OpenJDK 21u `Collections.java`](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/Collections.java)
- [OpenJDK 21u `CopyOnWriteArrayList.java`](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/concurrent/CopyOnWriteArrayList.java)
- [OpenJDK 21u `ConcurrentHashMap.java`](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java)
- [OpenJDK 21u `ImmutableCollections.java`](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/ImmutableCollections.java)
- [OpenJDK 21u `Arrays.java`](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/Arrays.java)
- [OpenJDK 21u `Iterator.java`](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/Iterator.java)
- [OpenJDK 21u `Collection.java`](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/Collection.java)
- [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
- [Java 심화: Java 24 Virtual Thread(JEP 491)](https://find-marshmello.tistory.com/304)
- [Java 트러블슈팅: CPU 100%와 스레드 deadlock 해결, jstack 스레드 덤프](https://find-marshmello.tistory.com/320)
- [실무에서 자주 터지는 Spring 버그 모음](https://find-marshmello.tistory.com/251)
