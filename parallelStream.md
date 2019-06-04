- 深入浅出 
> https://blog.csdn.net/u011001723/article/details/52794455

- 平行流内list.add()，list为外部变量
> https://blog.csdn.net/rocketluoqq/article/details/81809655

- 实例认证
> https://m.jb51.net/article/149901.htm

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;
import java.util.stream.Collectors;
import java.util.stream.IntStream;

/**
 * https://m.jb51.net/article/149901.htm
 */
public class Main {
//    private static List<Integer> list1 = new ArrayList<>();
//    private static List<Integer> list2 = new ArrayList<>();
//    private static List<Integer> list3 = new ArrayList<>();
//    private static Lock lock = new ReentrantLock();

    public static void main(String[] args) {
        List<Integer> list1 = new ArrayList<>();
        List<Integer> list2 = new ArrayList<>();
        List<Integer> list3 = new ArrayList<>();
        Lock lock = new ReentrantLock();

       /* IntStream.range(0, 10000).forEach(list1::add);

        IntStream.range(0, 10000).parallel().forEach(list2::add);

        IntStream.range(0, 10000).forEach(i -> {
            lock.lock();
            try {
                list3.add(i);
            } finally {
                lock.unlock();
            }
        });

        System.out.println("串行执行的大小：" + list1.size());
        System.out.println("并行执行的大小：" + list2.size());
        System.out.println("加锁并行执行的大小：" + list3.size());*/
        IntStream.range(0, 10).forEach(list1::add);

        List<Integer> collect = list1.parallelStream().collect(Collectors.toList()); // 有序

        List<String> res = new ArrayList<>();

        list1.parallelStream().forEach(a -> res.add("s" + a)); // 无序

        System.out.println("执行的大小：" + collect.size());
        System.out.println("内容：" + collect);
        System.out.println("串行执行的大小：" + res.size());
        System.out.println("内容：" + res);
    }

}
```