# Item 46 스트림에서는 부작용 없는 함수를 사용하라

<br>



스트림은 API가 아닌, 함수형 프로그래밍에 기초한 패러다임이다

스트림이 제공하는 표현력, 속도, 병렬성을 얻기 위해서는 API를 넘어 패러다임까지 함께 받아들여야 한다

<br>



#### 스트림 패러다임의 핵심 

계산을 일련의 변환(Transformation)으로 재구성하는 부분

스트림의 각 변환 단계는 가능한 한 이전 단계의 결과를 받아 처리하는 순수함수여야 한다

- 순수 함수 : 오직 입력만이 결과에 영향을 주는 함수 (다른 가변 상태 참조 X, 함수가 다른 상태 변경 X)
  - 순수 함수이기 위해서는 중간, 종단 단계 상관없이 스트림 연산에 건네는 함수 객체는 모두 부작용이 없어야 한다

<br>



###### 스트림 패러다임을 이해하지 못한 코드

```java
Map<String, Long> freq = new HashMap<>();
try (Stream<String> words = new Scanner(file).tokens()) {
    words.forEach(word -> {
       freq.merge(word.toLowerCase(), 1L, Long::sum); 
    });
}
```

##### 문제점

- 반복적 코드인데 같은 기능의  반복적 코드보다 길고, 가독성 없으며 유지보수에 좋지 않다
- 또한 forEach 안에서 freq 외부 상태를 수정하는 람다를 실행한다 -> 순수 함수 X

<br>



###### 스트림을 제대로 활용한 코드

```java
Map<String, Long> freq = new HashMap<>();
try (Stream<String> words = new Scanner(file).tokens()) {
    freq = words.collect(groupingBy(String::toLowerCase, counting()));
}
```

- 짧고 명확
- 스트림 종단 연산 forEach는 **스트림 계산 결과를 보고할 때만** 사용하고, 계산하는 데는 쓰지 말자

<br>



#### `java.util.stream.Collectors` 클래스

- 스트림을 사용하려면 꼭 배워야 하는 새로운 개념
- 복잡하다면 그저 축소(reduction) 전략을 캡슐화한 블랙박스 객체라고 생각하기
  - 축소 -> 스트림의 원소들을 객체 하나에 취합한다는 뜻
- 수집기 collector 가 생성하는 객체는 일반적으로 컬렉션이다
- 스트림의 원소를 손쉽게 컬렉션으로 모을 수 있다
  - toList() : 리스트가 ~
  - toSet() : 집합이 ~
  - toCollection(collectionFactory) : 프로그래머가  ~
  - ~ 지정한 컬렉션 타입을 반환한다 

- example

  ```java
  List<String> topTen = freq,keySet().stream()
      .sorted(comparing(freq::get).reversed())
      .limit(10)
      .collect(toList());	// Collectors의 toList()
  ```

<br>



> 너무 뜬금없는 수집기 나열에 할말을 잃엇슴니다

<br>



#### 결론 

- 스트림 파이프라인 프로그래밍의 핵심은 부작용 없는 함수 객체에 있다
- 종단 연산 중 forEach는 스트림이 수행한 계산 결과를 보고할 때만 이용해야 한다 -> 계산에 이용 X
- 스트림의 올바른 사용에는 수집기를 알아두면 좋다