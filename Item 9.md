# Item 9 try-finally보다는 try-with-resources를 사용하라



자바 라이브러리에는 close() 메소드를 호출해 직접 닫아줘야 하는 자원이 많다

- (ex) InputStream, OutputStream, java.sql.Connection

<br>



전통적으로 자원이 제대로 닫힘을 보장하는 수단으로 try-finally가 쓰였다

- 예외가 발생하거나 메소드에서 반환되는 경우를 포함

- 하지만 여러 개의 자원을 사용해야 한다면..?

  ```java
  static void copy(String src, String dst) throws IOException {
      InputStream in = new FileInputStream(src);
      try {
          OutputStream out = new FileOutputStream(dst);
          try {
              byte[] buf = new FileOutputStream(dst);
              int n;
              while ((n=in.read(buf)) >= 0) {
                  out.write(buf, 0, n);
              }
          } finally {
              out.close();
          }
      } finally {
          in.close();
      }
  }
  ```

  - 자원이 둘 이상이면 코드가 지저분해진다
  - 예외는 try블록과 finally 블록 모두에서 발생할 수 있다

- **try-with-resources**를 통해 해결

  - 이 구조를 사용하기 위해 해당 자원은 `AutoCloseable` 인터페이스를 구현해야 한다

  - ##### 닫아야 하는 자원을 뜻하는 클래스를 작성한다면 `AutoCloseable`을 반드시 구현하자

  ```java
  static String firstLineOffFile(String path) throws IOEXception {
      try (BufferedReader br = new BefferedReader(new FileReader(path))) {
  		return br.readLine();        
      }
  }
  ```

  ```java
  static void copy(String src, String dst) throws IOException {
      try (InputStream in = new FileInputStream(src); OutputStream out = new FileOutputStream(dst)) {
          byte[] buf = new byte[BUFFER_SIZE];
          int n;
          while ((n=in.read(buf)) >= 0) {
              out.write(buf, 0, n);
          }
      }
  }
  ```

  - 짧고 읽기 수월할 뿐 아니라 문제를 진단하기도 훨씬 좋다
  - catch 절과 함께 사용하면 try문을 더 중첩하지 않아도 다수의 예외를 처리할 수 있다

<br>



#### 결론

- 꼭 회수해야 하는 자원을 다룰 때는 **try-with-resources** 사용
- 코드가 더 짧고 분명해지며, 예외 정보도 훨씬 유용하다