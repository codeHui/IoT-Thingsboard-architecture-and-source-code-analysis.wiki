该方案没有改动Thingsboard源码（如果用收费版，是无法修改源码的，但是可以自己新建一个服务去访问thingsboard数据库），所以想到了通过html的iframe进行页面嵌套。 
下面看效果，简直无缝衔接
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/b4b690d6-4702-4b13-a9ec-cef24cab2251)

配置如下，iframe的url拼接了一个静态token（可手动轮换，这里映射了一个customerId，所以可以给不同customer创建不同的dashboard），该token就是thingsboard到二次开发系统的customer凭证
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/4131d6c5-e048-481f-9b3f-c6c5631a14f8)

# 安全问题讨论
上面一个url可以一直访问一个网站，其实不符合最佳安全实践，可以拼接上Thingsboard的jwt token进行校验  
具体后续再更新