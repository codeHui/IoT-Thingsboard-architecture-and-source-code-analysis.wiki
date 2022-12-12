1，基础概念理解
* mqtt是应用层协议，基于下层的tcp协议
* 使用Netty是使用NIO,用少量线程管理大量连接，这个连接在这里就是指tcp连接，或者叫socket连接，或者叫Netty中的Channel
* Thingsboard的源码，则部分实现了应用层的mqtt协议（注意是基于自己的业务部分实现了mqtt协议，比如topic都是代码定死的，不支持QOS2,再比如每个设备订阅的topic都一样但收到的消息不一致(标准的发布订阅模式，订阅相同的topic应该都到相同的消息才对（thingsboard是用deviceId查到设备的Channel的)），而另一款开源框架EMQX则是声称100%实现了MQTT V3.1.1和V5.0）


2，源码
源码中有两处有mqtt
netty-mqtt：是netty实现的mqtt客户端，用于rule-engine组件以及单元测试中，并不是mqtt服务端的代码