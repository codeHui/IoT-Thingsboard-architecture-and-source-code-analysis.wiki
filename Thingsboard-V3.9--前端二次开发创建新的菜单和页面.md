# 前端二次开发方案
- 方案1：我之前利用html iframe页面嵌套实现的自定义前端页面（react写的），好处是不用动Thingsboard源码，直接用自己熟悉的语言写单独的前端项目  
[基于iframe页面嵌套的Thingsboard二次开发方案](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/wiki/%E5%9F%BA%E4%BA%8Eiframe%E9%A1%B5%E9%9D%A2%E5%B5%8C%E5%A5%97%E7%9A%84Thingsboard%E4%BA%8C%E6%AC%A1%E5%BC%80%E5%8F%91%E6%96%B9%E6%A1%88)  
- 方案2：官方dashboard支持写Angular的插件（好处也是不用动源码，缺点就是和方案1一样，页面会被局限在dashboard里面了）  
https://thingsboard.io/docs/user-guide/contribution/widgets-development/
- 方案3：本次教程则是修改Thingsboard源码，新增一个菜单和页面

# Angular版本说明
1. Thingsboard V3.9的 Angular 版本由 15 升级到了最新的 18

# 教程
## 1.新增一个hello页面模块
命令行cd到 `ui-ngx\src\app\modules\home\pages` 文件夹下  
执行下面两个命令（如果提示ng命令识别不到，先安装下Angular命令行工具`npm install -g @angular/cli`）  
`ng g module hello --routing`  
`ng g c hello`  
![image](https://github.com/user-attachments/assets/2f7cbd67-172c-4fed-8885-650bf1b318d6)
然后你就能看到`ui-ngx\src\app\modules\home\pages`下多了一个hello的页面模块  
![image](https://github.com/user-attachments/assets/3bf0effa-1b4e-4f06-a523-5974d6322b99)

## 2，在hello模块里面配置路由
![image](https://github.com/user-attachments/assets/4c5ce8a6-4ebb-40b3-b8bd-3c2f550c61d4)

## 3，将hello加入系统菜单  
![image](https://github.com/user-attachments/assets/76f1e870-9846-4d38-a0e4-b144fa52cb08)

![image](https://github.com/user-attachments/assets/709469c1-dee3-4e97-a0d8-186e6a86e4b7)


