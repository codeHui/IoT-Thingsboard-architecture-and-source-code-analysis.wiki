# 需求场景
IoT中的电表（水表等一样，就是单调增加的累计数据），会持续上报累计总耗电量，如何能展示每天的耗电量？

# Thingsboard 规则引擎（rule engine）的实现方案
Thingsboard PE收费版本提供了封装好的统计节点 (如果大家用社区版就没这个节点，大家可以尝试理解流计算的思想，也可以尝试自己基于Kafka的流计算实现)
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/ce26b4a7-3940-4995-a910-7d28d1bd414e)

## 1，下图为第一个节点，代表了每天会将最大的值存为energyMax
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/3b0636fc-1921-4f9a-ae27-14d268f98189)
## 2，下图为第二个节点，代表了每天会用今天的energyMax减去昨天的energyMax，其结果其实就是今天的耗电量
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/de5c98ad-12c2-4d33-b00b-c62c9f565821)

# 效果
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/e79c26ff-f5da-45e9-89bf-e94be4fd86e7)

# 扩展：展示每层，每栋楼的总耗电量
可以参考官方教程：https://thingsboard.io/docs/user-guide/rule-engine-2-0/tutorials/aggregate-incoming-data-stream/
## 配置（需要配置设备属于哪一层的关系）
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/300debc7-bece-4525-b2c2-1b2451780656)
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/6a1d217a-8277-459f-8d90-1e47a3b5e427)
## 效果
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/ee9c8a64-d2f8-48bc-b6b3-59e727cdb15e)

# 后续优化方案
上面方案不可以实时显示当日的统计，下面新方案可以实时显示所有电表及其所属的楼层与建筑，当日和当月的实时统计
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/6573a9f6-cf3e-4f8f-868f-d64dde500633)
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/65e70d4d-dcc7-43f0-9150-652b130993a3)

![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/68a9836f-86a7-42cf-97ce-a2f556001ae6)


  

