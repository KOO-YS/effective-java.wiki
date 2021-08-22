# Item 25 톱레벨 클래스는 한 파일에 하나만 담으라

<br>

소스 파일 하나에 톱 레벨 클래스를 여러 개 선언하는 것은 **심각한 위험을 감수해야 하는 행위**다

- 한 클래스를 여러 가지로 정의할 수 있으며, 그중 어느 것을 사영할지는 어느 소스 파일을 먼저 컴파일하냐에 따라 달라지기 때문
- 그 중 어느 것을 사용할지는 어느 소스 파일을 먼저 컴파일하냐에 따라 달라진다



`example`

```java
// the same level
class Utensil {
    static final String name = "Pan";
}

class Dessert {
    static final String name = "Cake";
}
```

- 컴파일러에 어느 소스 파일을 먼저 건네느냐에 따라 동작이 달라지므로 반드시 바로 잡아야 할 문제



#### 해결책

- 단순히 톱 레벨 클래스들을 서로 다른 소스 파일로 분리하면 그만
- 굳이 여러 톱 레벨 클래스를 한 파일에 담고 싶다면 정적 멤버 클래스를 사용하는 방법을 고민해 볼 수 있다
  - 다른 클래스에 딸린 부차적인 클래스보다 정적 멤버 클래스로 만드는 쪽이 일반적으로 더 낫다
  - 가독성 있고, private으로 선언하면 접근 범위도 최소로 관리할 수 있기 때문

`example`

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(Utensil.name+Dessert.name);
    }
    private static class Utensil {
        static final String name = "Pan";
    }
    private static class Dessert {
    	static final String name = "Cake";
	}
}
```

<br>



#### 결론 

- 소스 파일 하나에는 반드시 톱 레벨 클래스 하나
- 이 규칙만 따른다면 
  - 컴파일러가 한 클래스에 대한 정의를 여러 개 만들어내는 일은 사라진다
  - 소스 파일을 어떤 순서로 컴파일하든 바이너리 파일이나 프로그램의 동작이 달라지는 일은 일어나지 않을 것