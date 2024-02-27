# 大家用Thingsboard肯定做过下面的统计图
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/59e3fa16-8730-4e73-87c8-a859853b148b)
# 前后端通讯用websocket
## request
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/d06ebb1b-1001-4a27-8df3-9e3a5930c8df)
# response (所以是后端做的统计如SUM)
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/49a850c1-6f17-4866-a842-6f4575b3fdc0)
# 后端部分代码
- 统计类型的枚举类
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/c8db2837-2e94-4df5-85fb-18485e03d17d)
- 这里处理统计，tsService.findAllByQueries查出原始时序数据

![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/a2236200-a3f9-49db-a95a-6c88b6fa6696)
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/7ff5e9e1-f589-4dcc-9e46-7edb2452ab9f)
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/73792035-d981-453b-850f-0b0ac8d03d6f)
- 返回前端的时间戳ts，实际是每个时间段开始和结束时间段中间值
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/2b5471f7-8fbf-4952-af03-85002de1f537)
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/bb42b677-c413-48ec-ab13-f916184bee97)





