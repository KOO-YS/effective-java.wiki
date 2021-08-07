# Item 14 Comparable을 구현할지 고려하라 

<br>

Comparable 인터페이스의 유일한 메소드 compareTo

##### compareTo

= `equals()` 메소드의 동치성 비교

\+ **순서 비교** + **제네릭**



Comparable을 구현했다는 것 == 클래스의 인스턴스들에는 자연적인 순서가 있음을 뜻하며, <br>

Comparable을 구현한 객체들의 배열은 `Arrays.sort(a)`로 정렬할 수 있다

<br>

### compareTo 메소드의 일반 규약

- 이 객체와 주어진 객체의 순서 비교
  - 주어진 객체보다 작으면 음의 정수, 같으면 0, 크다면 양의 정수 반환
  - 객체와 비교할 수 없는 타입의 객체가 주어지면 `ClassCastException`을 던진다
- 두 객체 참조의 순서를 바꿔 비교해도 예상한 결과가 나와야 한다
- y가 x보다 크고 z가 y보다 크면 z는 x보다 커야 한다
- 크기가 같은 객체들끼리는 어떤 객체와 비교하더라도 항상 같아야 한다

compareTo 규약을 지키지 못하면 비교를 활용하는 클래스와 어울리지 못한다

<br>



> ##### compareTo 메소드로 수행한 동치성 테스트의 결과는 equals와 같아야 한다
>
> 결과가 일관되지 않은 경우도 동작을 한다. 
>
> BUT 컬렉션 인터페이스(Collections, Set or Map 등)은 정렬된 컬렉션들을 compareTo를 사용해 동치성을 비교하므로 주의



<br>



### compareTo 메소드 작성 요령

- Comparable은 타입을 인수로 받는 제네릭 인터페이스이므로 compareTo의 인수 타입은 **컴파일타임**에 정해진다

- null을 인수로 넣어 호출하면 `NullPointerException`을 던져야 한다
- 각 필드가 동치인지 비교하는 게 아닌 순서를 비교한다
  - 객체 참조 필드를 비교하려면 compareTo 메소드를 재귀적으로 호출
  - Comparable을 구현하지 않은 필드나 표준이 아닌 순서로 비교해야 한다면 Comparator을 대신 사용한다
  - 비교자는 직접 만들거나 자바가 제공하는 것 중에 골라 쓰면 된다

<br>



#### 버전별 compareTo 메소드 추천

#####  ~ Java 6 

- 정수 기본 타입 필드 : 관계 연산자 `>`, `<`
- 실수 기본 타입 필드 : 정적 메소드인 `Double.compare`, `Float.compare`

##### Java 7 ~

- 박싱된 기본 타입 클래스들에 새로 추가된 정적 메소드인 compare을 이용

- ##### *compareTo 메소드에서 관계연산자 `>`, `<`를 사용하는 이전 방식은 번거롭 & 오류를 유발하니, 이제는 추천하지 않는다*

- 핵심적인 필드부터 비교하는 예시 (-> 정적 메소드 compare 사용해서 ! )

  ```java
  public int compareTo(PhoneNumber pn) {
      int result = Short.compare(areaCode, pn.areaCode);	// boxing class -> Short [compare() : static method of Short class]
      if (result == 0) {
          result = Short.compare(prefix, pn.prefix);
          if(result == 0) ...
      } 
  }
  ```

##### Java 8 ~

- Comparator 인터페이스가 일련의 비교자 생성 메소드 (comparator construction method)와 팀을 꾸려 메소드 연쇄 방식으로 비교자 생성 가능

  - 간결하지만, 약간의 성능 저하가 뒤따른다

- 비교자 생성 메소드를 활용한 비교자

  ```java
  private static final Comparator<PhoneNumber> COMPARATOR 
      = comparingInt((PhoneNumber pn) -> pn.areaCode)
      				.thenComparingInt(pn -> pn.prefix)		// thenComparingInt : Comparator 인스턴스 메소드
      				.thenComparingInt(pn -> pn.lineNum);
  
  public int compareTo(PhoneNumber pn) {
      return COMPARATOR.compare(this, pn);
  }
  ```

  - comparing이라는 정적 메소드 2개가 다중정의되어 있다.
    1. 키 추출자를 받아서 그 키의 자연적 순서를 사용한다
    2. 키 추출자 하나와 추출된 키를 비교할 비교자까지 총 2개의 인수를 받는다
  - thenComparing이란 인스턴스 메소드가 3개 다중정의되어 있다
    1. 비교자 하나만 인수로 받아 그 비교자로 1차, 2차, 3차 ... 순서를 정한다
    2. 키 추출자를 인수로 받아 그 키의 자연적 순서로 보조 순서를 정한다
    3. 키 추출자 하나와 추출된 키를 비교할 비교자까지 총 2개의 인수를 받는다



> #### 해시코드 값의 차를 기준으로 하는 비교자는 사용하지 말자!
>
> ```java
> // X X X X X X 사용 NO
> static Comparator<Object> hashCodeOrder = new Comparator<>() {
>     public int compare(Object o1, Object o2) {
>         return o1.hashCode() - o2.hashCode();
>     }
> }
> ```
>
> 추이성을 위배한다
>
> 정수 오버플로를 일으키거나 부동소수점 계산 방식에 따른 오류를 낼 수 있다

<br>



####  결론 

- 순서를 고려해야 하는 값 클래스를 작성한다면 꼭 Comparable 인터페이스를 구현해야 한다

- 관계연산자 `>`, `<`를 사용하지 말자

- 박싱된 기본 타입 클래스가 제공하는 정적 compare 메소드나,

  ```java
  static Comparator<Object> hashCodeOrder = new Comparator<>() {
      public int compare(Object o1, Object o2) {
          return Integer.compare(o1.hashCode(), o2.hashCode());
      }
  }
  ```

- Comparator 인터페이스가 제공하는 비교자 생성 메소드를 사용하자

  ```java
  static Comparator<Object> hashCodeOrder = Comparator.comparingInt(o -> o.hashCode());
  ```

  

















