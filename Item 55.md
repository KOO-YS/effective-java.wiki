# Item 55 옵셔널 반환은 신중히 하라

<br>



#### 자바 8 이전 메소드가 특정 조건에서 값을 반환할 수 없을 때 취할 수 있는 선택지

- 예외를 던진다
-  반환 타입이 객체 참조라면 null을 반환한다

두 방법 다 모두 허점이 있다

- 예외는 진짜 예외적인 상황에서만 사용해야 하며, 예외를 생성할 때 스택 추적 전체를 캡쳐해야 하므로 비용도 만만치 않다
- null을 반환하면 이런 문제가 생기지 않지만, null을 반환할 수 있는 메소드 호출 시에는 별도의 null  처리 코드를 추가해야 한다
  - null 처리를 무시하고 반환된 null 값을 어딘가에 저장해두면 언젠가 `NullPointerException`이 반환될 수 있다
  - 특히나 근본적인 null 반환 원인이 아닌 전혀 상관없는 코드에서 반환되면 치명적

<br>



#### 자바 8 이후 추가된 선택지

**Optional<T>** : null이 아닌 T 타입의 참조를 하나 담거나, 혹은 아무것도 담지 않을 수 있다

- 아무것도 담지 않은 옵셔널은 '비었다'라고 말한다

- 어떤 값을 담은 옵셔널은 '비지 않았다'고 한다

- ##### 원소를 최대 1개 가질 수 있는 불변 컬렉션

  - 참고 : Optional\<T>이 Collection\<T>를 구현하지는 않았다

- 보통 T를 반환해야 하지만 특정 조건에서는 아무것도 반환하지 않아야할 때 T 대신 Optional\<T>를 반환하도록 선언하면 된다

  - 유효한 값이 없을 때는 빈 결과를 반환하는 메소드가 만들어진다

- 옵셔널을 반환하는 메소드는 예외를 던지는 메소드보다 유연하고 사용하기 쉬우며, null을 반환하는 메소드보다 오류 가능성이 작다

<br>



###### example

주어진 컬렉션에서 최댓값을 뽑아주는 메소드

```java
public static <E extends Comparable<E>> E max(Collection<E> c) {
    if (c.isEmpty())
        throw new IllegalArgumentException("빈 컬렉션");
    E result = null;
    for (E e : c)
        if (result == null || e.compareTo(result) > 0)
            result = Objects.requireNonNull(e);
    return result;
}
```

- 빈 컬렉션을 건네면 `IllegalArgumentException`을 던진다

<br>



###### 개선된 example

Optional을 반환하도록 구현

```java
public static <E extends Comparable<E>> Optional<E> max(Collection<E> c) {
    if (c.isEmpty())
        return Optional.empty();	// 정적 팩토리 사용

    E result = null;
    for (E e : c)
        if (result == null || e.compareTo(result) > 0)
            result = Objects.requireNonNull(e);
    return Optional.of(result);
}
```

- 반환값에 null을 포함하고 싶다면 `Optional.ofNullable(value)` 사용
  - BUT 옵셔널을 반환하는 메소드에 절대 null을 반환하지 말자. 옵셔널 도입 취지를 어긋난다

<br>



스트림의 종단 연산 중 상당수가 옵셔널을 반환한다

###### 스트림 버전으로 변형된 example

```java
public static <E extends Comparable<E>> Optional<E> max(Collection<E> c) {
    return c.stream().max(Comparator.naturalOrder());
}
```

<br>



#### WHY? 왜 null을 반환하거나 예외를 던지는 대신 옵셔널 반환을 선택할까?

옵셔널은 **검사 예외**와 취지가 비슷 -> 반환 값이 없을 수도 있음을 API 사용자에게 명확히 알려준다

비검사 예외를 던지거나 null을 반환한다면 사용자가 그 사실을 인지하지 못한다

검사 예외를 던지는 대신, 클라이언트에서는 반드시 이에 대처하는 코드를 작성해넣어야한다

:heavy_plus_sign:

메소드가 옵셔널을 반환한다면 클라이언트는 값을 받지 못했을 때 취할 행동을 선택해야 한다

<br>



#### 메소드가 옵셔널을 반환한다면 클라이언트는 값을 받지 못했을 때 취할 행동 

1. 기본값 설정
    ```java
    String lastWordInLexicon = max(words).orElse("단어 없음");
    ```
    
    - 만약 기본값 설정 비용이 부담이 된다면?
    
      > `Supplier<T>`를 인수로 받는 `orElseGet`을 사용하면, 값을 처음 필요할때 즉석으로 생성하므로 초기 설정 비용을 낮출 수 있다

2. 상황에 맞는 예외를 던질 수 있다

   ```java
   Toy myToy = max(toys).orElseThrow(TemperTantrumException::new);
   ```

3. 항상 값이 채워져 있다고 확신한다면 곧바로 값을 꺼내 쓸 수 있다 (신중)

   ```java
   Element lastNobleGas = max(Elements.NOBLE_GASES).get();
   ```

4. `isPresent` 메소드로 옵셔널이 비어있는지 여부를 반환한다
   - 실제로 `isPresent`를 쓴 메소드 중 상당수는 앞서 언급한 메소드로 대체 가능하니 주의 -> 더 짧고 명확한 용법에 맞는 코드를 추구하자

<br>



자바 9 이후 Optional에 `stream()` 메소드가 추가되었다

- Optional을 Stream으로 변환해주는 어댑터
- 옵셔널에 값이 있으면 그 값을 원소로 담은 스트림으로, 값이 없다면 빈 스트림으로 변환한다

<br>



#### 옵셔널 주의점

반환값으로 옵셔널을 사용한다고 해서 무조건 득이 되는 건 아니다

- 컬렉션, 스트림, 배열, 옵셔널 같은 컨테이너 타입은 옵셔널로 감싸면 안된다
  - 빈 Optional\<List\<T>>을 반환하기 보다는 빈 List\<T>를 반환하는 게 좋다
  - 빈 컨테이너를 그대로 반환하면 클라이언트에 옵셔널 처리 코드를 넣지 않아도 된다

##### 메소드 반환 타입을 T 대신 Optional\<T>로 선언해야 할 경우

- 결과가 없을 수 있으며, 클라이언트가 이 상황을 특별하게 처리해야 한다면 Optional\<T>를 반환한다

박싱된 기본 타입을 담는 옵셔널은 기본 타입 자체보다 무거울 수 밖에 없다

- 자바 API에는 int, long, double 전용 옵셔널 클래스들이 준비되어 있다
  - OptionalInt, OptionalLong, OptionalDouble
- 박싱된 기본 타입을 담는 옵셔널 대신, 기본 타입 전용 옵셔널을 사용 











