# 在CentOS 7中安装与配置JDK8 
##删除自带的openjdk

  1)       在系统终端输入：rpm -qa | grep java，如果有openjdk的话，会出现类似于XXXX_openjdk_XXX的信息

  2)       删除openjdk，在终端输入：rpm -e –-nodeps XXXX_openjdk_XXX 。即可删除自带的openjdk。

##Jdk的安装

  cd /usr/local/

  cp jdk_XXXX.tar.gz .

  tar -xzvf jdk_XXXX.tar.gz 

  mv jdk_XXXX/ jdk1.8/
  
  cd jdk1.8/

  pwd

##jdk的配置

a)         使用vim命令打开系统的环境变量配置文件：

    vi /etc/profile

b)         在profile文件最后加入：

    export JAVA_HOME=/usr/local/jdk1.8
    export PATH=$PATH:$JAVA_HOME/bin
c)

    source /etc/profile

# 在CentOS 7中安装与配置sbt

##下载sbt通用平台压缩包：sbt-0.13.13.tgz

  http://www.scala-sbt.org/download.html

