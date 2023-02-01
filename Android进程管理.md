# 一、Android进程分类

https://blog.csdn.net/zhongshujunqia/article/details/72458271

## 1、前台进程

有组件正和用户进行交互的应用程序的进程，也称为Active进程。

如果一个进程满足以下任一条件，即视为前台进程：


（1）屏幕顶层运行Activity（处于onResume()状态），用户正与之交互

（2）BroadcastReceiver正在执行onReceive()方法

（3）有Service在其回调方法（onCreate()、onStart()、onDestroy()）中正在执行代码

（4）正在运行且被标记为在前台运行的Service，即调用了该Service的startForeground()方法。

（5）托管某个Service，且该Service正绑定在用户正在交互的Activity的Service，即该Activity正处于活动状态。

**一句话总结：在前台的Activity、服务或者与前台Activity绑定的服务。**

## 2、可见进程

没有任何前台组件、但仍然会影响用户在屏幕上所见内容的进程。如果一个进程满足以下任一条件，即视为可见进程：

（1）屏幕上显示Activity，但不可操作（处于onPause()状态）

（2）托管绑定到可见Activity的Service

## 3、服务进程 

    含有以startService()方法启动的service。虽然该进程用户不直接可见，但是它们一般做一些用户关注的事情（如数据的上传与下载）。

## 4、缓存/后台进程

   Activity实例，但是都不可见


