# Item 27 비검사 경고를 제거하라

<br>



### unchecked warnings

When you program with generics, you will see many compiler warnings: unchecked cast warnings, unchecked method invocation warnings, unchecked parameterized vararg type warnings, and unchecked conversion warnings. 



##### 할 수 있는 한 모든 비검사 경고를 제거하라

- 모두 제거한다면 그 코드는 타입 안정성이 보장된다
- 즉, 런타임에 ClassCastException이 발생할 일이 없고 의도한 대로 동작이 된다



#### 경고를 제거할 수 없지만, 타입 안전하다고 확신할 수 있다면 @SuppressWarnings("unchecked") 어노테이션을 달아 경고를 숨기자

- 검증되지 않은 채 경고를 숨기면 스스로에게 잘못된 보안 인식을 심어주는 꼴
- 개별 지역변수 선언부터 클래스 전체까지 어떤 선언에도 달 수 있다
  - **가능한 한 좁은 범위에 적용하자**

- 한 줄이 넘는 메소드나 생성자에 달린 어노테이션을 발견한다면, 지역변수 선언 쪽으로 옮기자

  before

  ```java
  public <T> T[] toArray(T[] a) {
      if (a.length < size) {
          return (T[]) Arrays.copyOf(elements, size, a.getClass());
      }
      System.arraycopy(elements, 0, a, 0, size);
      if (a.length > size) {
          a[size] = null;
      }
      return a;
  }
  ```

  after

  ```java
  public <T> T[] toArray(T[] a) {
      if (a.length < size) {
          @SuppressWarnings("unchecked") T[] result = (T[]) Arrays.copyOf(elements, size, a.getClass());
      	return result;
      }
      System.arraycopy(elements, 0, a, 0, size);
      if (a.length > size) {
          a[size] = null;
      }
      return a;
  }
  ```

  - 깔끔하게 컴파일 되고 비검사 경고를 숨기는 범위도 최소로 좁혔다



#### @SuppressWarnings("unchecked") 를 사용할려면 그 경고를 무시해도 안전한 이유를 항상 주석으로 남기자







[english ver](https://www.informit.com/articles/article.aspx?p=2861454&seqNum=2)