# Item 28 배열보다는 리스트를 사용하라



#### [공변과 불공변에 대해서](https://github.com/KOO-YS/effective-java/issues/6)



```java
Object[] objArr = new Long[1];
objArr[0] = "타입이 다르다";	// ArrayStoreException
```

```java
List<Object> ol = new ArrayList<Long>();		// 호환되지 않는다
```

두 경우 다 Long 저장소에 String을 넣을 수 없다. 

다만 배열에서는 런타임에서 알 수 있고, 리스트를 사용하면 컴파일할 떄 바로 알 수 있다.

<br>

##### 배열은 실체화(reify)된다	

배열은 런타임에도 자신이 담기로 한 원소의 타입을 인지하고 확인한다

반면 제네릭은 타입 정보가 런타임에는 소거된다

원소 타입을 컴파일 타임에만 검사하여 런타임에는 알 수 없다. 

<br>



##### 배열

- 제네릭 타입, 매개변수화 타입, 타입 매개변수로 사용할 수 없다
  - 컴파일할 때 제네릭 배열 생성 오류 일으킴
- 타입이 안전하지 않아 제네릭 배열 생성을 못함

<br>



##### 실체화 불가 타입 non-reifiable type

- E, List\<E>, List\<String> 같은 타입
- 실체화되지 않아서 런타임에는 컴파일타임보다 타입 정보를 적게 가지는 타입

<br>



#### Chooser

- 생성자에서 컬렉션을 받는 예시

```java
public class Chooser {
    private final Object[] choiceArray;

    public Chooser(Collection choices) {
        this.choiceArray = choices.toArray();
    }
    public Object choose() {
        Random rnd = ThreadLocalRandom.current();
        return choiceArray[rnd.nextInt(choiceArray.length)];
    }
}
```

- 이 클래스를 사용하려면 choose 메소드를 호출할 때마다 반환된 Object를 원하는 타입으로 형변환해야 한다

```java
public class Chooser<T> {
    private final T[] choiceArray;

    public Chooser(Collection<T> choices) {
        this.choiceArray = (T[]) choices.toArray();
    }
    ...
}
```

- 경고 : T가 무슨 타입인지 알 수 없으니 컴파일러는 이 형변환이 런타임에도 안전한지 보장할 수 없다

```java
public class Chooser<T> {
    private final List<T> choiceList;

    public Chooser(Collection<T> choices) {
        this.choiceList = new ArrayList<>(choices);
    }
    public Object choose() {
        Random rnd = ThreadLocalRandom.current();
        return choiceList.get(rnd.nextInt(choiceList.size()));
    }
}
```

- 비검사 형변환 경고를 제거하려면 배열 대신 리스트를 쓰면 된다
