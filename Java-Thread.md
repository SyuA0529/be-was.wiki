# References
[Oracle java 8 document: Class Thread](https://docs.oracle.com/javase/8/docs/api/java/lang/Thread.html)

[Oracle java 8 document: Class Runnable](https://docs.oracle.com/javase/8/docs/api/java/lang/Runnable.html)

[IBM: Thread models and virtual processors](https://www.ibm.com/docs/nl/aix/7.1?topic=processes-thread-models-virtual-processors)

[Java on Solaris 7 Developer's Guide: Multithreading Models](https://docs.oracle.com/cd/E19620-01/805-4031/6j3qv1oej/index.html)

[HotSpot Runtime Overview](https://openjdk.org/groups/hotspot/docs/RuntimeOverview.html)

# Java Thread

## java.lang.Thread
- 프로세스의 실행 단위
- 자바에서는 JVM에 의해서 관리
- 우선순위가 존재
- 데몬으로 동작할지, 비 데몬으로 동작할지 결정할 수 있음
- JVM이 시작될 때 일반적으로 비 단일 데몬 스레드가 존재(지정된 클래스의 main 메소드)

### Thread.start() vs Thread.run()
- Thraed.start()는 새로운 스레드를 만들어 run() 메소드를 호출하나 Thread.run()은 main 스레드에서 run() 메소드를 호출한다.
- 즉, 작업을 병렬로 처리하고 싶다면 Thread.start()를 사용해야 한다

## java.lang.Runnable
- 활성 상태에서 코드를 실행하려는 객체에 대한 공통 프로토콜을 제공
    - 활성 상태는 스레드가 시작되었으며 아직 중지되지 않았음을 의미
- 스레드에 의해 인스턴스가 실행되는 모든 클래스는 Runnable 인터페이스를 구현해야 함

## Thread vs Runnable
- Thread를 상속 받게 되면 다른 클래스를 상속 받지 못하는 반면, Runnable은 구현하더라도 다른 클래스를 상속받을 수 있음
- Runnable을 구현하게 되면 Thread에서 제공하는 다른 메소드를 사용하지 못한다는 단점이 존재
- 개인적인 의견: Thread에서 제공하는 메소드들이 필요한 경우 Thread를 상속, 그게 아니라면 Runnable을 구현하는 것이 좋을 것 같다

# Thread Models

User Thread는 스레드 라이브러리에 의해 Kernel Thread에 매핑된다. 이 매핑이 수행되는 방식을 Thread Model이라고 한다.

Thread Model은 3가지 종류가 존재한다.

- M:1 Model(many-to-one Model)
- 1:1 Model(one-to-one Model)
- M:N Model(many-to-many Model)

## Green Thread Model(many-to-one)

![image](https://github.com/SyuA0529/be-was/assets/45464572/a98b7123-34d7-43d8-9df7-7dcc1cbe6318)

many-to-one 모델에서 모든 User Thread는 라이브러리 스케줄러에 의해 하나의 Kernel Thread에 매핑되고, 모든 User Thread 프로그래밍 기능은 라이브러리에서 완전히 처리된다. 따라서 커널 입장에서는 몇 개의 User Thread가 생성 되었는지 알지 못하기 때문에 multi-core 프로세서 위에서 동작함에도 불구하고 multi-core의 장점을 얻지 못한다는 단점이 존재한다.

## One-to-One model(가장 최근 JVM)

![image](https://github.com/SyuA0529/be-was/assets/45464572/ff931d97-81c4-4b78-8f65-f09044a74a95)

one-to-one 모델에서 각 User Thread는 하나의 Kernel Thread에 매핑된다. 따라서 User Thread 프로그래밍 기능은 Kernel Thread에 의해 처리된다.

이 구현 방식은 User Thread가 많아지면 많아질 수록 Kernel Thread 또한 많아져야 하므로 User Thread 수를 제한한다.

가장 최근의 oracle hot spot VM은 One-to-One model을 사용한다.

## Native Thread Model(Many-to-Many)

![image](https://github.com/SyuA0529/be-was/assets/45464572/3a953ceb-2119-40e7-ad2a-4f1dddf4d5a8)

many-to-many 모델은 OS의 도움을 받아 JVM이 스레드를 관리하는 모델로 동시에 여러 스레드들이 공존할 수 있다. 이 모델은 user-level thread 라이브러리를 통해 Kernel Thread 위에 있는 사용자 수준 스레드를 정교하게 스케줄링한다.

이 모델은 JVM 1.3부터 적용되었으며, 사용자 수준에서 구현되기 때문에 User Thread 수의 제한이 존재하지 않는다