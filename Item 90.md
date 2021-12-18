# Item 90 직렬화된 인스턴스 대신 직렬화 프록시 사용을 검토하라

<br>



##### Serializable을 구현하기로 결정한 순간 언어의 정상 메커니즘인 생성자 이외의 방법으로 인스턴스를 생성할 수 있게 된다

버그와 보안 문제가 일어날 가능성이 커진다는 뜻이며, 이 위험을 크게 줄여줄 기법이 있다

#### 직렬화 프록시 패턴 (serialization proxy pattern)

- 바깥 클래스의 논리적 상태를 정밀하게 표현하는 중첩 클래스(직렬화 프록시)를 설계해 private static으로 선언

  - 중첩 클래스의 생성자는 단 하나, 바깥 클래스를 매개변수로 받아야 한다

- `writeReplace` in 바깥 클래스 : 직렬화 프록시를 사용하는 모든 클래스에 그대로 복사해 사용

  ```java
  private Object writeReplace() {
      return new SerializationProxy(this);	// 바깥 클래스의 인스턴스 대신 프록시 인스턴스를 반환하게 하는 역할
  }
  ```

- `readObject` in 바깥 클래스 : 불변식을 훼손하고자 하는 공격을 막아낼 수 있다

  ```java
  private void readObejct(ObjectInputStream stream) throws InvalidObjectException {
      throw new InvalidObjectException("proxy is needed");
  }
  ```

- `readResolve` 메소드를 SerializationProxy 클래스에 추가 : 역직렬화 시에 직렬화 시스템이 직렬화 프록시를 다시바깥 클래스의 인스턴스로 변환하게 해줌

<br>



##### 장점

- 객체 필드를 final로 선언해도 된다 -> 불변
- 직렬화 공격의 목표가 될지 걱정하지 않아도 된다

##### 한계

- 클라이언트가 멋대로 확장할 수 있는 클래스에는 적용할 수 없다
- 객체 그래프에 순환이 있는 클래스에도 적용할 수 없다
- 직렬화 프록시 패턴이 주는 안전함의 대가 -> 성능 저하



