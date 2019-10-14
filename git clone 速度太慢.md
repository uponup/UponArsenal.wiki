# git clone 速度太慢
上周更换工作电脑，git clone项目的时候，发现downloading太慢。网上查找原因，是github.global.ssl.fastly.net域名被限制了。所以解决思路就是找到这个域名所对应的ip地址，然后修改Hosts文件中的映射，然后刷新DNS缓存即可。(开启VPN)
## 第一步：  https://www.ipaddress.com/ 搜索域名->IP
> 199.232.5.194		github.global.ssl.fastly.net
> 140.82.113.4		github.com 

## 第二步：打开Hosts文件（Linux系统）：
> sudo vim /etc/hosts

## 第三步：添加映射：![09F95EDB-84BD-4DD7-A883-88C78F906F63](media/15692189381508/09F95EDB-84BD-4DD7-A883-88C78F906F63.jpeg)

## 第四步：保存更新DSN
> sudo /etc/init.d/networking restart
> 或者
> sudo dscacheutil -flushcache