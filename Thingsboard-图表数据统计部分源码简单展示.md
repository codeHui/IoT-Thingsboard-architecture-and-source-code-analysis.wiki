# 大家用Thingsboard肯定做过下面的统计图
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/59e3fa16-8730-4e73-87c8-a859853b148b)

# 前后端通讯用websocket
- request
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/d06ebb1b-1001-4a27-8df3-9e3a5930c8df)

- response (所以是后端做的统计如SUM)  
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/49a850c1-6f17-4866-a842-6f4575b3fdc0)

# 后端部分代码
- 统计类型的枚举类
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/c8db2837-2e94-4df5-85fb-18485e03d17d)
- 这里处理统计，tsService.findAllByQueries查出原始时序数据

![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/a2236200-a3f9-49db-a95a-6c88b6fa6696)
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/7ff5e9e1-f589-4dcc-9e46-7edb2452ab9f)
我下面的代码路径就展示Cassandra的路径，如果是用PostgreSQL,就看另外一个实现
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/73792035-d981-453b-850f-0b0ac8d03d6f)
- 返回前端的时间戳ts，实际是每个时间段开始和结束时间段中间值
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/2b5471f7-8fbf-4952-af03-85002de1f537)
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/bb42b677-c413-48ec-ab13-f916184bee97)
- Cassandra 查询统计数据
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/9fe077e1-7275-46a0-a520-536f8b3cb297)
  - getPartitionsFuture ，根据时序时间段的开始结束时间，从数据库获取Cassandra的分区List
Cassandra的某个设备的某个字段的某个时间段（默认一个月）分区，是维护在数据库中的
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/f7e7dddb-1545-4a4f-ac52-62c4a09d6736)

  - getFetchChunksAsyncFunction 根据分区List，將所有分区的原始数据查出来（多个分区并发查询）
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/8c5a9e52-7122-4d54-8b5f-dbd63bd4aacc)
  - AggregatePartitionsFunction 将所有分区的原始数据进行统计
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/067cd508-9df9-44ca-824e-2a8e62d288c4)
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/441ef79d-eab0-415f-b27a-2ecc95ab5c93)
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/bd1b0e9f-a36d-4860-8e92-0c5b5e6104f7)

# 相关信息
* 如果你想通过http API获取某个设备某个时间段的数据（包括选择统计方式），请调用这个API
![image](https://github.com/user-attachments/assets/6916e5e3-4116-4abf-89f6-3774e93f9db2)






