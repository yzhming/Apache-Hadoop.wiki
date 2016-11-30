 Hadoop集群安装
  - 目的

    本文档描述了如何设置和配置一个单节点Hadoop安装,这样您就可以快速执行简单的操作使用Hadoop MapReduce和Hadoop分布式文件系统(HDFS)。

- 基础条件
 - 支持的平台

         UNIX/Linux作为一个支持开发和生产环境的平台，已经被证明了在UNIX/Linux上可以部署2000个节点。
         Windows也是一个支持的平台，以下步骤仅对Linux平台进行说明。在Windows上安装Hadoop，可以参考 [[wiki page](https://wiki.apache.org/hadoop/Hadoop2OnWindows)][1] 。

 - 软件环境

         1.需要安装Java jdk.请参考推荐的Java版本  [HadoopJavaVersions][2]

         2.必须安装SSH，使用Hadoop脚本运行sshd来远程管理Hadoop的守护进程。
         
 - 软件安装
         ```
         $ sudo apt-get install ssh
         
         $ sudo apt-get install rsync
         ```
         
 - DownLoad

         Hadoop稳定版下载地址： [Apache Download Mirrors][3]
         
 - 启动Hadoop Cluster
         解压缩下载的Hadoop安装包，根据以下的参数信息编辑/hadoop-env.sh配置文件

         ```
           # set to the root of your Java installation
            export JAVA_HOME=/usr/java/latest
         ```

         运行以下命令：

         ```
         $ bin/hadoop
         ```

         这将显示使用hadoop的文档脚本
         现在你已经准备好启动三种集群模式中的其中一种模式。
         > * 单机模式
         > * 伪分布式模式
         > * 分布式模式

- 单机模式

  默认情况，Hadoop以单节点模式运行，这有利于程序的调试。以下的例子复制Conf中的配置文件作为输入目录，然后通过正则表达式找到并显示匹配的文件。
         
  ```
$ mkdir input
$ cp etc/hadoop/*.xml input
$ bin/hadoop jar share/hadoop/mapreduce/hadoop-mapreduce-examples-2.7.3.jar grep input output 'dfs[a-z.]+' 
$ cat output/*
```
         
- 伪集群模式
  Hadoop也可以运行一个单节点在伪分布式模式上，每一个Hadoop守护进程运行在一个单独的Java线程中。

   1.Configuration配置文件
     - [x] etc/hadoop/core-site.xml

     ```
        <configuration>
            <property>
                <name>fs.defaultFS</name>
                <value>hdfs://localhost:9000</value>
            </property>
         </configuration>
      ```

      - [x] etc/hadoop/hdfs-site.xml

      ```
        <configuration>
            <property>
                <name>dfs.replication</name>
                <value>1</value>
            </property>
        </configuration>
      ```
         
- 安装SSH
    在本地确认不需要密码能通过SSH进行本地登录

    ```
    $ ssh localhost
    ```
         
     
    如果你不能通过SSH登录到本地，执行以下命令：

```
  $ ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
  $ cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
  $ chmod 0600 ~/.ssh/authorized_keys
```

 - 执行

   以下是说明如何在本地运行MapReduce，如果想通过yarn上执行job,可以参考 [YARN on Single Node][4]

   1.格式化文件系统

   ```
   $ bin/hdfs namenode -format
   ```
        
   2.启动NameNode和DataNode
        
    ```
    $ sbin/start-dfs.sh
    ```

- Yarn运行单节点

   你可以在伪分布式模式下通过设定参数运行 ResourceManager和NodeManager，实现通过Yarn运行MapReduce任务。

    1.配置参数信息

   - [x] etc/hadoop/mapred-site.xml

     ```
       <configuration>
            <property>
                <name>mapreduce.framework.name</name>
                <value>yarn</value>
            </property>
        </configuration>
     ```
         
    - [x] etc/hadoop/yarn-site.xml
         
     ```
        <configuration>
            <property>
                <name>yarn.nodemanager.aux-services</name>
                <value>mapreduce_shuffle</value>
            </property>
        </configuration>
     ```
         
    2.启动ResourceManager 和 NodeManager 

     ```
     $ sbin/start-yarn.sh
     ```
         
     3.通过浏览器查看ResourceManager，默认为有效

           - ResourceManager - http://localhost:8088/
         
     4.执行MapReduce
         
     5.如果已经启动，需要执行stop命令

      ```
      $ sbin/stop-yarn.sh
      ```

- 分布式模式

  有关分布式集群的安装，参考 [Cluster Setup][5]

  [1]: https://wiki.apache.org/hadoop/Hadoop2OnWindows
  [2]: https://wiki.apache.org/hadoop/HadoopJavaVersions
  [3]: http://www.apache.org/dyn/closer.cgi/hadoop/common/
  [4]: http://hadoop.apache.org/docs/r2.7.3/hadoop-project-dist/hadoop-common/SingleCluster.html#YARN_on_Single_Node
  [5]: http://hadoop.apache.org/docs/r2.7.3/hadoop-project-dist/hadoop-common/ClusterSetup.html