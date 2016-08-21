jps(Java Virtual Machine Process Status Tool)是JDK 1.5提供的一个显示当前所有java进程pid的命令。
## 位置
jdk自带的一个命令，位于JAVA_HOME/bin/目录下面。
## 功能
可以列出正在运行的虚拟机进程，并显示虚拟机执行主类（Main Class, main()方法所在的类）名称以及这些进程的本地虚拟机唯一ID(Local Virtual Machine Identifier,LVMID)。
## 原理
jdk中的jps命令可以显示当前运行的java进程以及相关参数，它的实现机制如下：
java程序在启动以后，会在java.io.tmpdir指定的目录下，就是临时文件夹里，生成一个类似于hsperfdata_User的文件夹，这个文件夹里（在Linux中为/tmp/hsperfdata_{userName}/），有几个文件，名字就是java进程的pid，因此列出当前运行的java进程，只是把这个目录里的文件名列一下而已。 至于系统的参数什么，就可以解析这几个文件获得。
```
root@AY140718114810245c7aZ:/tmp/hsperfdata_root# pwd
/tmp/hsperfdata_root
root@AY140718114810245c7aZ:/tmp/hsperfdata_root# ll
total 104
drwxr-xr-x 2 root root  4096 Aug 21 19:27 ./
drwxrwxrwt 4 root root  4096 Aug 21 19:55 ../
-rw------- 1 root root 32768 Aug 21 19:55 12655
-rw------- 1 root root 32768 Aug 21 19:55 26672
-rw------- 1 root root 32768 Aug 21 19:55 3688
root@AY140718114810245c7aZ:/tmp/hsperfdata_root#
```
## 使用