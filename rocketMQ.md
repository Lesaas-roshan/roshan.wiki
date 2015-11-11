
##rocketMQ是什么？
引用官方描述：<br/>
rocketMQ是一款分布式、队列模型的消息中间件，具有以下特点：<br/>

支持严格的消息顺序<br/>
支持Topic与Queue两种模式<br/>
亿级消息堆积能力<br/>
比较友好的分布式特性<br/>
同时支持Push与Pull方式消费消息<br/>
历经多次天猫双十一海量消息考验<br/>

rocketMQ是纯java编写，基于通信框架Netty。<br/>
##专业术语
###[专业术语](https://github.com/keeping-action/spring-rocketMQ/wiki/专业术语)
##rocketMQ安装和配置
###安装
1.下载最新的jdk和rocketMq包，并保存到指定位置，我保存在 `/home`下。<br/>
2.解压压缩包到指定位置，我保存在了`/usr/local`下<br/>
<pre><code>＃tar -xvf /home/jdk-7u67-linux-x64.tar.gz -C /usr/local
＃tar -xvf /home/alibaba-rocketmq-3.1.8.tar.gz -C /usr/local</code></pre>
###配置环境变量
在/etc/profile最后添加
<pre><code>#export JAVA_HOME=/usr/local/jdk-7u67-linux-x64.tar.gz
#export ROCKETMQ_HOME=/usr/local/alibaba-rocketmq
#export PATH=$JAVA_HOME/bin:$ROCKETMQ_HOME/bin:$PATH</code></pre>
使变量生效
<pre><code>＃source /etc/profile</code></pre>
验证java
<pre><code># java -version
java version "1.7.0_67"
Java(TM) SE Runtime Environment (build 1.7.0_67-b01)
Java HotSpot(TM) 64-Bit Server VM (build 24.65-b04, mixed mode)</code></pre>
给下列命令可执行权限
<pre><code>#cd /usr/local/alibaba-rocketmq/bin/;chmod +x mqadmin mqbroker mqfiltersrv mqshutdown  mqnamesrv</code></pre>
### 启动
启动nameserver
<pre><code>#nohup  mqnamesrv >/var/log/ns.log &</code></pre>
验证nameserver是否启动
<pre><code>#nohup  mqnamesrv ># tail -f /var/log/ns.log
The Name Server boot success.</code></pre>
启动broker<br/>
在启动borker之前需要指定nameserver地址
<pre><code>#export NAMESRV_ADDR=Your_name_IP:9876
#nohup mqbroker >/var/log/mq.log &</code></pre>
验证mqbroker是否启动
<pre><code># tail -f /var/log/mq.log
The broker[Your_hostname, Your_IP:10911] boot success. and name server is Your_IP:9876/code></pre>
### 关闭nameserver broker
<pre><code>#mqshutdown namesrv
#mqshutdown broker</code></pre>