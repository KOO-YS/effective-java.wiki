# Item 33 타입 안전 이종 컨테이너를 고려하라

<br>



#### 제네릭

- 컬렉션(`Set<E>`, `Map<K,V>`)과 단일 원소 컨테이너(`ThreadLocal<T>`, `AtomicReference<T>`)에서도 흔하게 쓰인다
- 주로 매개변수화가 되는 대상은 컨테이너 자신 T

<br>



더 유연한 수단이 필요할 때,

#### 타입 안전 이종 컨테이너 패턴 (type safe heterogeneous container pattern)

- 컨테이너 대신 키를 매개변수화한 다음, 컨테이너에 값을 넣거나 뺼 때 매개변수화한 키를 함께 제공
- 제네릭 타입 시스템이 값의 타입이 키와 같은지 보장  

###### example

```java
public class Favorites {
    // 키가 와일드 타입, 모든 키가 서로 다른 매개변수화 타입일 수 있다
    // 값이 Object인 이유, 이 맵은 키와 값 사이의 타입 관계를 보증하지 않는다 
    private Map<Class<?>, Object> favorites = new HashMap<>();
    
    public <T> void putFavorite(Class<T> type, T instance) {
        favorites.put(Objects.requireNonNull(type), instance);
    }
    
    public <T> T getFavorite(Class<T> type) {
        // 클라이언트 코드가 깔끔히 컴파일 된다면, 타입 캐스팅이 안되는 예외는 발생하지 않는다
        return type.cast(favorites.get(type));
    }
}

```

```java
public static void main(String[] args) {
    Favorites f = new Favorites();
    
    f.putFavorite(String.class, "Java");
    f.putFavorite(Integer.class, 0xcafebabe);
    f.putFavorite(Class.class, Favorites.class);
    
    String favoriteString = f.getFavorite(String.class);
    int favoriteInteger = f.getFavorite(Integer.class);
   	Class<?> favoriteClass = f.getFavorite(Class.class);
    
}
```

- 타입 안전하다

- 키를 String으로 설정하였을 때, Integer를 반환하는 일은 절대 없다

- 모든 키의 타입이 제각각으로 여러 타입의 원소를 담을 수 있다

- ###### Favorites 클래스의 제약 두 가지

  - 악의적으로 **Class(최상위) 객체를 타입으로 넘기면**, Favorites 인스턴스의 타입 안정성이 쉽게 깨진다
  - 실체화 불가 타입에는 사용할 수 없다
    - ex) List\<String>, List\<Integer>는 List.class라는 같은 Class 객체를 공유한다

- Favorites의 타입 토큰은 비한정적 -> 어떤 클래스든 받아들인다

  - 때론 타입을 제한하고 싶을 수 있다 -> **한정적 타입 토큰 활용**

  - **한정적 타입 토큰** : 단순히 한정적 타입 매개변수나 한정적 와일드카드를 사용하여 표현 가능한 타입을 제한하는 타입 토큰

  - 어노테이션 API는 한정적 타입 토큰을 적극적으로 사용

    - AnnotatedElement 인터페이스에 선언된 메소드 : 대상 요소에 달려 있는 어노테이션을 런타임에 읽어오는 기능

    ```java
    public <T extends Annotation> T getAnnotation(Class<T> annotationType);
    // * annotationType 인수는 어노테이션 타입을 뜻하는 한정적 타입
    ```

    - 토큰으로 명시한 타입의 어노테이션이 대상 요소에 달려 있으면 그 어노테이션을 반환하고, 없다면 null을 반환한다
    - 즉, 어노테이션된 요소는 그 키가 어노테이션 타입인 타입 안전 이종 컨테이너
    
  - ###### Class\<?> 타입의 객체가 있고 이를 한정적 타입 토큰을 받는 메소드에 넘기려면?
  
    - 객체를 Class\<? extends Annotation>으로 형변환 :x: -> 비검사. 덜 안전하다
  
      - Class가 제공하는 `asSubclass` 메소드
        - 형변환을 안전하고 동적으로 수행해주는 인스턴스 메소드 
        - 호출된 인스턴스 자신의 Class 객체를 **인수가 명시한 클래스**로 형변환 -> 한정적
        -  형변환에 성공 -> 인수로 받은 클래스 객체를 반환
        - 형변환에 실패 -> ClassCastException 발생
  
      ```java
      static Annotation getAnnotation(AnnotatedElement element, String annotationTypeName) {
          Class<?> annotationType = null; 		// 비한정적 토큰
          
          try {
              annotationType = Class.forName(annotationTypeName);
          } catch (Exception ex) {
              throw new IllegalArgumentException(ex);
          }
          return element.getAnnotation(annotationType.asSubclass(Annotation.class));
      }
      ```



<br>



### 결론 

컨테이너 자체가 아닌 키를 타입 매개변수로 바꿔 만드는 **타입 안전 이종 컨테이너**

###### 타입 안전 이종 컨테이너 

- Class를 키로 사용
- 이런 식으로 쓰이는 Class 객체를 '타입 토큰'이라 한다