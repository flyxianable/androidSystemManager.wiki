# 一、Android进程分类

## 1、前台进程

有组件正和用户进行交互的应用程序的进程，也称为Active进程。

如果一个进程满足以下任一条件，即视为前台进程：


（1）托管处于活动状态的Activity，也就是说，它们位于前台并对用户事件进行响应，此时的情形为响应了Activity中的onResume()生命周期方法，但没有响应onPause()。

（2）托管正在执行onReceive()方法处理事件程序的BroadcastReceiver。

（3）托管正在执行onStart()、onCreate()或onDestroy()事件处理程序的Service。

（4）托管正在运行且被标记为在前台运行的Service，即调用了该Service的startForeground()方法。

（5）托管某个Service，且该Service正绑定在用户正在交互的Activity的Service，即该Activity正处于活动状态。

**一句话总结：在前台的Activity、服务或者与前台Activity绑定的服务。**

## 2、可见进程

没有任何前台组件、但仍然会影响用户在屏幕上所见内容的进程。如果一个进程满足以下任一条件，即视为可见进程：

（1）托管不在前台、但仍对用户可见的Activity（已调用其onPause（）方法）。例如：如果前台Acitivty启动了一个对话框，或者启动了一个非全屏，亦或是一个透明的Activity，允许在其后显示上一个Activity，则可能会发生这种情况，这类Activity不在前台运行，也不能对用户事件作出反应。

（2）托管绑定到可见Activity的Service

（3）服务进程 

    含有以startService()方法启动的service。虽然该进程用户不直接可见，但是它们一般做一些用户关注的事情（如数据的上传与下载）。

（4）缓存/后台进程

   Activity实例，但是都不可见


