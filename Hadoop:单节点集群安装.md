 - 单节点集群安装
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