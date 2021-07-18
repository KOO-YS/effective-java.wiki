# Item 2 생성자에 매개변수가 많다면 빌더를 고려하라



##### 정적 팩토리와 생성자에게 있는 제약

:arrow_forward: 선택적 매개변수가 많을 때 적절히 대응하기 어렵다

<br>



이런 클래스를 대비해 프로그래머들은 점층적 생성자 패턴(telescoping constructor pattern)을 즐겨 사용했다.

##### 1. 점층적 생성자 패턴(telescoping constructor pattern)

- 필수 매개변수만 받는 생성자, 필수 매개변수와 선택 매개변수 1개를 받는 생성자, 선택 매개변수 2개까지 받는 생성자, ... 형태로 **선택 매개변수를 하나부터 전체까지 다 받는 생성자까지 늘려가는 방식** 

- 이런 생성자는 사용자가 설정하길 원치 않는 매개변수까지 포함하기 쉽지만, 어쩔 수 없이 그런 매개변수에도 값을 지정해줘야 한다
- 매개변수 개수가 많아지면 클라이언트 코드를 작성하거나 읽기 어렵다

<br>



##### 2. 자바빈즈 패턴(JavaBeans pattern)

- 매개변수가 없는 생성자로 객체를 만든 후, setter 메소드들을 호출해 원하는 매개변수의 값을 설정하는 방식
- 객체 하나를 만들려면 메소드를 여러 개 호출해야 하고, 객체가 완전히 생성되기 전까지는 일관성(consistency)이 무너진 상태에 놓이게 되는 심각한 단점이 있다 
- 이런 단점을 완화하고자 생성 끝난 객체를 "얼리고(Freezing)" 얼리기 전에 사용할 수 없도록 하기도 한다. -> 실전에서는 거의 쓰이지 않는다

<br>



##### 3. 빌더 패턴(Builder pattern)

- 점층적 생성자 패턴의 안전성과 자바빈즈 패턴의 가독성 겸비

- 빌더 패턴으로 객체를 생성하는 순서

  - 클라이언트는 필요한 객체를 직접 만드는 대신, 필수 매개변수만으로 생성자(혹은 정적 팩토리)를 호출해 빌더 객체를 얻음
  - 그런 다음 빌더 객체가 제공하는 일종의 setter 메소드들로 원하는 선택 매개변수들을 설정
  - 마지막으로 매개변수가 없는 build 메소드를 호출해 의도한 객체를 얻는다

- 빌더는 생성할 클래스 안에 정적 멤버 클래스로 만들어두는 게 보통이다

  ```java
  public class NutritionFacts {
      private final int servingSize;
      private final int servings;
      private final int calories;
      private final int fat;
      
      public static class Builder {
          // 필수 매개변수
          private final int servingSize;
          private final int servings;
          
          // 선택 매개변수 -> 기본값으로 초기화
          private int calories = 0;
          private int fat = 0;
          
          public Builder(int servingSize, int servings) {
              this.servingSize = servingSize;
              this.servings = servings;
          }
          
          public Builder calories(int val) { calories = val; return this; }
          public Builder fat(int val) { calories = val; return this; }
      
      	public NutritionFacts(Builder builder) {
          	return new NutritionFacts(this);
          }
      }
      
      private NutritionFacts(Builder builder) {
          servingSize = builder.servingSize;
          servings = builder.servings;
          calories = builder.calories;
          fat = builder.fat;
      }
      
  }
  ```

  - NutritionFacts 클래스는 불변이며, 모든 매개변수의 기본값들을 한 곳에 모아뒀다.
  - 빌더의 세터 메소드들은 **빌더 자신을 반환**하기 때문에 **연쇄적으로 호출**할 수 있다
    - 플루언트 API(fluent API) 혹은 메소드 연쇄(method chaining)라 한다

- 빌더 패턴을 사용하는 클라이언트 코드의 모습

  ```java
  NutritionFacts cocaCola = new NutritionFacts.Builder(240, 8)
      .calories(100).build();
  // 유효성 검사 코드는 생략
  ```

- 잘못된 매개변수를 최대한 일찍 발견하려면 빌더의 생성자와 메소드에서 입력 매개변수를 검사하고 build 메소드가 호출하는 생성자에서 여러 매개변수에 걸친 불변식(invariant)을 검사

  - 공격을 대비해 불변식을 보장하려면 빌더로부터 매개변수를 복사한 후 해당 객체 필드도 검사해야 한다

  - 검사해서 잘못된 점을 발견하면 어떤 매개변수가 잘못되었는지를 자세히 알려주는 메시지를 담아 `IllegalArgumentException` 예외를 던진다

    > ###### 불변식 invariant
    >
    > 프로그램이 실행되는 동안, 혹은 정해진 기간 동안 반드시 만족해야하는 조건
    >
    > 변경을 허용할 수는 있으나 주어진 조건 내에서만 허용
    >
    > 가변 객체에서도 불변식은 존재할 수 있으며, 넓게 보면 불변은 불변식의 극단적인 예라고 볼 수 있다

- 빌더 패턴은 계층적으로 설계된 클래스와 함께 쓰기에 좋다

  - 추상 클래스는 추상 빌더를, 구체 클래스(concrete class)는 구체 빌더를 갖게 한다

- **예시** : 피자의 다양한 종류를 표현하는 계층 구조의 루트에 놓인 추상 클래스 Pizza

  ```java
  public abstract class Pizza {
  
      public enum Topping { HAM, MUSHROOM, ONION, PEPPER, SAUSAGE }
      final Set<Topping> toppings;
  
      // 재귀적 타입 한정을 이용하는 제네릭 타입
      abstract static class Builder<T extends Builder<T>> {
          EnumSet<Topping> toppings = EnumSet.noneOf(Topping.class);
          public T addTopping(Topping topping) {
              toppings.add(topping);
              return self();	// 추상 메서드이기 때문에 하위 클래스에서는 형변환하지 않고도 메서드 연쇄를 지원할 수 있다
          }
          
          abstract Pizza build();
  
          // 하위 클래스는 이 메소드를 재정의하여 this를 반환해야 한다.
          protected abstract T self();
      }
  
      Pizza(Builder<?> builder) {
          this.toppings = builder.toppings.clone();
      }
  }
  ```

  - 자바에는 self 타입이 없기 때문에 우회해서 표현한 상단 방법 -> `시뮬레이트한 셀프 타입 관용구`라 칭한다

- Pizza의 하위 클래스

  ```java
  public class NyPizza extends Pizza {
  
      public enum Size { SMALL, MEDIUM, LARGE }
      private final Size size;		// 필수 매개변수
  
      public static class Builder extends Pizza.Builder<Builder> {
          private final Size size;
  
          public Builder(Size size) {
              this.size = Objects.requireNonNull(size);
          }
  
          @Override
          public NyPizza build() {
              return new NyPizza(this);
          }
  
          @Override
          protected Builder self() { return this; }
      }
  
      private NyPizza(Builder builder) {
          super(builder);
          this.size = builder.size;	// 하위 클래스 NyPizza의 필수 매개변수가 더해져 NyPizza를 반환한다  
      }
  }
  ```

  ```java
  public class Calzone extends Pizza {
      private final boolean sauseInside;		// 필수 매개변수
  
      public static class Builder extends Pizza.Builder<Builder> {
  
          private boolean sauseInside = false;    // 기본값
  
          public Builder sauseInside() {
              sauseInside = true;
              return this;
          }
  
          @Override
          public Calzone build() {
              return new Calzone(this);
          }
  
          @Override
          protected Builder self() {
              return this;
          }
      }
  
      private Calzone(Builder builder) {
          super(builder);
          sauseInside = builder.sauseInside;  // 하위 클래스 Calzone의 필수 매개변수가 더해져 Calzone를 반환한다
      }
  }
  ```

  - 공변 반환 타이핑 (convariant return typing)
    - 하위 클래스의 메소드가 상위 클래스의 메소드가 정의한 반환 타입이 아닌, 그 **하위 타입을 반환하는 기능**
    - 이 기능을 이용하면 클라이언트가 형변환에 신경 쓰지 않고도 빌더를 사용할 수 있다 

- 빌더 패턴의 단점
  - 객체를 만들기 앞서 빌더부터 만들어야 한다 -> 성능에 민감한 상황에서는 문제가 될 수 있다
  - 점층적 생성자 패턴보다는 코드가 장황해서 매개변수가 많아지는 경향이 있다







