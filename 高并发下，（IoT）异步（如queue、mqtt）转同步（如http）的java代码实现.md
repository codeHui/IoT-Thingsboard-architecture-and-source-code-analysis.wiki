## 什么是（IoT）异步转同步的场景
[**Thingsboard微服务分布式下-设备控制的数据流-架构与可用性分析（有架构图）**](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/wiki/Thingsboard%E5%BE%AE%E6%9C%8D%E5%8A%A1-%E5%88%86%E5%B8%83%E5%BC%8F-%E8%AE%BE%E5%A4%87%E6%8E%A7%E5%88%B6%E7%9A%84%E6%95%B0%E6%8D%AE%E6%B5%81-%E6%9E%B6%E6%9E%84%E4%B8%8E%E5%8F%AF%E7%94%A8%E6%80%A7%E5%88%86%E6%9E%90)  
![image](https://user-images.githubusercontent.com/17940498/209542239-2174bd10-1eb8-4f86-9f8f-cbbba2fd9641.png)
如上面文章中的该图部分（左边用户，中间服务器，右边是队列用于设备mqtt长连接消息的发布和订阅）：  
1，http是请求响应模式的短连接，图左边的用户通过http请求控制设备的服务器接口，并阻塞知道返回设备控制是否成功的状态（或超市），该部分同步的  
2，右边是队列，是异步的。或者我们从设备角度看，设备用发布订阅模式的mqtt长连接协议连接服务器，和服务器的通讯是异步的  
3，所以服务器做了一个异步转同步的功能，那么该功能用Java如何实现？