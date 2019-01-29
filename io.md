Java IO模型

BIO:JDK1.4以前我们使用都是BIO阻塞IO

阻塞到我们的读写方法，阻塞到线程来提供性能.对于线程的开销本来

就是性能的浪费.

NIO:jdk1.4

linux多路复用技术(selet模式)

实现IO事件的轮询

方式:同步非阻塞的模式这个种方式目前是主流的网络通信模式

- BIO 阻塞的IO
- NIO select + 非阻塞 同步非阻塞
- AIO 异步非阻塞IO