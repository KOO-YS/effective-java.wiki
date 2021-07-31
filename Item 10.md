# Item 10 equals는 일반 규약을 지켜 재정의하라



equals 메소드는 재정의하기 쉬워보이지만 잘못된 결과를 가져올 확률이 있다.

그런 문제를 예방할 방법은 아예 equals 메소드를 재정의하지 않는 방법이 있다.

#### equals 재정의를 하지 말아야할 경우

- 각 인스턴스가 본질적으로 고유
  - 값을 표현하기 위한 인스턴스가 아닌 동작하는 개체를 표현하는 클래스
  - `ex` : Thread
  
- 인스턴스의 '논리적 동치성(logical equaility)'을 검사할 일이 없다

- 상위 클래스에서 재정의한 equals가 하위 클래스에서도 딱 들어맞는다

  - `ex` : 대부분의 Set 구현체는 AbstractSet이 구현한 eqauls를 상속받아 쓰고, List 구현체들은 AbstractList로부터, Map 구현체들은 AbstractMap으로부터 상속받아 사용

- 클래스가 private이거나 package-private이고 equals 메소드를 호출할 일이 없다

  - 혹시 모를 호출에도 대비하고 싶다면 에러 던지기ㅌ

    ```java
    @Override
    public boolean equals(Object o) {
        throw new AssertionError();	
    }
    ```

#### equals를 재정의해야 할 경우

- 논리적 동치성을 확인해야 하지만 상위 크래스의 equals가 미리 재정의 되어있지 않을 경우
  - `ex` 값 클래스 (Integer, String)
- 인스턴스의 논리적 동치성을 확인하도록 재정의해두면, **Map**이나 **Set**의 원소로 사용할 수 있다

#### equals 메소드를 재정의할 때 따라야하는 규약

##### -> 동치 관계를 만족하기 위한 다섯 요건

- 반사성 reflexivity : null이 아닌 모든 참조 값 x에 대해 x.equals(x)는 true
- 대칭성 symmetry : null이 아닌 모든 참조 값 x,y에 대해 x.equals(y)가 true면 y.equals(x)도 true
- 추이성 transitivity : null이 아닌 모든 참조 값 x,y,z에 대해 x.equals(y)가 true이고 y.equals(z)도 true면 x.equals(z)도 true
- 일관성 consistency : null이 아닌 모든 참조 값 x,y에 대해 x.equals(y)를 반복해서 호출하면 항상 true를 반환하거나 항상 false를 반환
- not null : null이 아닌 모든 참조 값 x에 대해 x.equals(null)은 false

<br>

#### 양질의 equals 메소드 구현 방법

1. == 연산자를 사용해 입력이 자기 자신의 참조인지 확인
2. instanceof 연산자로 입력이 올바른 타입인자 확인
   - 인터페이스를 구현한 클래스끼리 equals를 사용하려면 구현 클래스 대신 인터페이스를 사용해야 한다
3. 입력을 올바른 타입으로 형변환 한다 Casting
4. 입력 객체와 자기 자신의 대응되는 **핵심 필드**들이 모두 일치하는지 각각 검사
   - 하나라도 다르면 false
   - 인터페이스로 비교했다면 필드 값을 확인할 때 인터페이스의 메소드를 사용해야 한다



##### 메소드 구현 tip

- 기본타입 필드는 `==`, 참조 타입 필드는 `equals`, float은 `Float.compare(float, float)`, Double은 `Double.compare(double, double)`로 비교
  - Float, Double 역시 `equals`를 사용할 수 있지만 오토박싱을 수반하여 성능상 좋지 않다
- 비교하기가 아주 복잡한 필드를 가진 클래스의 경우, 그 필드의 표준형을 저장해둔 후 표준형끼리 비교하는 것이 경제적  🔏🔏
- 어느 필드를 먼저 비교하는냐가 성능을 좌우하기도 한다
  - 값이 다를 가능성이 큰, 비교 비용이 싼 필드를 먼저 비교
  - 객체의 논리적 상태와 관련없는 필드는 비교하면 안된다 -> ex)동기화용 락

  <br>

##### Tip에 맞춰 작성해본 PhoneNumber 클래스의 equals 메소드

```java
public final class PhoneNumber {
    private final short areaCode, prefix, lineNum;
    
    public PhoneNumber(int areaCode, int prefix, int lineNum) {
        this.areaCode = rangeCheck(areaCode, 999, "지역코드");
        this.prefix = rangeCheck(prefix, 999, "프리픽스");
        this.lineNum = rangeCheck(lineNum, 9999, "가입자 번호");
    }
    
    private static short rangeCheck(int val, int max, String arg) {
        if (val < 0 || val > max) {
            throw new IllegalArgumentException(arg+": "+val);
        }
        return (short) val;
    }
    
    @Override
    public boolean equals(Object o) {
        if (o == this) return true;
        if (!(o instanceof PhoneNumber)) return false;
        PhoneNumber pn = (PhoneNumber)o;
        return pn.lineNum == lineNum && pn.prefix == prefix && pn.areaCode == areaCode
    }
    ...
}
```



<br>

##### + 추가 Advice

- `equals`를 재정의할 땐 `hashCode`도 반드시 재정의하자

- 너무 복잡하게 해결하려 들지 말자

- `equals`의 매개변수 타입을 Object로 받자

  - 잘못된 코드

    ```java
    public boolean equals(MyClass o) {
        ...
    }
    ```

  - 이 메소드는 Object.equals를 재정의 한것이 아닌 다중 정의가 된 메소드다

  - 타입을 구체적으로 명시한 equals는 오히려 해가 된다

    - 하위 클래스에서의 @Override 어노테이션이 긍정 오류(false positive)를 내게 하고
    - 보안 측면에서도 잘못된 정보를 준다

  - 아직도 잘못된 코드

    ```java
    @Override		// 컴파일 되지 않는다
    public boolean equals(MyClass o) {
        ...
    }
    ```

  - @Override 어노테이션을 활용하자

  

