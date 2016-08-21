> jstat(JVM Statistics Monitoring Tool)是用于监控虚拟机各种运行状态信息的命令行工具。他可以显示本地或远程虚拟机进程中的类装载、内存、垃圾收集、JIT编译等运行数据，在没有GUI图形的服务器上，它是运行期定位虚拟机性能问题的首选工具。

jstat位于java的bin目录下，主要利用JVM内建的指令对Java应用程序的资源和性能进行实时的命令行的监控，包括了对Heap size和垃圾回收状况的监控。可见，Jstat是轻量级的、专门针对JVM的工具，非常适用.

## 命令格式
```
jstat -<option> [-t] [-h<lines>] <vmid> [<interval> [<count>]]
```
|   参数  |  含义 |
|--------|-------|
|Option|选项|
|vmid|VM的进程号，即当前运行的java进程号|
|interval|间隔时间，单位为秒或者毫秒|
|count|打印次数，如果缺省则打印无数次|

参数interval和count代表查询间隔和次数，如果省略这两个参数，说明只查询一次。假设需要每250毫秒查询一次进程5828垃圾收集状况，一共查询5次，那命令行如下:
```
jstat -gc 5828 250 5
```

## options
|选项|作用|
|----|----|
|-class|监视类装载、卸载数量、总空间及类装载所耗费的时间|
|–gc|监视Java堆状况，包括Eden区、2个Survivor区、老年代、永久代等的容量|
|–gccapacity|监视内容与-gc基本相同，但输出主要关注Java堆各个区域使用到的最大和最小空间|
|–gcutil|监视内容与-gc基本相同，但输出主要关注已使用空间占总空间的百分比|
|–gccause|与-gcutil功能一样，但是会额外输出导致上一次GC产生的原因|
|–gcnew|监视新生代GC的状况|
|–gcnewcapacity|监视内容与-gcnew基本相同，输出主要关注使用到的最大和最小空间|
|–gcold|监视老年代GC的状况|
|–gcoldcapacity|监视内容与——gcold基本相同，输出主要关注使用到的最大和最小空间|
|–gcpermcapacity|输出永久代使用到的最大和最小空间|
|–compiler|输出JIT编译器编译过的方法、耗时等信息|
|–printcompilation| 输出已经被JIT编译的方法|