# Item 80 스레드보다는 실행자, 태스크, 스트림을 애용하라

<br>



##### `java.util.concurrent` 패키지 

- 실행자 프레임워크(Executor Framework)라고 하는 인터페이스 기반의 유연한 태스크 실행 기능을 담고 있다

- 작업 큐(work queue)를 한 줄로 생성하는 방법

  ```java
  ExecutorService exec = Executors.newSingleThreadExecutor();
  ```

- 실행자에 실행할 태스크 넘기는 방법

  ```java
  exec.execute(runnable);
  ```

- 실행자 종료 방법

  ```java
  exec.shutdown();
  ```

- 그 외의 활용 방식들

  - 특정 태스크가 완료되기를 기다린다
  - 태스크 모음 중 아무것 하나(invokeAny) 또는 모든 태스크(all 메소드)가 완료되기를 기다린다
  - 실행자 서비스가 종료하기를 기다린다(awaitTermination)
  - 완료된 태스크들의 결과를 차례로 받는다(ExecutorCompletionService 이용)
  - 태스크를 특정 시간에 혹은 주기적으로 실행하게 한다(ScheduledThreadPoolExecutor 이용)

<br>



큐를 둘 이상의 스레드가 처리하게 하고 시다면 간단히 다른 정적 팩토리를 이용하여 다른 종류의 실행자 서비스(스레드 풀)을 생성하면 된다

- 스레드 풀의 스레드 개수 : 고정 or 필요에 따라 확장,축소 가능
- 웬만한 필요한 실행자 대부분은 `java.util.concurrent.Executors`의 정적 팩토리들을 이용해 생성할 수 있을 것이다
- 특이한 실행자를 원한다면 ThreadPoolExecutor 클래스를 직접 사용해도 된다

<br>



#### 실행자 서비스를 사용하기에 까다로운 애플리케이션

- 작은 프로그램, 가벼운 서버의 경우
  - `Executors.newCachedThreadPool`이 



