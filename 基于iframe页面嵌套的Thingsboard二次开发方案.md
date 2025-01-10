# 一期：通過Iframe嵌套二次开发系统的web页面
该方案没有改动Thingsboard源码（如果用收费版，是无法修改源码的，但是可以自己新建一个服务去访问thingsboard数据库），所以想到了通过html的iframe进行页面嵌套。 
下面看效果，简直无缝衔接
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/b4b690d6-4702-4b13-a9ec-cef24cab2251)

配置如下，iframe的url拼接了一个静态token（可手动轮换，这里映射了一个customerId，所以可以给不同customer创建不同的dashboard），该token就是thingsboard到二次开发系统的customer凭证
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/4131d6c5-e048-481f-9b3f-c6c5631a14f8)
```
.card {
    font-weight: bold;
    font-size: 32px;
    color: #999;
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
}
```

# 二期優化：安全校驗增強
上面一个静态url可以一直访问一个网站（如果没轮换token的话），其实不符合最佳安全实践，可以拼接上Thingsboard的jwt token进行校验，如下面代码  

* HTML Card
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/a52fc3e4-fa27-46a0-9440-fce6024414db)
```
 <script type="text/javascript">
    var jwtToken = localStorage.getItem('jwt_token');//或者localStorage.getItem('refresh_token')
    var iFrameBlock =  `<iframe src="https:/xxxxxxxxxxxxxxx?jwtToken=${jwtToken}" style="position:fixed; top:0; left:0; bottom:0; right:0; width:100%; height:100%; border:none; margin:0; overflow:hidden; z-index:999999;" >
    </iframe>`
    
    document.getElementById('card').innerHTML = iFrameBlock;
</script>
<div class='card' id="card">
</div>
```
* 如果不用HTML Card，而是用更复杂的Customized widgets，也都可以在代码中获取Thingsboard的jwtToken
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/73c171f6-e6dc-4aa2-a637-c6b10e2b88bf)


如下图的web页面，大家可以看到url成功拼接到了Thingsboard的动态jwt token，那么二次开发的系统就可以对该动态token进行进一步的安全校验（1，jwt是否有效期内, 2，用户权限校验）
![image](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/assets/17940498/5744a441-1ce7-4373-9802-322ef9739cd7)

# 其他前端二次开发方案分享
[Thingsboard V3.9 前端二次开发创建新的菜单页面](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/wiki/Thingsboard-V3.9--%E5%89%8D%E7%AB%AF%E4%BA%8C%E6%AC%A1%E5%BC%80%E5%8F%91%E5%88%9B%E5%BB%BA%E6%96%B0%E7%9A%84%E8%8F%9C%E5%8D%95%E9%A1%B5%E9%9D%A2)