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
- `HTTPException`: 网络请求异常，请检查您的网络状态，确保已连接可用网络。  
- `EncryptException`: 加密异常，此异常理论上是不会出现的。如果出现了，大概率是学校更新了加密逻辑(登录所发送的密码是经加密的)。  
- `LoginException`: 登录失败，导致原因为账号密码错误或同一用户频繁登录导致的校服务器内部错误。  

注意事项：  
> 1. 您应当妥善保管Cookie，频繁地获取Cookie永远是**最坏**的选择。且由于不明原因，同一账号频繁的登录会导致**校服务器**内部错误。
> 2. 洛理门户网站Cookie的认证经过了6次重定向，所以登录速度较慢，合理的加载动画可以帮助用户认识到这一点，而不是以为卡死了。  



## 退出登录  
频繁的注册Cookie会导致服务器内部错误且大大增加您登录失败的概率，所以要么长期维护Cookie（推荐），要么在完成所有服务后请及时地注销您的Cookie。  

```java
Lit.logout(cookie);
```

参数:  
- `cookie`: 登录Cookie  

返回:  
- true（成功） or false（失败，不太可能，报错的概率更大）

可能的异常:  
- `HTTPException`: 网络请求异常，请检查您的网络状态，确保已连接可用网络。  



## 外部认证  
单单洛理智慧门户的功能并不完善，平台上还有大量的外部网站，所以我们要充分利用这些资源（例如个人信息需要综合门户网站、健康上报网站、教务系统三者来获取相对全面的信息）。  
在洛理智慧门户整合这些资源前，外部网站都是独立运行的，有自己的一套认证流程。洛理智慧门户则是利用Cookie向Redis中插入数据，去获取外部网站的访问权限（啊这...这合理吗？）。

```java
String token = Lit.registry(cookie);
```

参数: 
- `cookie`: 智慧门户网站的登录Cookie  

返回:  
- 健康上报平台的token，与健康上报平台相关的方法都需要token  

可能的异常:  
- `HTTPException`: 网络请求异常，请检查您的网络状态，确保已连接可用网络。  

注意事项:  
> 1. 您应当妥善保管您的token，这和Cookie一样重要
> 2. 此方法应该在所有涉及到外部网站的方法前调用。  
> 3. 虽然此方法只返回了一个token，但这是因为健康上报平台的特殊性，实质上本项目所需要的外部网站皆已在此方法内认证。  



## 获取个人信息  
整合洛理智慧门户、健康上报网站、教务系统三者中的个人基本信息。  

```java
Student student = StudentDirector.getStudent(cookie, token);
```

参数:  
- `cookie`: 门户网站登录Cookie
- `token`: 健康上报平台token（通过[外部认证](#外部认证)获得）

返回:  
- 学生类，包含学生基本信息：id（学号）、nickname（姓名）、sex（性别 0女 1男）、age（年龄）、phone（手机号）、idNumber（身份证号码）、state（学籍状态 1在籍 0其他）、lastLoginTime（最近一次登录时间）、memberIdAesEncrypt（经加密的学号）、birthday（生日）、facultiesCode（学院编号）、facultiesName（学院名）、majorCode（专业编号）、majorName（专业名）、grade（年级）、classCode（班级编号）、className（班级名）、eductionalSystem（学制）、category（科目 本科/专科）、nativaAddress（家庭住址）、localAddress（学校住址）、instructorName（辅导员姓名）、nation（民族）、outlook（政治面貌）、origin（生源地）、imagePath（照片链接）  

可能的异常:  
- `HTTPException`: 网络请求异常，请检查您的网络状态，确保已连接可用网络。  

注意事项:  
> 1. eductionalSystem真的没有拼错吗？直接抄的网站响应哈哈，educational和eductional网上都能找到，望英语好的解惑。  
> 2. 如果您需要展示个人信息，对敏感信息做遮掩处理是很有必要的，推荐您在后端把这一项工作完成，永远不要把完整的身份证号码等返回给前端（点名批评xxxxxx）。  