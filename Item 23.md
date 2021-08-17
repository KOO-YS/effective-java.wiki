# Item 23 태그 달린 클래스보다는 클래스 계층구조를 활용하라

<br>



##### 태그 달린 클래스는 장황하고 오류를 내기 쉽고 비효율적이다

- 필드들을 final로 선언하려면 해당 의미에 쓰이지 않는 필드들까지 생성자에서 초기화해야 한다
- 엉뚱한 필드를 초기화해도 런타임에나 문제가 드러나고, 의미를 추가하려면 코드를 수정해야 한다
- 인스턴스의 타입만으로는 현재 나타내는 의미를 알 길이 없다

<br>



**클래스 계층 구조를 활용하는 서브타이핑(subtyping)** 로 타입 하나로 다양한 의미의 객체를 표현하는 수단

### 태그 달린 클래스를 클래스 계층구조로 바꾸는 방법

##### before :cactus:

```java
class Figure {
    enum Shape { RECTANGLE, CIRCLE };
    
    // 태그 필드
    final Shape shape;
    
    // 다음 필드들은 모양이 사각형일때만 쓰인다
    double length;
    double width;
    
    // 다음 필드는 모양이 원일 때만 쓰인다
	double radius;
    
    // 원용 생성자
    Figure(double radius) {
        shape = Shape.CIRCLE;
        this.radius = radius;
    }
    // 사각형용 생성자
    Figure(double length, double width) {
        shape = Shape.RECTANGLE;
        this.length = length;
        this.width = width;
    }
    
    double area() {
        switch(shape) {
            case RECTANGLE:
                return length*width;
            case CIRCLE:
                return Math.PI*(radius*radius);
            default:
                throw new AssertionError(shape);
        }
    }
    
}
```



1. 가장 먼저 계층 구조의  root가 될 추상 클래스를 정의

   ```java
   // BEFORE
   class Figure { ... }
   // AFTER
   abstract class Figure { ... }
   ```

2. 태그 값에 따라 동작이 달라지는 메소드들을 루트 클래스의 추상 메소드로 선언
   - `ex` 태그 클래스의 값에 따라 switch문으로 동작을 달리함

     ```java
     case RECTANGLE:
         return length*width;
     case CIRCLE:
         return Math.PI*(radius*radius);
     default:
         throw new AssertionError(shape);
     // area() 메소드에서 각 태그별로 동작이 달라진다
     // -> 루트 클래스의 추상 메소드로 선언하여 각 하위 클래스에서 구현하게 함
     ```

3. 태그 값에 상관없이 동작이 일정한 메소드들을 루트 클래스에 일반 메소드로 추가

   - 예시 코드에는 X

4. 모든 하위 클래스에서 공통으로 사용하는 데이터 필드들도 전부 루트 클래스로 올린다

   - 예시 코드에는 X

5. 루트 클래스를 확장한 구체 클래스를 의미별로 하나씩 정의

   ```java
   class Circle extends Figure { ... }
   class Retangle extends Figure { ... }
   ```

6. 각자 하위 클래스에는 각자 의미에 해당하는 데이터 필드들을 넣는다

   - circle -> radius
   - rectangle -> length, width

7. 루트 클래스가 정의한 추상 메소드를 각자의 의미에 맞게 구현한다

   ```java
   // in Circle...
   @Override double area() { return Math.PI*(radius*radius); }
   
   // in Rectangle
   @Override double area() { return length*width; }
   ```

   

##### after :cactus:

```java
abstract class Figure {
    abstract double area;
}

class Circle extends Figure {
    final double radius;
    
    Circle(double radius) { this.radius = radius; }
    
    @Override double area() { return Math.PI*(radius*radius); }
}
class Retangle extends Figure {
    final double width;
  	final double length;
    
    Retangle(double length, double width) {
        this.length = length;
        this.width = width;
    }
    
    @Override double area() { return length*width; }
} 
```

- 간결하고 명확하다
- 각 의미를 독립된 클래스에 담아 관련 없던 데이터 필드를 모두 제거
- 타입 사이의 자연스러운 계층 관계를 반영할 수 있어서 유연성은 물론 컴파일타임 타입 검사 능력을 높여준다
