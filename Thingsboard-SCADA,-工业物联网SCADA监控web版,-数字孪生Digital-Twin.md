# 效果
Thingsboard v3.8和3.9重点支持了SCADA，效果如下（组件是实时动态变化的，图中的按钮都可以点击进行控制或者弹出详情）
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/284b2ac2a5b449c6adc7a64924e0784f.png)这里我还可以吹下牛：现在能支持SCADA这个功能，还得多谢我在Github提的这个需求被他们架构师采纳了（附上Github Feature Request 证据 https://github.com/thingsboard/thingsboard/issues/8514 )  
另外我这边也都买了Thingsboard专业版，我给Thingsboard提的bug和优化，被Thingsboard采用的都超过10多个了（有收费版的技术支持系统，提问题24小时内回复，另外我和Thingsboard的不同工程师都在线交流过几次，所以都能了解些Thingsboard网上没有的资料）。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/b3f1b6aa5c8743349eb3eec3a42dbb39.png) 
# 如何用Thingsboard免费版跑起来这个SCADA Demo
我上面的截图是我用收费的专业版跑起来的，如果你用的免费版，如何在本地跑起来这个Demo？我给提供一个方法：
* 1，用邮箱注册一个免费的Thingsboard Cloud账号（有试用期），登录进去Thingsboard Cloud，其实就和专业版的功能一样。
* 2，点菜单Solution templates, 找到SCADA, 然后点install
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/09ccfa389ba7456c8c80a70200c6d88c.png)
* 3，install后就可以看见SCADA 的dashboard，你可以点击下载按钮，然后在你的免费版进行导入。但这种方法并不会包括Devices, 所以最好的方法是用下一步。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/c8a91ff83435490081714236fa7100cd.png)
* 4，可以使用Vision Control功能，把所有的配置同步到Github上，再用Github同步到免费版，这样dashboard和devices就全都复制到免费版了，下面是Vision Control的官方文档，用起来也很方便。
https://thingsboard.io/docs/user-guide/version-control/

其实我操作上完全可以把这个SCADA的配置放到Github上开源给大家的。但毕竟买的专业版，不确定万一条款里面会不会有禁止分享专业版的数据与配置到互联网上，所以我还是保险点不敢放到网上。但哪位兄台觉得没问题的，就可以按上面操作，然后在评论区把自己开源的Github发出来。


# 其他数字孪生Digital Twin的方案，感兴趣的可以看下
* aws iot twinmaker

* azure digital twins

* 用C4D或者3DM等软件。three.js
https://www.cnblogs.com/yeyunfei/p/15676559.html 



