# Item 6 불필요한 객체 생성을 피하라



똑같은 기능의 객체를 매번 생성하기보다는 객체 하나를 재사용하는 편이 나을 때가 많다 



##### :hourglass: 문자열 인스턴스 생성

- 하지 말아야 할 코드 예시

  ```java
  String s = new String("test");
  ```

  > - 실행될 때마다 String 인스턴스를 새로 만든다

- 개선된 코드 예시

  ```java
  String s = "test";
  ```

  > - 하나의 인스턴스를 사용
  > - 같은 가상 머신 안에서 이와 똑같은 문자열 리터럴을 사용하는 모든 코드가 같은 객체를 재사용함이 보장된다

<br>

생성자 대신 정적 팩토리 메소드를 제공하는 불변 클래스에서는 정적 팩토리 메소드를 사용해 불필요한 객체 생성을 피할 수 있다

Boolean(String) 생성자 대신 Boolean.valueOf(String) 팩터리 메소드를 사용하는 것이 좋다

-> ISSUE 증명



<br>ㅌ

##### :hourglass: 주어진 문자열이 유효한 로마 숫자인지 확인하는 메소드

- 성능이 아쉬운 예시

  ```java
  static boolean isRomanNumeral(String s) {
      return s.matches("^(?=.)M*(C[MD]|D?C{0,3})(X[CL]|L?X{0,3})(I[XV]|V?I{0,3})$");
  }
  ```

  > - String.matches는 정규표현식으로 문자열 형태를 확인하는 가장 쉬운 방법이지만, 성능이 중요한 상황에서 반복해 사용하기엔 적합하지 않다
  > - WHY? 메소드 내부에서 만드는 Pattern 인스턴스는 1회 사용 후 곧바로 가비지 컬렉션 대상이 되기 때문 
  > - Pattern은 입력받은 정규표현식에 해당하는 유한 상태 머신(finite state machine)을 만들기 때문에 인스턴스 생성 비용이 높다

- 성능 개선을 위해 Pattern **인스턴스 클래스 초기화 과정**에서(정적 초기화) 직접 생성해 **캐싱**한 후, 인스턴스 **재사용**하는 예시

  ```java
  public class RomanNumerals {
      // 불변 객체
      private static final Pattern ROMAN = Pattern.compile(
      	"^(?=.)M*(C[MD]|D?C{0,3})(X[CL]|L?X{0,3})(I[XV]|V?I{0,3})$"
      );
      
      static boolean isRomanNumeral(String s) {
          return ROMAN.matcher(s).matches();
      }
  }
  ```

<br>



객체가 불변이라면 재사용해도 안전함이 명백하다.

But, 훨씬 덜 명확하거나 심지어 직관에 반대되는 상황도 있다

p.33 Map keyset 뭔소리임



##### :hourglass: 불필요한 객체를 만들어내는 auto boxing

- 아쉬운 예시

  ```java
  private static long sum() {
      Long sum = 0L;
      for(long i=0; i<=Integer.MAX_VALUE; i++) sum += i;
      
      return sum;
  }
  ```

  > - long이 아닌 Long을 선언해서 불필요한 Long 인스턴스가 약 2^31 개가 만들어졌다

- 한끝차이인 올바른 예시

  ```java
  private static long sum() {
      long sum = 0L;
      for(long i=0; i<=Integer.MAX_VALUE; i++) sum += i;
      
      return sum;
  }
  ```

  > - ###### 박싱된 기본 타입보다는 기본타입을 사용하고 의도치 않은 오토박싱이 숨어들지 않도록 주의

  

<br>



##### 결론

- 프로그램의 명확성, 간결성, 기능을 위해서 객체를 추가로 생성하는 것을 피할 필요는 없다!
- 단순히 객체 생성을 피하고자 개인의 객체 풀(pool)을 만들지 말자 
  - 무거운 객체가 아니라면....
  - 코드를 헷갈리게 만들고 메모리 사용량을 늘리고 성능을 떨어뜨리기 때문

##### 여러 조건을 고려해서 최적의 객체 생성을 하자 :star2: