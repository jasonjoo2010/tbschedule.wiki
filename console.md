# tbschedule 控制台

## 简介

控制台是对schedule任务和配置进行管理的工具，一般可自己在本地配置启动一个控制台，即可配置和连接不同入口进行调度管理。

## ide运行方式
```
git clone git@github.yoloho.com:dop/tbschedule.git
```
在ide（以eclipse为例）导入tbschedule项目（含两个子项目）  
按正常的方式来新建调试Server并运行即可  

## war包
### 直接下载
[tbschedule-console-3.3.4.0.war.zip](https://github.com/jasonjoo2010/tbschedule/files/2720504/tbschedule-console-3.3.4.0.war.zip)

### 或自行编译
```
git clone git@github.yoloho.com:dop/tbschedule.git
cd tbschedule
mvn compile package -DskipTests
cd tbschedule-console/target/
ls -l tbschedule-console-3.3.3.2.war
-rw-r--r--  1 hblzxsj  staff  6578359 Mar 15 12:31 tbschedule-console-3.3.4.0.war
```

## tomcat一键运行包
下载[19999.zip](https://github.com/jasonjoo2010/tbschedule/files/2720529/19999.zip)
执行  
```
tar zxf 19999.tar.gz
cd 19999
bin/startup.sh
```

之后可通过 http://127.0.0.1:19999/schedule/index.jsp?manager=true 来访问

# 控制台配置

通过Zookeeper连接配置可灵活连接不同的schedule配置入口。  
注意，同时只能对一个入口进行访问和管理工作。  
配置可以方便地导出，也可以方便地导入（导出的txt文本粘贴）