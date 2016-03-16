JMap用来产生当前内存使用情况的快照。  
当出现out of memory 错误或者频繁发生GC的情况时，应该考虑用Jmap来分析内存，发现内存泄露问题  
我们先来看一下它的帮助  
daisydeMacBook-Air:~ daisy$ jmap -help  
Usage:  
    jmap [option] <pid>
        (to connect to running process)  
    jmap [option] <executable <core>
        (to connect to a core file)  
    jmap [option] [server_id@]<remote server IP or hostname>
        (to connect to remote debug server)   

where <option> is one of:  
    <none>               to print same info as Solaris pmap  
    -heap                to print java heap summary  
    -histo[:live]        to print histogram of java object heap; if the "live"
                         suboption is specified, only count live objects  
    -clstats             to print class loader statistics  
    -finalizerinfo       to print information on objects awaiting finalization  
    -dump:<dump-options> to dump java heap in hprof binary format  
                         dump-options:
                           live         dump only live objects; if not specified,
                                        all objects in the heap are dumped.
                           format=b     binary format
                           file=<file>  dump heap to <file>
                         Example: jmap -dump:live,format=b,file=heap.bin <pid>
    -F                   force. Use with -dump:<dump-options> <pid> or -histo
                         to force a heap dump or histogram when <pid> does not
                         respond. The "live" suboption is not supported
                         in this mode.  
    -h | -help           to print this help message  
    -J<flag>             to pass <flag> directly to the runtime system  

下面我们通过实例来来了解这些参数的作用，