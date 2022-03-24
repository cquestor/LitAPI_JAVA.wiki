欢迎来到LitAPI，接下来我将告诉您应该如何使用这个jar包！  

## 登录  
本项目一切的功能皆来自洛理智慧门户网站及其外部接口，所以要想合法的使用这些接口，登录是必须的。  
通过洛理智慧门户的账号密码调用登录方法，这将返回一串经认证的Cookie，这是你合法身份的证明，其他的大部分服务接口都依赖于这一串Cookie。

```java
String cookie = Lit.login("BXXXXXXX", "XXXXXXXX");
```

参数:  
- `username`: 学号  
- `password`: 密码

返回:  
- 经认证的Cookie字符串（成功）或null（失败），通常格式为`sessionid=xxxxxxxxxxxxxxxx;client_vpn_ticket=xxxxxxxxx;`。

可能的异常:  
- `HTTPException`: 网络请求异常，请检查你的网络状态，确保已连接可用网络。  
- `EncryptException`: 加密异常，此异常理论上是不会出现的。如果出现了，大概率是学校更新了加密逻辑(登录所发送的密码是经加密的)。  
- `LoginException`: 登录失败，导致原因为账号密码错误或同一用户频繁登录导致的校服务器内部错误。  

注意事项：  
> 1. 您应当妥善保管Cookie，频繁地获取Cookie永远是**最坏**的选择。且由于不明原因，同一账号频繁的登录会导致**校服务器**内部错误。
> 2. 洛理门户网站Cookie的认证经过了6次重定向，所以登录速度较慢，请耐心等待。