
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
###Producer
消息生产者，负责生产消息，一般由业务系统负责产生消息。
###Consumer
消费消息者，负责消息消息，一般是后台系统负责异步消费
###Push Consumer
consumer 的一种，应用通常向Consumer注册一个Listener接口，一旦收到消息，Consumer对象立即回调Listener接口的方法。
###Pull Consumer 
Consumer的一种，应用通常调用Consumer的拉消息方法从Broker拉消息，主动权由应用控制。
###Producer Group
一类Producer的集合名称，这类Producer通常发送一类消息，且发送逻辑一致。
###Broker
消息中转角色，负责存储消息，转发消息，一般也为Sever。在JMS 规范中称为Provider
###广播消息
一条消息被多个Consumer消息，即使这些Consumer属于同一个Consumer Group,消息也会被其中每一个Consumer都消费一次。此时，可以认为Consumer Group 概念划分无意义。
###集群消息
一个Consumer Group中的Consumer实例平均分摊消费消息。
###顺序消息
消费消息的顺序要同发送的消息的一致。**注意：romcketMQ中的顺序指的是局部顺序，即必须Producer单线程顺序发送，且发送到同一个队列。**
####普通顺序消息
顺序消息的一种，正常情况下可以保证完全的顺序消息，但是一旦发生通信异常，Broker重启，由于队列总数发生变化，哈希取模后定位的队列会变化，产生短暂的消息不一致。<br>
如果业务上能够接受异常情况消息的短暂乱序，可以采用普通顺序消息。
####严格顺序消息
顺序消息的一种，无论什么情况都必须保障消息顺序消费。但是牺牲了分布式失效转移（Failover）特性，即Broker集群中只要有一台机器不可用，则整个集群都不可用，服务性大大降低。<br>
###Message Queue
在Rocket MQ中，所有的消息队列都是持久化，长度无限的数据结构，所谓的长度无限是队列中的每个存储单元都是定长，访问其中的存储单元使用offset来访问，offset为java long 类型，64位，理论上在100年内不会溢出，所以认为是长度无限，另外队列中只保存最近几天的数据，之前的数据会按照过期时间来删除。<br/>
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