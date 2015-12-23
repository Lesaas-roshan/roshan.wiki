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
与SAVE相反，BGSAVE由服务器子进程执行，在执行时依然可以接收客户端发送命令并处理。但是，服务器处理SAVE、BGSAVE、BGREWRITEAOF三种方式和平时有些不一样。<br>
1. 对于SAVE，在执行BGSAVE时，客户端发送的SAVE命令会被服务器拒绝。服务器禁止SAVE和BGSAVE命令同时执行是为了防止父进程（服务器进程）和子进行同时执行产生竞争条件<br>
2. 对于BGSAVE。在执行BGSAVE时，客户端发送的BGSAVE命令时同样也是被拒绝。原因是为了防止两个BGSAVE产生竞争条件。<br>
3. 对于BGREWRITEAOF。在执行BGSAVE时，也是被拒绝的。原因是因为BGSAVE和BGREWRITEAOF不能同时执行。<br>
### 服务器自动执行RDB持久化
Redis允许用户通过设置服务器配置的save选项（在`redis.conf`文件中），让服务器每隔一段时间自动执行一次BGSAVE命令。
对于save值。redis默认是这样的配置
<pre><code>
save 900 1            //服务器在900秒之内，对数据库进行了至少1次修改。
save 300 10           //服务器在300秒之内，对数据库进行了至少10次修改。
save 60 10000         //服务器在60秒之内，对数据库进行了至少10000次修改。
</code>
</pre>
只要满足上面三个条件中的容易一个条件，就会触发BGSAVE的执行。
## AOF
AOF持久化是通过保存Redis服务器所执行的写命令来记录数据库状态的。AOF持久化命令可以分为命令追加（append）、文件写入、文件同步三个步骤。开启AOF持久化的配置   
<pre>appendonly ye</pre>
### 命令追加
resist服务器中的结构是这样的<br>
<pre><code>
struct redisServer {
     // ...

     // AOF缓冲区
     sds aof_buf;

     // ...
}
</code>
</pre>
服务器在执行一个写命令后，会将命令追加到 aof_buf 缓冲区的末尾。
### 命令的写入
将命令写入到aof文件中去
### 将aof文件中的命令同步到磁盘
### appendfsync配置说明
1. appendfsync no   （同步操作交给数据库）
   当设置appendfsync为no的时候，Redis不会主动调用fsync去将AOF日志内容同步到磁盘，所以这一切就完全依赖于操作系统的调试了。对大多数Linux操作系统，是每30秒进行一次fsync，将缓冲区中的数据写到磁盘上。<br>
2. appendfsync everysec    （每隔一秒执行一次同步操作）
   当设置appendfsync为everysec的时候，Redis会默认每隔一秒进行一次fsync调用，将缓冲区中的数据写到磁盘。但是当这一次的fsync调用时长超过1秒时。Redis会采取延迟fsync的策略，再等一秒钟。也就是在两秒后再进行fsync，这一次的fsync就不管会执行多 长时间都会进行。这时候由于在fsync时文件描述符会被阻塞，所以当前的写操作就会阻塞。<br>
    结论就是，在绝大多数情况下，Redis会每隔一秒进行一 次fsync。在最坏的情况下，两秒钟会进行一次fsync操作。这一操作在大多数数据库系统中被称为group commit，就是组合多次写操作的数据，一次性将日志写到磁盘。
3. appendfsync always    （每一次写操作都会执行同步操作）
   置appendfsync为always时，每一次写操作都会调用一次fsync，这时数据是最安全的，当然，由于每次都会执行fsync，所以其性能也会受到响。