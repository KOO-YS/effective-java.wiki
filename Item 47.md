# Item 47 반환 타입으로는 스트림보다 컬렉션이 낫다

<br>



일련의 원소, 시퀀스를 반환하는 다양한 메소드가 존재하며, 

이런 메소드의 반환 타입으로는 **Collection, Set, List** 같은 **컬렉션 인터페이스** 혹은 **Iterable**이나 **배열**을 사용했다.

<br>



#### 이 중 가장 적합한 타입을 선택하는 법

- 기본은 **컬렉션 인터페이스 사용**
- for-each 문에서만 쓰이거나, 반환된 원소 시퀀스가 일부 Collection 메소드를 구현할 수 없을 때 **Iterable 인터페이스 사용**
- 반환 원소들이 기본 타입 or 성능에 민감하다면 **배열 사용**

#### :x: java 8 스트림 이후 타입 선택이 복잡해졌다

스트림은 반복(iteration)을 지원하지 않는다. 스트림과 반복을 알맞게 조합해야 좋은 코드가 나온다.

API를 스트림만 반환하도록 짜놓았다면, 반환된 스트림을 for-each로 반복이 번거로울 것

##### BUT 

##### 사실 Stream 인터페이스는 Iterable 인터페이스가 정의한 추상 메소드를 전부 포함할 뿐만 아니라, 

##### Iterable 인터페이스가 정의한 방식대로 동작

그럼에도 for-each로 스트림을 반복할 수 없는 이유는 바로 Stream이 Iterable을 확장(extend)하지 않았기 때문

<br>



Stream의 iterator 메소드에 메소드 참조를 건네면 해결될 것 같지만, 

```java
for (ProcessHandle ph : ProcessHandle.allProcesses()::iterator) {
    // 프로세스 처리
}
// ERROR -> 하지만 자바 타입 추론의 한계로 컴파일되지 않는다
```

아쉽게도 이 코드는 컴파일 에러를 발생시킨다

이 오류를 바로 잡기 위해서 **메소드 참조 -> 매개변수화된 Iterable** 로 형변환 해야 한다

```java
for (ProcessHandle ph : (Iterable<ProcessHandle>)ProcessHandle.allProcesses()::iterator) {
    // 프로세스 처리
}
```

작동은 하지만 코드가 난잡하고 직관성이 떨어진다

가독성을 위해 어댑터 메소드를 사용

```java
public static <E> Iterable<E> iterableOf(Steam<E> stream) {
    return stream::iterator;
}
```

```java
for ( ProcessHandle ph : iterable(ProcessHandle.allProcesses()) ) {
    // 프로세스 처리
}
```

어댑터를 사용하면 어떤 스트림도 for-each문으로 반복 가능

<br>



##### 이 메소드가 오직 스트림 파이프라인에서만 쓰일 걸 안다면, 스트림 반환 가능

##### BUT, 반환된 객체들이 반복문에서만 쓰일 걸 안다면 Iterable을 반환

하지만 공개 API를 작성할 때는 스트림 파이프라인을 사용하는 사람과 반복문에서 쓰려는 사람 모두를 배려할 것

###### example

##### Collection 인터페이스

- Iterable의 하위 타입이며 stream 메소드도 제공하니 반복과 스트림을 동시에 지원

- 원소 시퀀스를 반환하는 공개 API 반환 타입에는 Collection이나 그 하위 타입을 쓰는 게 일반적으로 최선

- Arrays 역시 `Arrays.asList`, `Stream.of` 메소드로 손쉽게 반복과 스트림을 지원할 수 있다

- 반환하는 시퀀스의 크기가 메모리에 올려도 안전할 만큼 작다면 `ArrayList`, `HashSet` 같은 표준 컬렉션 구현체를 반환하는 게 최선

- ##### 하지만 단지 컬렉션을 반환한다는 이유로 덩치 큰 시퀀스를 메모리에 올려서는 안된다

<br>



#### 반환할 시퀀스가 크지만 표현을 간결하게 할 수 있다면 전용 컬렉션을 구현하는 방안 검토

##### example

주어진 집합의 멱집합(한 집합의 모든 부분집합을 원소로 하는 집합)을 반환하는 상황

원소 개수가 n개면 멱집합의 원소 개수는 2^n개이다

##### 그러니 표준 컬렉션 구현체에 멱집합을 저장하는 것은 매우 위험

##### BUT, AbstractList를 이용하면 전용 컬렉션을 손쉽게 구현 가능

- 인덱스의 n번째 비트 값은 멱집합의 해당 원소가 원래 집합의 n번째 원소를 포함하는지 여부를 알려준다

```java
public class PowerSet {
    public static final <E>Collection<Set<E>> of(Set<E> s) {
        List<E> src = new ArrayList<>();
        if (src.size() > 30)
            throw new IllegalArgumentException("집합에 원소가 너무 많습니다 (최대 30개) : "+s);
        return new AbstractList<Set<E>>() {
            @Override
            public Set<E> get(int index) {
                Set<E> result = new HashSet<>();
                for (int i=0; index != 0; index >>= 1)
                    if ((index&1) ==  1)
                        result.add(src.get(i));
                return result;
            }

            @Override
            public int size() {
                // 멱집합의 크기는 2의 n 거듭제곱 (n: 집합의 원소 수)
                return 1 << src.size();
            }
            
            @Override
            public boolean contains(Object o) {
                return o instanceof Set && src.containsAll((Set)o);
            }
        };
    }
}
```

- AbstractCollection을 활요해서 Collection 구현체를 작성할 때는 Iterable용 메소드 외에 2개만 더 구현하면 된다 -> `contains`, `size`
  - (반복이 시작되기 전 시퀀스의 내용을 확정할 수 없는 등의 이유로) 두 매소드를 구현하는 게 불가능할 때는 컬렉션보다는 스트림이나 Iterable을 반환하는 편이 낫다

<br>



#### 단순히 구현하기 쉬운 쪽을 선택하기도 한다

##### example

입력 리스트의 연속적인 부분리스트를 모두 반환하는 메소드 작성

- 필요한 부분리스트를 만들어 표준 컬렉션에 담는 코드 -> 짧다
- BUT, 이 컬렉션은 입력 리스트 크기의 거듭제곱만큼 메모리를 차지한다

- 기하급수적으로 늘어나는 멱집합보다는 낫지만, 역시 좋은 방식이 아님은 확실하다

```java
public class SubLists {
    public static <E> Stream<List<E>> of(List<E> list) {
        // 빈 리스트를 추가
        return Stream.concat(Stream.of(Collections.emptyList()),
                        // 모든 프리픽스 & 서픽스로 구성된 스트림 만들기
             			prefixes(list).flatMap(SubLists::suffixes));
    }
    private static <E> Stream<List<E>> prefixes(List<E> list) {
        return IntStream.rangeClosed(1, list.size())
                .mapToObj(end -> list.subList(0, end));
    }
    private static <E> Stream<List<E>> suffixes(List<E> list) {
        return IntStream.range(0, list.size())
                .mapToObj(start -> list.subList(start, list.size()));
    }
}
```

<br>



---

스트림을 반환하는 두 가지 구현을 보았을 때 유용하게 사용 가능

BUT, 반복을 사용하는 게 더 유용한 상황에서도 사용자는 

-  그냥 스트림을 사용하거나
- Stream을 Iterable로 변환해주는 어댑터를 이용해야 한다

이러한 방식은 클라이언트 코드를 어수선하게 만들고 속도가 느려진다

<br>



#### 결론

- 원소 시퀀스를 반환하는 메소드를 작성할 떄는, 이를 **스트림으로 처리하기를 원하는 사용자**와 **반복으로 처리하길 원하는 사용자**가 모두 있음을 떠올리고 둘 모두 고려하자
- 컬렉션을 반환할 수 있다면 그렇게 하자
- 반환 전 이미 원소들을 컬렉션에 담아 관리하고 있거나, 컬렉션을 하나 더 만들어도 될 정도로 원소 개수가 적다면 ArrayList 같은 표준 컬렉션에 담아 반환하자
- 컬렉션을 반환하는게 불가능하다면 스트림과 Iterable중 더 자연스러운 것을 반환하라



 

