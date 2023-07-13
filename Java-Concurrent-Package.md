# References
[Oracle Java SE 8 documents: java.util.concurrent](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/package-summary.html)

[망나니개발자: [Java] Thread와 Runnable에 대한 이해 및 사용법](https://mangkyu.tistory.com/258)

[Oracle Java SE 8 documents: Class ForkJoinTask<V>](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ForkJoinTask.html)

# Package java.util.concurrent
- 동시 프로그래밍에 유용한 유틸리티 클래스들
- Thread와 Runnable의 단점 및 한계점들을 극복
- 주요 구성 요소로는 Executors, Queues, Timing, Synchronizers, Concurrent Collections, Memory Consistency Properties가 존재한다

### 💡 Thread와 Runnable의 단점 및 한계점
- 지나치게 저수준의 API(쓰레드의 생성)에 의존
- 값의 반환이 불가능(처리 결과를 알 수 없음)
- 매번 쓰레드 생성과 종료하는 오버헤드가 발생
- 쓰레드들의 관리가 어려움

## Executors
- **스레드 풀, 비동기 I/O 및 경량 작업 프레임워크를 포함한 사용자 지정 스레드 유사 하위 시스템을 정의하기 위한 표준화된 인터페이스**
- 구체적인 Executor 클래스에 따라 작업은 새로 생성된 스레드, 기존 task-execution 스레드 또는 thread calling execute에서 실행될 수 있으며 순차적으로 또는 동시에 실행될 수 있다
- ExecutorService는 작업의 대기열 및 스케줄링을 관리하고 제어된 종료를 허용
- ExecutorService들은 Runnable의 결과를 갖는 유사체인 Callable로 표현되는 함수의 비동기 실행을 정렬하는 메서드를 제공
- Future는 함수의 결과를 반환하고 실행이 완료되었는지 여부를 확인할 수 있으며 실행을 취소할 수 있는 수단을 제공
- Fork/Join을 통해 대규모 작업을 스레드로 나누어서 처리하는 ForkJoinTask 제공

## Queues
- 확장 가능한 thread-safe non-blocking Queue/Dequeue 제공

## Timing

## Synchronizers

## Concurrent Collections

## Memory Consistency Properties

