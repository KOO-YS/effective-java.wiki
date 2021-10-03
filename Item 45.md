# Item 45 스트림은 주의해서 사용하라

<br>



스트림 API는 다량의 데이터 처리 작업을 돕고자 자바 8에 추가되었다

##### 스트림 API이 제공하는 핵심 추상 개념

- **스트림** : 데이터 원소의 (유한 혹은 무한) 시퀀스
- **스트림 파이프라인** : 이 원소들로 수행하는 연산 단계를 표현하는 개념

<br>



##### 스트림의 원소

- 어디로부터든 올 수 있다 

  -> 컬렉션, 배열, 파일, 정규표현식 패턴 matcher, 난수 생성기, 혹은 다른 스트림 등

- 객체 참조나 기본 타입 값

  -> 기본 타입 값으로는 [int, long, double] 세 가지를 지원

##### 스트림 파이프라인

- 소스 스트림에서 시작해 종단 연산(terminal operation)으로 끝나며, 그 사이에 하나 이상의 중간 연산(intermediate operation)이 있을 수 있다
- 각 중간 연산은 스트림을 어떠한 방식으로 변환(transform)한다
  - ex) 각 원소에 함수를 적용하거나, 특정 조건을 만족 못하는 원소를 걸러내는 등
  - 중간 연산은 모두 한 스트림을 다른 스트림으로 변환
- 종단 연산은 마지막 중간 연산이 내놓은 스트림에 최후의 연산을 가한다

- **지연 평가(lazy evaluation)된다** :label:
  - 평가는 종단 연산이 호출될 때 이뤄지며
  - 종단 연산에 쓰이지 않는 데이터 원소는 계산에 쓰이지 않는다
  - *무한 스트림을 다룰 수 있게 해주는 열쇠* :key:

- 종단 연산 없는 스트림 파이프라인은 아무것도 하지 않는 것과 같다

##### 스트림 API

- 메소드 연쇄를 지원하는 플루언트 API(fluent API)
- 파이프라인 하나를 구성하는 모든 호출을 연결하여 단 하나의 표현식으로 완성할 수 있다
- 파이프라인 여러 개를 연결해 표현식 하나로 만들 수도 있다 

<br>



스트림을 언제 써야 하는지를 규정하는 확고부동한 규칙은 없지만 참고할 만한 노하우는 있다

#### Example with 아나그램

\* 아나그램 : 철자를 구성하는 알파벳이 같고 순서만 다른 단어

- 사전 하나를 훑어 원소 수가 많은 아나그램 그룹들을 출력

    ```java
    import java.io.File;
    import java.io.FileNotFoundException;
    import java.util.*;
    
    public class Anagram {
        public static void main(String[] args) throws FileNotFoundException {
            File dictionary = new File(args[0]);
            int minGroupSize = Integer.parseInt(args[1]);
    
            Map<String, Set<String>> groups = new HashMap<>();
            try (Scanner s = new Scanner(dictionary)) {
                while (s.hasNext()) {
                    String word = s.next();
                    groups.computeIfAbsent(alphabetize(word),       // -> 키(단어의 음절 사전순으로 정렬)
                            // 키가 있으면 그 키에 매핑된 값을 반환
                            (unused) -> new TreeSet<>())
                            // 키가 없으면 건네진 Function을 키에 적용하여 값을 계산하고(TreeSet 생성),
                            // 키와 값을 매핑한 다음 계산 값을 반환한다
                            .add(word);
                }
            }
            for (Set<String> group : groups.values()) {
                if (group.size() >= minGroupSize)
                    System.out.println(group.size() + ": "+group);
            }
        }
        private static String alphabetize(String s) {
            char[] a = s.toCharArray();
            Arrays.sort(a);
            return new String(a);
        }
    }
    ```

- 스트림을 과용하면 프로그램이 읽거나 유지보수하기 어려워진다

- 스트림을 적절히 활용하면 깔끔하고 명료해진다

  ```java
  import java.io.FileNotFoundException;
  import java.io.IOException;
  import java.nio.file.Files;
  import java.nio.file.Path;
  import java.nio.file.Paths;
  import java.util.*;
  import java.util.stream.Stream;
  
  import static java.util.stream.Collectors.groupingBy;
  
  public class Anagram {
      // 사전 하나를 훑어 원소 수가 많은 아나그램 그룹들을 출력
      public static void main(String[] args) throws IOException {
          Path dictionary = Paths.get(args[0]);
          int minGroupSize = Integer.parseInt(args[1]);
  
          // 파일 안에 모든 라인으로 구성된 스트림을 얻는다
          try (Stream<String> words = Files.lines(dictionary)) {
              words.collect(groupingBy(word -> alphabetize(word)))
                      .values().stream()
                      .filter(group -> group.size() >= minGroupSize)
                      .forEach(g -> System.out.println(g.size()+": "+g));
          }
      }
      private static String alphabetize(String s) {
          char[] a = s.toCharArray();
          Arrays.sort(a);
          return new String(a);
      }
  }
  ```

<br>



> :tea:
>
> ##### 참고 사항
>
> - 람다에서는 타입 이름을 자주 생략하므로 매개변수의 이름을 잘 지어야 스트림 파이프라인의 가독성이 유지된다
> - alphabetize() : 단어의 철자를 알파벳순으로 정렬하는 일을 별도 메소드를 만들어 수행
>   - 도우미 메소드를 적절히 활용하는 일 중요!

<br>



스트림 파이프라인은 되풀이되는 계산을 함수 객체(주로 람다나 메소드 참조)로 표현

반면에 반복 코드에서는 코드 블록을 사용해 표현

<br>



##### :male_detective: 함수 객체로는 할 수 없지만 코드 블록으로는 할 수 있는 일 example

- 코드 블록에서는 범위 안의 지역변수를 읽고 수정 가능
  - BUT, 람다에서는 final에 가까운 변수만 읽을 수 있으며, 지역 변수 수정 불가
- 코드 블록에서는 return 문을 사용해 메소드에서 빠져나가거나, break&continue 문으로 **블록 바깥의 반복문을 종료하거나 반복을 한번 건너뛸 수 있다**
  - BUT, 람다는 불가능 
- 메소드 선언에 명시된 검사 예외를 던질 수 있다
  - BUT, 람다는 불가능

<br>



##### :female_detective: 스트림에게 적합한 일 example

- 원소들의 시퀀스를 일관되게 변환
- 원소들의 시퀀스를 필터링
- 원소들의 시퀀스를 하나의 연산을 사용해 결합 (덧셈, 연결, 최솟값 구하기 등)
- 원소들의 시퀀스를 컬렉션에 모은다 (주로 공통된 속성을 기준으로 묶어가며)
- 원소들의 시퀀스에서 특정 조건을 만족하는 원소 찾기

<br>



##### 🤓 스트림으로 처리하기 어려운 일 example

- 한 데이터가 파이프라인의 여러 단계를 통과할 때, 이 데이터를 각 단계에서의 값들에 동시에 접근하기 어려운 경우
  - 스트림 파이프라인은 한 값을 다른 값에 매핑하고 나면 원래의 값을 잃는 구조이기 때문

<br>



#### 결론

- 스트림을 사용해야 또는 반복 방식을 사용해야 더 알맞은 일이 있다
- 어느 쪽을 선택해야 하는 확고한 규칙은 없지만 참고까지는 가능
- 스트림과 반복 중 어느 쪽이 나은지 확신하기 어렵다면 둘다 해보고 더 나은 쪽을 택하자

