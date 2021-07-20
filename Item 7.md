# Item 7 다 쓴 객체 참조를 해제하라



가비지 컬렉터를 믿고 메모리 관리에 신경쓰지 않아도 된다고 생각하면 오산!

<br>



```java
public class Stack {
    private Object[] elements;
    private int size = 0;
    private static final int DEFAULT_INITIAL_CAPACITY = 16;
    
    public stack() {
        elements = new Object[DEFAULT_INITIAL_CAPACITY];
    }
    
    public void push(Object e) {
        ensureCapacity();
        elements[size++] = e;		// ☆
    }
    
    public Object pop() {
        if(size == 0) {
            throw new EmptyStackException();
        }
        return elements[--size]; 	// ☆
    }
    /**
    	원소를 위한 공간을 적어도 하나 이상 확보
    	배열 크기를 늘려야 할 때마다 대략 두 배씩 늘린다 
    */
 	private void ensureCapacity() {
        if(elements.length == size)
            elements = Arrays.copyOf(elements, 2*size +1);
    }   
}
```

- ☆는 메모리 누수의 위치
- 스택에서 꺼내진 객체들을 더이상 사용하지 않더라도 가비지 컬렉터가 회수하지 않는다

<br>



---



##### :hourglass_flowing_sand: Problem

메모리 누수 -> 객체 참조 하나를 살려두면 가비지 컬렉터는 그 객체뿐 아니라 그 객체가 참조하는 모든 객체를 줄줄이 회수해가지 못한다

##### :green_apple: Solved

해당 참조를 다 썼을 때 **null 처리(참조 해제)**하면 된다

- 제대로 구현한 pop 메서드

  ```java
  public Object pop() {
      if(size == 0) {
          throw new EmptyStackException();
      }
      Object result = elements[--size];
      elements[size] = null;		// 참조 해제
      return result;
  }
  ```

##### :honey_pot: Advantage

만약 null 처리한 참조를 실수로 사용하려 하면 `NullPointerException`과 함께 오류 조기 발견

<br>



#### null 처리가 유용할 상황

- 클래스가 자기 메모리를 **직접 관리**하는 상황

  - Stack
    - elements 배열로 저장소 풀을 만들어 직접 원소들을 관리한다
    - 배열의 활성 영역에 속한 원소들이 사용된다
    - 인덱스 범위를 벗어난 비활성 영역에 속한 원소들은 쓰이지 않지만 가비지 컬렉터는 인식하지 못한다

- 객체 참조를 캐시에 넣은 상황

  - 캐시 외부에서 / key를 참조하는 동안 / 엔트리가 살아있는 캐시가 필요하다면?

    - WeakHashMap로 캐시를 만드는 것이 유용하다

  - 캐시는 유효기간을 명확히 정의하기 어렵다

    - 시간이 지날수록 엔트리의 가치를 떨어뜨린다
    - 쓰지 않는 엔트리를 종종 청소해줘야 한다

    > ###### 백그라운드 스레드를 활용 or 캐시에 새 엔트리를 추가할 때 부수 작업으로 수행하는 방법?
    >
    > LinkedHashMap는 removeEldestEntry 메서드를 써서 청소
    >
    > \* 만약 더 복잡한 캐시를 만들고 싶다면 `java.lang.ref` 패키지를 직접 활용할 것

- 리스너(listener) or 콜백(callback)을 등록만 하고 명확히 해지하지 않은 상황

  - 약한 참조(weak reference)로 저장하면 가비지 컬렉터가 즉시 수거해간다
  - WeakHashMap에 키로 저장하면 된다

<br>



##### 결론

- 메모리 누수는 겉으로 잘 드러나지 않아 시스템에 수년간 잠복하는 사례도 있다
- 누수는 철저한 코드리뷰 & 디버깅 도구를 동원해야만 발견되기도 한다
- **메모리 누수의 예방법을 익혀두는 것이 중요!** :raised_back_of_hand: