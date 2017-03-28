[Wget](http://gnuwin32.sourceforge.net/packages/wget.htm) for Windows. Binaries   Zip

wget err:
[Error: stderr maxBuffer exceeded.]
---


[说说Node.js child_process模块中的spawn和exec方法](http://www.html-js.com/article/1961)

child_process.spawn方法是**“异步中的异步”**  
意思是在子进程开始执行时，它就开始从一个流总将数据从子进程返回给Node。

child_process.exec方法是**“同步中的异步”**，  
意思是尽管exec是异步的，它一定要等到子进程运行结束以后然后一次性返回所有的buffer数据。如果exec的buffer体积设置的不够大，它将会以一个“maxBuffer exceeded”错误失败告终。


child_process.exec方法会从子进程中返回一个完整的buffer。默认情况下，这个buffer的大小应该是**200k**。如果子进程返回的数据大小超过了200k，程序将会崩溃，同时显示错误信息“Error：maxBuffer exceeded”。你可以通过在exec的可选项中设置一个更大的buffer体积来解决这个问题，但是你不应该这样做，因为exec本来就不是用来返回很多数据的方法。对于有很多数据返回的情况

当你想要从子进程返回大量数据时使用spawn，
如果只是返回简单的状态信息，那么使用exec。