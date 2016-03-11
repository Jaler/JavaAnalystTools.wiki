JStack 用于产生虚拟机当前时刻的线程快照；即所有线程当前的堆栈状态，通过分析当前堆栈的状态我们可以知道当前线程在等待什么资源，占有什么资源。
通过分析各个线程占有的资源和等待的资源发现死锁问题等等。
我这里专门写了一个饥饿版哲学家思考问题，来产生死锁问题， 我将jstack主要信息列出，如下：
daisydeMacBook-Air:~ daisy$ jps
1099 DiningPhilosophers
daisydeMacBook-Air:~ daisy$ jstack 1099

"Philosopher4" #13 prio=5 os_prio=31 tid=0x00007fa3ba81f800 nid=0x5403 waiting for monitor entry [0x000000011e1e3000]
   java.lang.Thread.State: BLOCKED (on object monitor)
at jaler.deadlock.Philosopher.eat(Philosopher.java:22)
- waiting to lock <0x00000007aabee7d8> (a jaler.deadlock.Chopstick)
- locked <0x00000007aabee818> (a jaler.deadlock.Chopstick)
at jaler.deadlock.Philosopher.run(Philosopher.java:38)
at java.lang.Thread.run(Thread.java:745)

"Philosopher3" #12 prio=5 os_prio=31 tid=0x00007fa3bb02e800 nid=0x5203 waiting for monitor entry [0x000000011e0e0000]
   java.lang.Thread.State: BLOCKED (on object monitor)
at jaler.deadlock.Philosopher.eat(Philosopher.java:22)
- waiting to lock <0x00000007aabee818> (a jaler.deadlock.Chopstick)
- locked <0x00000007aabee808> (a jaler.deadlock.Chopstick)
at jaler.deadlock.Philosopher.run(Philosopher.java:38)
at java.lang.Thread.run(Thread.java:745)

"Philosopher2" #11 prio=5 os_prio=31 tid=0x00007fa3bb034000 nid=0x5003 waiting for monitor entry [0x000000011dfdd000]
   java.lang.Thread.State: BLOCKED (on object monitor)
at jaler.deadlock.Philosopher.eat(Philosopher.java:22)
- waiting to lock <0x00000007aabee808> (a jaler.deadlock.Chopstick)
- locked <0x00000007aabee7f8> (a jaler.deadlock.Chopstick)
at jaler.deadlock.Philosopher.run(Philosopher.java:38)
at java.lang.Thread.run(Thread.java:745)

"Philosopher1" #10 prio=5 os_prio=31 tid=0x00007fa3bb8b9000 nid=0x4e03 waiting for monitor entry [0x000000011deda000]
   java.lang.Thread.State: BLOCKED (on object monitor)
at jaler.deadlock.Philosopher.eat(Philosopher.java:22)
- waiting to lock <0x00000007aabee7f8> (a jaler.deadlock.Chopstick)
- locked <0x00000007aabee7e8> (a jaler.deadlock.Chopstick)
at jaler.deadlock.Philosopher.run(Philosopher.java:38)
at java.lang.Thread.run(Thread.java:745)

"Philosopher0" #9 prio=5 os_prio=31 tid=0x00007fa3ba81f000 nid=0x4c03 waiting for monitor entry [0x000000011ddd7000]
   java.lang.Thread.State: BLOCKED (on object monitor)
at jaler.deadlock.Philosopher.eat(Philosopher.java:22)
- waiting to lock <0x00000007aabee7e8> (a jaler.deadlock.Chopstick)
- locked <0x00000007aabee7d8> (a jaler.deadlock.Chopstick)
at jaler.deadlock.Philosopher.run(Philosopher.java:38)
at java.lang.Thread.run(Thread.java:745)

