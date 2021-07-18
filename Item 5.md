# Item 5 자원을 직접 명시하지 말고 의존 객체 주입을 사용하라

<br>

#### 📢 예시를 통한 설명

- 맞춤법 검사기
- 검사에 사용될 사전
  - 언어별, 특수 어휘용, 테스트용 사전 등 다양하게 활용되야 한다

---

<br>



사용하는 자원에 따라 동작이 달라지는 클래스에는 **정적 유틸리티 클래스**나 **싱글턴 방식**이 적합하지 않다.

- 정적 유틸리티 클래스

  ```java
  public class SpellChecker {
      private final Lexicon dictionary = ... ;
      
      private SpellChecker() {}		// 객체 생성 방지
      
      public boolean isValid(String word) {...}
      public List<String> suggestions(String typo) {...}
  }
  ```

- 싱글턴 

  ```java
  public class SpellChecker {
      private final Lexicon dictionary = ... ;
      
      private SpellChecker(...) {}
      public static SpellChecker INSTANCE = new SpellChecker(...);
      
      public boolean isValid(String word) {...}
      public List<String> suggestions(String typo) {...}
  }
  ```

- 두 방식 다 사전을 하나만 사용한다고 가정한 점에서 적절하지 못하다

---

클래스가 여러 자원 인스턴스를 지원해야 하며 클라이언트가 원하는 자원을 사용해야 한다.

:arrow_forward: **인스턴스를 생성할 때 생성자에 필요한 자원을 넘겨주는 방식** 으로 해결!

- 의존 객체 주입

  ```java
  public class SpellChecker {
      private final Lexicon dictionary;
      
      public SpellChecker(Lexicon dictionary) {	// 딱 하나의 자원만 사용하지만, 자원이 몇 개든 의존관계가 어떻든 상관없이 잘 작동한다
          this.dictionary = Objects.requireNonNull(dictionary);
      }
      
      public boolean isValid(String word) {...}
      public List<String> suggestions(String typo) {...}
  }
  ```

- (의존 객체 주입의 변형) 생성자에 자원 팩토리를 넘겨주는 방식

  \* 팩토리 : 호출할 때마다 특정 타입의 인스턴스를 반복해서 만들어주는 객체 -> ex) `Supplier<T> 인터페이스` 

<br>



---

<br>



#### 핵심 :notebook_with_decorative_cover:

클래스가 내부적으로 **하나 이상의 자원에 의존하고**, 그 자원이 클래스 동작에 영향을 준다면 싱글턴과 정적 유틸리티 클래스는 **사용하지 않는 것이 좋다**.

이 자원들을 클래스가 직접 만들게 해서도 안된다. 대신 필요한 자원을 (혹은 그 자원을 만들어주는 팩토리를) 생성자에 (또는 정적 팩토리나 빌더에) 넘겨주자. 

**의존 객체 주입**이라 하는 이 기법은 클래스의 유연성, 재사용성, 테스트 용이성을 기막히게 개선해준다

