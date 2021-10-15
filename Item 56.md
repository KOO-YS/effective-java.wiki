# Item 56 공개된 API 요소에는 항상 문서화 주석을 작성하라

<br>



### Javadoc

- 소스코드 파일에서 문서화 주석(doc comment; 자바독 주석)이라는 특수한 형태로 기술된 설명을 추려 API 문서로 변환해준다

#### 문서화 주석 작성법

- 메소드용 문서화 주석에는 해당 메소드와 클라이언트 사이의 규약을 명료하게 기술해왔다

- 상속용으로 설계된 클래스의 메소드가 아니라면 **메소드가 무엇을 하는지** 기술해야 한다

- **메소드가 어떻게 동작하는지 기술하는 것이 아님** :x:

- **How 가 아닌 What**

  ---

- 클라이언트가 해당 메소드를 호출하기 위한 전제조건(precondition)을 모두 나열

  - 일반적으로 전제조건은 `@throws` 태그로 비검사 예외를 선언하여 암시적으로 기술
  - `@param` 태그를 이용해 그 조건에 영향받는 매개변수에 기술할 수도 있다

- 메소드가 성공적으로 수행된 후에 만족해야 하는 사후조건(postcondition)도 모두 나열해야 한다 

- 부작용 역시 문서화해야 한다

  - 사후조건으로 명확히 나타나지는 않지만 시스템의 상태에 어떠한 변화를 가져오는 것
  - ex) 백그라운드 스레드를 시작시키는 메소드라면 그 사실을 문서에 밝혀야 한다



> 메소드의 계약을 완벽히 기술하려면, 
>
> 모든 매개변수에 `@param` 태그를 
>
> 반환 타입이 `void`가 아니라면 `@return` 태그를
>
> 발생할 가능성 있는 (검사 & 비검사 모두) 예외에 `@throws` 태그를 달아야 한다
>
> \* `@return` 태그의 설명이 메소드 설명과 같을 때 `@return` 태그를 생략해도 좋다  

<br>



#### 문서화 주석의 HTML

###### example

```java
/**
* Returns a sequential {@code Stream} with this collection as its source.
*
* <p>This method should be overridden when the {@link #spliterator()}
* method cannot return a spliterator that is {@code IMMUTABLE},
* {@code CONCURRENT}, or <em>late-binding</em>. (See {@link #spliterator()}
* for details.)
*
* @implSpec
* The default implementation creates a sequential {@code Stream} from the
* collection's {@code Spliterator}.
*
* @return a sequential {@code Stream} over the elements in this collection
* @since 1.8
*/
default Stream<E> stream() {
    return StreamSupport.stream(spliterator(), false);
}
```

- 자바독 유틸리티는 문서화 주석을 HTML로 변환하므로 문서화 주석 안의 HTML 요소들이 최종 HTML 문서에 반영된다

- ##### 요약 설명 (summary description)

  - 문서화 주석의 첫 번째 문장. 대상의 기능을 고유하게 기술
  - :warning: 요약 설명이 끝나는 판단 기준은 처음 발견되는 `.` 까지다
  - 의도치 않은 마침표는 `{@literal}` 사용 

  > ###### `{@summary}` (java 10 ~)
  >
  > 요약 설명 전용 태그 추가

- ##### `{@code}` 

  - 태그로 감싼 내용을 코드용 폰트로 렌더링
  - 태그로 감싼 내용에 포함된 HTML 요소나 다른 자바독 태그를 무시
    - HTML 메타 문자 \< 기호 등을 별다른 처리 없이 바로 사용 가능

- ##### `@implSpec` (java 8 ~)

  - 자기 사용 패턴
  - 일반적인 문서화 주석은 해당 메소드와 클라이언드 사이의 계약을 설명하는 반면,
    `@implSpec`은 **해당 메소드와 하위 클래스 사이의 계약을 설명** 
    - 하위 클래스들이 그 메소드를 **상속**하거나 **super 키워드를 이용해 호출**할 때 그 메소드가 어떻게 동작하는지 명확히 인지하고 사용하도록 해줘야한다
  - java 11 까지는 자바독 명령줄에 `-tag "implSpec:a:Implementation Requirements:"`를 설정해야 이 태그를 포함한다

- ##### `{@literal}`

  - API 설명에 HTML 메타문자를 포함하고 싶은 경우
  - ex) `<`, `>`, `&` 등

<br>



#### 문서화 주석 주의사항

- 문서화 주석은 코드에서건 변환된 API 문서에서건 가독성을 우선시해야 한다

- 자바 9부터 자바독이 생성한 HTML 문서에 검색(색인) 기능이 추가
  - `{@index}` 태그를 사용해 API 중요 용어를 추가 색인화할 수 있다
- API 문서화에 자주 누락되는 스레드 안전성과 직렬화 가능성도 반드시 포함해야 한다 

##### 특별히 주의해야 할 타입들

- **제네릭** 타입이나 제네릭 메소드를 문서화할 때는 **모든 타입 매개변수에 주석**을 달아야 한다
- **열거 타입**을 문서화할 때는 **상수들에도 주석**을 달아야 한다
- **어노테이션 타입**을 문서화할 때는 **멤버들에도 모두 주석**을 달아야 한다

##### 특정 파일에 작성

- package-info.java : 패키지를 설명하는 문서화 주석
- module-info.java (java 9 ~) : 모듈 시스템 관련 설명

<br>



##### 메소드 주석의 상속

- 문서화 주석이 없는 API 요소를 발견하면 자바독이 가장 가까운 문서화 주석을 찾아준다
- 이때 상위 '클래스'보다 그 클래스가 구현한 '인터페이스'를 더 먼저 찾는다
- `{@inheriDoc}` : 상위 타입의 문서화 주석 일부를 상속할 수 있다

<br>



##### 문서화 주석 이외에도 전체 아키텍처를 설명하는 별도의 설명이 필요할 때

- `{@link}` : 설명 문서가 별도로 있다면 관련 클래스나 패키지의 문서화 주석에서 그 문서의 링크를 제공

<br>



#### 자바독 작성 확인

- ##### `-Xdoclint`

  - 자바독을 올바르게 작성했는지 확인
  - ~ java 7 : 명령줄에서 `-Xdoclint` 스위치를 켜서 기능 활성화
  - java 8 ~ : default 작동

- ##### HTML 유효성 검사기

  - 로컬 설치형 검사기 & 웹에서 바로 사용 가능한 W3C 마크업 검사 서비스 [W3C-validator]

- ##### `-html5`

  - 스위치를 켜서 HTML 5버전으로 생성
  - java 9, 10은 default로 HTML 4.01 문서를 생성



