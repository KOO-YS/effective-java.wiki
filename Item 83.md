# Item 83 지연 초기화는 신중히 사용하라

<br>



#### 지연 초기화 (Lazy Initialization)

- 필드의 초기화 시점을 그 값이 처음 필요할 때까지 늦추는 기법
- 값이 쓰이지 않으면 초기화도 끝까지 일어나지 않는다
- 정적 필드, 인스턴스 필드 모두 사용 가능
- 주로 최적화 용도로 쓰이지만, 클래스와 인스턴스 초기화 때 발생하는 위험한 **순환** 문제를 해결하는 효과도 가짐 -> like JPA join

 <br>



#### 지연 초기화의 주의점

- 클래스 or 인스턴스 생성 시의 초기화 비용은 줄지만 그 대신 지연 초기화하는 필드에 접근하는 비용이 커진다
- 지연 초기화가 오히려 느려지는 경우
  - 지연 초기화하려는 필드들 중 결국 초기화가 이루어지는 비율이 높을 때
  - 실제 초기화에 드는 비용이 많을 때
  - 초기화된 각 필드를 호출하는 횟수가 많아질 때

<br>



#### 지연 초기화가 필요할 때

- 해당 클래스의 인스턴스 중 그 필드를 사용하는 인스턴스의 비율이 낮은 반면, 그 필드를 초기화하는 비용이 클 때
  - 효과를 알 수 있는 방법 -> 직접 적용 전후를 비교해보는 방법 뿐

<br>



멀티스레드 환경에서는 지연 초기화가 까다롭다

**둘 이상의 스레드가 지연 초기화 필드를 공유**한다면 **반드시 동기화해야 한다**

<br>



##### *대부분의 상황에서 일반적인 초기화가 지연 초기화보다 낫다*

- 일반적인 초기화

  ```java
  private final FieldType field = computeFieldValue();
  ```

- 지연초기화 & synchronized 접근자

  ```java
  private FieldType field;
  
  private synchronized FieldType getField() {
      if (field == null)
          field = computeFieldValue();
      return field;
  }
  ```

- 지연 초기화 홀더 클래스 (lazy initialization holder class) -> 정적 필드 지연초기화가 필요할 때

  ```java
  private static class FieldHolder {
  	static final FieldType field = computerFieldValue();    // 2. 클래스 초기화 촉발 
  }    
  // 1. getField가 호출되는 순간 field가 처음 읽히면서 
  private static final FieldType getField() { return FieldHolder.field; }
  
  ```

  


##### 만약 성능 때문에 인스턴스 필드를 지연 초기화해야 한다면?

#### 이중 검사 (double check 관용구 사용)

- 이중 검사 관용구가 초기화된 필드에 접근할 때의 동기화 비용을 없애줌

- 필드의 값을 두 번 검사하는 방식으로 
  한 번은 동기화 없이 검사, (필드가 아직 초기화되지 않았다면) 두 번째는 동기화하여 검사 
  -> 두 번째 검사에서도 필드가 초기화되지 않았ㄷ면 필드를 초기화

- 필드가 초기화된 후로는 동기화하지 않으므로 해당 필드는 반드시 volatile로 선언

  ```java
  private volatile FieldType field;
  
  private FieldType getField() {
      FieldType result = field;
      if (result != null)	// 첫 번째 검사 (락 사용 X)
  	    return field;
  
  	synchronized(this) {
          if (field == null) 	// 두 번째 검사 (락 사용)
              field = computeFieldValue();
          return field;
      }
  }
  ```

  - 정적 필드라면 지연 초기화 홀더 클래스 방식이 더 낫다

<br>



#### 이중 검사에 유의해야 할 예외 

- 반복해서 초기화해도 상관없는 인스턴스 필드를 지연 초기화해야 할 경우, 두 번째 검사를 생략할 수 있다 -> **단일 검사 관용구 (single-check)**
- 모든 스레드가 필드의 값을 다시 계산해도 상관없고 필드의 타입이 long과 double을 제외한 다른 기본 타입이라면, 단일 검사의 필드 선언에서 volatile 한정자를 없애도 된다 -> **짜릿한 단일검사 관용구? (racy single-check)**
  - 어떤 환경에서는 필드 접속 속도를 향상, BUT 초기화가 스레드당 최대 한 번 더 이뤄질 수 있으며, 거의 사용하지 않는다



