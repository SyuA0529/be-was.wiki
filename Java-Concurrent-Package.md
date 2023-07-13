# References
[Oracle Java SE 8 documents: java.util.concurrent](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/package-summary.html)

[망나니개발자: [Java] Thread와 Runnable에 대한 이해 및 사용법](https://mangkyu.tistory.com/258)

[Oracle Java SE 8 documents: Class ForkJoinTask<V>](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ForkJoinTask.html)

[망나니개발자: [Java] Callable, Future 및 Executors, Executor, ExecutorService, ScheduledExecutorService에 대한 이해 및 사용법](https://mangkyu.tistory.com/259)

# Package java.util.concurrent
- 동시 프로그래밍에 유용한 유틸리티 클래스들 제공
- Thread와 Runnable의 단점 및 한계점들을 극복
- 다음과 같은 주요 구성 요소가 존재
   - **Executors**: 스레드 풀, 비동기 I/O, 작업의 대기열 및 스케줄링을 관리등의 기능 제공
   - **Queues**: 확장 가능한 thread-safe non-blocking Queue/Dequeue 제공
   - **Timing**: 시간 초과 기반 작업을 지정하고 제어하기 위한 여러 세분화(나노초 포함)를 제공
   - **Synchronizers**: 일반적인 특수 목적 동기화 관용구를 지원하는 5개의 클래스 제공
       - Semaphore, CountDownLatch, CyclicBarrier, Phaser, Exchanger
   - **Concurrent Collections**: 멀티스레드 컨텍스트에서 사용하도록 설계된 Collection 구현을 제공

### 💡 Thread와 Runnable의 단점 및 한계점
- 지나치게 저수준의 API(쓰레드의 생성)에 의존
- 값의 반환이 불가능(처리 결과를 알 수 없음)
- 매번 쓰레드 생성과 종료하는 오버헤드가 발생
- 쓰레드들의 관리가 어려움

## Executors
![image](https://github.com/SyuA0529/be-was/assets/45464572/56546846-a052-4561-bd37-27df994808b5)

- **스레드 풀, 비동기 I/O 및 경량 작업 프레임워크를 포함한 사용자 지정 스레드 유사 하위 시스템을 정의하기 위한 표준화된 인터페이스**
- 구체적인 Executor 클래스에 따라 작업은 새로 생성된 스레드, 기존 task-execution 스레드 또는 thread calling execute에서 실행될 수 있으며 순차적으로 또는 동시에 실행될 수 있다
- ExecutorService는 작업의 대기열 및 스케줄링을 관리하고 제어된 종료를 허용
- ExecutorService들은 Runnable의 결과를 갖는 유사체인 Callable로 표현되는 함수의 비동기 실행을 정렬하는 메서드를 제공
- Future는 함수의 결과를 반환하고 실행이 완료되었는지 여부를 확인할 수 있으며 실행을 취소할 수 있는 수단을 제공
- Fork/Join을 통해 대규모 작업을 스레드로 나누어서 처리하는 ForkJoinTask 제공

### 대표적인 Thread poll 생성 방법
- Executors.newFixedThreadPool(int): 제한되지 않은 공유 큐에서 작동하는 고정된 수의 스레드를 재사용하는 스레드 풀 생성
- Executors.newCachedThreadPool(): 필요에 따라 새 스레드를 생성하지만 사용 가능한 경우 이전에 구성된 스레드를 재사용하는 스레드 풀 생성
- Executors.newScheduledThreadPool(int): 지정된 지연 후 실행하거나 주기적으로 실행할 명령을 예약할 수 있는 스레드 풀 생성
- Executors.newSingleThreadExecutor(): 지정된 지연 후 실행하거나 주기적으로 실행할 명령을 예약할 수 있는 단일 스레드 실행기 생성

### Callable 및 Future 사용 예제

```java
@Test
void future() {
    ExecutorService executorService = Executors.newSingleThreadExecutor();

    Callable<String> callable = new Callable<String>() {
        @Override
        public String call() throws InterruptedException {
            Thread.sleep(3000L);
            return "Thread: " + Thread.currentThread().getName();
        }
    };


    // It takes 3 seconds by blocking(블로킹에 의해 3초 걸림)
    Future<String> future = executorService.submit(callable);

    System.out.println(future.get());

    executorService.shutdown();
}
```

