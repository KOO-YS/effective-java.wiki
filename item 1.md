# Item 1 생성자 대신 정적 팩터리 메서드를 고려하라



#### 클라이언트가 클래스의 인스턴스를 얻는 수단

- public 생성자
- 정적 팩토리 메소드 (static factory method)



#### 정적 팩토리 메소드 방식의 장단점

##### 장점

- 이름을 가질 수 있다

  - 반환될 객체의 특성을 묘사할 수 있다

- 호출될 때마다 인스턴스를 새로 생성하지 않아도 된다

  - 인스턴스를 미리 만들어 놓거나 새로 생성한 인스턴스를 캐싱하여 재활용하는 식으로 불필요한 객체 생성을 피할 수 있다

  ---

  반복되는 요청에 같은 객체를 반환하는 식으로 정적 팩토리 방식의 클래스는 언제 어느 인스턴스를 살아 있게 할지를 철저히 통제할 수 있다 

  :arrow_forward: 인스턴스 통제(instance-controlled) 클래스

  > ##### 인스턴스를 통제하는 이유?
  >
  > 인스턴스를 통제하면 클래스를 싱글턴으로 만들 수도, 인스턴스화 불가로 만들 수도 있다.
  >
  > 불변 값 클래스에서 동치인 인스턴스가 단 하나뿐임을 보장할 수 있다. 

- 반환 타입이 하위 타입 객체를 반환할 수 있는 능력이 있다

  - :keyboard:

-  입력 매개변수에 따라 매번 다른 클래스의 객체를 반환할 수 있다

  - [EnumSet 클래스 예시](https://siyoon210.tistory.com/152)

- 정적 팩터리 메서드를 작성하는 시점에는 반환할 객체의 클래스가 존재하지 않아도 된다

  - 이런 유연함은 서비스 제공자 프레임워크를 만드는 근간이 된다

  :arrow_forward: 서비스 제공자 프레임워크

  > 서비스 제공자 프레임워크는 3개의 핵심 컴포넌트로 이루어진다
  >
  > 1. 서비스 인터페이스
  >    - 구현체의 동작을 정의
  > 2. 제공자 등록 API
  >    - 제공자가 구현체를 등록할 때 사용
  > 3. 서비스 접근 API
  >    - 클라이언트가 서비스의 인스턴스를 얻을 때 사용
  >    - 클라이언트는 서비스 접근 API를 사용할 때 원하는 구현체의 조건을 명시할 수 있다. 명시하지 않으면 기본 구현체 반환 or 지원하는 구현체들을 하나씩 돌아가며 반환
  >
  > :heavy_plus_sign:
  >
  > 4. 서비스 제공자 인터페이스 
  >    - 서비스 인터페이스의 인스턴스를 생성하는 팩토리 객체를 설명해준다
  >
  > ---
  >
  > ###### example
  >
  > [ JDBC ]
  >
  > - Connection -> 서비스 인터페이스 역할
  > - DriverManager.registerDriver -> 제공자 등록 API 역할
  > - DriverManager.getConnection -> 서비스 접근 API 역할
  > - Driver -> 서비스 제공자 인터페이스 역할

##### 단점

- 상속을 하려면 public 이나 protected 생성자가 필요하니 정적 팩토리 메소드만 제공하면 하위 클래스를 만들 수 없다

  - 어쩌면 이 제약은 상속보다 컴포지션을 사용하도록 유도하고 불변 타입으로 만들려면 이 제약을 지켜야 한다는 점에서 오히려 장점으로 받아들일 수도 있다 

- 정적 팩토리 메소드는 프로그래머가 찾기 힘들다

  - API 설명이 명확히 드러나지 않는다

  > 프로그래머가 쉽게 알아낼 수 있도록 알려진 규약을 따라 짓는 식으로 문제를 완화해준다
  >
  > <br>
  >
  > 
  >
  > ##### 정적 팩토리 메소드가 흔히 사용하는 명명 방식
  >
  > - from : 매개변수를 하나 받아서 해당 타입의 인스턴스를 반환하는 형변환 메소드
  >   - Date d = Date.from(instant);
  > - of : 여러 매개변수를 받아 적합한 타입의 인스턴스를 반환하는 집계 메소드
  >   - Set\<Rank> faceCards = EnumSet.of(JACK, QUEEN, KING);
  >
  > - valueof : from과 of의 더 자세한 버전
  >   - BigInteger prime = BigInteger.valueof(Integer.MAX_VALUE);
  > - instance or getInstance : (매개변수를 받는다면) 매개변수로 명시한 인스턴스를 반환하지만, 같은 인스턴스임을 보장하지 않는다
  >   - StackWalker luke = StackWalker.getInstance(options);
  > - create of newInstance : instance 혹은 getInstance와 같지만 매번 새로운 인스턴스를 생성해 반환함을 보장
  >   - Object newArray =  Array.newInstance(classObject, arrayLen);
  > - getType : getInstance와 같으나 생성할 클래스가 아닌 다른 클래스에 팩토리 메소드를 정의할 때 사용. "Type"은 팩토리 메소드가 반환할 객체의 타입이다
  >   - FileStore fs = Files.getFileStore(path)
  > - newType : newInstance와 같으나 생성할 클래스가 아닌 다른 클래스에서 팩토리 메소드를 정의할 때 사용. "Type"은 팩토리 메소드가 반환할 객체의 타입이다
  >   - BufferedReader br = Files.newBufferedReader(path)
  > - type : getType과 newType의 간결한 버전
  >   - List\<Complaint> litany = Collections.list(legacyLitany);

















>Flyweight pattern 
>
>ㅇ
>서비스 제공자 프레임워크 (service provider framework)
>
>ㅇ
>
>브리지 패턴
