# Item 13 clone 재정의는 주의해서 진행하라

<br>



#### Cloneable

- 복제해도 되는 클래임을 명시하는 용도의 mixin interface
- 의도한 목적을 제대로 이루지 못했다
  - clone 메소드 선언 위치가 Cloneable이 아닌 Object이다
  - 그마저도 protected
-  Cloneable을 구현한 것만으로는 외부 객체에서 clone 메소드를 호출할 수 없다
- Object의 protected 메소드 clone의 동작 방식을 결정한다
- Cloneable을 구현한 클래스의 인스턴스에서 clone을 호출하면 그 객체의 필드들을 하나하나 복사한 객체를 반환 
  - 그렇지 않은 클래스에서 호출하면 `CloneNotSupportedException` 예외 발생

<br>



### Object 명세에서 발췌한 규약

> 허술하다

- x.clone() != x  :arrow_forward: 참 
  - 원본 객체, 복사 객체는 서로 다른 객체
- x.clone().getClass() == x.getClass()  :arrow_forward: 참
  - 하지만 반드시 만족해야 하는 것은 아니다
- x.clone().equals(x) :arrow_forward: 참
  - 하지만 필수는 아니다.
- x.clone().getClass() == x.getClass() :arrow_forward: 참
  - 관례상, 반환된 객체와 원본 객체는 독립적이어야 한다. 이를 만족하려면 super.clone으로 얻은 객체의 필드 중 하나 이상을 반환 전에 수정해야 할 수도 있다.



<br>

##### 가변 상태를 참조하지 않는 클래스용 clone 메소드

```java
// Cloneable 인터페이스를 상속받아야 clone() 메소드 사용 가능
@Override
public PhoneNumber clone() {
    try {
        // PhoneNumber의 필드는 int, 전체가 기본타입의 필드라서 정상적으로 인스턴스가 복제된다
        return (PhoneNumber) super.clone();
    } catch(CloneNotSupportedException e) {
        throw new AssertionError();
    }
}	
```

- Object의 clone 메소드는 Object를 반환하지만 PhoneNumber의 clone 메소드는 PhoneNumber를 반환하게 했다
  - 자바가 공변 반환 타이핑(covariant return typing)을 지원하니 이렇게 하는 것이 가능하고 권장하는 방식
  - `==` 재정의한 메소드의 반환타입은 상위 클래스의 메소드가 반환하는 타입의 하위 타입일 수 있다



> 가변 객체를 포함한 객체의 clone 메소드가 단순히 super.clone()의 결과를 그대로 반환한다면 어떻게 될까?
>
> 참조 타입 필드(가변 객체)를 가진 인스턴스를 복제한다면, 
>
> 객체의 기본타입 필드는 독립적인 필드로 잘 생성이 되지만, **객체의 참조 필드의 참조값**이 복사본에도 **그대로 일치**하며
>
> 원본과 복제본중 하나를 수정하면 다른 하나도 따라서 수정되어 불변식을 해친다

#### clone 메소드는 사실상 생성자와 같은 효과를 낸다. 즉, clone은 원본 객체에 아무런 해를 끼지지 않는 동시에 복제된 객체의 불변식을 보장해야 한다

<br>



#### 가변 상태를 참조하는 클래스용 clone 메소드

```java
@Override 
public Stack clone() {
    try {
        Stack result = (Stack) super.clone();
        // elements 배열의 clone을 재귀적으로 호출
        result.element = elements.clone();		// element의 타입은 배열이다 -> 참조 타입 객체 -> 가변 객체
    } catch (CloneNotSupportedException e) {
        throw new AssertionError();
    }
}
```

- elements.clone()의 결과를 Object[]로 형변환할 필요는 없다. 배열의 clone은 런타임 타입과 컴파일타임 타입 모두가 원본 배열과 똑같은 배열을 반환한다
- 배열을 복제할 때는 배열의 clone을 권장
- 만약 elements 필드가 final이었으면, 작동 불가
  - final 필드에 새로운 값을 할당할 수 없기 때문인데,
  - *Cloneable 아키텍처는 '가변 객체를 참조하는 필드는 final로 선언하라'라는 일반 용법과 충돌하기 때문* 

<br>



#### clone을 재귀적으로 호출하는 것만으로는 충분하지 않을 경우

`Example`

- Hashtables 객체를 만들어 clone 메소드 호출
- 해시테이블 내부는 버킷들의 배열이고 각 버킷은 키-값 쌍을 담는 연결 리스트의 첫 번째 엔트리를 참조
- 또한, 성능을 위해 `java.util.LinkedList` 대신 직접 구현한 경량 연결 리스트 사용

```java
public class Hashtables implements Cloneable {
    private Entry[] buckets = ...;

    private static class Entry {
        final Object key;   // Entry의 키
        Object value;       // Entry의 값
        Entry next;     // 다음 Entry 객체와 연결한다

        public Entry(Object key, Object value, Entry next) {
            this.key = key;
            this.value = value;
            this.next = next;
        }
    }
    ...
}
```

#### clone() 구현

```java
@Override
public Hashtables clone() {
    try {
        Hashtables result = (Hashtables) super.clone();
        result.buckets = buckets.clone();
        return result;
    } catch (CloneNotSupportedException e) {
        throw new AssertionError();
    }
}
```

- 결과의 복제본은 자신만의 Entry[] 배열을 가지게 된다. 하지만 `next` **변수를 통해 원본과 같은 연결 리스트를 참조**하고 원본과 복제본 모두 정상적으로 동작하지 않을 가능성이 있다

#### Hashtables에 적절한 clone 메소드 구현

```java
public class Hashtables implements Cloneable {
    private Entry[] buckets = ...;

    private static class Entry {
        final Object key;   // Entry의 키
        Object value;       // Entry의 값
        Entry next;     // 다음 Entry 객체와 연결한다

        public Entry(Object key, Object value, Entry next) {
            this.key = key;
            this.value = value;
            this.next = next;
        }
        Entry deepCopy() {
            // 연결 리스트의 마지막 객체는 next에 null을 가지고 있기 마련
            // 재귀를 통해 마지막 객체를 생성한 다음 차례로 먼저 호출한 deepCopy에게 Entry next 반환 
            return new Entry(key, value,
                    next == null? null : next.deepCopy());
        }
    }

    @Override
    public Hashtables clone() {
        try {
            Hashtables result = (Hashtables) super.clone();
            // 먼저 적절한 크기의 새로운 버킷 배열 할당
            result.buckets = new Entry[buckets.length];
            // 원래의 버킷 배열을 순회하며 null이 아닌 각 버킷에 대해 깊은 복사 수행
            for (int i=0; i<buckets.length; i++) {
                if (buckets[i] != null) {
                    result.buckets[i] = buckets[i].deepCopy();
                }
            }
            return result;
        } catch (CloneNotSupportedException e) {
            throw new AssertionError();
        }
    }
    ...
}

```

- private 클래스 Entry는 배열 참조 주소가 아닌 각각의 값을 복사할 수 있는 deep copy를 지원하도록 보강되었다

- Entry의 deepCopy 메소드는 자신이 가리키는 연결 리스트 전체를 복사하기 위해 자신을 재귀적으로 호출

- 이 기법은 간단하며, 버킷이 너무 길지 않다면 잘 작동

- BUT, 연결 리스트를 복제하는 방법으로는 그다지 좋지 않다. 재귀 호출 때문에 리스트의 원소 수만큼 스택 프레임을 소비하여, **리스트가 길면 스택 오버플로를 일으킬 위험이 있기 때문**

  - 이 문제를 피하기 위해 deepCopy를 재귀 호출 대신 **반복자를 써서 순회하는 방향으로 수정**해야 한다

  #### 엔트리 자신이 가리키는 연결 리스트를 반복적으로 복사

  ```java
  Entry deepCopy() {
      Entry result = new Entry(key, value, next);
      // 엔트리 자신이 가리키는 연결 리스트를 반복적으로 복사
      for (Entry p = result; p.next != null; p = p.next)
          p.next = new Entry(p.next.key, p.next.value, p.next.next);
      return result;
  }
  ```

#### 복잡한 가변 객체를 복제하는 마지막 방법

- super.clone을 호출하여 얻은 객체의 모든 필드를 초기 상태로 설정

- 원본 객체의 상태를 다시 생성하는 고수준 메소드들을 호출

  - `ex` Hashtables 에서 buckets 필드를 새로운 버킷 배열로 초기화하는 등...
  - 이런 고수준 API를 활용해 복제하면 간단하고 가독성있는 코드를 얻지만, 아무래도 저수준에서 바로 처리할 때보다는 느리다
  - 또한 Cloneable 아키텍처의 기초가 되는 필드 단위 객체 복사를 우회하기 때문에 전체 Cloneable 아키텍처와는 어울리지 않는 방식

  ---

  - 생성자에서는 재정의될 수 있는 메소드를 호출하지 않아야 하는데, clone 메소드도 마찬가지
  - 만약 clone이 하위클래스에서 재정의한 메소드를 호출한다면? 하위 클래스는 복제 상태가 달라질 가능성 크다!! -> 재정의 메소드는 `final`이나 `private`이어야 한다
  - Object clone() 메소드는 `CloneNotSupportedException`을 던진다고 선언했지만, 재정의한 메소드는 그렇지 않다 -> clone 메소드에서 `throws` 절 삭제!!



상속해서 쓰기 위한 클래스 설계 방식 두 가지 중 어느 쪽에서든, 상속용 클래스는 Cloneable을 구현해서는 안된다

1. 제대로 작동하는 clone 메소드를 구현해 protected로 두고 `CloneNotSupportedException`도 던질 수 있다고 선언한다면?
   - 이 방식은 **Object와 같은 방식**
   - 마치 Object를 바로 상속할 때처럼 Cloneable 구현 여부를 하위 클래스에서 선택하도록 해준다

2. clone을 동작하지 않게 구현해놓고 하위 클래스에서 재정의하지 못하게 할 수도 있다

   - clone을 퇴화시킴

     ```java
     @Override
     protected final Object clone() throws CloneNotSupportedException {
         throw new CloneNotSupportedException();
     }
     ```

<br>



##### remember ! 

##### Cloneable을 구현한 스레드 안전 클래스를 작성할 때는 clone 메소드 역시 적절히 동기화해줘야 한다

- Object의 clone 메소드는 동기화를 신경쓰지 않았다. 그러니 super.clone 호출 이외에 다른 할 일이 없더라도 clone을 재정의하고 **동기화 해줘야한다**
- Cloneable을 구현하는 모든 클래스는 clone을 재정의 해야한다
  - 접근제한자 -> public
  - 반환 타입 -> this 클래스
  - super.clone을 호출한 후 필요한 필드를 전부 적절히 수정(가변 객체의 복사까지)

<br>



##### 이 모든 작업이 꼭 필요할까?

Cloneable을 이미 구현한 클래스를 확장한다면 어쩔 수 없이 clone을 잘 작동하도록 구현해야 한다. 그렇지 않은 상황에서는 **복사 생성자와 복사 팩토리라는 더 나은 객체 복사 방식을 제공할 수 있다**

- 복사 생성자 : 단순히 자신과 같은 클래스의 인스턴스를 인수로 받는 생성자

  ```java
  public Yum(Yum yum) { ... };
  ```

  ```java
  public static Yum newInstance(Yum yum) { ... };
  ```

- ##### Cloneable/clone 방식보다 복사 생성자&팩토리가 나은 점

  - 언어 모순적이고 위험천만한 객체 생성 메커니즘(생성자를 사용하지 않는 방식)을 사용하지 않는다
  - 엉성하게 문서화된 규약에 기대지 않는다
  - 정상적인 final 필드 용법과도 충돌하지 않음
  - 불필요한 검사 예외를 던지지않음
  - 형변환 필요없음

- 복사 생성자와 복사 팩토리는 해당 클래스가 구현한 **'인터페이스' 타입의 인스턴스를 인수**로 받을 수 있다.
  - `example` 모든 범용 컬렉션 구현체는 Collection이나 Map 타입을 받는 생성자를 제공한다. 
  - 인터페이스 기반 복사 생성자와 복사 팩토리의 더 정확한 이름은 변환 생성자(conversion constructor)와 변환 팩토리(conversion factory)다
  - 클라이언트는 원본의 구현타입에 얽매이지 않고 복제본의 타입을 직접 선택할 수 있다
    - `example` HashSet 객체 s를 TreeSet 타입으로 복제 가능

<br>



### 결론

- Cloneable이 몰고온 모든 문제를 되짚어봤을 때, 새로운 인터페이스를 만들 때는 절대 Cloneable을 확장해서는 안 되며, 새로운 클래스도 이를 구현해서는 안 된다
- 배열만은 clone 메소드 방식이 가장 깔끔한 예외
- 기본적으로 복제 기능은 생성자와 팩토리를 이용하자 

<br>



> ##### 참고
>
> [english ver](https://biratkirat.medium.com/learning-effective-java-item-11-390fbf94e41c)
