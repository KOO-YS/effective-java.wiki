# Item 62 다른 타입이 적절하다면 문자열 사용을 피하라

<br>



### 문자열을 쓰지 않아야 하는 사례

- 문자열은 다른 값 타입을 대신하기에 적합하지 않다

  - 데이터를 입력받을 때 주로 문자열을 사용하는 경향이 있지만, 적절한 값 타입이 있다면 그 타입을 사용하고 없다면 새로 작성하라

- 문자열은 열거 타입을 대신하기에 적합하지 않다

- 문자열은 혼합 타입을 대신하기에 적합하지 않다

- 문자열은 권한을 표현하기에 적합하지 않다

  - ex) 문자열 키로 스레드별 지역변수를 식별하는 경우. 스레드 구분용 문자열이 전역 이름 공간에 공유된다면 중복성 체크가 힘들며 보안도 취약하다

    - 잘못된 경우

      ```java
      public class TreadLocal {
          private ThreadLocal() { }	// 객체 생성 불가
          // 현 스레드의 값을 키로 구분해 저장
          public static void set(String keu, Object value);
          // 현 스레드값 반환
          public static Object get(String key);
      }
      ```

    - Key 클래스로 권한 구분

      ```java
      public class TreadLocal {
          private ThreadLocal() { }	// 객체 생성 불가
          
          public static class Key {
              Key() { }
          }
          // 위조 불가능한 고유 키 생성
          public static Key getKey() {
              return new Key();
          }
          public static void set(Key key, Object value);
          public static Object get(Key key);
      }
      ```

    - 최종 리펙토링 (Key를 ThreadLocal 자체로 변경)

      ```java
      public class TreadLocal {
          public TreadLocal();
          public void set(T value);
          public T get();
      }
      ```

      