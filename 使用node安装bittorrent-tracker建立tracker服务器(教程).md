使用node安装bittorrent-tracker建立tracker服务器 项目地址：https://github.com/webtorrent/bittorrent-tracker

npmjs官网bittorrent-tracker介绍：https://www.npmjs.com/package/bittorrent-tracker
 
***


# 前景摘要

之前无意中在小萝卜丁的博客看到 Sublime Text 3 插件HTML-CSS-JS Prettify(格式化Html)：http://xlbd.me/2094/

于是就入坑安装了node.js 关于Sublime Text 3 安装 HTML-CSS-JS Prettify 插件 我也是捣腾了很久 那个配置反向斜干...

node.js的安装很简单我就不说了 插件不是重点也跳过 如果有安装的问题欢迎跟帖提问……

提醒一下本文的实践环境是windows……

# 安装配置：

如果你系统 环境变量 没设置好 跟着图设置一下
![环境变量](http://upload-images.jianshu.io/upload_images/927838-930e5ac2a676c206.jpg?imageMogr2/auto-orient/)
npm命令就是node安装程序要进安装目录

> E:\SublimeText3\node-8.9.1x64\node_modules\npm\node_modules\tar\node_modules\minizlib

`package.json`不然找不到（就是你自己node的安装路径 cd /d 路径 <-进去）

使用`npm install bittorrent-tracker`命令安装

![安装完成](http://upload-images.jianshu.io/upload_images/927838-54173d0b92183ab4.png)

这样就安装好了 很简单吧

然后你系统环境配置好了就可以直接输入`bittorrent-tracker`命令运行（运行输入 也行）

![命令测试](http://upload-images.jianshu.io/upload_images/927838-22a0949aafb43cc2.png)
![命令on](http://upload-images.jianshu.io/upload_images/927838-f2075db7093a8297.jpg?imageMogr2/auto-orient/)
![防火墙允许](http://upload-images.jianshu.io/upload_images/927838-0c187f11925864c0.png)

路径在
> E:\SublimeText3\node-8.9.1x64\node_modules\npm\node_modules\tar\node_modules\minizlib\node_modules\.bin\bittorrent-tracker.cmd

自己打开也行……

如果要修改监听服务器端口的话 找到路径：
> E:\SublimeText3\node-8.9.1x64\node_modules\npm\node_modules\tar\node_modules\minizlib\node_modules\bittorrent-tracker\bin\cmd.js

打开然后如图
![监听端口修改](http://upload-images.jianshu.io/upload_images/927838-e0b60dbd3ee02106.png?imageMogr2/auto-orient/)
***
网页打开“[http://127.0.0.1:8000/stats](http://127.0.0.1:8000/stats)”有人用你tracker就会出现这个了
![网页内容测试](http://upload-images.jianshu.io/upload_images/927838-b4cad911c55c1f65.png?imageMogr2/auto-orient/)

最后要分享一下我做的tracker服务器……不然不就白搞了？哦对了 忘记说了 做完这些步骤你是内网tracker！

~http://tracker.btsync.ga:80/announce~

~http://tracker.btsync.tk:443/announce~

~http://tracker.btsync.buzz:6969/announce~

~udp://tracker.btsync.buzz:6969/announce~

~http://tracker.btsync.buzz:2710/announce~

~udp://tracker.btsync.buzz:2710/announce~

~http://tracker.btsync.cf:2710/announce~

~udp://tracker.btsync.cf:2710/announce~

~http://tracker.btsync.cf:6969/announce~

~udp://tracker.btsync.cf:6969/announce~

~ws://tracker.btsync.cf:2710/announce~

~ws://tracker.btsync.cf:6969/announce~

~ws://tracker.btsync.buzz:2710/announce~

~ws://tracker.btsync.buzz:6969/announce~


```
udp://bt.rer.lol:2710/announce
http://ipv6.rer.lol:6969/announce
udp://ipv4.rer.lol:6969/announce
```

查询 ip： <a href="https://github.com/game-turn-over-skill-group/ip-site">如何使用ip命令查询归属地</a>
```bat
C:\Users\Administrator\Desktop>ip ipv4.rer.lol
C:\Users\Administrator\Desktop>ip ipv6.rer.lol
```


除非你有公网IP或者路由器端口转发进来到你本机端口 才能给别人用 不过我想一般安装这个tracker的人都知道吧

## 知识补充
1. 查看工作详情：[http://127.0.0.1:8000/stats](http://127.0.0.1:8000/stats)

1. 为人做服务器：[http://127.0.0.1:8000/announce](http://127.0.0.1:8000/announce)

1. 下载所有磁力：[http://127.0.0.1:8000/scrape](http://127.0.0.1:8000/scrape)


***

# 文章后续……

其实windows根本不用这么麻烦和这么累 因为是有程序直接打开设置start就做tracker了

只是本文的主要价值观在于学习 探讨 方便以后的命令行一键运行而已

* 懒人频道：
BitComet Tracker 简介[windows]：[https://www.bitcomet.com/cn/tools/tracker](https://www.bitcomet.com/cn/tools/tracker)

下载这里面的 [BitCometTracker_0.5.zip](https://github.com/lirener/lirener.github.io/blob/c1d7fbb55c805950abc2e65a1bb2f87d97068bd5/File/BitCometTracker_0.5%5B%E5%81%9A%E6%9C%8D%E5%8A%A1%E5%99%A8tracker%5D%E7%A7%8D%E5%AD%90%E5%9F%BA%E5%9C%B0.zip) 即可一键开启tracker做服务器

只不过官网已经禁止下载了 (其实是需要特殊手段 才能下载 比如SSR)

