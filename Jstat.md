JStat 是一个命令行的实时监控工具  
它可以查看系统的gc情况，内存使用情况，类加载情况等  
daisydeMacBook-Air:bin daisy$ jstat -help  
Usage: jstat -help|-options
       jstat -<option> [-t] [-h<lines>] <vmid> [<interval> [<count>]]

Definitions:  
  <option>      An option reported by the -options option  
  <vmid>        Virtual Machine Identifier. A vmid takes the following form:
                     <lvmid>[@<hostname>[:<port>]]
                
  <lines>       Number of samples between header lines.
  <interval>    Sampling interval. The following forms are allowed:
                    <n>["ms"|"s"]
                Where <n> is an integer and the suffix specifies the units as
                milliseconds("ms") or seconds("s"). The default units are "ms".  
  <count>       Number of samples to take before terminating.  

这里主要介绍一下后两个参数：  
interval 采样频率，即多少毫秒输出一次统计信息  
count采样次数，一共输出多少次  
如为了查看内存是否有泄露 我们可以用下面的指令  
jstat -gcutil <pid> 1000 10  
每1000ms采集一次数据，连续输出10次，看看内存使用情况，如果老生代使用量一直在涨，则可能存在内存泄露  

下面我们重点介绍一下option的取值，及其意义  
–class     显示类加载信息  
–gc         显示堆内存使用情况，eden区， S0, S1, Old Gen, Perm Gen的容量和使用情况  
daisydeMacBook-Air:bin daisy$ jstat -gc 1066  
 S0C    S1C    S0U    S1U      EC       EU        OC         OU       MC     MU    CCSC   CCSU   YGC     YGCT    FGC    FGCT     GCT
2560.0 2560.0  0.0    0.0   16384.0   3277.7   44032.0      0.0     4480.0 677.9  384.0   66.6       0    0.000   0      0.000    0.000
S0C suvivor0的容量  
 S0U S0使用的容量  

–gccapacity  也是关注堆信息，重点关注堆得最大最小使用情况  
–gcutil 监视内容与-gc基本相同，但输出主要关注已使用空间占总空间的百分比  
–gccause 与-gcutil功能一样，但是会额外输出导致上一次GC产生的原因  
–gcnew     迷你版gc，只关注new generation  
–gcnewcapacity迷你版gccapacity,只关注 new generation  
–gcold  
–gcoldcapacity  

–gcpermcapacity
  
–compiler 输出JIT编译器编译过的方法、耗时等信息  
–printcompilation 输出已经被JIT编译的方法  