# Item 37 ordinal 인덱싱 대신 EnumMap을 사용하라

<br>



###### Base

```java
class Plant {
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

생애주기를 총 3개의 집합으로 만들고 각 식물을 해당 집합에 넣는다고 할 때

<br>



```java
Set<Plant> plantsByLifeCycle = (Set<Plant>[]) new Set[Plant.LifeCycle.values().length];
for (int i=0; i<plantsByLifeCycle.length; i++)
    plantsByLifeCycle[i] = new HashSet<>();

for (Plant p : garden)
    plantsByLifeCycle[p.lifeCycle.ordinal()].add(p);

// 결과 출력
for (int i=0; i<plantsByLifeCycle.length; i++) {
    System.out.printf("%s: %s%n", Plant.LifeCycle.values()[i], plantsByLifeCycle[i]);
}
```

**단점**

-  배열은 제네릭과 호환되지 않는다 -> 비검사 형변환 수행
- 배열 각 인덱스의 의미를 모르니 출력 결과에 직접 라벨을 단다
- 정확한 정수값을 사용한 다는 것? 