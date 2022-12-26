## 什么是异步转同步（的场景）
[**Thingsboard微服务分布式下-设备控制的数据流-架构与可用性分析（有架构图）**](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/wiki/Thingsboard%E5%BE%AE%E6%9C%8D%E5%8A%A1-%E5%88%86%E5%B8%83%E5%BC%8F-%E8%AE%BE%E5%A4%87%E6%8E%A7%E5%88%B6%E7%9A%84%E6%95%B0%E6%8D%AE%E6%B5%81-%E6%9E%B6%E6%9E%84%E4%B8%8E%E5%8F%AF%E7%94%A8%E6%80%A7%E5%88%86%E6%9E%90)  
![image](https://user-images.githubusercontent.com/17940498/209542239-2174bd10-1eb8-4f86-9f8f-cbbba2fd9641.png)  
如上面文章中的该图部分（左边用户，中间服务器，右边是队列用于设备mqtt长连接消息的发布和订阅）：  
1，http是请求响应模式的短连接，图左边的用户通过http请求控制设备的服务器接口，并阻塞知道返回设备控制是否成功的状态（或超市），该部分同步的  
2，右边是队列，是异步的。或者我们从设备角度看，设备用发布订阅模式的mqtt长连接协议连接服务器，和服务器的通讯是异步的  
3，所以服务器做了一个异步转同步的功能，那么该功能用Java如何实现？

## 方案一：用锁实现
该场景其实就是需要实现一个阻塞等待的功能，可以用java的锁实现（wait() and notify() Methods in Java），而锁的对象就是标志这一个请求响应过程的id，比如 (deviceId + transactionId).intern() 作为锁。下面拿控制设备开关（如开灯）示例下  
1，服务器收到打开deviceId的灯的http请求后，为该次请求生产了一个消息id transactionId，然后带着该transactionId通过mqtt给灯发送控制命令，然后用(deviceId + transactionId).intern()作为锁将线程阻塞wait（timeout超时时间）
2，deviceId的灯收到transactionId的控制消息后，完成开灯，然后通过mqtt发布带有该transactionId的控制成果的消息
3，服务器收到deviceId的灯通过mqtt异步返回的带有transactionId的消息后，用一个Map作为临时存储设备响应消息的容器（key就是(deviceId + transactionId).intern()， value就是设备响应的消息），然后该线程拿到(deviceId + transactionId).intern() 的锁，然后notifyAll()后该线程就结束了。  
4，然后第1步中的线程就被notify，从Map中get key为(deviceId + transactionId).intern()的值就是设备响应的消息，然后该线程返回http请求，结束，通过线程间通讯完成了异步转同步  