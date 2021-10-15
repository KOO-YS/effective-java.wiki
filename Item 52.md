# Item 52 다중정의는 신중히 사용하라

<br>



###### example 

컬렉션을 집합, 리스트, 그 외로 구분하고자 만든 프로그램

```java
import java.util.*;

public class CollectionClassifier {
    public static String classify(Set<?> s) {
        return "집합";
    }
    public static String classify(List<?> list) {
        return "리스트";
    }
    public static String classify(Collection<?> c) {
        return "그 외";
    }

    public static void main(String[] args) {
        Collection<?>[] collections = {
                new HashSet<String>(),
                new ArrayList<String>(),
                new HashMap<String, String>().values()
        };

        // collections 배열을 순환하며 각 매개변수에 맞는 String 값을 반환할 것 같지만?
        for (Collection<?> c : collections) {
            // 컴파일 타임에는 항상 c는 Collection<?>일 뿐이다. 호출할 메소드를 선택하지 못한다
            System.out.println(classify(c));
        }
    }
}
```

###### result

```
그 외
그 외
그 외
```

<br>



###### 예상했던 결과는 아래와 같지만 실제 결과는 위와 같다

```
집합
리스트
그 외
```

#### WHY?

다중정의, overroading된 세 classify 중 어느 메소드를 호출할지는 **컴파일타임에 정해지기 때문** 

컴파일 타임에는 for 문 안의 c는 항상 Collection\<?> 타입이다.

런타임에는 타입이 매번 달라지지만, 호출할 메소드를 선택하는 데는 영향을 주지 못한다

##### 따라서 컴파일 타임의 매개변수 타입을 기준으로 항상 마지막 메소드만 호출한다

<br>



##### :icecream: 재정의한 메소드는 '동적'으로 선택되고, 다중정의한 메소드는 '정적'으로 선택되기 때문

- 메소드를 재정의했다면 해당 객체의 런타임 타입이 어떤 메소드를 호출할지의 기준이된다
  - 메소드 재정의 -> 상위 클래스가 정의한 것과 똑같은 시그니처의 메소드를 하위 클래스에서 다시 정의한 것
- 메소드를 재정의한 다음 '하위 클래스의 인스턴스'에서 그 메소드를 호출하면 재정의한 메소드가 실행된다
- 컴파일 타임에 그 인스턴스의 타입이 무엇이었냐는 상관없다

###### example

오버로딩 X 오버라이딩 O

```java
class Wine {
    String name() { return "포도주"; }
}
class SparklingWine extends Wine{
    @Override
    String name() {
        return "스파클링 와인";
    }
}
class Champagne extends Wine{
    @Override
    String name() {
        return "샴페인";
    }
}
public class Overriding {
	public static void main(String[] args) {
        List<Wine> wineList = List.of(new Wine(), new SparklingWine(), new Champagne());
        for (Wine wine : wineList) {
            System.out.println(wine.name());
        }
    }
}
```

###### result 

```java
포도주
스파클링 와인
샴페인
```

의도한대로 출력이 나온다

가장 하위(클래스)에서 정의한 재정의 메소드가 실행되는 것일 뿐.

<br>

 

다중정의된 메소드 사이에서는 객체의 런타임 타입은 전혀 중요치 않다

선택은 컴파일타임에, 오직 매개변수의 컴파일타임 타입에 의해 이뤄진다

CollectionClassifier를 원래 의도에 맞게 표현하자면 `instanceof`로 명시적으로 검사하면 된다

```java
public static String classify(Collection<?> c) {
    return c instanceof Set ? "집합" :
    	   c instanceof List ? "리스트" : "그 외";
}
```

<br>



#### 다중정의가 혼동을 일으키는 상황을 피해야 한다

가변 인수를 사용하는 메소드가 있다면 다중정의 대신, 메소드 이름을 다르게 지어주는 방법도 있다

##### ObjectOutputStream 클래스의 경우 write 메소드가 {모든 기본타입과 일부 참조 타입용 변형}을 가지고 있고 모든 메소드가 다른 이름을 가진다.

장점

-  혼동을 일으키지 않는다
- read 메소드의 이름과 짝을 맞추기 좋다. -> `readBoolean()`, `readInt()`, `readLong()` ...

##### 생성자의 경우?

생성자는 이름을 다르게 지을 수 없으니 두 번째 생성자부터는 무조건 다중정의가 된다 -> & 생성자는 오버라이딩은 당연히 불가능

하지만 **정적 팩토리**를 대안으로 활용할 수 있는 경우가 많다

###### 여러 생성자가 같은 수의 매개변수를 받아야 하는 경우 대비 

-> 매개변수 수가 같은 다중정의 메소드가 많더라도, 그중 어느 것이 주어진 매개변수 중 하나 이상이 "근본적으로 다르다"면 혼동 올 일이 없다

"근본적으로 다르다" -> radically different -> **두 타입이 null이 아니며 서로 쪽으로 형변환이 불가능**

이 조건만 충족하면 어느 다중정의 메소드를 호출할지가 컴파일 타임에 영향받지 않고 매개변수들의 런타임 타입만으로 결정

<br>



#### 자바의 발전에 따른 다중정의 문제점

- 자바 4 : 모든 기본 타입이 모든 참조 타입과 근본적으로 달랐다

- 자바 5 : AutoBoxing이 도입 -> Object와 int가 근본적으로 다르지 않다

  ```java
  public static void main(String[] args) {
      Set<Integer> set = new TreeSet<>();
      List<Integer> list = new ArrayList<>();
  
      for (int i=-3; i<3; i++) {
          set.add(i);
          list.add(i);
      }
  
      for (int i=0; i<3; i++) {
          // List 인터페이스의 다중정의
          set.remove(i);	// remove(Object o);
          list.remove(i); // remove(int index);
      }
      System.out.println(set +" "+list);
  }
  
  // result
  // [-3, -2, -1] [-2, 0, 2]
  ```

  - set.remove(i)는 remove(Object o)를 뜻한다
    - Integer 객체 0, 1, 2를 제거해서 [-3, -2, -1]가 남았다
  -  list.remove(i)는 remove(int index)를 뜻한다
    - 각 상황의 index 0, 1, 2의 객체를 제거해서 [-2, 0, 2]가 남았다
  - 리스트의 제거 메소드를 `list.remove((Integer) i)`로 바꾼다면 Set과 같은 결과가 나온다

- 자바 8 : 람다와 메소드 참조

  ```java
  new Thread(System.out::println).start();
  
  ExecutorService exec = Executors.newCachedThreadPool();
  exec.submit(System.out::println);   // COMPILE ERROR
  ```

  - 넘겨진 인수가 출력 메소드로 같고, 양쪽 모두 Runnable을 받는 메소드를 다중정의하였다
  - submit의 다중정의 메소드 중 Callable\<T>를 받는 메소드(반환값O)도 있기 때문
    - 반환값 여부가 다른 두 메소드라 하더라도, println의 부정확한 메소드 참조와 충돌로 제대로 컴파일되지 않는다
    - 부정확한 메소드 참조 (inexact method reference) : 목표 타입이 선택되기 전에는 그 의미가 정해지지 않았기 때문에 적용성 테스트 때 무시된다
  - **결론** : 다중정의된 메소드들이 함수형 인터페이스를 인수로 받을 때, 비록 서로 다른 함수형 인터페이스라도 인수 위치가 같으면 혼란이 생긴다
    - 서로 다른 함수형 인터페이스라도 서로 근본적으로 다르지 않다  

<br>



다중정의된 메소드 중 하나를 선택하는 규칙은 매우 복잡하며, 자바가 업그레이드 될수록 더욱 복잡해질 것이다

다중정의를 불가피하다면, 헷갈릴 만한 매개변수를 형변환하여 정확한 다중정의 메소드가 선택되도록 해야 한다  