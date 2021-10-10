# Item 50 적시에 방어적 복사본을 만들라

<br>



자바는 안전한 언어이며, 네이티브 메소드를 사용하지 않으니C, C++ 같이 안전하지 않은 언어에서 흔히 보는 버퍼 오버런, 배열 오버런, 와일드 포인터 같은 메모리 충돌 오류에서 안전하다

자바로 작성한 클래스는 시스템의 다른 부분에서 무슨 짓을 하든 그 불변식이 지켜진다

메모리 전체를 하나의 거대한 배열로 다루는 언어에서는 누릴 수 없는 강점

<br>



자바를 사용하더라도 다른 클래스로부터의 침범을 아무런 노력 없아 다 막을 수 있는 건 아니다.

그러니 클라이언트가 작성한 코드의 불변식을 깨뜨릴 수 있다고 가정하고 **방어적인 프로그래밍을 해야 한다**

적절치 않은 클라이언트로부터 클래스를 보호하는 데 충분한 시간을 투자하는 게 좋다

<br>



어떤 객체든 그 객체의 허락 없이는 외부에서 내부를 수정하는 일은 불가능하다

하지만 주의하지 않으면 나도 모르게 내부를 수정하도록 허락하는 경우가 생긴다

###### example

기간을 표현하는 하단 클래스는 한번 값이 정해지면 변하지 않도록 할 예정

```java
public final class Period {
    private final Date start;
    private final Date end;

    /**
     *
     * @param start 시작 시각
     * @param end 종료 시작; 시작 시각보다 뒤여야 한다
     * @throws IllegalArgumentException 시작 시각이 종료 시작보다 늦을 때 발생
     * @throws NullPointerException start나 end가 null이면 발생
     */
    public Period(Date start, Date end) {
        if (start.compareTo(end) > 0) 
            throw new IllegalArgumentException(start+"가 "+end+"보다 늦을 수 없다.");
        this.start = start;
        this.end = end;
    }
    public Date start() {
        return start;
    }
    public Date end() {
        return end;
    }
    
    // .. 나머지 코드 생략
}
```

 이 클래스가 불변으로 보이고 시작&종료 시각의 불변식이 무리 없이 지켜질 것 같지만, 

**Date가 가변이라는 사실을 이용한다면, 불변식을 깨뜨릴 수 있다**

###### example

```java
Date start = new Date();
Date end = new Date();
Period p = new Period(start, end);
end.setYear(78); 	// Date 객체 참조값을 통해 p의 내부를 수정 성공!
```

<br>



자바 8 이후, 쉬운 해결 방법 등장

Date 대신 불변인 Instant( or LocalDateTime, ZonedDateTime)을 사용하면 된다

##### *Date는 낡은 API로 새로운 코드를 작성할 때는 더 이상 사용하지 말자*

하지만 새 코드로 작성하지 않는다 하더라도, Date를 사용하던 시절이 워낙 길었던 탓에 여전히 많은 API에 잔재가 남아있다.

<br>



#### 낡은 Date 코드에 대처하는 법

##### :one: 생성자 수정

- 외부 공격으로부터 Period 인스턴스의 내부를 보호하려면 **생성자에서 받은 가변 매개변수 각각을 방어적으로 복사(defensive copy)해야 한다**

  ```java
  public Period(Date start, Date end) {
      this.start = new Date(start.getTime());
      this.end = new Date(end.getTime());
      
      if (start.compareTo(end) > 0) 
          throw new IllegalArgumentException(start+"가 "+end+"보다 늦을 수 없다."); 	// 순서가 왜 바뀌었을까?
  }
  ```

- 상단의 코드와 함께라면 불변식을 깨뜨릴 수 없다

- **WHY**:question: 
  매개변수의 유효성을 검사하기 전에 방어적 복사본을 만들고, 이 복사본으로 유효성을 검사

  - ##### 순서가 부자연스러워 보이더라도 반드시 이 순서로 작성하자

  - 멀티스레딩 환경이라면 원본 객체의 유효성 검사한 후 복사본을 만드는 그 찰나에 다른 스레드가 원본 객체를 수정할 위험이 있기 때문

  - 방어적 복사를 매개변수 유효성 검사 전에 수행하면 위험을 없을 수 있다

    :arrow_forward: 검사시점/사용시점(time-of-check/time-of-use) 공격. TOCTOU 공격

- Date의 clone을 사용하지 않았다
  - Date는 final이 아니므로 clone이 Date가 정의한 게 아닐 수 있다
  - 악의적인 하위 클래스의 인스턴스를 반환하는 것을 예방
  - 매개변수가 제3자에 의해 확장될 수 있는 타입이라면 방어적 복사본을 만들 때 clone을 사용해서는 안 된다

<br>



##### :two: 접근자 수정

여전히 접근자 메소드의 내부는 Date 가변 정보를 직접 드러내는 중 

###### example

```java
public Date start() {
    return start;
}
public Date end() {
    return end;
}
```

```java
Date start = new Date();
Date end = new Date();
Period p = new Period(start, end);
end.setYear(78); 	// Date 객체 참조값을 통해 p의 내부를 수정 성공!
```

###### solution : 가변 필드의 방어적 복사본을 반환

```java
public Date start() {
    return new Date(start.getTime());
}
public Date end() {
    return new Date(end.getTime());
}
```

- 새로운 접근자까지 갖추면 Period는 완벽한 불변으로 거듭난다

생성자와 달리 접근자 메소드에서는 방어적 복사에 clone을 사용해도 된다.

Period가 가지고 있는 Date 객체는 `java.util.Date`임이 확실하기 때문(악의적인 하위 클래스가 아니기 때문)

<br>



매개변수를 방어적으로 복사하는 목적이 불변 객체를 만들기 위해서만은 아니다

메소드든 생성자든 **클라이언트가 제공한 객체의 참조를 내부의 자료구조에 보관해야 할 때**면 항시 그 **객체가 잠재적으로 변경될 수 있는지를 생각**해야 한다

<br>



변경될 수 있는 객체라면 그 객체가 클래스에 넘겨진 뒤 임의로 변경되어도 그 클래스가 문제 없이 동작할지 생각 -> 확신이 없다면 복사본을 만들어 저장

<br>



내부 객체를 클라이언트에 건네주기 전 방어적 복사본을 만드는 일

클래스가 불변이든 가변이든, 가변인 내부 객체를 클라이언트에 반환할 때는 반드시 심사숙고해야 한다

- ###### example

  - 길이가 1 이상인 배열은 무조건 가변. 
  - 내부에서 사용하는 배열을 클라이언트에게 반환한다면, 방어적 복사 수행
  - 또는 배열의 불변 뷰를 반환

<br>



방어적 복사에는 성능 저하가 따르고, 또 항상 쓸 수 있는 것도 아니다

호출자가 컴포넌트 내부를 수정하지 않는다고 확신한다면 방어적 복사를 생략할 수 있다. 대신 호출자에서 값을 수정하지 말아야 함을 명확히 문서화해둘 것

<br>



불변식이 깨지더라도 그 영향이 오직 호출한 클라이언트로 국한될 때

##### Wrapper Class Pattern

클라이언트는 래퍼에 넘긴 객체에 여전히 직접 접근할 수 있다.

따라서 래퍼의 불변식을 쉽게 파괴할 수 있지만 그 영향을 오직 클라이언트 자신만 받게 된다
