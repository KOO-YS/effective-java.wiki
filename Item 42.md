# Item 42 익명 클래스보다는 람다를 사용하라

<br>



###### 과거 익명 클래스의 인스턴스를 함수 객체로 사용하는 기법

```java
Collections.sort(words, new Comparator<String>() /*정렬을 담당하는 추상 전략*/) {
    // 구체적인 전략을 익명 클래스로 구현 
    public int compare(String s1, String s2) {
		return Integer.compare(s1.length(), s2.length());
    }
});
```

- 익명 클래스 방식은 코드가 너무 길기 때문에 자바는 함수형 프로그래밍에 적합하지 않았다

<br>



자바 8에 와서 **[추상 메소드 하나짜리 인터페이스]**는 특별한 의미를 인정받아 특별한 대우를 받게 되었다

지금의 **[함수형 인터페이스]**로 불리는 이 인터페이스들의 인스턴스를 **[람다식(Lambda expression)]**이라고 말한다

람다는 함수나 익명 클래스와 개념은 비슷하지만 코드는 훨씬 간결하다

##### 람다식을 함수 객체로 사용한 기법

```java
Collections.sort(words, 
                 // 컴파일러가 문맥을 살펴 타입을 추론
                (s1, s2) -> Integer.compare(s1.length(), s2.length()));
```

\+ 타입을 명시해야 코드가 더 명확할 때만 제외하고는, 람다의 모든 매개변수 타입은 생략할 것

-> 컴파일러가 타입을 추론하는 데 필요한 타입 정보 대부분을 제네릭에서 얻기 때문

<br>



##### 람다 자리에 비교자 생성 메소드 사용

```java
Collections.sort(words, comparingInt(String::length));
```

##### java 8 List 인터페이스에 추가된 sort 메소드

```java
words.sort(comparingInt(String::length));
```

- 람다를 언어 차원에서 지원하면서 기존에는 적합하지 않았던 곳에서도 함수 객체를 실용적으로 사용할 수 있게 되었다

<br>



##### 기존 Item 34의 코드를 람다로 바꿔보자

###### before

```java
public enum Operation {
    PLUS("+") {
        @Override
        public double apply(double x, double y) {
            return x + y;
        }
    }, MINUS("-") {
        @Override
        public double apply(double x, double y) {
            return x - y;
        }
    }, TIMES("*") {
        @Override
        public double apply(double x, double y) {
            return x*y;
        }
    }, DIVIDE("/") {
        @Override
        public double apply(double x, double y) {
            return x/y;
        }
    };

    private final String symbol;
    Operation(String symbol) {
        this.symbol = symbol;
    }

    @Override
    public String toString() {
        return symbol;
    }

    public abstract double apply(double x, double y);
}
```

###### after

```java
public enum Operation {
    PLUS ("+", (x, y) -> x+y),
    MINUS ("-", (x, y) -> x-y),
    TIMES ("*", (x, y) -> x*y),
    DIVIDE("/", (x, y) -> x/y);
    
           ...       
}
```

#### :alembic:

상단의 예시를 보면 상수별 클래스 몸체는 더 이상 사용할 이유가 없다고 느낄지 모르지만,

람다는 이름이 없고 문서화도 불가능하다. 따라서 코드 자체로 동작이 명확히 설명되지 않거나 코드 줄 수가 많아지면 람다를 쓰지 말아야 한다

<br>



##### 람다로 대체할 수 없는 곳은?

- 람다는 함수형 인터페이스에서만 쓰인다
  - 추상 클래스의 인스턴스를 만들 때, 람다 사용 불가
- 람다는 자신을 참조할 수 없다
  - 람다에서 this 키워드는 바깥 인스턴스를 가리킨다
  - 함수 객체가 자기 자신을 참조해야 한다면 반드시 익명 클래스를 써야 한다

<br>



람다도 익명 클래스처럼 직렬화 형태가 구현별(or 가상머신별) 다를 수 있다

따라서 람다를 직렬화하는 일은 극히 삼가야 한다

직렬화해야만 하는 함수 객체가 있다면, private 정적 중첩 클래스(item 24)의 인스턴스를 사용하자

