加载单独的jar包
在项目底下添加libs目录,将jar包仍进libs目录

build.gradle配置如下:

dependencies { compile files('lib/ojdbc-14.jar')}
 

加载某个目录的jar包
在自己的 Gradle 项目里建立一个名为 libs （这个名字可以自己定义，不一定非要叫这个名字）的文件夹，把自己本地的 jar 包拷贝到这个文件夹中。

build.gradle配置如下:

dependencies { compile fileTree(dir:'libs',include:['*.jar'])}
--------------------- 
作者：RoyalRay 
来源：CSDN 
原文：https://blog.csdn.net/qq_31945977/article/details/81778044 
版权声明：本文为博主原创文章，转载请附上博文链接！