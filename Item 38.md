# Item 38 확장할 수 있는 열거 타입이 필요하면 인터페이스를 사용하라

<br>



**열거 타입**은 거의 모든 상황에서 **'타입 안전 열거 패턴'**보다 우수하지만, 하나의 예외가 있다.

- *타입 안전 열거 패턴은 확장할 수 있지만, 열거 타입은 불가능하다*

- 즉, **타입 안전 열거 패턴**은 **열거한 값들을 그대로 가져오고**, **다음 값을 더 추가**하여 다른 목적으로 쓸 수 있는 반면,
  **열거 타입**은 그럴 수 없다

<br>



BUT

##### 사실 대부분의 상황에서 열거 타입을 확장하는 것은 좋지 않은 생각. WHY?

- [확장한 타이브이 원소 :arrow_forward: 기반 타입의 원소로 취급], 하지만 그 반대는 성립하지 않는다
- 기반 타입과 확장된 타입들의 원소 모두를 순회할 방법도 마땅치 않다
- 확장성을 높이려면 고려할 요소가 늘어나 설계외 구현이 더 복잡해진다

<br>



##### 그 중에서도 확장할 수 있는 열거 타입이 어울리는 쓰임은?

- 연산 코드(operation code -> opcode) 
  - 연산 코드의 각 원소는 특정 기계가 수행하는 연산을 뜻한다
  - 이따금 API가 제공하는 기본 연산 외에 사용자 확장 연산을 추가 가능하도록 만들 경우가 있다 

##### :arrow_forward: 열거 타입으로 이 효과를 내는 방법! HOW?

- 열거 타입이 임의의 인터페이스를 구현할 수 있다는 사실 이용
  - 연산 코드용 인터페이스를 **정의**하고 열거 타입이 **구현**하게 하면 된다
    - 열거타입 : 인터페이스 표준 구현체 역할

```java
public interface Operation {
    double apply(double x, double y);
}

public enum BasicOperation implements Operation{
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
    BasicOperation(String symbol) {
        this.symbol = symbol;
    }

    @Override
    public String toString() {
        return symbol;
    }
}
```

- 열거 타입인 BasicOperation은 확장할 수 없지만, 인터페이스인 Operation은 확장 가능
  - 이 인터페이스를 연산의 타입으로 사용 -> Operation을 구현한 또 다른 열거 타입을 정의해 기본 타입인 BasicOperation을 대체할 수 있다

##### 연산 타입을 확장해 지수 연산과 나머지 연산을 추가

```java
public enum ExtendedOperation implements Operation{
    EXP("^") {  // 지수 연산
        @Override
        public double apply(double x, double y) {
            return Math.pow(x, y);
        }
    },
    REMAINDER("%") {    // 나머지 연산
        @Override
        public double apply(double x, double y) {
            return x%y;
        }
    };

    private final String symbol;

    ExtendedOperation(String symbol) {
        this.symbol = symbol;
    }

    @Override
    public String toString() {
        return symbol;
    }
}
```

- 새로 작성된 연산은 기존 연산을 쓰던 곳이면 어디든 쓸 수 있다
  - `BasicOperation`이 아닌 `Operation` 인터페이스를 사용하도록 작성되어 있기만 하면 된다

<br>



:warning: 인터페이스를 이용해 확장 가능한 열거 타입을 흉내 내는 방식에도 한 가지 사소한 문제가 있다

###### -> 열거 타입끼리 구현을 상속할 수 없다는 점

`Operation`에 연산 기호를 저장하고 찾는 로직이 구현한 `BasicOperation`과 `ExtendedOperation` 모두에 들어가야 한다

if 공유하는 기능이 많다면 중복량을 우려해야 한다



<br>



#### 결론

- 열거 타입 자체는 확장할 수 없지만, **인터페이스와 그 인터페이스를 구현하는 기본 열거 타입을 함께 사용해 같은 효과를 낼 수 있다**
- 클라이언트는 인터페이스를 구현해 자신만의 열거 타입을 만들 수 있다
- 인터페이스 기반으로 작성되있을 시, 기본 열거 타입의 인스턴스가 쓰이는 모든 곳을 새로 확장한 열거 타입의 인스턴스로 대체해 사용 가능