org.thingsboard.server.transport.mqtt.MqttTransportHandler 这个类是入口类   
在logback文件（做Java的应该知道这个文件，但很少人知道可以根据package自定义多个日志打印级别）多加一行   
`<logger name="org.thingsboard.server.transport.mqtt.MqttTransportHandler" level="TRACE" />`   
不需要重启服务，默认配置10秒钟就会更新日志级别   
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/cf44a4c5-d419-499b-9ed7-b76df7169bac)
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/f3fb7ee2-ac61-4926-b213-bb7752d2d0f7)

