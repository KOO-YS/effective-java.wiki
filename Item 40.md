# Item 40 @Override 어노테이션을 일관되게 사용하라

<br>



### @Override

- 메소드 선언에만 들 수 있으며, 상위 타입의 메소드를 재정의했음을 뜻한다
- 일관되게 사용할 시, 버그 예방 가능



##### example

영어 알파벳 2개로 구성된 문자열을 표현하는 클래스

```java
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

public class Bigram {
    private final char first;
    private final char second;

    public Bigram(char first, char second) {
        this.first = first;
        this.second = second;
    }

    public boolean equals(Bigram b) {
        return first == b.first && second == b.second;
    }

    @Override
    public int hashCode() {
        return 31 * first + second;
    }

    public static void main(String[] args) {
        Set<Bigram> s = new HashSet<>();
        for (int i=0; i<10; i++) {
            for (char ch = 'a'; ch <= 'z'; ch++) {
                // 똑같은 소문자 2개로 구성된 바이그램 26개를 10번 반복해 집합에 추가
                s.add(new Bigram(ch, ch));
            }
        }
        // 집합의 크기 출력
        System.out.println(s.size());
    }
}
// PRINT : 260
```

- Set은 중복을 허용하지 않으므로 26을 출력할 것 같지만 260을 출력한다 **WHY?**
  - equals와 hashCode 메소드를 함께 재정의하는 것도 잊지 않았지만, **코드 속의 equals는 '재정의'가 아닌 '다중정의'이다**

  - ##### 결론

    - Object의 equals로 객체를 식별하고**(== 비교)** Set에 담겨졌기 때문에 같은 소문자를 소유한 바이그램 각각이 서로 다른 객체로 인식된다

##### 해결

메소드 위에 재정의한다는 의도를 명시

```java
@Override
public boolean equals(Bigram b) {	// COMPILE ERROR :: equals를 재정의 하려면 매개변수를 Object 타입으로 변경해야 한다 
    return first == b.first && second == b.second;
}
```

<br>



#### 상위 클래스의 메소드를 재정의하려는 모든 메소드에 @Override 어노테이션을 달자

[예외] 구체 클래스에서 상위 클래스의 추상 메소드를 재정의할 때 달지 않아도 된다

- 구체 클래스임에도 불구하고 구현하지 않은 추상 메소드가 있다면, 컴파일러가 그 사실을 바로 알려주기 때문

##### 재정의 중 실수를 알려주는 컴파일 오류의 보완재 역할

<br>



@Override는 클래스뿐 아니라 인터페이스의 메소드를 재정의할 때도 사용할 수 있다

