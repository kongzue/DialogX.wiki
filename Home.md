# 引入 DialogX

要在您的项目引入 DialogX，您需要在 app 的 build.gradle 文件中找到 `dependencies{}` 代码块，并在其中加入以下语句：

```
implementation 'com.kongzue.dialogx:DialogX:0.0.3'
```

然后 Sync 项目即可。

若有需要，也可以手动配置 Maven：

```xml
<dependency>
  <groupId>com.kongzue.dialogx</groupId>
  <artifactId>DialogX</artifactId>
  <version>0.0.3</version>
  <type>pom</type>
</dependency>
```

# 配置 DialogX

请在使用 DialogX 前，首先需要进行配置。

一般建议在 Application 的实现类中的 onCreate 方法中进行配置：

```java
//初始化
DialogX.init(this);
```

要进行额外设置，可参考如下代码：

```java
//开启调试模式，在部分情况下会使用 Log 输出日志信息
DialogX.DEBUGMODE = true;

//设置主题样式
DialogX.globalStyle = MaterialStyle.style();

//设置亮色/暗色（在启动下一个对话框时生效）
DialogX.globalTheme = DialogX.THEME.LIGHT;

//设置对话框最大宽度（单位为像素）
DialogX.dialogMaxWidth = 1920;

//设置 InputDialog 自动弹出键盘
DialogX.autoShowInputKeyboard = true;

//限制 PopTip 一次只显示一个实例（关闭后可以同时弹出多个 PopTip）
DialogX.onlyOnePopTip = true;
```

要使用开启组件的实时模糊效果（例如IOS主题），还需在 app 的 build.gradle 文件中找到`android{defaultConfig{...}}`代码块，在其中添加配置：

```
renderscriptTargetApi 21
renderscriptSupportModeEnabled true   
```

另外，因 DialogX 的实现方式限制，建议将 Activity 所使用的 theme 引用改为非自带 ActionBar 的主题，例如`Theme.AppCompat.Light.NoActionBar`，具体请修改默认项目资源`res/values/style.xml`或者新版本的 Android Studio 项目资源`res/values/themes/themes.xml`中的默认 Activity 主题的继承`parent`：

```
<resources xmlns:tools="http://schemas.android.com/tools">
    <!-- Base application theme. -->
    <style name="Theme.Test" parent="Theme.AppCompat.Light.NoActionBar">
        ...
    </style>
</resources>
```

配置完毕后就可以显示对话框了。
