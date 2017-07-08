以下是RePlugin组内经常遇到的问题，在此进行解答。以方便新人，避免踩坑。

敬请留意，请先进入GitHub官网查看相关的文档：
https://github.com/Qihoo360/RePlugin
https://github.com/Qihoo360/RePlugin/wiki

在此非常感谢RePlugin开源大家庭群中， @志鹏-深圳 @老王头 @Youloft-Coder @不知不觉 的热心贡献！

模板：

```markdown
#### Q：xxx

**A：xxx**
[Detail]

回答人：@xxx （GitHub上的帐号信息，或QQ昵称）
```
## RePlugin 基础原理问答

#### Q：为什么你们要采用“独立代码”方案？
**A：其实我们早在2013年就研究出“共享代码”（当时是修改android.jar）方案了**，大家可以反编译当年手机卫士的APK即可了解。但后来经过一年的尝试后发现：

* **最容易出现的，就是“插件间版本”导致的问题。**
 试想，无论是反射，还是走Binder，其实都要求“必须做Try-catch”才行，这样就“天然的”将版本情况考虑了进来。但“直接调用”则不需要*（例如你调用x.aa()方法，通常情况下，下意识里是不会想到做Try-Catch的）*。
  我们曾在2013年底时，**遇到过“主防”模块因重构而删除了一个类的方法，导致很多调用者“莫名其妙”的Crash掉。其原因就是没有做Try-Catch和版本判断。**此情此景，历历在目。
* 其次，就是ClassLoader共享时，需要求各插件不能有“重复的包名和类名”，否则会出现强制类型转换问题。大家可以看到，2013年的卫士APK里面的插件，其“类名”都带上了插件前缀，就是为了防止这个情况的出现。
* 再次，就是Hook点了。

当然，和“共享资源”方案不同的是，代码共享方案不涉及到“ROM适配”情况，所以，在Hook点上稳定性还是可以的。如果大家对这个问题的呼声很高，我们会考虑在未来加入进来（但不会采用2013年那种“自动修改android.jar”的方法，确实太……）。

回答人：@张炅轩


#### Q：为什么你们要采用“独立资源”方案？
**A：其实我们早在2013年就研究出“共享资源”（修改Aapt）方案，当时是联合台湾团队一起搞的。大家可以反编译当年手机卫士的APK即可了解。**但后来经过一年的尝试后发现：

* **机型适配，机型适配，机型适配！**
 这个和RePlugin核心诉求——稳定是第一要义，是背离的。我们肯定不能做这个，即便当时看起来依然稳定。
* 当我们插件数量达到20多个时，会发现**随着插件的增多，“资源分区ID”会越来越难管控**，这对我们来说，也是一种挑战。

不同于“共享代码”方案，**RePlugin是不会计划支持共享资源方案的**，因为我们不想修改RePlugin的主打说明（1 Hook点，0 Binder Hook，无需厂商适配）。但我们会尽可能提供方便的办法，让开发者们可以“调用一些API”即可获取插件的资源，相对来讲，稳定又比较方便。

回答人：@张炅轩

## RePlugin 接入和类库开发解惑

#### Q：为什么我的插件时出现：Caused by: java.lang.IllegalStateException: You need to use a Theme.AppCompat theme (or descendant) with this activity.
**A：有两种方法如下：**
* 在Mainifest中将主题定义到Activity上。这样可以应用到插件本身的样式[推荐]

> 改了之后一定要删除宿主应用重新安装哟(因为很可能缓存原因让你还以为有问题)。近期版本将解决“同版本覆盖”问题。

*  在宿主的build.gradle中加入
```groovy
	repluginHostConfig {
		useAppCompat = true
	}
```
***注意一定要清空缓存 直接删除module下面的build文件夹***

回答人：@Coder

#### Q：Clone了项目后如何使用本地的Gradle插件而不是使用jcenter托管的呢
**A：需要遵循这两个步骤：**
1. 首先你需要将host-gradle/plugin-gradle打开然后执行publishToMavenLocal来进行将你需要使用的插件发布到Maven本地仓库中
2. 在你需要使用本地插件的项目根目录的build.gradle加入如下配置

![MavenLocal](https://qqadapt.qpic.cn/txdocpic/0/a3d234f63e5ba16f6334c7f9f656055f/0)

如果这样操作之后还是没有能使用到本地的插件则需要检查在你相应gradle工程中的版本配置是否与你使用的一致，参考文章 ：http://note.youdao.com/share/?id=61c0f27494c5a466a40642829da2938c&type=note#/

回答人：@Coder

## RePlugin 插件管理解惑

#### Q：内置插件可否按需选择是否默认加载呢？
**A：只要放入了assets/plugins中的*.jar是不支持按需加载的**，如果你真的需要按需加载的话也是可以如下操作的：
1. 将你需要按需加载的插件放入assets的其它目录中这样gradle就不会生成相关的内置插件信息
2. 释放你的插件到一个磁盘目录
3. 调用Replugin.install(path)方法来进行安装调用即可实现

回答人：@Coder

#### Q：插件怎么与宿主之间代码共享
A：由于独立ClassLoader的原因，本身是不支持不同ClassLoader之间共享代码的，但是RePlugin还是以另一种方式提供了这种可能，但也有一些限制

先说限制：
* 插件中不能有与宿主相同的类(Android系统的除外，但是Support包不算)

再说实现方式：
1. 宿主中有相应的实现代码将其制作为jar
2. 在插件中以provided的方式依赖这个jar（目的是为了骗过编译器）
3. 在宿中打开UseHostClassIfNotFound

回答人：@Coder

#### Q : 如何监听安装事件
**A : 如图。也可参考最新的Sample工程。**

![EventCallbacks](https://qqadapt.qpic.cn/txdocpic/0/0c6025a6ada89d4af6bdfa20a9910399/0)

回答人 : @志鹏-深圳

#### Q : 如何判断插件的各种 Activity 被成功替换成 PluginXXXActivity
**A : 如图~**

![EventCallbacks](https://qqadapt.qpic.cn/txdocpic/0/0e977730fa1eefd11edcd108e0dfef92/0)

在继承AppCompatActivity的类中打印父类名，如果替换成功，上图会显示 PluginAppCompatActivity。这算是一个小技巧，更多的可以查看 Gradle Console的输出日志。

回答人 : @志鹏-深圳
