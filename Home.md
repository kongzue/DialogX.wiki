# 引入 DialogX

要在您的项目引入 DialogX，您需要在 app 的 build.gradle 文件中找到 `dependencies{}` 代码块，并在其中加入以下语句：

```
implementation 'com.kongzue.dialogx:DialogX:0.0.24'
```

然后 Sync 项目即可。

若有需要，也可以手动配置 Maven：

```xml
<dependency>
  <groupId>com.kongzue.dialogx</groupId>
  <artifactId>DialogX</artifactId>
  <version>0.0.24</version>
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

另外，因 DialogX 的实现方式限制，建议将 Activity 所使用的 theme 引用改为非自带 ActionBar 的主题，例如`Theme.AppCompat.Light.NoActionBar`，具体请修改默认项目资源`res/values/style.xml`或者新版本的 Android Studio 项目资源`res/values/themes/themes.xml`中的默认 Activity 主题的继承`parent`：

```
<resources xmlns:tools="http://schemas.android.com/tools">
    <!-- Base application theme. -->
    <style name="Theme.Test" parent="Theme.AppCompat.Light.NoActionBar">
        ...
    </style>
</resources>
```

若您使用的是新版本 Android Studio 构建的项目，默认主题为`Theme.MaterialComponents.DayNight.DarkActionBar`则可以改为`Theme.MaterialComponents.DayNight.NoActionBar`。

另外建议启用沉浸式，DialogX 的输入法弹出方式依赖于“安全区”的判断，启用沉浸式可以有效帮助 DialogX 获取“安全区”相关参数，这个过程是自动的。

```
Window window = getWindow();
View decorView = window.getDecorView();
int option = View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN | View.SYSTEM_UI_FLAG_LAYOUT_STABLE;
decorView.setSystemUiVisibility(option);
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP) {
    window.addFlags(WindowManager.LayoutParams.FLAG_DRAWS_SYSTEM_BAR_BACKGROUNDS);
    window.setStatusBarColor(Color.TRANSPARENT);
}
```
如果有其他适配方案也可以使用，本项目 Demo 采用的是 [BaseFramework](https://github.com/kongzue/BaseFramework) 自带的适配方案。

配置完毕后就可以显示对话框了。

## 模糊效果

要使用开启组件的实时模糊效果（例如IOS主题），还需在 app 的 build.gradle 文件中找到`android{defaultConfig{...}}`代码块，在其中添加配置：

```
renderscriptTargetApi 21
renderscriptSupportModeEnabled true   
```

## 额外配置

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

//设置对话框默认按钮文本字体样式
DialogX.buttonTextInfo = (TextInfo);

//设置对话框默认确定按钮文字样式
DialogX.okButtonTextInfo = (TextInfo);

//设置对话框默认标题文字样式
DialogX.titleTextInfo = (TextInfo);

//设置对话框默认内容文字样式
DialogX.messageTextInfo = (TextInfo);

//设置默认 WaitDialog 和 TipDialog 文字样式
DialogX.tipTextInfo = (TextInfo);

//设置默认输入框文字样式
DialogX.inputInfo = (InputInfo);

//设置默认底部菜单、对话框的标题文字样式
DialogX.menuTitleInfo = (TextInfo);

//设置默认底部菜单文本样式
DialogX.menuTextInfo = (TextInfo);

//设置默认对话框背景颜色（值为ColorInt，为-1不生效）
DialogX.backgroundColor = Color.WHITE;

//设置默认对话框默认是否可以点击外围遮罩区域或返回键关闭，此开关不影响提示框（TipDialog）以及等待框（TipDialog）
DialogX.cancelable = true;

//设置默认提示框及等待框（WaitDialog、TipDialog）默认是否可以关闭
DialogX.cancelableTipDialog = false;

//设置默认取消按钮文本文字，影响 BottomDialog
DialogX.cancelButtonText = (String);

//设置默认 PopTip 文本样式
DialogX.popTextInfo = (TextInfo);

//设置全局 Dialog 生命周期监听器
DialogX.dialogLifeCycleListener = (DialogLifecycleCallback);

//设置 TipDialog 和 WaitDialog 明暗风格，不设置则默认根据 globalTheme 定义
DialogX.tipTheme = (THEME);

//默认 TipDialog 和 WaitDialog 背景颜色（值为 ColorInt，为-1不生效）
DialogX.tipBackgroundColor = (ColorInt)

/**
 * 重写 TipDialog 和 WaitDialog 进度动画颜色，
 * 注意此属性为覆盖性质，即设置此值将替换提示框原本的进度动画的颜色，包括亮暗色切换的颜色变化也将被替代
 * （值为 ColorInt，为-1不生效）
 */
DialogX.tipBackgroundColor = (ColorInt)
```

### 备注

TextInfo 用于存储基础文本样式设置，其包含一系列属性和响应的 get/set 方法，例如方法解释如下：

| 属性      | 解释                                                         | 默认值 |
| --------- | ------------------------------------------------------------ | ------ |
| fontSize  | 字号大小，值为-1时使用默认样式，单位：dp                     | -1     |
| gravity   | 对齐方式，值为-1时使用默认样式，取值可使用`Gravity.CENTER`等对齐方式 | -1     |
| fontColor | 文字颜色，值为1时使用默认样式，取值可以用Color.rgb(r,g,b)等方式获取 | 1      |
| bold      | 是否粗体                                                     | false  |

InputInfo 用于提供输入内容的自定义设置，其包含一系列属性和响应的 get/set 方法，例如方法解释如下：

| 属性          | 解释                                            | 默认值     |
| ------------- | ----------------------------------------------- | ---------- |
| MAX_LENGTH    | 最大长度,-1不生效                               | -1         |
| inputType     | 自定义输入类型，类型详见 android.text.InputType |            |
| textInfo      | 默认字体样式                                    | (TextInfo) |
| multipleLines | 是否支持多行                                    | false      |
| selectAllText | 默认选中所有文字（便于修改）                    | false      |

### 混淆配置
```
-keep class com.kongzue.dialogx.** { *; }
-dontwarn com.kongzue.dialogx.**

# 额外的，建议将 android.view 也列入 keep 范围：
-keep class android.view.** { *; }

# 若启用模糊效果，请增加如下配置：
-dontwarn androidx.renderscript.**
-keep public class androidx.renderscript.** { *; }
```
