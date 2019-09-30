
### 近期因为重开了 `tracker—server`【bittorrent-tracker】 所以用户UDP连接数很多 ###

之前设置不正确 导致用户进不来 把路由器挤爆了

<a href="https://photo.weibo.com/5588835961/photos/detail/photo_id/4422370742894679/album_id/4180462657517802"><img src="https://wx1.sinaimg.cn/large/0066ebxvgy1g7hzdj4ak7g30r10eju0y.gif" alt="233" border="0" /></a>

所以现在 特别发个正确的设置教程 方便以后自己忘了 如何正确设置路由器

## ①级`tp-link`路由器设置=默认 ##

<a href="https://ibb.co/hsVfLLH"><img src="https://i.ibb.co/TctLYYR/1-tp-link.jpg" alt="1-tp-link" border="0" /></a>

## ②级`Pandora`防火墙设置=必须关闭aria2外网访问=防止连接错乱 ##
<a href="https://ibb.co/mJTHJ3s"><img src="https://i.ibb.co/cJ3NJj5/2-aria2.jpg" alt="2-aria2" border="0" /></a>

## ②级`Pandora`防火墙Netfilter打开更多UDP通道+设置linux类型NAT(必须为linux之前就是设置别的卡爆了) ##
<a href="https://ibb.co/KcPm5xX"><img src="https://i.ibb.co/hx6CgFy/2-Netfilter-UDP-linux-NAT.jpg" alt="2-Netfilter-UDP-linux-NAT" border="0" /></a>

