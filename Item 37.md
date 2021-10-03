# Item 37 ordinal 인덱싱 대신 EnumMap을 사용하라

<br>



###### Base

```java
/**
	식물을 표현한 클래스
*/
class Plant {
    /* 식물의 생애 주기 */
    enum LifeCycle { ANNUAL, PERENNIAL, BIENNIAL }
    
    final String name;
    final LifeCycle lifeCycle;
    
    Plant(String name, LifeCycle lifeCycle) {
        this.name = name;
        this.lifeCycle = lifeCycle;
    }
    
    @Override
    public String toString() {
        return name;
    }
}
```

식물을 간단히 나타낸 클래스

#####  :heavy_plus_sign: if

생애주기를 총 3개의 집합으로 만들고 각 식물을 해당 집합에 넣는다고 할 경우

<br>



##### Case : 집합들을 배열 하나에 넣고 생애주기의 ordinal 값을 그 배열의 인덱스로 사용

```java
// <생애주기로 구분한 식물 집합>의 배열
Set<Plant>[] plantsByLifeCycle = (Set<Plant>[]) new Set[Plant.LifeCycle.values().length];

// 초기화
for (int i=0; i<plantsByLifeCycle.length; i++)
    plantsByLifeCycle[i] = new HashSet<>();

for (Plant p : garden)
    plantsByLifeCycle[p.lifeCycle.ordinal()].add(p);	// 생애주기 배열 중 ordinal 값을 인덱스로 찾아서 식물 p 넣기

// 결과 출력
for (int i=0; i<plantsByLifeCycle.length; i++) {
    System.out.printf("%s: %s%n", Plant.LifeCycle.values()[i], plantsByLifeCycle[i]);
}
```

**단점**

-  배열은 제네릭과 호환되지 않는다 -> 비검사 형변환 수행
-  배열 각 인덱스의 의미를 모르니 출력 결과에 직접 라벨을 단다
-  정확한 정수값을 사용한다는 것 자체를 개발자가 직접 보증해야 함 -> **타입 안전 X**
   -  잘못된 값을 사용하면 잘못된 동작을 묵묵히 수행하거나, `ArrayIndexOutOfBoundException`을 던질 것이다

<br>



**해결**

- ##### 열거 타입을 키로 사용하도록 설계한 빠른 Map 구현체 : EnumMap

  ```java
  Map<Plant.LifeCycle, Set<Plant>> plantsByLifeCycle = new EnumMap<>(Plant.LifeCycle.class);
  
  // 초기화
  for (Plant.LifeCycle lc : Plant.LifeCycle.values())
      plantsByLifeCycle.put(lc, new HashSet<>());
  
  // 각 생애주기에 맞춰 식물 p를 분류
  for (Plant p : garden) 
      plantByLifeCycle.get(p.lifeCycle).add(p);
      
  System.out.println(plantByLifeCycle);
  ```

- :o: 안전하지 않은 형변환을 쓰지 않는다

- :o: 맵의 키인 열거 타입이 그 자체로 출력용 문자열을 제공

- :o: 출력결과에 직접 라벨을 달 필요도 없다

- :o: 배열 인덱스를 계산하는 과정에서 오류가 날 가능성도 없다!

###### :heavy_plus_sign: 스트림을 사용해 맵을 관리하면 코드를 더 단축시킬 수도 있다

```java
System.out.println(Arrays.stream(garden)
                  .collect(groupingBy(p -> p.lifeCycle)));
// 단, EnumMap이 아닌 고유한 맵 구현체를 사용했기 때문에 EnumMap을 써서 얻은 공간과 성능 이점이 사라진다
```

<br>



##### EnumMap의 성능이 ordinal을 쓴 배열과 비슷할 수 있는 이유

- EnumMap의 내부에서 배열을 사용하기 때문
- 내부 구현 방식을 안으로 숨겨서 Map의 타입 안전성과 성능을 모두 얻어냄

<br>



---

#### 결론

- 배열의 인덱스를 얻기 위해 ordinal을 쓰는 것은 일반적으로 좋지 않으니, 대신 EnumMap을 사용

 

