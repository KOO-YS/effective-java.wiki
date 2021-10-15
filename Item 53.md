# Item 53 가변인수는 신중히 사용하라

<br>



가변인수(varargs) 메소드는 명시한 타입의 인수를 0개 이상 받을 수 있다

가변인수 메소드를 호출하면, 가장 먼저 인수의 개수와 길이가 같은 **배열을 만들고** **인수들을** 이 배열에 **저장**하여 가변인수 메소드에 건네준다

###### example 1

입력받은 int 인수들의 합을 계산해주는 가변인수 메소드

```java
static int sum(int ... args) {
    int sum = 0;
    for (int arg : args)
        sum += arg;
    return sum;
}
```

###### example 2

입력값 중 최소값을 찾는 메소드. 인수가 1개 이상이어야하는 가변인수 메소드

```java
static int sum(int ... args) {
        if (args.length == 0)
            throw new IllegalArgumentException("인수가 1개 이상 필요합니다");
        int min = args[0];
        for (int i=1; i<args.length; i++) {
            if(min > args[i]) min = args[i];
        }
        return min;
    }
```

**문제점**

- 인수를 0개만 넣어 호출하면 컴파일이 아닌 런타임에 실패한다
- 코드가 지저분하다
- args 유효성 검사를 명시적으로 해야한다
- min의 초깃값을 Integer.MAX_VALUE으로 설정 &  foreach 문 사용이 안된다

###### 개선한 example 2

매개변수를 2개 받도록 한다

```java
static int sum(int firstArg, int ... args) {
    int min = firstArg;
    for (int arg : args) {
        if(min > arg) min = arg;
    }
    return min;
}
```

<br>



가변인수는 인수 개수가 정해지지 않았을 때 아주 유용하다

BUT, 성능에 민감한 상황이라면 가변인수가 걸림돌이 될 수 있다

**가변인수 메소드는 호출될 때마다 배열을 새로 하나 할당하고 초기화한다**

-> 가변인수를 항상 사용하기에는 비용이 많이 들기에, 대체할 수 있는 방안이 있다

```java
public void foo() {}
public void foo(int a1) {}
public void foo(int a1, int a2) {}
public void foo(int a1, int a2, int a3) {}
public void foo(int a1, int a2, int a3, int... rest) {}
```

자주 사용하는 인수 개수들을 골라 다중정의해둔다. 나머지 경우를 대비해 가변인수 메소드도 추가로 정의해둔다

-> 대다수의 경우에는 다중정의된 메소드를 사용하기에 비용 부담을 줄일 수 있다

