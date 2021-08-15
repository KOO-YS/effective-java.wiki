# Item 18 상속보다는 컴포지션을 사용하라

<br>



> 인터페이스를 확장&구현하는 인터페이스 상속과 무관하게 
>
> 클래스가 다른 클래스를 확장하는 구현 상속을 말할 예정!

<br>



메소드 호출과 달리 상속은 캡슐화를 깨뜨린다

#### 상속의 문제점

- 상위 클래스의 메소드 동작을 다시 구현하는 방식은 어렵고 시간이 더 들고, 자칫 오류를 내거나 성능을 떨어뜨릴 수 있다.
- 하위 클래스에서는 접근할 수 없는 private 필드를 써야하는 상황이라면 이 방식으로는 구현이 불가능
- `if` 만약, 다음 release에서 상위 클래스에 새로운 메소드를 추가한다면?
  - `example` 보안 때문에 컬렉션에 추가된 모든 원소가 특정 조건을 만족해야하는 프로그램
  - 컬랙션을 상속하여 원소를 추가하는 모든 메소드를 재정의해 필요한 조건을 먼저 검사하게 할 수 있도록 유도
  - BUT, 다음 release에서 상위 클래스에 새로운 메소드를 추가
  - 하위 클래스에서 재정의하지 못한 그 새로운 메소드를 하용해 '허용되지 않은' 원소를 추가할 수 있다
  - 메소드를 작성할 당시에는 상위 클래스 추가 메소드가 요구하는 규약을 만족하지 못할 가능성이 크다

```java
public class InstrumentedHashSet<E> extends HashSet<E> {
    // 추가된 원소의 수
    private int addCount = 0;

    public InstrumentedHashSet() { }

    public InstrumentedHashSet(int initialCapacity, float loadFactor) {
        super(initialCapacity, loadFactor);
    }

    @Override
    public boolean add(E e) {
        addCount++;
        return super.add(e);
    }

    @Override
    public boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return super.addAll(c);
    }

    public int getAddCount() {
        return addCount;
    }
}
```

- 이 클래스는 잘 구현된 것처럼 보이지만 제대로 작동하지 않는다
- :x: HashSet의 addAll 메소드가 add 메소드를 구현된 데 있다

<br>



#### 기존의 클래스를 확장하는 대신, 기존의 클래스가 새로운 클래스의 구성요소로 쓰인다는 뜻에서 Comopsition 설계 사용 (위임)

- 새 클래스의 인스턴스 메소드들은 (private 필드 참조) 기존 클래스의 대응하는 메소드를 호출해 그 결과 반환 → `forwarding method`
- 새로운 클래스는 기존 클래스의 내부 구현 방식의 영향에서 벗어난다
- 기존 클래스에 새로운 메소드가 추가되더라도 전혀 영향받지 않는다

```java
public class InstrumentedSet<E> extends ForwardingSet<E> {
	private int addCount = 0;
  
  public InstrumentedSet(Set<E> s) {
		super(s);	
	}

  @Override
  public boolean add(E e) {
	  addCount ++;
    return super.add(e);
  }

  @Override
  public boolean addAll(Collection<? extends E> c) {
    addCount += c.size();
    return super.addAll(c);
  }
  public int getAddCount() {
    return addCount;
  }
}

/*
	Set 인터페이스를 구현받고 Set의 인스턴스를 인수로 받는 생성자를 하나 제공
	임의의 Set에 계측 기능을 덧씌워 새로운 Set으로 확장하는 것이 핵심
*/
public class ForwardingSet<E> implements Set<E>{ 
  private final Set<E> s;   // composition
  public ForwardingSet(Set<E> s) { this.s = s; }

  ...
  public boolean add(E e) {return s.add(e); }
  public boolean addAll(Collection<?> c) { return s.addAll(c); }
  ...
}
// 사용
static void walk(Set<Dog> dogs) {
  InstrumentedSet<Dog> iDogs = new InstrumentedSet<>(dogs);
}
```

- Set 인스턴스를 감싸고(wrap) 있다는 뜻에서 InstrumentedSet 같은 클래스를 **Wrapper Class**라고 한다
- 다른 Set에 계측 기능을 덧씌운다는 뜻에서 **데코레이터 패턴**이라고 한다
- 래퍼 클래스의 주의사항

<br>



##### WARNING ⚠️

상속은 반드시 하위 클래스가 상위 클래스의 '진짜' 하위 타입인 상황에서만 쓰여야 한다.

`A is-a B`, `A는 B다`라고 확신할 수 없다면 A를 private 인스턴스를 두고, A와는 다른 API를 제공해야한다

컴포지션을 써야 할 상황에 상속을 사용하는 건 내부 구현을 불필요하게 노출하는 꼴

- API가 내부 구현에 묶이고 그 클래스의 성능도 영원히 제한
- 클라이언트가 노출된 내부에 직접 접근할 수 있다 → 사용자 혼란

상속에 앞서 마지막 자문 **"확장하려는 클래스의 API에 아무런 결함이 없는가? 결함이 있다면 이 결함이 상속 클래스의 API까지 전파돼도 괜찮은가?"**

- 컴포지션은 이런 결함을 숨기는 새로운 API를 설계할 수 있지만, 상속은 상위 클래스의 API를 '그 결함까지도' 그대로 승계