##Watcher机制
###客户端注册Watcher
###服务端处理 Watcher
###客户端回调Watcher
## 常见问题
在停tomcat后，直接启动程序，报NodExists错误，这个是由于两次操作之间的间隔太小，zookeeper的心态机制还未监测到。要解决这个问题，我们需要让两次操作之间有一定的时间间隔，3-4秒即可。