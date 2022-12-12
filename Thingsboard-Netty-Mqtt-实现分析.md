# 1，基础概念理解
* mqtt是应用层协议，基于下层的tcp协议
* 使用Netty是使用NIO,用少量线程管理大量连接，这个连接在这里就是指tcp连接，或者叫socket连接，或者叫Netty中的Channel
* Thingsboard的源码，则部分实现了应用层的mqtt协议（注意是基于自己的业务部分实现了mqtt协议，比如topic都是代码定死的（比如温度计上报温度只能publish到'v1/devices/me/telemetry'这个topic，从而接入Thingsboard的框架），不支持QOS2,再比如每个设备订阅的topic都一样但收到的消息不一致(标准的发布订阅模式，订阅相同的topic应该都到相同的消息才对（thingsboard是用deviceId查到设备的Channel的)），而另一款开源框架EMQX则是声称100%实现了MQTT V3.1.1和V5.0）


# 2，源码
源码中有两个文件名有mqtt，第一处是netty-mqtt，该处是netty实现的mqtt客户端，用于rule-engine组件以及单元测试中，并不是mqtt服务端的代码
## mqtt 服务器（也就tb-mqtt-transport(微服务模式)）启动的代码分析
![image](https://user-images.githubusercontent.com/17940498/207058072-86764e88-143d-4e6e-9f2d-1a5f05682a3c.png)
![image](https://user-images.githubusercontent.com/17940498/207058607-ae3460d9-a2d2-4cd1-88b2-beaad3238bbe.png)
用@PostConstruct注解初始化，这个类就是标准的Netty服务器启动的代码了。  
bossGroupThreadCount核心线程数，workerGroupThreadCount工作线程数，bind(host, port)绑定mqtt服务器端口1883，MqttTransportServerInitializer处理handler继续往下
![image](https://user-images.githubusercontent.com/17940498/207058879-a09e1531-5ed6-40e9-974a-e340796acc2d.png)
这个类继承ChannelInitializer，就代表一个设备的网络连接了（mqtt长连接，tcp连接，或者叫socket连接，或者叫Netty中的Channel）
![image](https://user-images.githubusercontent.com/17940498/207059590-e58ae03e-0eb4-442a-be57-321f497e5975.png)
处理收到的设备消息
![image](https://user-images.githubusercontent.com/17940498/207060190-9c6d01bb-2d98-4e7f-8247-5a01a08c758c.png)
是否是connect消息
![image](https://user-images.githubusercontent.com/17940498/207060410-a699adbc-2f2c-485a-9ac4-dd3b659ff873.png)
![image](https://user-images.githubusercontent.com/17940498/207060729-0c43fdd9-1469-4160-8b25-3b94efd755eb.png)
![image](https://user-images.githubusercontent.com/17940498/207060904-916d46cb-6a59-421c-bdd0-d85770fc4a9f.png)
我们选择publish继续
![image](https://user-images.githubusercontent.com/17940498/207061211-d8836ca7-9e2b-4146-a0c7-28d3ae70cdda.png)
![image](https://user-images.githubusercontent.com/17940498/207061309-f1e2997a-fa2f-4e28-bc8c-e7b96a696380.png)
我们选择设备上报的Telemetry状态消息继续（也就是'v1/devices/me/telemetry'这个topic，比如温度计每分钟上报一次温度）
![image](https://user-images.githubusercontent.com/17940498/207061398-be3ee480-ef4f-4a0d-af23-663a224b5948.png)



