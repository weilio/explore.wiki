
1. 当Android应用启动的时候，最先启动的是Splash 还是 Application?

最先启动APPLICATION.

2. 每个App运行时只能创建一个Application 还是可以创建多个？

创建一个

3. Application的生命周期？

整个app生命周期

4. Application常见的方法？

oncreate  onattach  onterminate onlowmemory ontrimmemmory  registerActivityLifecycleCallbacks unregisterActivityLifecycleCallbacks

5. Application的作用 应用场景？

全局初始化 toast等需要用到context的时候为了避免内存泄漏，用全局的context, 监听activity , leakcanary blogcanary用的都是这种方式。

6. 查看当前页面命令
adb shell dump activity | grep "mFocusedActity"

