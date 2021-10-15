# Item 54 null이 아닌, 빈 컬렉션이나 배열을 반환하라

<br>



###### example

```java
private final List<Cheese> cheesesInStock = ...;

/**
* 치즈목록을 반환. 재고가 없다면 null을 반환
*/
public List<Cheese> getCheeses() {
    return cheesesInStock.isEmpty() ? null : new ArrayList<>(cheesesInStock);
}
```

- 메소드가 null을 반환한다면 클라이언트는 이 null 상황을 처리하는 코드를 추가로 작성해야 한다  

컬렉션이나 배열 같은 container가 비었을 때 null을 반환하는 메소드를 사용할 때면 null 처리 코드를 넣어줘야 한다

##### :question: 빈 컨테이너를 할당하는 데도 비용이 드니 null을 반환하는 쪽이 낫다는 주장 -> Wrong

- 성능 분석 결과 이 할당이 성능 저하의 주범이라고 확인되지 않는 한, 이 정도의 성능 차이는 미세하다

- 빈 컬렉션과 배열은 굳이 새로 할당하지 않고도 반환할 수 있다

  - 빈 컬렉션 반환 example

    ```java
    public List<Cheese> getCheeses() {
    	// 매번 똑같은 빈 불변 컬렉션을 반환
        return cheesesInStock.isEmpty() ? Collections.emptyList() : new ArrayList<>(cheesesInStock);	
    }
    ```

<br>



배열의 경우에도 역시 null을 반환하지 말고 길이가 0인 배열을 반환하자

- 빈 배열을 매번 새로 할당하지 않도록 최적화

  ```java
  private static final Cheese[] EMPTY_CHEESE_ARRAY = new Cheese[0];
  
  public Cheese[] getCheeses() {
      return cheesesInStock.toArray(EMPTY_CHEESE_ARRAY);
  }
  ```

