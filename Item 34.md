# Item 34 int 상수 대신 열거 타입을 사용하라

<br>



#### 열거 타입

- 일정 개수의 상수 값을 정의한 다음, 그 외의 값은 허용하지 않는 타입



###### 정수 열거 패턴  example

```java
public static final int APPLE_FUJI = 0;
public static final int APPLE_PIPPIN = 1;
public static final int APPLE_GRANNY_SMITH = 2;

public static final int ORANGE_NAVEL = 0;
public static final int ORANGE_TEMPLE = 1;
public static final int ORANGE_BLOOND = 2;
```

###### 단점 

- 타입 안전을 보장할 방법이 없다
- 모든 이름이 `APPLE_`, `ORANGE_`로 시작한다
  - 정수 열거 패턴은 별도 이름 공간을 지원하지 않음
  - 어쩔 수 없이 접두어를 써서 이름 충돌을 방지 
- `APPLE_FUJI`와 `ORANGE_NAVEL`의 값을 구분할 수 없다
- 프로그램이 깨지기 쉽다
  - 평범한 상수를 나열한 것뿐
  - 컴파일 시, **상수 숫자 값이** **그대로** 클라이언트 데이터에 새겨지기 때문에, **상수의 값이 바뀌면 클라이언트도 반드시 다시 컴파일**해야 한다

<br>



정수 상수를 문자열로 만들거나 다른 처리를 하기 위해,

정수 열거 그룹에 속한 모든 상수를 한 바퀴 순회하는 식으로 사용해야 한다...

정수 대신 문자열 상수 패턴도 있지만, **이름 대신 값으로만 문자열 뜻을 입력하기에 오히려 더 안좋다**



<br>



열거 패턴의 단점을 극복할 수 있는 대안

#### 열거 타입 (Enum Type)

###### enum example

```java
public enum Apple { FUJI, PIPPIN, GRANNY_SMITH }
public enum Orange { NAVEL, TEMPLE, BLOOD }
```

- 열거 타입은 **완전한 형태의 클래스**라서 단순 정수값인 다른 언어의 열거타입보다 훨씬 강력
- 상수 하나당 자신의 인스턴스를 하나씩 만들어 public static final 필드로 공개
  - 밖에서 접근할 수 있는 생성자를 제공하지 않으므로 사실상 final
- 클라이언트가 인스턴스를 직접 생성하거나 확장할 수 없다 -> 만들어진 인스턴스들은 딱 하나씩만 존재하도록 보장
- 컴파일타임 타입 안전성을 제공한다
  - 첫 예제와 비교해본다면 Apple을 매개변수로 받는 메소드가 있다면, Orange와 혼동할 일이 절대 없다
- 각자 이름 공간이 있어서 이름이 같은 상수도 공존 가능
- 공개되는 것이 오직 이름뿐이라, 열거 타입의 상수값이 클라이언트로 컴파일되어 각인되지 않기 때문
- 열거 타입에는 임의의 메소드나 필드를 추가할 수 있고 임의의 인터페이스를 구현하게 할 수도 있다

<br>



#### 열거 타입 클래스 특징

- 열거 타입 상수 각각을 특정 데이터와 연결지으려면 생성자에서 데이터를 받아 인스턴스 필드에 저장
- 근본적으로 불변이라 모든 필드는 final이어야 한다 -> 별도의 public 접근자 메소드 추가
- 열거 타입은 자신 안에 정의된 상수들의 값을 배열에 담아 반환하는 정적 메소드 : `values`를 제공

<br>



##### If :question:열거 타입에서 상수를 하나 제거하면?

-> 제거한 상수를 참조하지 않는 클라이언트에는 아무 영향이 없다 

-> 참조하고 있던 클라이언트의 경우, 컴파일 시 오류가 발생하여 대응할 수 있다

<br>



##### 상수마다 동작이 달라져야 하는 상황

###### before : 상수의 값에 따라 분기하는 방법

```java
public enum Operation {
    PLUS, MINUS, TIMES, DIVIDE;
    public double apply(double x, double y) {
        switch (this) {
            case PLUS:  return x+y;
            case MINUS: return x-y;
            case TIMES: return x*y;
            case DIVIDE: return x/y;
        }
        // 실제로 도달할 일이 없지만 기술적으로는 도달 가능하기에 컴파일을 위해 선언
        throw new AssertionError("알 수 없는 연산 : "+this);
    }
}
```

<br>



###### after 1 : 상수별 메소드 구현 (constant-specific method implementation)

```java
public enum Operation {
    PLUS {
        // 재정의가 강요되어 반드시 구현하기 마련
        @Override
        public double apply(double x, double y) {
            return x + y;
        }
    }, MINUS {
        @Override
        public double apply(double x, double y) {
            return x - y;
        }
    }, TIMES {
        @Override
        public double apply(double x, double y) {
            return x*y;
        }
    }, DIVIDE {
        @Override
        public double apply(double x, double y) {
            return x/y;
        }
    };

    // 추상 메소드 선언 -> 각자에 맞게 재정의하는 ㅂ압버
    public abstract double apply(double x, double y);
}
```

###### after 2 : 상수별 메소드 구현 + 상수별 데이터와 결합

- Operation의 toString을 재정의해 해당 연산을 뜻하는 기호를 반환하도록 함

```java
public enum Operation {
    PLUS("+") {
        // 재정의가 강요되어 반드시 구현하기 마련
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

    // 추상 메소드 선언 -> 각자에 맞게 재정의하는 ㅂ압버
    public abstract double apply(double x, double y);
}
```

- 출력 시 자동으로 toString symbol 값으로 출력된다

<br>

---



- 열거 타입에는 상수 이름을 입력받아 그 이름에 해당하는 상수를 반환해주는 `valueOf(String)` 메소드 자동 생성

- 열거 타입의 toString 메소드를 재정의하려거든, fromString 메소드도 함께 제공 고려

  - **fromString** : toString이 반환하는 문자열을 해당 열거 타입 상수로 변환해주는 메소드
  - 단, 타입 이름을 적절히 바꿔야 하고 모든 상수의 문자열 표현이 고유해야 한다

  ```java
  // Operation 상수가 Map 필드에 추가되는 시점은 열거 타입 생성 후,
  // 정적 필드가 초기화될 때이다
  private static final Map<String, Operation> stringToEnum
              = Stream.of(values()).collect(
                      toMap(Object::toString, e-> e));
  
  // 지정한 문자열에 해당하는 Operation을 반환
  public static Optional<Operation> fromString(String symbol) {
      return Optional.ofNullable(stringToEnum.get(symbol));
  }
  ```

  - 주의점
    - **fromString Optional\<Operation>을 반환** -> 주어진 문자열이 가리키는 연산이 존재하지 않을 수 있음을 클라이언트에 알리고, 그 상황을 클라이언트에서 대처하도록 한 것

<br>



###### example : 상수별 메소드 구현은 열거 타입 상수끼리 코드를 공유하기 어렵다

###### before

```java
public enum PayrollDay {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY,
    SATURDAY, SUNDAY;

    private static final int MINS_PER_SHIFT = 8*60;

    int pay(int minutesWorked, int payRate) {
        int basePay = minutesWorked*payRate;

        int overtimePay;

        switch (this) {
            case SATURDAY: case SUNDAY:
                overtimePay = basePay / 2;
                break;
            default:
                overtimePay = minutesWorked <= MINS_PER_SHIFT ?
                        0 : (minutesWorked - MINS_PER_SHIFT)*payRate/2;
        }
        return basePay + overtimePay;
    }
}
```

- 관리 관점에서 위험한 코드

- 휴가 같이 새로운 값 추가 -> case 문을 추가해야 한다! 

- ###### 상수별 메소드 구현으로 급여를 정확히 계산하는 법

  - 잔업 수당을 계산하는 코드를 모든 상수에 중복 추가
  - 계산 코드를 평일용과 주말용으로 나눠 각각을 도우미 메소드로 작성한 다음 각 상수가 자신에게 필요한 메소드를 적절히 호출

  > 두 방식 모드 코드가 장황해짐. 가독성 저하, 오류 발생 가능성 추가

  - 새로운 상수를 추가할 때 **잔업수당 전략**을 선택하도록 하는 것 -> 가장 깔끔

###### after

```java
public enum PayrollDay {
    MONDAY(PayType.WEEKDAY),
    TUESDAY(PayType.WEEKDAY),
    WEDNESDAY(PayType.WEEKDAY),
    THURSDAY(PayType.WEEKDAY),
    FRIDAY(PayType.WEEKDAY),
    SATURDAY(PayType.WEEKEND),
    SUNDAY(PayType.WEEKEND);

    private final PayType payType;
    PayrollDay(PayType payType) { this.payType = payType; }

    int pay(int minutesWorked, int payRate) {
        return payType.pay(minutesWorked, payRate);
    }

    // 전략 열거 타입 -> 잔여수당 계산
    enum PayType {
        WEEKDAY {
            @Override
            int overtimePay(int minsWorked, int payRate) {
                return minsWorked <= MINS_PER_SHIFT?
                        0 : (minsWorked - MINS_PER_SHIFT)*payRate/2;
            }
        }, WEEKEND {
            @Override
            int overtimePay(int minsWorked, int payRate) {
                return minsWorked*payRate/2;
            }
        };

        abstract int overtimePay(int minsWorked, int payRate);
        private static final int MINS_PER_SHIFT = 8*60;

        int pay(int minsWorked, int payRate) {
            int basePay = minsWorked * payRate;
            return basePay + overtimePay(minsWorked, payRate);
        }

    }
}
```

<br>



switch 문은 열거 타입의 상수별 동작을 구현하는 데 적합하지 않다.

하지만 **기존 열거 타입에 상수별 동작을 혼합해 넣을 때는 switch문이 좋은 선택이 될 수 있다**

- example : 각 연산의 반대 연산을 반환하는 메소드 필요

  ```java
  public static Operation inverse(Operation op) {
      switch (op) {
          case PLUS:  return Operation.MINUS;
          case MINUS: return Operation.PLUS;
          case TIMES: return Operation.DIVIDE;
          case DIVIDE:return Operation.TIMES;
  
          default: throw new AssertionError("알 수 없는 연산 : "+op);
      }
  }
  ```

  - 추가하려는 메소드가 의미상 열거 타입에 속하지 않는다면 직접 만든 열거 타입이라도 이렇게 적용하자

열거 타입을 사용할 타이밍

- **필요한 원소를 컴파일 타임에 다 알 수 있는 상수 집합**이라면 항상 열거 타입 사용

<br>



#### 결론 

열거 타입은 확실히 정수 상수보다 뛰어나다 -> 가독성, 안정성

대부분 열거 타입이 명시적 생성자나 메소드 없이 쓰이지만, 각 상수를 특정 데이터와 연결짓거나 상수마다 다르게 동작할 때는 필요

상수별 메소드 구현 : 하나의 메소드가 상수별로 다르게 동작해야 할 때

전략 열거 타입 패턴 : 열거 타입 상수 일부가 같은 동작을 공유 



