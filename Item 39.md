# Item 39 명명 패턴보다 어노테이션을 사용하라

<br>



전통적으로 도구나 프레임워크가 특별히 다뤄야 할 프로그램 요소에는 딱 구분 되는 명명 패턴을 적용해왔다.

예시로 

##### JUnit은 버전 3까지 테스트 '메소드 명'이 `test메소드명` 규칙을 가졌다.

하지만, 명명 패턴은 효과적인 만큼 단점도 크다

1. 오타 주의
   - JUnit의 경우 규칙을 어긴 메소드 명을 지으면 JUnit 3이 이 메소드를 무시하고 지나친다
2. 올바른 프로그램 요소에서만 사용되리라는 보증할 방법이 없다
   - 메소드가 아닌 클래스이름을  `test클래스명`으로 지었다면, 이것 역시 무시하고 지나간다
3. 프로그램 요소를 매개변수로 전달할 마땅한 방법이 없다

<br>



어노테이션은 명명 패턴의 문제들의 해결책으로써, JUnit도 4 버전부터 전면 도입했다

<br>



#### @Test 어노테이션 정의

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

/**
 * 테스트 메소드임을 선언하는 어노테이션
 * ---
 * 매개변수 없는 정적 메소드 전용
 *	 -> 이 제약을 컴파일러가 강제할 수 있으면 좋겠지만 그렇게 하기 위해서는 적절한 어노테이션 처리기를 직접 구현해야 한다
 */
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Test {
}
```

`@Test` 어노테이션 타입 선언 자체에 두 가지 다른 어노테이션이 달려 있다

\* 메타 어노테이션 : 어노테이션 선언에 다는 어노테이션

- `@Retention` : `@Test`가 런타임에도 유지되어야 한다는 표시. 이 메타 어노테이션을 생략하면 테스트 도구는 `@Test`를 인식할 수 없다 
- `@Target` : `@Test`가 반드시 메소드 선언에서만 사용되어야 한다는 뜻. 선언이 가능한 타입 지정



#### @Test 어노테이션 실제 적용 모습

이와 같은 어노테이션을 '아무 매개변수 없이 단순히 대상에 마킹한다'라는 뜻으로 **마커 어노테이션**이라 한다 

*-> 이 어노테이션을 사용하면 Test의 이름에 오타 or 메소드가 아닌 다른 요소에 선언한다면 컴파일 오류를 발생시킨다*

##### 준비물

```java
/**
	준비 메소드 총 8개 (@Test 어노테이션을 단 메소드 4개)
*/

@Test
public static void m1() { } // 반드시 성공
public static void m2() { }
@Test
public static void m3() {
    throw new RuntimeException("실패");
} // 반드시 실패
public static void m4() { }
@Test
public void m5() { } // 잘못된 예 -> 정적 메소드가 아니다
public static void m6() { }
@Test
public static void m7() {
    throw new RuntimeException("실패");
}   // 실패
public static void m8() { }
```

##### 실행

```java
public static void main(String[] args) throws ClassNotFoundException {
    int tests = 0;
    int passed = 0;
    Class<?> testClass = Class.forName("준비 메소드를 담은 클래스명");
    for (Method m : testClass.getDeclaredMethods()) {
        if (m.isAnnotationPresent(Test.class)) {
            tests++;
            try {
                m.invoke(null);
                passed++;
            } catch (InvocationTargetException e) {
                Throwable exc = e.getCause();
                System.out.println(m +" 실패 : "+exc+"\n");
            } catch (Exception e) {
                System.out.println("잘못 사용한 @Test : "+m+"\n");
            }
        }
    }
    System.out.printf("성공 : %d, 실패 : %d%n", passed, tests-passed);
}
```

##### 출력

```java
잘못 사용한 @Test : public void Solution.m5()

public static void Solution.m3() 실패 : java.lang.RuntimeException: 실패

public static void Solution.m7() 실패 : java.lang.RuntimeException: 실패

성공 : 1, 실패 : 3
```

---

<br>



#### 특정 예외를 던져야만 성공하는 @ExceptionTest 예외 정의

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

/**
 * 특정 예외를 던져야만 성공하는 테스트 메소드용 어노테이션
 */
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ExceptionTest {
    Class<? extends Throwable> value();	// 매개변수 타입
    // Throwable을 확장한 클래스의 Class 객체 라는 뜻 -> 모든 예외 타입 수용
}
```



##### 준비물

```java
@ExceptionTest(ArithmeticException.class)
public static void m1() {
    int i = 0;
    i = i/i;
} // 반드시 성공
@ExceptionTest(ArithmeticException.class)
public static void m2() {   
    int[] a = new int[0];
    int i = a[1];
}   // 다른 예외 발생으로 실패
@ExceptionTest(ArithmeticException.class)
public static void m3() { } // 반드시 실패 : 예외가 발생하지 않아서	
```



##### 실행 

@Test 어노테이션용 코드와 차이점은 **어노테이션 매개변수의 값을 추출**하여 테스트 메소드가 올바른 예외를 던지는지 확인하는 데 사용

```java
public static void main(String[] args) throws ClassNotFoundException {
    int tests = 0;
    int passed = 0;
    Class<?> testClass = Class.forName("Solution");
    for (Method m : testClass.getDeclaredMethods()) {
        if (m.isAnnotationPresent(ExceptionTest.class)) {
            tests++;
            try {
                m.invoke(null);
                System.out.printf("테스트 %s 실패 : 예외를 던지지 않음 %n", m);
            } catch (InvocationTargetException e) {
                Throwable exc = e.getCause();
                Class<? extends Throwable> extType = m.getAnnotation(ExceptionTest.class).value();
                if (extType.isInstance(exc)) {
                    passed++;
                } else {
                    System.out.printf("테스트 %s 실패 : 기대한 예외 %s, 발생한 예외 %s%n", m, extType.getName(), exc);
                }
            } catch (Exception e) {
                System.out.println("잘못 사용한 @ExceptionTest : "+m+"\n");
            }
        }
    }
    System.out.printf("성공 : %d, 실패 : %d%n", passed, tests-passed);
}
```

---

<br>



#### 예외를 여러 개 명시하고 그 중 하나가 발생하면 성공시키는 경우

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ExceptionTest {
    Class<? extends Throwable>[] value();		// Class 객체 배열로 변경
}
```

##### 준비물

```java
@ExceptionTest({IndexOutOfBoundsException.class,
                NullPointerException.class })
public static void doublyBad() {
    List<String> list = new ArrayList<>();

    // java API 명세에 따라 다음 메소드는 IndexOutOfBoundsException이나 
    // NullPointerException을 던질 수 있다
    list.addAll(5, null);
}
```

##### 수행

```java
public static void main(String[] args) throws ClassNotFoundException {
    int tests = 0;
    int passed = 0;
    Class<?> testClass = Class.forName("Solution");
    for (Method m : testClass.getDeclaredMethods()) {
        if (m.isAnnotationPresent(ExceptionTest.class)) {
            tests++;
            try {
                m.invoke(null);
                System.out.printf("테스트 %s 실패 : 예외를 던지지 않음 %n", m);
            } catch (Throwable e) {
                int oldPassed = passed;
                Throwable exc = e.getCause();
                Class<? extends Throwable>[] excTypes = m.getAnnotation(ExceptionTest.class).value();
                for (Class<? extends Throwable> excType : excTypes) {
                    if (excType.isInstance(exc)) {
                        passed++;
                        break;
                    }
                }
                if (passed == oldPassed) {
                    System.out.printf("테스트 %s 실패 : %s%n", m, exc);
                }
            }
        }
    }
}
```

---

<br>



자바 8에서는 여러 개의 값을 받는 어노테이션을 **배열 매개변수 사용**이 아닌 다른 방식으로도 만들 수 있다

#### @Repeatable 메타 어노테이션을 다는 방식

- `@Repeatable`을 단 어노테이션은 하나의 프로그램 요소에 여러 번 달 수 있다.

- :warning:**주의** 

  - `@Repeatable`을 단 **어노테이션을 반환하는 컨테이너 어노테이션을 하나 더 정의**하고,

    `@Repeatable`에 이 **컨테이너 어노테이션의 class 객체를 매개변수로 전달**해야 한다

  - 컨테이너 어노테이션은 내부 어노테이션 타입의 **배열**을 반환하는 value 메소드를 정의해야 한다.
  
  - 컨테이너 어노테이션 타입에는 적절한 보존정책(`@Retention`)과 적용대상(`@Target`)을 명시해야 한다 -> 그렇지 않으면 컴파일 되지 않는다

##### 준비

```java
// 반복 가능한 어노테이션
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@Repeatable(ExceptionTestContainer.class)
public @interface ExceptionTest {
    Class<? extends Throwable> value();
}

// 컨테이너 어노테이션 -> 하나만 달았을 때와 구분하기 위해 적용
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ExceptionTestContainer {
    ExceptionTest[] value();
}
```

##### 적용

```java
@ExceptionTest(IndexOutOfBoundsException.class)
@ExceptionTest(NullPointerException.class)
public static void doublyBad() {
    List<String> list = new ArrayList<>();

    // java API 명세에 따라 다음 메소드는 IndexOutOfBoundsException이나 
    // NullPointerException을 던질 수 있다
    list.addAll(5, null);
}
```

```java
public static void main(String[] args) throws ClassNotFoundException {
    int tests = 0;
    int passed = 0;
    Class<?> testClass = Class.forName("Solution");
    for (Method m : testClass.getDeclaredMethods()) {
        if (m.isAnnotationPresent(ExceptionTest.class)) {
            tests++;
            try {
                m.invoke(null);
                System.out.printf("테스트 %s 실패 : 예외를 던지지 않음 %n", m);
            } catch (Throwable e) {
                Throwable exc = e.getCause();
                int oldPassed = passed;

                ExceptionTest[] excTests = m.getAnnotationsByType(ExceptionTest.class);
                for (ExceptionTest excTest : excTests) {
                    if (excTest.value().isInstance(exc)) {
                        passed++;
                        break;
                    }
                }
                if (passed == oldPassed) {
                    System.out.printf("테스트 %s 실패 : %s%n", m, exc);
                }
            }
        }
    }
}
```



