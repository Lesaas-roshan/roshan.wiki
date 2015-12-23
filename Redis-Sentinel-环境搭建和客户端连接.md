# 环境搭建
# Redis持久化
 众所周知，Redis是内存数据库，且使用单个线程来处理命令请求。它将自己的数据库状态（非空数据库以及它们的键值对）存储在内存里面。所以如果没有持久化机制，不把数据保存到硬盘里面，那么一旦服务器进程退出，服务器中的数据库状态也会消失不见。<br/>
为了解决这个问题，redis 提供两种方法进行数据持久化，分别是RDB和AOF。RDB可以将Redis在内存中的状态保存到磁盘里面以实现持久化，AOF通过记录写命令达到持久化效果。两种方法都有各自的优点，需要我们在生产环境中依照实际的业务情况进行裁定。服务器按照下面的流程图选择持久化方式：<br><br>
![Redis  流程](http://image.webreader.duokan.com/mfsv2/download/s010/p0182gqaJYOQ/TWyqkUQBEobU4f.jpg)
## RDB
RDB持久化既可以手动执行，也可以依据配置文件选项定期执行。RDB持久化生成的RDB文件是一个二进制文件，通过此二进制文件能够还原数据库状态。
如图:<br>
![Redis RDB](http://image.webreader.duokan.com/mfsv2/download/s010/p01ncplHCFhm/qHHds12Uxz9kEv.jpg)![RDB 数据还原](http://image.webreader.duokan.com/mfsv2/download/s010/p01cuVQ1vTmC/yuDKp4PNnumSl8.jpg)<br>
RDB提供两种方式生成RDB文件，分别通过执行SAVE和BGSAVE命令生产RDB文件。SAVE由服务器进程直接执行保存，它会阻塞服务器的进程。BGSAVE是服务器子进程执行保存操作，它的运行不会阻塞服务器进程的运行。
### SVAE
上面已经说过，SAVE命令执行时会阻塞服务器的运行。因此，在服务器执行SAVE命令时，客户端发送的所有命令请求都会被拒绝。只有服务器执行完SAVE命令，服务器才会重新接收客户端发送的命令请求。
### BGSAVE
与SAVE相反，BGSAVE由服务器子进程执行，在执行时依然可以接收客户端发送命令并处理。
## AOF