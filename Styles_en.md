🌐 View [简体中文文档](https://github.com/kongzue/DialogX/wiki/%E4%BD%BF%E7%94%A8%E5%85%B6%E4%BB%96-DialogX%E4%B8%BB%E9%A2%98) | [繁體中文文檔](https://github.com/kongzue/DialogX/wiki/Styles_tc)

# 👔 Using Other DialogX Themes

![Using Other DialogX Themes](https://github.com/kongzue/DialogX/raw/master/readme/allstyle.png)

In addition to the default Material theme, users can choose to introduce other themes.

Each theme comes with light/dark modes, which can be switched through DialogX's light and dark mode setting properties. The change takes effect when the next dialog opens.

## iOS Theme Style

![iOS Theme](https://github.com/kongzue/DialogX/raw/master/readme/style_ios.png)

## Kongzue Theme Style

![Kongzue Theme](https://github.com/kongzue/DialogX/raw/master/readme/style_kongzue.png)

## MIUI Theme Style

![MIUI Theme](https://github.com/kongzue/DialogX/raw/master/readme/style_miui.png)

# How to Use

**Choose one of the following four methods.**

### Method 1: Using MavenCentral Source

<div>
Latest Version:
<a href="https://central.sonatype.dev/artifact/com.kongzue.dialogx/DialogX/0.0.48"><img src="https://img.shields.io/maven-central/v/com.kongzue.dialogx/DialogX" alt="DialogX Release"></a></div>


1) In the project's build.gradle file, find the `allprojects{}` block and add the following code:

```gradle
allprojects {
    repositories {
        google()
        mavenCentral()      // Add mavenCentral repository
    }
}
```

⚠️Note: For projects created using Android Studio Arctic Fox, you need to go to settings.gradle to add the above jitpack repository configuration.

2) In the app's build.gradle file, find the `dependencies{}` block, and add the following statement:

```gradle
// Please modify to use the latest version of DialogX
def dialogx_version = "0.0.49"
// Add corresponding package files as needed, please keep the dialogx_version version number consistent with the DialogX main library you are using
implementation "com.kongzue.dialogx.style:DialogXIOSStyle:${dialogx_version}"
implementation "com.kongzue.dialogx.style:DialogXKongzueStyle:${dialogx_version}"
implementation "com.kongzue.dialogx.style:DialogXMIUIStyle:${dialogx_version}"
implementation "com.kongzue.dialogx.style:DialogXMaterialYouStyle:${dialogx_version}"
```

### Method 2: Using jitPack Source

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

2) In the app's build.gradle file, find the `dependencies{}` block, and add the following statement:

```gradle
// Please modify to use the latest version of DialogX
def dialogx_version = "0.0.49"
// Add corresponding package files as needed, please keep the dialogx_version version number consistent with the DialogX main library you are using
implementation "com.github.kongzue.DialogX:DialogXIOSStyle:${dialogx_version}"
implementation "com.github.kongzue.DialogX:DialogXKongzueStyle:${dialogx_version}"
implementation "com.github.kongzue.DialogX:DialogXMIUIStyle:${dialogx_version}"
implementation "com.github.kongzue.DialogX:DialogXMaterialYou:${dialogx_version}"
```

### Method 3: Using jCenter Source

⚠️Warning: jCenter has ceased operations!

1) In the project's build.gradle file, find the `allprojects{}` block and add the following code:

```gradle
allprojects {
    repositories {
        google()
        jcenter()
        maven{
            url 'https://dl.bintray.com/myzchh/maven'
        }
    }
}
```

2) In the app's build.gradle file, find the `dependencies{}` block, and add the following statement:

```gradle
dependencies {
    // Add corresponding package files as needed
    implementation 'com.github.kongzue.DialogX:DialogXIOSStyle:latest.release'
    implementation 'com.github.kongzue.DialogX:DialogXKongzueStyle:latest.release'
    implementation 'com.github.kongzue.DialogX

:DialogXMIUIStyle:latest.release'
    implementation 'com.github.kongzue.DialogX:DialogXMaterialYou:latest.release'
    ...
}
```

### Method 4: Directly Importing AAR Theme Packages

Please visit the [Release](https://github.com/kongzue/DialogX/releases) page to download AAR package files for the needed theme and version.

1) Place the AAR in the libs directory.

2) Add the following code in the Module's build.gradle:

```gradle
repositories{
    flatDir {
        dirs 'libs'
    }
}

implementation(name: 'AAR file name', ext: 'aar')
```

### Usage

Sync Gradle, and then set DialogX in the code. Generally, we recommend placing it in the `onCreate` method of the Application:

```java
// Set to IOS theme
DialogX.globalStyle = new IOSStyle();

// Set to Kongzue theme
DialogX.globalStyle = new KongzueStyle();

// Set to MIUI theme
DialogX.globalStyle = new MIUIStyle();

// Set to MaterialYou theme
DialogX.globalStyle = new MaterialYouStyle();
```

Launch the dialog, and you can see the corresponding style.