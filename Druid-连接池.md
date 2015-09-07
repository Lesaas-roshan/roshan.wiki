**一、数据库密码加密(使用内置加密算法)**<br/>
     \t1. 运行加密类，加密密码<br/>
           windows系统：<br/>
                  ①进入命令控制台(cmd)，进入到druid-x.x.x.jar的目录。<br/>
                  ②执行：java -cp druid-x.x.x.jar com.alibaba.druid.filter.config.ConfigTools you_password(你的密码)。<br/>
                  ③将输出的字符串拷贝至你的配置文件中，此字符串就为该密码加密后的字符串。<br/>
           linux系统:操作类似。<br/>
     \t2. 修改数据源配置：<br/>
           U:<property name="filters" value="config" /><br/>
           A:<property name="connectionProperties" value="config.decrypt=true" /><br/>
     \t3. 测试。<br/>

