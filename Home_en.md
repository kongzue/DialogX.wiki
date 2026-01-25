🌐 View [简体中文文档](https://github.com/kongzue/DialogX/wiki/home) | [繁體中文文檔](https://github.com/kongzue/DialogX/wiki/home_tc)

# 🏠 Introducing DialogX

Please choose one of the following two sources to import the project.

### MavenCentral Source

<div>
Latest Version:
<a href="https://central.sonatype.dev/artifact/com.kongzue.dialogx/DialogX/0.0.49"><img src="https://img.shields.io/maven-central/v/com.kongzue.dialogx/DialogX" alt="DialogX Release"></a></div>

1) In the project's build.gradle file, find the `allprojects{}` block and add the following code:

```gradle
allprojects {
    repositories {
        google()
        jcenter()
        mavenCentral()      // Add mavenCentral repository
    }
}
```

⚠️ Please note, for projects created with Android Studio Arctic Fox, you need to go to settings.gradle and add the above mavenCentral repository configuration.

2) In the app's build.gradle file, find the `dependencies{}` block and add the following statement:

```gradle
def dialogx_version = "0.0.49"
implementation "com.kongzue.dialogx:DialogX:${dialogx_version}"
```

### Jitpack Source

<div>
<b>Latest Version:</b>
<a href="https://jitpack.io/#kongzue/DialogX">
<img src="https://jitpack.io/v/kongzue/DialogX.svg" alt="Jitpack.io">
</a> 
</div>

1) In the project's build.gradle file, find the `allprojects{}` block and add the following code:

```gradle
allprojects {
    repositories {
        google()
        jcenter()
        maven { url 'https://jitpack.io' }      // Add jitPack Maven repository
    }
}
```

2) In the app's build.gradle file, find the `dependencies{}` block and add the following statement:

```gradle
// Please replace dialogx_version with the latest version
def dialogx_version = "0.0.49"
implementation "com.github.kongzue.DialogX:DialogX:${dialogx_version}"
```

From version 0.0.43.beta8, the minimum API compatibility version has been lowered to 19. However, please note that some effects, such as icon tinting in the bottom menu dialog, cannot be used when it is lower than 21.

Beginners can refer to this article for instructions on how to integrate DialogX: [【Beginner Tutorial】Step-by-Step Guide to Integrate DialogX into Your Project](https://github.com/kongzue/DialogX/wiki/%E3%80%90%E6%96%B0%E6%89%8B%E6%95%99%E7%A8%8B%E3%80%91%E6%89%8B%E6%8A%8A%E6%89%8B%E6%95%99%E4%BD%A0%E5%A6%82%E4%BD%95%E5%BC%95%E5%85%A5DialogX%E5%88%B0%E8%87%AA%E5%B7%B1%E7%9A%84%E9%A1%B9%E7%9B%AE%E9%87%8C%E4%BD%BF%E7%94%A8)

# Configuring DialogX

Before using DialogX, it must first be configured.

It is generally recommended to configure it in the onCreate method of the Application's implementation class:

```java
// Initialization
DialogX.init(this);
```

Once configured, you can display dialog boxes.

## Blur Effect

To use the real-time blur effect of components (such as the IOS theme), you also need to find the `android{defaultConfig{...}}` block in the app's build.gradle file and add the following configuration:

```gradle
renderscriptTargetApi 21
renderscriptSupportModeEnabled true   
```

## Additional Configuration

For additional settings, refer to the following code:

```java
// Enable debug mode, in some cases logs will be output using Log
DialogX.DEBUGMODE = true;

// Set theme style
DialogX.globalStyle = MaterialStyle.style();

// Set light/dark theme (effective when launching the next dialog)
DialogX.globalTheme = DialogX.THEME.LIGHT;

// Set the maximum width of the dialog box (in pixels)
DialogX.dialogMaxWidth = 1920;

// Set InputDialog to automatically pop up the keyboard
DialogX.autoShowInputKeyboard = true;

// Limit PopTip to display only one instance at a time (multiple PopTips can pop up simultaneously after closing)
DialogX.onlyOnePopTip = true;

// Set the default button text style for dialog boxes
DialogX.buttonTextInfo = (TextInfo);

// Set the default OK button text style for dialog boxes


DialogX.okButtonTextInfo = (TextInfo);

// Set the default title text style for dialog boxes
DialogX.titleTextInfo = (TextInfo);

// Set the default content text style for dialog boxes
DialogX.messageTextInfo = (TextInfo);

// Set the default text style for WaitDialog and TipDialog
DialogX.tipTextInfo = (TextInfo);

// Set the default text style for the input box
DialogX.inputInfo = (InputInfo);

// Set the default title text style for bottom menus and dialog boxes
DialogX.menuTitleInfo = (TextInfo);

// Set the default text style for bottom menus
DialogX.menuTextInfo = (TextInfo);

// Set the default background color for dialog boxes (value is ColorInt, -1 is ineffective)
DialogX.backgroundColor = Color.WHITE;

// Set whether the dialog box can be closed by clicking the outer mask area or the back button by default, this switch does not affect the tip box (TipDialog) and the waiting box (TipDialog)
DialogX.cancelable = true;

// Set whether the default tip box and waiting box (WaitDialog, TipDialog) can be closed
DialogX.cancelableTipDialog = false;

// Set the default text for the cancel button, affecting BottomDialog
DialogX.cancelButtonText = (CharSequence);

// Set the default text style for PopTip
DialogX.popTextInfo = (TextInfo);

// Set the global Dialog lifecycle listener
DialogX.dialogLifeCycleListener = (DialogLifecycleCallback);

// Set the light and dark style for TipDialog and WaitDialog, if not set, it will default according to globalTheme
DialogX.tipTheme = (THEME);

// Default background color for TipDialog and WaitDialog (value is ColorInt, -1 is ineffective)
DialogX.tipBackgroundColor = (ColorInt)

// Enable immersive adaptation
DialogX.enableImmersiveMode = true;

// ignore unsafe insets on left and right sides (to deal with the problem of margins on the left side of the dialog when some activities are displayed horizontally on devices with a bangs screen)
DialogX.ignoreUnsafeInsetsHorizontal = false;

/**
 * Override the progress animation color of TipDialog and WaitDialog,
 * Note that this property is of overriding nature, that is, setting this value will replace the original progress animation color of the tip box, including the color changes in the light and dark color switch
 * (value is ColorInt, -1 is ineffective)
 */
DialogX.tipProgressColor = (ColorInt)

/**
 * Set the navigation bar background color for BottomDialog
 */
DialogX.bottomDialogNavbarColor = Color.TRANSPARENT;

// Automatically execute on the main thread
DialogX.autoRunOnUIThread = true;

// Use haptic feedback (affects WaitDialog, TipDialog)
DialogX.useHaptic = true;

// Default message dialog title text
DialogX.defaultMessageDialogTitleText = (CharSequence);

// Default WaitDialog text
DialogX.defaultWaitDialogWaitingText = (CharSequence); 

// Default text for success TipDialog
DialogX.defaultTipDialogSuccessText = (CharSequence);

// Default text of the error TipDialog
DialogX.defaultTipDialogErrorText = (CharSequence); 

// Default text of the warning TipDialog
DialogX.defaultTipDialogWarningText = (CharSequence);

// Automatically reclaim memory when destroying dialogs
DialogX.autoGC = (boolean);
```

The theme style (DialogX.globalStyle) by default only comes with Material.style(). You can also import other themes. DialogX adopts a modular design, so you need to additionally import the theme package to use it.

[View other themes here](https://github.com/kongzue/DialogX/wiki/%E4%BD%BF%E7%94%A8%E5%85%B6%E4%BB%96-DialogX%E4%B8%BB%E9%A2%98) or [see how to customize themes](https://github.com/kongzue/DialogX/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89-DialogX-%E4%B8%BB%E9%A2%98)

Light and dark theme settings allow you to specify whether DialogX displays in light or dark effects. The meanings of the values are as follows:

| Attribute | Explanation                      |
| --------- | -------------------------------- |
| LIGHT     | 🌕 Force light mode              |
| DARK      | 🌑 Force dark mode               |
| AUTO      | 🌗 Automatic, changes based on the device's light and dark setting |

Please note, when using AUTO, and the dialog box has already started, if the user switches the system theme, the dialog box may restart (flicker). However, this will not lose the content and data of the dialog box. For example, if a user has entered a string of text in an InputDialog input box, this text will still be displayed in the input box after the dialog box restarts. If you have customized the layout of the dialog box, the state of these layouts will not change, but the dialog box lifecycle listener may reset, which means you may receive an additional onDismiss and onShow event trigger.

### Remarks

TextInfo is used to store basic text style settings, including a series of attributes and corresponding get/set methods. For example, the methods are explained as follows:

| Attribute  | Explanation                                                   | Default Value |
| ---------- | ------------------------------------------------------------- | ------------- |
| fontSize   | Font size, use default style when the value is -1, unit: dp   | -1            |
| gravity    | Alignment, use default style when the value is -1, can use alignment methods like `Gravity.CENTER` | -1            |
| fontColor  | Text color, use default style when the value is 1, can obtain values using methods like Color.rgb(r,g,b) | 1             |
| bold       | Whether bold                                                  | false         |

InputInfo is used to provide custom settings for input content, including a series of attributes and corresponding get/set methods. For example, the methods are explained as follows:

| Attribute     | Explanation                                      | Default Value |
| ------------- | ------------------------------------------------ | ------------- |
| MAX_LENGTH    | Maximum length, -1 means no effect               | -1            |
| inputType     | Custom input type, see android.text.InputType for types |               |
| textInfo      | Default font style                               | (TextInfo)    |
| multipleLines | Support for multiple lines                       | false         |
| selectAllText | Default select all text (for easy modification) | false         |

### Proguard Configuration

```
-keep class com.kongzue.dialogx.** { *; }
-dontwarn com.kongzue.dialogx.**

# Additionally, it's recommended to include android.view in the keep scope:
-keep class android.view.** { *; }

# If using blur effects, add the following configuration:
-dontwarn androidx.renderscript.**
-keep public class androidx.renderscript.** { *; }

# Preventing OnBindingView Bug Confusion
-keep class com.kongzue.dialogx.interfaces.OnBindingView
-keep class * extends com.kongzue.dialogx.interfaces.OnBindingView
```

### Dependencies

DialogX depends on some other components to implement specific functionalities. Please check the following list to ensure your app has and meets the dependency requirements:

1. androidx.appcompat component version 1.2.0 or above:

```gradle
implementation 'androidx.appcompat:appcompat:1.2.0'
```

2. Real-time blur effect of the iOS theme depends on RenderScript. If you want to use the blur effect, please refer to the [Blur Effect](https://github.com/kongzue/DialogX/wiki#%E6%A8%A1%E7%B3%8A%E6%95%88%E6%9E%9C) section for configuration.
3. Material You theme requires material component version 1.3.0 or above:

```
implementation 'com.google.android.material:material:1.3.0'
```

## Common Issues

If you encounter some problems or don't achieve the expected effects, please try the following steps:

1. Download the [Demo program](https://github.com/kongzue/DialogX#demo) from the [DialogX main repository page](https://github.com/kongzue/DialogX) and try running it. If it behaves abnormally on your device, please [submit an Issue](https://github.com/kongzue/DialogX/issues) and specify the device model and system version. If it works normally, proceed to step 2.

2. Check the [Common Issues](https://github.com/kongzue/DialogX/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98) to see if your issue has been explained and follow the suggestions.

3. If the above methods don't help, please [submit an Issue](https://github.com/kongzue/DialogX/issues) explaining the problem and how to reproduce it, or you can join the group and discuss with me directly: [590498789](https://jq.qq.com/?_wv=1027&k=GUZToduM)

<div align=center><img src="https://github.com/kongzue/DialogX/raw/master/readme/feedback_qq_qrcode.png" alt="Feedback on DialogX" width="250" height="250" /></div>

## Advanced Extension Usage

DialogX also provides many APIs to enrich usage and extend functionality. To learn about these APIs, please visit [《Advanced Extension Usage》](https://github.com/kongzue/DialogX/wiki/%E9%AB%98%E9%98%B6%E6%89%A9%E5%B1%95%E7%94%A8%E6%B3%95).

