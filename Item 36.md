# Item 36 비트 필드 대신 EnumSet을 사용하라

<br>



열거한 값들이 주로 집합으로 사용될 경우, 예전에는 각 상수에 서로 다른 2의 거듭제곱 값을 할당한 정수 열거 패턴을 사용해 왔다

###### before

```java
public class Text {
    // 0001
    public static final int STYLE_BORD = 1 << 0;
    // 0010
    public static final int STYLE_ITALIC = 1 << 1;
    // 0100
    public static final int STYLE_UNDERLINE = 1 << 2;
    // 1000
    public static final int STYLE_STRIKETHROUGH = 1 << 3;

    // 매개변수 styles는 0개 이상의 STYLES_ 상수를 비트별 OR한 값이다
	public void applyStyles(int styles) { ... } 
}
```

**비트 필드(bit field)** 

- 비트별 OR를 사용해 여러 상수를 하나의 집합으로 모을 수 있으며, 이렇게 만들어진 집합

**장점**

-  비트별 연산을 사용해 합집합과 교집합같은 집합 연산을 효율적으로 수행할 수 있다

**단점**

- 비트 필드 값이 그대로 출력되면 단순한 정수 열거 상수를 출력할 때보다 해석하기가 훨씬 어렵다
- 비트 필드 하나에 녹아 있는 모든 원소를 순회하기도 까다롭단
- 최대 몇 비트가 필요한지를 API 작성 시 미리 예측하여 적절한 타입을 선택해야 한다 

<br>



`java.util` 패키지의 **EnumSet** 클래스는 열거 타입 상수의 값으로 구성된 집합을 효과적으로 표현

- Set 인터페이스를 완벽히 구현하며, 타입 안전하고 다른 어떤 Set 구현체와도 함께 사용할 수 있다
- BUT, **EnumSet의 내부는 비트 벡터로 구현**되었다
  - 원소가 64개 이하라면, EnumSet 전체를 long 변수 하나로 표현 가능

###### after

```java
public class Text {
    public enum Style { BOARD, ITALIC, UNDERLINE, STRIKETHROUGH }
    
    // 어떤 Set을 넘겨도 되나, EnumSet이 가장 좋다
    // @Param example -> EnumSet.of(Style.BOLD, Style.ITALIC)
    public void applyStyles(Set<Style> styles) { ... }
}
```

