
距离自建tracker服务器的文章也有一段时间了.... 
发现使用tcp(http)的tracker连接数太多 用户太多会造成windows系统卡顿

特此发表一下修改配置和路由器的方法 解决卡顿问题


# 路由器设置（参考了2篇文章）

> 解决方法1(参考内容)：
> 修改 /etc/sysctl.conf 添加 

> net.ipv4.tcp_keepalive_time = 3600 established 状态保持时间为 3600 秒 

> net.ipv4.tcp_keepalive_probes = 6 established 状态保持时间到期后

> 请求次数 

> net.ipv4.tcp_keepalive_intvl = 25 每次请求的间隔时间为 25 秒 

> 然后保存文件 sysctl – p 使修改的文件立即生效

> [解决连接数过多和半开攻击](http://www.tceic.com/jgk0gl8814791711ij791795.html)

> 解决方法2(使用内容)：

> 解决这个问题的方法是修改系统的参数，系统默认超时时间的是7200秒，也就是2小时， 这个太大了，可以修改如下几个参数：

> sysctl -w net.ipv4.tcp_keepalive_time=30

> sysctl -w net.ipv4.tcp_keepalive_probes=2

> sysctl -w net.ipv4.tcp_keepalive_intvl=2

> 然后，执行sysctl命令使修改生效。

> [解决TCP连接数过多的问题](http://www.cppblog.com/yehao/articles/146984.html)

![sysctl.conf](https://image.ibb.co/ipy2aR/121212.png)
原路由器/etc/sysctl.conf配置如连接：
[sysctl.conf](https://raw.githubusercontent.com/lirener/lirener.github.io/master/%E8%B7%AF%E7%94%B1%E5%99%A8sysctl%E9%BB%98%E8%AE%A4.conf)

`net.ipv4.tcp_keepalive_time=30`

`net.ipv4.tcp_keepalive_probes=2`

`net.ipv4.tcp_keepalive_intvl=2`

`net.netfilter.nf_conntrack_tcp_timeout_established=3600`

`net.ipv4.tcp_tw_recycle=1`

增加与修改以上的内容就行了……（值得一提要先下载回本地修改完再上传 不然权限不足修改保存失败等问题）

------------

## Padavan [2023年12月20日 07:58:43]创建内容

`由于 padavan 没有sysctl.conf 所以更新这个TCP优化教程：https://www.right.com.cn/forum/thread-7273870-1-1.html`

`半连接队列溢出 参考资料：https://www.cnblogs.com/morse/articles/15186960.html`

```
sysctl -a //查看 -a 所有
sysctl net.ipv4.tcp_keepalive_time	//状态保持时间 默认1800秒
sysctl net.ipv4.tcp_keepalive_probes	//状态保持时间到期后 请求次数 默认5
sysctl net.ipv4.tcp_keepalive_intvl	//每次请求的间隔时间 默认30
sysctl net.ipv4.tcp_syncookies		//避免SYN半连接队列被攻击SYN包填满 默认0=关闭
sysctl net.ipv4.tcp_tw_recycle		//优化TIME_WAIT状态回收算法是否启动，但启动可能导致NAT网络用户无法3次握手 默认=01启用
sysctl net.ipv4.tcp_fin_timeout		//本端断开的socket连接，保持在FIN-WAIT-2状态的时间 默认40
sysctl net.ipv4.tcp_max_syn_backlog	//TCP协议的SYN队列的最大长度。默认128
sysctl net.netfilter.nf_conntrack_udp_timeout		//检测UDP连接后空闲时间多久后超时 默认50
sysctl net.netfilter.nf_conntrack_tcp_timeout_fin_wait	//TCP连接关闭后，等待远程端点发送FIN的超时时间 默认120
sysctl net.netfilter.nf_conntrack_tcp_timeout_time_wait	//TCP连接关闭后，等待所有分节被丢弃的超时时间 默认120
sysctl net.netfilter.nf_conntrack_tcp_timeout_close_wait//TCP连接关闭后，等待连接的另一端关闭连接的超时时间 默认60
sysctl net.netfilter.nf_conntrack_tcp_timeout_last_ack//设置LAST_ACK状态的TCP连接超时时间。默认30
sysctl net.netfilter.nf_conntrack_tcp_timeout_syn_sent//设置SYN_SENT状态的TCP连接超时时间。默认120
sysctl net.netfilter.nf_conntrack_tcp_timeout_syn_recv//设置SYN_RECV状态的TCP连接超时时间。默认60
sysctl net.netfilter.nf_conntrack_tcp_timeout_close//设置CLOSE状态的TCP连接超时时间。默认10
```

```
手动一个个修改太慢 只是展示给你们看看……
sysctl -w net.ipv4.tcp_keepalive_time=30
sysctl -w net.ipv4.tcp_keepalive_probes=2
sysctl -w net.ipv4.tcp_keepalive_intvl=2
sysctl -w net.ipv4.tcp_syncookies=1
sysctl -w net.ipv4.tcp_tw_recycle=0
sysctl -w net.ipv4.tcp_max_syn_backlog=8192
sysctl -w net.netfilter.nf_conntrack_udp_timeout=15
sysctl -w net.netfilter.nf_conntrack_tcp_timeout_fin_wait=15
sysctl -w net.netfilter.nf_conntrack_tcp_timeout_time_wait=15
sysctl -w net.netfilter.nf_conntrack_tcp_timeout_close_wait=15
sysctl -w net.netfilter.nf_conntrack_tcp_timeout_last_ack=15
sysctl -w net.netfilter.nf_conntrack_tcp_timeout_syn_sent=10
sysctl -w net.netfilter.nf_conntrack_tcp_timeout_syn_recv=10
```

```
--------路由器初始化执行=连接优化脚本----------
# conntrack
echo 0        > /proc/sys/net/netfilter/nf_conntrack_checksum
echo 1        > /proc/sys/net/netfilter/nf_conntrack_tcp_be_liberal
echo 300      > /proc/sys/net/netfilter/nf_conntrack_generic_timeout
echo 1800     > /proc/sys/net/netfilter/nf_conntrack_tcp_timeout_established
echo 15       > /proc/sys/net/netfilter/nf_conntrack_icmp_timeout
echo 15       > /proc/sys/net/netfilter/nf_conntrack_udp_timeout
#------------------------
echo 8192     > /proc/sys/net/ipv4/tcp_max_syn_backlog
echo 1        > /proc/sys/net/ipv4/tcp_syncookies
echo 0        > /proc/sys/net/ipv4/tcp_tw_recycle
echo 10       > /proc/sys/net/netfilter/nf_conntrack_tcp_timeout_syn_sent
echo 10       > /proc/sys/net/netfilter/nf_conntrack_tcp_timeout_syn_recv
echo 15       > /proc/sys/net/netfilter/nf_conntrack_tcp_timeout_fin_wait
echo 15       > /proc/sys/net/netfilter/nf_conntrack_tcp_timeout_close_wait
echo 15       > /proc/sys/net/netfilter/nf_conntrack_tcp_timeout_last_ack
echo 15       > /proc/sys/net/netfilter/nf_conntrack_tcp_timeout_time_wait
```

最新版sysctl.conf配置参考：https://github.com/game-turn-over-skill-group/Padavan-Opentracker6/blob/main/sysctl%3D(openwrt).conf


![路由器初始化连接设置](https://raw.githubusercontent.com/lirener/lirener.github.io/master/Image/%E8%B7%AF%E7%94%B1%E5%99%A8%E5%88%9D%E5%A7%8B%E5%8C%96%E4%BC%98%E5%8C%96%E8%BF%9E%E6%8E%A5%E8%AE%BE%E7%BD%AE.png)

------------

# bittorrent-tracker配置设置(server.js)

路径：
> E:\SublimeText3\node-8.9.1x64\node_modules\npm\node_modules\tar\node_modules\minizlib\node_modules\bittorrent-tracker\server.js

默认是10分钟更新一次tracker 但是用户多了这个频率太快 新的还没进来旧的就又来更新了……

建议修改成半小时~1小时 我也才几百个种子就吃不消了 我已经改成了2小时……

    `: 10 * 60 * 1000 // 10 min`
改成

    `: 120 * 60 * 1000 // 120 min`
![server.js](https://image.ibb.co/i3xss6/56565656.png)

## 总结：
> 这样配置的好处就是你不卡了 当然也有缺点

> 原来tracker是高速现在变成龟速+等待 外面排队进来的人就多了也等的久了