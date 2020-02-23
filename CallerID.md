
# 竞品分析：

## RobotKiller
 * 支持国家：US、 Canada
 * iOS 11.2 or later.


### 一、功能：
#### 1、核心功能：机器人自动应答骚扰电话
>revenge骚扰电话的人，以其人之道还治其人之身，让他们也体验一下被浪费时间的感觉；have fun!  

>机器人回复录音最长5分钟

#### 2、拦截伪装号码。
>有的号码看起来像是本地号码，但其实是伪装成本地号码打进来的骚扰电话；  
>可以设置前4到6位的号码拦截

#### 3、SMS防护。
>可以过滤垃圾短信；

#### 4、查看拦截信息，自定义拦截列表。
>如果发现不小心拦截了不想拦截的号码或者信息，可以undo

#### 5、其他功能
>1）RobotKiller临时暂停服务(屏幕变为橙色)  
2）停用RobotKiller  
3）激活RobotKiller（其实就是重新登录）  


### 二、技术分析：
#### 1、采用了呼叫转移，但是叫有条件呼叫转移。
>这是在官网社区找到的一个问答：
>Why can't I access Answer Bots?<br>

>官方回答：If you are unable to access answer bots, it may be due to your carrier not supporting a feature called Conditional Call Forwarding. This feature is required for Answer Bots to work. <br>If your phone carrier does not support Conditional Call Forwarding, you will not see the option to enable Answer Bots in the app.

#### 2、有条件呼叫转移和标准呼叫转移：<br>
>标准：会将所有电话都转移到另外一个电话号码；<br>
有条件：忙、未答复、无法访问的时候，会转移到另外一个电话号码。

#### 3、实现原理：<br>
>1）用户注册的时候，需要先购买一个电话号码（eg：Twilio号码）；<br>
2）然后设置本机号码的Condition Call Forwarding为购买的号码；<br>
3）理论上所有添加进系统blockList的号码，都将会转接到购买的号码

拓展链接：[FCC的官方页面](https://www.fcc.gov/consumers) _ [YouMail](https://support.youmail.com/hc/en-us)  
美国运营商： <u>AT&T</u>  <u>Sprint</u>  <u>T-Mobile</u> <u>Verizon</u> <u>MetroPCS</u> <u>Straight Talk</u>  
类似竞品：[TrapCall](https://support.trapcall.com/hc/en-us)


# TrueCaller

### 我们数据库中所有的spam类别：
- Abandoned Calls<br>
* Autodialed Live Voice Call<br>
* Email<br>
* Live Voice<br>
* None<br>
* Prerecorded Voice<br>
* Text Message<br>

打标签  
上报次数