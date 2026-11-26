# Java 컬렉션 프레임워크 정리

## LinkedList는 여러 인터페이스를 구현한다

LinkedList는 List 인터페이스뿐만 아니라 Queue, Deque 인터페이스도 구현하고 있다.
즉, LinkedList 자체가 List이면서도 Queue, Deque도 된다.

```java
List<String> list = new LinkedList<>();   // 리스트로 사용
Queue<String> queue = new LinkedList<>();  // 큐로 사용
Deque<String> deque = new LinkedList<>();  // 덱으로 사용
```

선언 시 어떤 타입으로 받느냐에 따라 의도가 달라진다.
참조 타입을 인터페이스로 제한하면 해당 역할에 맞는 메서드만 노출되므로 코드의 의도가 명확해진다.

---

## Deque(Double-Ended Queue)란?

양쪽 끝에서 삽입과 삭제가 모두 가능한 자료구조다.
일반 Queue는 FIFO만 가능하지만, Deque는 앞/뒤 어디서든 가능하다.

### 주요 메서드

| 동작 | 앞(First) | 뒤(Last) |
|------|-----------|----------|
| 삽입 | `offerFirst()` | `offerLast()` |
| 삭제 | `pollFirst()` | `pollLast()` |
| 조회 | `peekFirst()` | `peekLast()` |

### Deque 하나로 Stack과 Queue 둘 다 가능

```java
Deque<String> deque = new ArrayDeque<>();

// Stack처럼 (LIFO)
deque.push("A");      // 앞에 넣고
deque.pop();           // 앞에서 빼기

// Queue처럼 (FIFO)
deque.offerLast("A");  // 뒤에 넣고
deque.pollFirst();     // 앞에서 빼기
```

Java 공식 문서에서도 Stack 클래스 대신 Deque를 스택 용도로 쓰라고 권장한다.
Stack은 Vector 기반이라 불필요한 동기화 오버헤드가 있기 때문이다.

### Deque를 만든 이유

- Queue만으로는 부족한 상황이 있다 (양방향 조작, undo, 작업 스틸링 등)
- Stack 클래스를 대체하기 위해
- 인터페이스이므로 구현체를 자유롭게 교체 가능

---

## Deque는 인터페이스이고, LinkedList는 구현체다

Deque가 LinkedList인 것이 아니라, LinkedList가 Deque를 구현한 것이다.

```
Deque (인터페이스) — "양쪽에서 넣고 뺄 수 있어야 한다"는 계약
  ├── ArrayDeque (구현체) — 배열 기반
  └── LinkedList (구현체) — 연결 리스트 기반
```

- **"모든 LinkedList는 Deque이다"** → 맞다
- **"모든 Deque가 LinkedList다"** → 틀리다

인터페이스를 `implements`하면 그 인터페이스의 모든 메서드를 반드시 구현해야 한다.
일부만 구현하면 컴파일 에러가 나고, 일부만 구현하려면 `abstract class`로 선언해야 한다.

---

## 구현체는 여러 인터페이스를 동시에 구현한다

```
LinkedList implements List, Deque, Queue, Serializable, Cloneable
HashSet implements Set, Serializable, Cloneable
ArrayList implements List, RandomAccess, Serializable, Cloneable
```

하나의 구현체가 여러 역할(인터페이스)을 동시에 수행한다.
하나의 알고리즘만으로 구현된 게 아니다.

---

## 인터페이스와 구현체를 분리하는 이유

근본적인 이유는 **변경에 유연하게 대응하기 위해서**다.

### 구현체를 직접 쓰면

```java
ArrayList<String> names = new ArrayList<>();
// 100군데에서 이 타입을 씀 → 바꿀 때 100군데 수정
```

### 인터페이스로 선언하면

```java
List<String> names = new ArrayList<>();
// 바꿀 때 이 한 줄만 수정하면 끝
List<String> names = new LinkedList<>();
```

### 세 가지 이유 정리

| 이유 | 설명 |
|---|---|
| **변경 용이성** | 구현체를 바꿔도 나머지 코드를 안 건드림 |
| **의도 표현** | `List`로 선언하면 "순서 있는 목록"이라는 의도가 명확 |
| **확장성** | 새로운 구현체를 만들어도 기존 코드와 호환됨 |

핵심은 **"무엇을 하느냐(인터페이스)"와 "어떻게 하느냐(구현체)"를 분리**하는 것이다.
이것이 객체지향의 **다형성(Polymorphism)**의 기본 원리이고,
Java 컬렉션 프레임워크가 이 원칙 위에 설계되어 있다.
