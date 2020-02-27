https://blog.csdn.net/MAIMIHO/article/details/93983239

File | Settings | Build, Execution, Deployment | Build Tools | Gradle
如图添加
-Dfile.encoding=utf-8

![](https://img-blog.csdnimg.cn/20190628120830277.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L01BSU1JSE8=,size_16,color_FFFFFF,t_70)
idea 更新到2019.2.3没有这个选项。 可以点击 help->edit custom vm options 然后加上 -Dfile.encoding=utf-8 重启一下就好了。