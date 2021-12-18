# Item 89 인스턴스 수를 통제해야 한다면 readResolve보다는 열거 타입을 사용하라

<br>



하단 클래스의 선언에 `implements Serializable`을 추가하는 순간 더 이상 싱글턴이 아니게 된다

```java
public class Elvis {
    public static final Elvis INSTANCE = new Elvis();
    private Elvis() { ... }
    // ...
}
```

- `readResolve` 기능을 이용하면 `readObject`가 만들어낸 인스턴스를 다른 것으로 대체할 수 있다
  - 역직렬화한 객체의 클래스가 readResolve 메소드를 적절히 정의해뒀다면 
    역직렬화 후 새로 생성된 객체를 인수로 이 메소드가 호출되고 
    이 메소드가 반환한 객체 참조가 새로 생성된 객체를 대신해 반환

<br>



Serializable을 구현한다면 하단의 `readResolve` 메소드를 추가해 싱글턴이라는 속성을 유지할 수 있다

```java
private Object readResolve() {
    return INSTANCE;	// 역직렬화한 객체는 무시하고 클래스 초기화 때 만들어진 Elvis 인스턴스를 반환
}
```

- 사실 `readResolve` 메소드를 인스턴스 통제 목적으로 사용한다면? -> 객체 참조 타입 인스턴스 필든ㄴ 모두 `transient`로 선언해야 한다

<br>



---

<br>



직렬화 가능한 인스턴스 통제 클래스를 열거 타입을 이용해 구현하면 선언한 상수 외의 다른 객체는 존재하지 않음을 자바가 보장해준다

```java
public enum Elvis {
	INSTANCE;
    private String[] favoriteSongs = {"A", "B"};
    // ...
}
```

- 훨씬 안정적

<br>



---

<br>



#### readResolve 메소드 방식이 완전히 쓸모없는 것일까? No

- 직렬화 가능 인스턴스 통제 클래스를 작성해야 하는데, 컴파일 타임에는 어떤 인스턴스들이 있는지 알 수 없는 상황이라면 열거 타입으로 표현하는 것이 불가능 -> readResolve 사용

##### 주의

- 접근성이 매우 중요
  - final 클래스라면 readResolve 메소드는 private
  - final 클래스가 아니라면?
    - private로 선언: 하위 클래스에서 사용할 수 없다
    - package-private로 선언 : 같은 패키지에 속한 하위 클래스에서만 사용
    - protected or public로 선언 : 이를 재정의하지 않은 모든 하위 클래스에서 사용 가능 