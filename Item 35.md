# Item 35 ordinal 메서드 대신 인스턴스 필드를 사용하라

<br>



대부분의 **Enum 타입의 상수**는 자연스럽게 **1:1 대응**하는 **정수값**을 가진다

#### ordinal

- 해당 상수가 **Enum 타입 중 몇 번째 위치인지를 반환**하는 메소드



#### ordinal의 단점

ordinal example 

```java
public enum Ensemble {
    SOLO, DUET, TRIO, QUARTET, QUINTET,		// 1, 2, 3, 4, 5
    SEXTET, SEPTET, OCTET, NONET, DECTET;	// 6, 7, 8, 9, 10
    
    public int numberOfMusicians() { return ordinal() + 1; }		// ordinal 사용
}
```

- 동작은 정상적 But 유지보수 최악
- 상수의 선언 순서를 바꾸는 순간 numberOfMusicians의 의도와 값이 달라진다 
- 이미 사용중인 정수와 값이 같은 상수는 추가할 방법이 없다
- 값을 중간에 비워둘 수 없다
  - 또는 dummy 상수를 중간에 추가하는 수 밖에

##### 결론 : 코드가 깔끔하지 못할 뿐 아니라, 쓰이지 않는 값이 많아질수록 실용성이 떨어진다

<br>



#### 해결책

- 열거 타입 상수에 연결된 값은 orinal 메소드로 얻지 말고, **인스턴스 필드에 저장**

example

```java
public enum Ensemble {
    SOLO(1), DUET(2), TRIO(3), QUARTET(4), QUINTET(5),		
    SEXTET(6), SEPTET(7), OCTET(8), NONET(9), DECTET(10);
    
    private final int numberOfMusicians;	// field
    Ensumble(int size) { this.numberOfMusicians = size; }
    public int numberOfMusicians() { return numberOfMusicians; }
}
```

<br>



#### 결론

>  ordinal을 쓰지 말자
>
> 이 메소드는 EnumSet과 EnumMap 같이 열거 타입 기반의 범용 자료구조에 쓸 목적으로 설계되었다

