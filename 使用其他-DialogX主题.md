# 使用其他 DialogX主题

![使用其他 DialogX主题](https://github.com/kongzue/DialogX/raw/master/readme/allstyle.png)

除了默认自带的 Material 主题实现外，用户还可以选择引入其他主题。

每一种主题自带亮色/暗色模式，可以通过 DialogX 的亮暗色设置属性进行切换，切换后打开下一个时生效。

## iOS主题样式

![iOS主题](https://github.com/kongzue/DialogX/raw/master/readme/style_ios.png)

## Kongzue主题样式

![iOS主题](https://github.com/kongzue/DialogX/raw/master/readme/style_kongzue.png)

## MIUI主题样式

![iOS主题](https://github.com/kongzue/DialogX/raw/master/readme/style_miui.png)

## 使用方法

请前往 [Release页面](https://github.com/kongzue/DialogX/releases/)  下载需要的主题对应的 aar 包，例如 IOS 主题扩展包 DialogXIOSStyle-release.aar

进入项目的 `app/libs` 目录，将下载好的主题包 aar 文件拷贝进去，如下图所示：

![引入主题包](https://github.com/kongzue/DialogX/raw/master/readme/addstyle.png)

进入项目 app 的 `build.gradle`文件，并加入如下语句：

```
repositories{
    flatDir {
        dirs 'libs'
    }
}
dependencies {
	//添加对应的包文件，可根据需要选择
    implementation(name: 'DialogXIOSStyle-release', ext: 'aar')
    implementation(name: 'DialogXKongzueStyle-release', ext: 'aar')
    implementation(name: 'DialogXMIUIStyle-release', ext: 'aar')
    
    ...
}
```

Sync Gradle 即可，然后在代码中进行 DialogX 设置，一般我们建议放在 Application 的 `onCreate` 方法中使用：

```java
//设置为IOS主题
DialogX.globalStyle = IOSStyle.style();

//设置为Kongzue主题
DialogX.globalStyle = KongzueStyle.style();

//设置为MIUI主题
DialogX.globalStyle = MIUIStyle.style();
```

启动对话框，就可以看到对应样式了。