# Item 16 public 클래스에서는 public 필드가 아닌 접근자 메서드를 사용하라

<br>



#### 지양해야 하는 코드

```java
class Point {
    public double x;
    public double y;
}
```

- 데이터 필드에 직접 접근할 수 있으며, 캡슐화(정보은닉)의 이점을 제공하지 못한다
- API를 수정히지 않고는 내부 표현을 바꿀 수 없다.
- 불변식을 보장할 수 없다
- 외부에서 필드에 접근할 때 부수 작업을 수행할 수 없다

​	

---

<br>



#### 개선한 코드

```java
class Point {
    private double x;
    private double y;
    
    // constructor
    
    // getter & setter
}
```

- 패키지 바깥에서 접근할 수 있는 클래스라면 접근자를 제공
- 클래스 내부 표현 방식을 언제든 바꿀 수 있는 유연성을 얻을 수 있다



##### BUT, package-private 클래스 or private 중첩 클래스라면 데이터필드를 노출한다 해도 하등의 문제가 없다

-> 클래스가 표현하려는 추상 개념만 올바르게 표현해주면 된다
