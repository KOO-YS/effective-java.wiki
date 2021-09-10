# Item 31 한정적 와일드카드를 사용해 API 유연성을 높여라

<br>



매개변수화 타입은 불공변(invariant)이다.

> 서로 다른 타입 Type1과 Type2가 있을 때 List\<Type1>은 List\<Type2>의 하위 타입도 상위 타입도 아니다.



#### Question

Integer는 Number의 하위 클래스이다

```java
public final class Integer extends Number { ... }
```

Stack\<Number>의 인스턴스에 Iterable\<Integer> 값을 담는다면?

논리적으로는 잘 동작해야 할 것 같지만, 실제로는 에러 발생 

`error: incompatible types: Iterable<Integer> cannot be converted to Iterable<Number> numberStack.pushAll(integers);`

<br>



#### Solution

자바는 이런 상황에 대처할 수 있는 **한정적 와일드카드 타입**이라는 특별한 매개변수화 타입을 지원

**기존**

```java
public void pushAll(Iterable<E> src) {
    for (E e : src)
        push(e);
}
```

 **한정적 와일드카드 타입**

```java
public void pushAll(Iterable<? extends E> src) {	// 'E의 하위타입'의 Iterable
    for (E e : src)
        push(e);
}
```

- 하위 클래스를 사용해도 말끔히 컴파일 된다 -> 타입 안전

<br>



#### \* 반대의 경우

##### 기존 문제

```java
public void popAll(Collection<E> dst) {
    while(!isEmpty()) {
        dst.add(pop());
    } 
}
```

- 이번에도 주어진 컬렉션의 원소 타입이 스택의 원소 타입과 일치한다면 말끔히 컴파일
- `Stack<Number>` 의  `numberStack.popAll( Object의 Collection )`를 동작시키면?
  - Number가 Object의 하위 타입이더라도 에러 발생

**한정적 와일드카드 타입 해결**

```java
public void popAll(Collection<? super E> dst) {
    while (!isEmpty()) {
		dst.app(pop());        
    }
}
```

- 말끔히 컴파일

<br>



##### 유연성을 극대화하려면 원소의 생산자나 소비자용 입력 매개변수에 와일드카드 타입을 사용하라

<br>



#### TIP

1. 

> ##### 펙스 (PECS) : producer-extends, consumer-super

매개변수화 타입 T가 생산자라면 \<? extends T>를 사용

소비자라면 \<? super T>를 사용

2. 

> ##### 반환 타입에는 한정적 와일드카드 타입을 사용하면 안 된다.
>
> 유연성을 높여주기는 커녕 클라이언트 코드에서도 와일드카드 타입을 써야하기 때문

3. 

클래스 사용자가 와일드카드 타입을 신경 써야 한다면 그 API에 무슨 문제가 있을 가능성이 크다

<br>



<br>



---

타입 매개변수와 와일드카드에는 공통되는 부분이 있어서, 메소드를 정의할 때 둘 중 어느것을 사용해도 괜찮을 때가 많다.

example

```java
// 비한정적 타입 매개변수 사용
public static <E> void swap(List<E> list, int i, int j);
// 비한정적 와일드카드 사용
public static void swap(List<?> list, int i, int j);
```

- public API라면 둘 중 두번째가 났다.
  - 어떤 리스트던 이 메소드에 넘기면 명시한 인덱스의 원소들을 교환해줄 것
  - 신경 써야 할 타입 매개변수도 없다

##### 규칙

- 메소드 선언에 타입 매개변수가 한 번만 나오면 와일드카드로 대체
  - 한정적 타입 매개변수 -> 한정적 와일드 카드, 비한정적 타입 매개변수 -> 비한정적 와일드 카드

> p.189 -> question??