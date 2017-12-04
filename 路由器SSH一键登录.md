
网络上一堆文章看傻了也学不会 一张图片就搞定……
![路由器设置](http://upload-images.jianshu.io/upload_images/927838-92049a5563e5ba18.png?imageMogr2/auto-orient/)

【`ssh-keygen`】命令 一路回车 生成公+私密匙

【`cp id_rsa.pub authorized_keys`】命令 生成本机authorized_keys文件

最后将> authorized_keys文本内容黏贴到路由器密匙认证…(应用保存)搞定

登录如图`ssh root@6.6.6.6`秒登陆无需密码

路由器这个添加SSH密匙的位置就是> /etc/dropbear/authorized_keys文件