# Item 26 Raw 타입은 사용하지 말라

<br>



#### 제네릭 클래스 or 제네릭 인터페이스 -> 제네릭 타입

- 클래스와 인터페이스 선언에 타입 매개변수가 쓰임
- 일련의 매개변수화 타입(parameterized type)을 정의
- 제네릭 타입을 하나 정의하면 그에 딸린 raw type도 함께 정의된다
  - **raw type** : 제네릭 타입에서 타입 매개변수를 전혀 사용하지 않을 때. 타입 선언에서 제네릭 타입 정보가 전부 지워진 것처럼 동작하는데, 제네릭이 도래하기 전 코드와 호환되도록 하기 위함



#### 제네릭 사용 전

컬렉션 선언

```java
private final Collection stamps = ...;	
```

실수로 Stamp 대신 Coin을 넣어도 아무 오류없이 컴파일되고 실행된다

```java
stamps.add(new Coin(...));
```

컬렉션에서 이 동전을 다시 꺼내기 전에는 오류를 알아채지 못한다 -> **발견 시점 : 런타임** 

```java
for (Iterator i = stamps.iterator()); i.hasNext(); ) {
    Stamp stamp = (Stamp) i.next();		// ClassCastException
    stamp.cancel();
}
```

<br>



#### 제네릭 사용 후

stamps에는 Stamp의 인스턴스만 넣어야 함을 컴파일러가 인지 -> **발견 시점 : 컴파일**

```java
private final Collection<Stamp> stamps = ...;
```

<br>



raw type을 쓰는 걸 언어 차원에서 막아 놓지는 않았지만 절대로 써서는 안 된다

raw type을 쓰면 제네릭이 안겨주는 안전성과 표현력을 모두 잃게 만든다

아직 남겨둔 이유는 단지 **호환성** 때문



#### [ List ]  vs [ List\<Object> ]

- List : 제네릭 타입에서 완전히 발을 뺀 것

- List\<Object> : 모든 타입을 허용한다는 의사를 컴파일러에 명확히 전달

List\<String>은 로 타입 List의 하위 타입이지만, List\<Object>의 하위 타입은 아니다 -> 확고

그렇기 때문에 로 타입의 사용은 타입 **안전성**을 잃게 된다

 

#### 원소의 타입을 모를 경우

- 비한정적 와일드카드(unbounded wildcard type) 타입을 대신 사용
- 제네릭 타입을 쓰고 싶지만 실제 타입 매개변수가 무엇인지 신경 쓰고 싶지 않을 때 사용 -> 제네릭에 `?`
- 컬렉션의 타입 불변식을 훼손하지 못하게 막는다



#### 로 타입을 사용하는 예외

- class 리터럴에는 로 타입을 써야 한다
  - 자바 명세에는 class 리터럴에 매개변수화 타입을 사용하지 못하게 했다 (배열&기본 타입 가능)
- instanceof 연산자
  - 런타임에는 제네릭 타입 정보가 지워지므로 instanceof 연산자는 비한정적 와일드카드 타입 이외의 매개변수화 타입에는 적용할 수 없다

