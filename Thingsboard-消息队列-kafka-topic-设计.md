本文解释为什么[**Thingsboard微服务分布式下-设备控制的数据流-架构与可用性分析（有架构图）**](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/wiki/Thingsboard%E5%BE%AE%E6%9C%8D%E5%8A%A1-%E5%88%86%E5%B8%83%E5%BC%8F-%E8%AE%BE%E5%A4%87%E6%8E%A7%E5%88%B6%E7%9A%84%E6%95%B0%E6%8D%AE%E6%B5%81-%E6%9E%B6%E6%9E%84%E4%B8%8E%E5%8F%AF%E7%94%A8%E6%80%A7%E5%88%86%E6%9E%90)  的图中，topic有"tb_rule_engine.main.3"，"tb_core.notification.tb-core-1"这两种的格式  

## .3是指partition是3  
因为TB（Thingsboard）对很多消息队列（queue）进行了支持，所以对queue做了抽象，抽象层的topic就是"tb_rule_engine.main.3"  
有的queue没有分区（partition）的概念，对于这些queue，topic就是"tb_rule_engine.main.3"（相当于一个一级菜单），该topic只会被一个node消费
Kafka有partition，最终子类实现时，topic是tb_rule_engine_main，而partition就是3（相当于一个二级菜单），该partition只会被一个node消费  

## .main是什么？  
‘tb_rule_engine.main’ 是一般消息  
‘tb_rule_engine.hp’ 是 high priority 高优先级消息.（如下图源码，highPriorityMsgs里有消息，就不会处理normalPriorityMsgs的消息，从而实现消息处理的优先级）   
‘tb_rule_engine.sq’ 是sequence有顺序的消息（会牺牲性能）
![image](https://user-images.githubusercontent.com/17940498/207049412-7b447258-6fb0-4548-a156-0078d13e0a5c.png)

## .notification是什么？
notification的消息只会发给制定的一个node（.tb-core-1），相当于消费组里只有一个消费者
![image](https://user-images.githubusercontent.com/17940498/207048938-afe6e4a2-f1b0-4473-9a50-3599abf4567b.png)

# [该文章的留言讨论区，欢迎留言相互讨论](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/issues/4)
