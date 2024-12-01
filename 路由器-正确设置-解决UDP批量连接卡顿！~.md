
### 近期因为重开了 `tracker—server`【bittorrent-tracker】 所以用户UDP连接数很多 ###

之前设置不正确 导致用户进不来 把路由器挤爆了

<a href="https://wx1.sinaimg.cn/large/0066ebxvgy1g7hzdj4ak7g30r10eju0y.gif"><img src="https://wx1.sinaimg.cn/large/0066ebxvgy1g7hzdj4ak7g30r10eju0y.gif" alt="233" border="0" /></a>

所以现在 特别发个正确的设置教程 方便以后自己忘了 如何正确设置路由器

> 友情提示：tp-link路由器设置已经过期 当前30分钟间隔 不管是tcp/udp 给予5000包/秒的速率都是不够用的 可能要4倍=2w

> 由于不知道哪个地方限制了udp速率 只能增大tracker请求间隔来临时解决
> 2024年12月01日 18:18:32

## ①级`tp-link`路由器设置=默认 ##

<a href="https://ibb.co/hsVfLLH"><img src="https://i.ibb.co/TctLYYR/1-tp-link.jpg" alt="1-tp-link" border="0" /></a>

## ②级`Pandora`防火墙设置=必须关闭aria2外网访问=防止连接错乱 ##
<a href="https://ibb.co/mJTHJ3s"><img src="https://i.ibb.co/cJ3NJj5/2-aria2.jpg" alt="2-aria2" border="0" /></a>

## ②级`Pandora`防火墙Netfilter打开更多UDP通道+设置linux类型NAT(必须为linux之前就是设置别的卡爆了) ##
<a href="https://ibb.co/KcPm5xX"><img src="https://i.ibb.co/hx6CgFy/2-Netfilter-UDP-linux-NAT.jpg" alt="2-Netfilter-UDP-linux-NAT" border="0" /></a>

