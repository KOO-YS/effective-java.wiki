# Item 59 라이브러리를 익히고 사용하라

<br>



##### 0에서 n까지 무작위 정수 생성하는 메소드 

```java
static Random random = new Random();

static int getRandom(int n) {
    return Math.abs(random.nextInt()) % n;
}
```

##### 이 코드의 문제점

- n이 크지 않은 2의 제곱수라면 같은 수열을 반복적으로 반환한다
- n이 2의 제곱수가 아니라면 몇몇 숫자에 한해서 평균보다 더 자주 반환된다 
- n 값이 크다면 이 현상이 더 두드러져 보인다
  - 메소드의 결함으로 지정한 범위 '바깥'의 수가 튀어나올 수도 있다
    - nextInt()가 `Integer.MIN_VALUE`를 반환하면 Math.abs를 통해 `Integer.MIN_VALUE`를 반환, 나머지 연산자로 음수를 반환하기 때문

##### 해결 방법 

- `Random.nextInt(int)` 사용 -> 자세한 동작 원리는 API 참고

> 표준 라이브러리를 사용하면 그 코드를 작성한 전문가와 앞서 사용한 다른 프로그래머들의 경험을 활용할 수 있다
>
> ##### "*바퀴를 다시 발명하지 말자*"
>
> 아주 특별한 나만의 기능이 아니라면 누군가 이미 라리브러리 형태로 구현해놓았을 가능성이 크다 

<br>



#### :nerd_face: ThreadLocalRandom

- 자바 7부터는 Random 사용을 지양하자
- 더 무작위 수를 생성할 뿐 아니라 속도도 더 빠르다
- 만약 포크-조인 풀이나 병렬 스트림이라면 SplittableRandom을 사용할 것