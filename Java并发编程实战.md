### [01 | 可见性、原子性和有序性问题：并发编程Bug的源头](https://time.geekbang.org/column/article/83682)
1. 缓存导致的**可见性**问题
1. 线程切换带来的**原子性**问题
1. 编译优化带来的**有序性**问题
    > - JVM逃逸分析

### [02 | Java内存模型：看Java如何解决可见性和有序性问题](https://time.geekbang.org/column/article/84017)
1. **按需禁用缓存**：解决可见性
1. **按需禁用编译优化**：解决有序性问题
    > 使用`volatile`禁用缓存和编译优化

- **Happens-Before规则**
    > 前面一个操作的结果对后续操作是可见的
    > [Java锁是如何保证数据可见性的](http://ifeve.com/java%E9%94%81%E6%98%AF%E5%A6%82%E4%BD%95%E4%BF%9D%E8%AF%81%E6%95%B0%E6%8D%AE%E5%8F%AF%E8%A7%81%E6%80%A7%E7%9A%84/)


### [03 | 互斥锁（上）：解决原子性问题](https://time.geekbang.org/column/article/84344)
1. **锁**：解决原子性问题
    > synchronized（管程）：保证原子性、也保证可见性（管程中锁的规则）

    > 受保护资源和锁之间的关联关系是 N:1 的关系——同一把锁来保护多个资源

### [04 | 互斥锁（下）：如何用一把锁保护多个资源？](https://time.geekbang.org/column/article/84601)
1. 锁能覆盖所有受保护资源
    > 可变对象不能作为锁 this.password this.balance
```
B=200(线程1)
B=200(线程2)
B=200+100=300(线程1)
B=200-100=100(线程2)

B=200(线程1)
B=200(线程2)
B=200-100=100(线程2)
B=200+100=300(线程1)
```

### [05 | 一不小心就死锁了，怎么办？](https://time.geekbang.org/column/article/85001)
1. **死锁**：一组互相竞争资源的线程因互相等待，导致“永久”阻塞的现象。

只有以下这四个条件都发生时才会出现死锁： 
1. 互斥，共享资源 X 和 Y 只能被一个线程占用
1. 占有且等待，线程 T1 已经取得共享资源 X，在等待共享资源Y 的时候，不释放共享资源 X
1. 不可抢占，其他线程不能强行抢占线程 T1 占有的资源；
1. 循环等待，线程 T1 等待线程 T2 占有的资源，线程 T2 等待线程 T1 占有的资源，就是循环等待。
>只要我们破坏其中一个，就可以成功避免死锁的发生
1. 对于“占用且等待”这个条件，我们可以一次性申请所有的资源，这样就不存在等待了。
1. 对于“不可抢占”这个条件，占用部分资源的线程进一步申请其他资源时，如果申请不到，可以主动释放它占有的资源，这样不可抢占这个条件就破坏掉了。
1. 对于“循环等待”这个条件，可以靠按序申请资源来预防。所谓按序申请，是指资源是有线性顺序的，申请的时候可以先申请资源序号小的，再申请资源序号大的，这样线性化后自然就不存在循环了。

- 占用且等待
```java
public class Allocator {
    private final List<Account> als=new LinkedList<Account>();
    // 一次性申请所有资源
    public synchronized void apply(Account from, Account to) {
        // 经典写法
        while (als.contains(from) || als.contains(to)) {
            try {
                System.out.println("等待用户 -> "+from.getId()+"_"+to.getId());
                wait();
            } catch (Exception e) {
                //notify + notifyAll 不会来这里
                System.out.println("异常用户 -> "+from.getId()+"_"+to.getId());
                e.printStackTrace();
            }
        }
        als.add(from);
        als.add(to);
    }
    // 归还资源
    public synchronized void free(Account from, Account to) {
        System.out.println("唤醒用户 -> "+from.getId()+"_"+to.getId());
        als.remove(from);
        als.remove(to);
        notifyAll();
    }
	
    private Allocator(){}
    public static Allocator getInstance(){
        return AllocatorSingle.install;
    }
    static class AllocatorSingle{
        public static Allocator install = new Allocator();
    }
}

Account a1 = new Account(Allocator.getInstance(), 1,1000);
Account a2 = new Account(Allocator.getInstance(), 2, 1000);
a1.transfer(a2, 100);

public class Account {
    // actr 应该为单例
    private final Allocator actr;
    //唯一账号
    private final long id;
    //余额
    private int balance;
    public Account(Allocator actr,long id,int balance){
        this.actr=actr;
        this.id=id;
        this.balance=balance;
    }
    // 转账
    public void transfer(Account target, int amt) {
        // 一次性申请转出账户和转入账户，直到成功
        actr.apply(this, target);
        try {
            //TODO 有了资源管理器，这里的synchronized锁就不需要了吧？！
            if (this.balance > amt) {
                this.balance -= amt;
                target.balance += amt;
            }
            //模拟数据库操作时间
            try {
                Thread.sleep(new Random().nextInt(2000));
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        } finally {
            actr.free(this, target);
        }
    }
	
    @Override
    public int hashCode() {
        final int prime = 31;
        int result = 1;
        result = prime * result + (int) (id ^ (id >>> 32));
            return result;
        }
	/**
	* 用于判断两个用户是否一致
	*/
	@Override
	public boolean equals(Object obj) {
            if (this == obj)
                return true;

            if (obj == null)
                return false;

            if (getClass() != obj.getClass())
                return false;

            Account other = (Account) obj;
            if (id != other.id)
                return false;

            return true;
	}
	public long getId() {
            return id;
        }
    }
}
```

### [06 | 用“等待-通知”机制优化循环等待？](https://time.geekbang.org/column/article/85241)
1. **一个完整的等待 - 通知机制**：线程首先获取互斥锁，当线程要求的条件不满足时，释放互斥锁，进入等待状态；当要求的条件满足时，通知等待的线程，重新获取互斥锁。
1. **用 synchronized 实现等待 - 通知机制**：synchronized 配合 wait()、notify()、notifyAll() 这三个方法就能轻松实现
   >如果 synchronized 锁定的是 this，那么对应的一定是 this.wait()、this.notify()、this.notifyAll()；如果 synchronized 锁定的是 target，那么对应的一定是 target.wait()、target.notify()、target.notifyAll() 。而且 wait()、notify()、notifyAll() 这三个方法能够被调用的前提是已经获取了相应的互斥锁，所以我们会发现 wait()、notify()、notifyAll() 都是在 synchronized{}内部被调用的。如果在 synchronized{}外部调用，或者锁定的 this，而用 target.wait() 调用的话，JVM 会抛出一个运行时异常：java.lang.IllegalMonitorStateException

### [07 | 安全行、活跃性以及性能问题](https://time.geekbang.org/column/article/85702)
1. 安全性问题：线程安全
2. 活跃性问题：死锁、活锁、饥饿锁
    - **死锁**：发生“死锁”后线程会互相等待，而且会一直等待下去，在技术上的表现形式是线程永久地“阻塞”了。
    - **活锁**：有时线程虽然没有发生阻塞，但仍然会存在执行不下去的情况，这就是所谓的“活锁”；
        > 解决“活锁”的方案很简单，谦让时，尝试等待一个随机的时间就可以了
    - **饥饿锁**：所谓“饥饿”指的是线程因无法访问所需资源而无法执行下去的情况
        > 解决“饥饿”问题的方案很简单，有三种方案：一是保证资源充足，二是公平地分配资源，三就是避免持有锁的线程长时间执行。这三个方案中，方案一和方案三的适用场景比较有限，因为很多场景下，资源的稀缺性是没办法解决的，持有锁的线程执行的时间也很难缩短。倒是方案二的适用场景相对来说更多一些。

        > 那如何公平地分配资源呢？在并发编程里，主要是使用公平锁。所谓公平锁，是一种先来后到的方案，线程的等待是有顺序的，排在等待队列前面的线程会优先获得资源。
3. 性能问题：

### [08 | 管程：并发编程的万能钥匙](https://time.geekbang.org/column/article/86089)
1. **管程**
    > 管理共享变量以及对共享变量的操作过程，让他们支持并发。翻译成Java领域的语言，就是管理类的成员变量和成员方法，让这个类是线程安全的。
1. **怎么管？**
    > ***互斥***：即同一时刻只允许一个线程访问共享资源
    > ***同步***：线程之间如何通信、协作。

### [14 | Lock和Condition（上）：隐藏在并发包中的管程](https://time.geekbang.org/column/article/87779)
**Java SDK 并发包通过 Lock 和 Condition两个接口来实现管程**
1. Lock用于解决***互斥***问题
1. Condition用于解决***同步***问题
1. 如何保证**可见性**? 利用了 **volatile** 相关的 Happens-Before规则
```java
class X {
  private final Lock rtl =
  new ReentrantLock();
  int value;
  public void addOne() {
    // 获取锁
    rtl.lock();  
    try {
      value+=1;
    } finally {
      // 保证锁能释放
      rtl.unlock();
    }
  }
}

```
推荐的三个用锁的最佳实践
    
    1. 永远只在更新对象的成员变量时加锁
    1. 永远只在访问可变的成员变量时加锁
    1. 永远不在调用其他对象的方法时加锁

### [15 | Lock和Condition（下）：Dubbo如何用管程实现异步转同步？](https://time.geekbang.org/column/article/88487)
1. Lock和Condition实现管程线程等待和通知需要调用***await()、signal()、signalAll()***，
Synchronized的 ***wait()、notify()、notifyAll()*** 语义一样
1. **同步**：需要等待结果； **异步**：不需要等待结果
1. **实现异步的两种方法：**
    1. 调用方创建一个子线程，在子线程中执行方法调用，这种调用我们称为异步调用；
    1. 方法实现的时候，创建一个新的线程执行主要逻辑，主线程直接 return，这种方法我们一般称为异步方法。
1. **异步转同步问题？**

### [16 | Semaphore：如何快速实现一个限流器？](https://time.geekbang.org/column/article/88499)
1. 信号量模型
   `init`、`down()`-acquire()、`up`-release()
```java
class Semaphore{
  // 计数器
  int count;
  // 等待队列
  Queue queue;
  // 初始化操作
  Semaphore(int c){
    this.count=c;
  }
  // 
  void down(){
    this.count--;
    if(this.count<0){
      // 将当前线程插入等待队列
      // 阻塞当前线程
    }
  }
  void up(){
    this.count++;
    if(this.count<=0) {
      // 移除等待队列中的某个线程 T
      // 唤醒线程 T
    }
  }
}

```
```java
static int count;
// 初始化信号量
static final Semaphore s 
    = new Semaphore(1);
// 用信号量保证互斥    
static void addOne() {
  s.acquire();
  try {
    count+=1;
  } finally {
    s.release();
  }
}

```

1. 

### [17 | ReadWriteLock：如何快速实现一个完备的缓存？](https://time.geekbang.org/column/article/88909)
1. 允许多个线程同时读共享变量
1. 只允许一个线程写共享变量
1. 如果一个写下线程正在执行写操作，此时禁止读线程读共享变量

```java
class Cache<K,V> {
  final Map<K, V> m =
    new HashMap<>();
  final ReadWriteLock rwl = 
    new ReentrantReadWriteLock();
  final Lock r = rwl.readLock();
  final Lock w = rwl.writeLock();
 
  V get(K key) {
    V v = null;
    // 读缓存
    r.lock();         ①
    try {
      v = m.get(key); ②
    } finally{
      r.unlock();     ③
    }
    // 缓存中存在，返回
    if(v != null) {   ④
      return v;
    }  
    // 缓存中不存在，查询数据库
    w.lock();         ⑤
    try {
      // 再次验证
      // 其他线程可能已经查询过数据库
      v = m.get(key); ⑥
      if(v == null){  ⑦
        // 查询数据库
        v= 省略代码无数
        m.put(key, v);
      }
    } finally{
      w.unlock();
    }
    return v; 
  }
}

```
### [18 | StampedLock：有没有比读写锁更快的锁？](https://time.geekbang.org/column/article/89456)
1. ReadWriteLock支持两种模式：**读锁**、**写锁**
1. StampedLock支持三种模式：**写锁**、**悲观读锁**、**乐观读**
    >写锁、悲观读锁和ReadWriteLock的写锁、读锁的语义非常类似，允许多个线程同时获取悲观读锁，但只允许一个线程获取写锁，写锁和悲观读锁是互斥的。不同的是：StampedLock里的写锁和悲观读锁加锁成功之后，都会返回一个stamp；然后解锁的时候，需要传入这个stamp。相关代码：
```java
final StampedLock sl = 
  new StampedLock();
  
// 获取 / 释放悲观读锁示意代码
long stamp = sl.readLock();
try {
  // 省略业务相关代码
} finally {
  sl.unlockRead(stamp);
}

// 获取 / 释放写锁示意代码
long stamp = sl.writeLock();
try {
  // 省略业务相关代码
} finally {
  sl.unlockWrite(stamp);
}

```
 
### [19 | CountDownLatch和CyclicBarrier：如何让多线程步调一致？](https://time.geekbang.org/column/article/89461)
```java
while(存在未对账订单){
  // 查询未对账订单
  pos = getPOrders();
  // 查询派送单
  dos = getDOrders();
  // 执行对账操作
  diff = check(pos, dos);
  // 差异写入差异库
  save(diff);
} 
```
1. 利用并行优化对账系统
```java
while(存在未对账订单){
  // 查询未对账订单
  Thread T1 = new Thread(()->{
    pos = getPOrders();
  });
  T1.start();
  // 查询派送单
  Thread T2 = new Thread(()->{
    dos = getDOrders();
  });
  T2.start();
  // 等待 T1、T2 结束
  T1.join();
  T2.join();
  // 执行对账操作
  diff = check(pos, dos);
  // 差异写入差异库
  save(diff);
} 
```
1. 用 CountDownLatch 实现线程等待
> 不建议：
```java
// 创建 2 个线程的线程池
Executor executor = 
  Executors.newFixedThreadPool(2);
while(存在未对账订单){
  // 查询未对账订单
  executor.execute(()-> {
    pos = getPOrders();
  });
  // 查询派送单
  executor.execute(()-> {
    dos = getDOrders();
  });
  
  /* ？？如何实现等待？？*/
  
  // 执行对账操作
  diff = check(pos, dos);
  // 差异写入差异库
  save(diff);
}  
 ```
> 建议：
```java
// 创建 2 个线程的线程池
Executor executor = 
  Executors.newFixedThreadPool(2);
while(存在未对账订单){
  // 计数器初始化为 2
  CountDownLatch latch = 
    new CountDownLatch(2);
  // 查询未对账订单
  executor.execute(()-> {
    pos = getPOrders();
    latch.countDown();
  });
  // 查询派送单
  executor.execute(()-> {
    dos = getDOrders();
    latch.countDown();
  });
  
  // 等待两个查询操作结束
  latch.await();
  
  // 执行对账操作
  diff = check(pos, dos);
  // 差异写入差异库
  save(diff);
}
```

1. 用 CyclicBarrier 实现线程同步
```java
// 订单队列
Vector<P> pos;
// 派送单队列
Vector<D> dos;
// 执行回调的线程池 
Executor executor = 
  Executors.newFixedThreadPool(1);
final CyclicBarrier barrier =
  new CyclicBarrier(2, ()->{
    executor.execute(()->check());
  });
  
void check(){
  P p = pos.remove(0);
  D d = dos.remove(0);
  // 执行对账操作
  diff = check(p, d);
  // 差异写入差异库
  save(diff);
}
  
void checkAll(){
  // 循环查询订单库
  Thread T1 = new Thread(()->{
    while(存在未对账订单){
      // 查询订单库
      pos.add(getPOrders());
      // 等待
      barrier.await();
    }
  });
  T1.start();  
  // 循环查询运单库
  Thread T2 = new Thread(()->{
    while(存在未对账订单){
      // 查询运单库
      dos.add(getDOrders());
      // 等待
      barrier.await();
    }
  });
  T2.start();
}

```