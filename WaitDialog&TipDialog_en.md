🌐 View [简体中文文档](https://github.com/kongzue/DialogX/wiki/%E7%AD%89%E5%BE%85%E6%A1%86-WaitDialog-%E5%92%8C%E6%8F%90%E7%A4%BA%E6%A1%86-TipDialog) | [繁體中文文檔](https://github.com/kongzue/DialogX/wiki/WaitDialog&TipDialog_tc)

# ⌛ WaitDialog and TipDialog

![WaitDialog and TipDialog](https://github.com/kongzue/DialogX/raw/master/readme/waitdialog.png)

A blocking wait dialog that displays basic circular waiting animations and progress display animations. It is a singleton, meaning the transition from the wait state (WaitDialog) to the tip state (TipDialog) is seamless. You can freely choose to display success/warning/error messages after the wait is over, with seamless animation transitions.

Please note, the background of WaitDialog and TipDialog is opposite to light/dark mode, to stand out.

## Displaying a Simple Wait Dialog

Use the following code to display a wait dialog:

```java
WaitDialog.show("Please Wait!");
```

It can even be launched directly if the global default wait prompt box text is set:

```java
WaitDialog.showWaitWithDefaultText();
```

WaitDialog will continue to run after display until a TipDialog pops up or it is closed using the `.dismiss()` method.

Here's a simple example where the program automatically closes the WaitDialog after 2 seconds:

```java
WaitDialog.show("Please Wait!");
new Handler(Looper.getMainLooper()).postDelayed(new Runnable() {
    @Override
    public void run() {
        WaitDialog.dismiss();
    }
}, 2000);
```

To change the text of an already displayed WaitDialog, simply re-execute `WaitDialog.show("other text");`.

## Displaying a Simple Tip Dialog

TipDialog has three styles: SUCCESS, WARNING, and ERROR.

![TipDialog](https://github.com/kongzue/DialogX/raw/master/readme/tipdialog.png)

TipDialog is actually a proxy class for WaitDialog. There will only be one instance of WaitDialog from start to close, so executing TipDialog during WaitDialog's display interrupts the wait dialog and transitions to a tip dialog. TipDialog can also be displayed independently.

The transition to the tip dialog is accompanied by line animation. If WaitDialog is displaying, executing the TipDialog display command may not immediately show the tip dialog; it may wait for the animation to seamlessly transition to TipDialog.

Use the following code to display a completed wait dialog:

```java
TipDialog.show("Success!", WaitDialog.TYPE.SUCCESS);
```

It can even be launched directly if the global default prompt box text is set:

```java
TipDialog.showTipWithDefaultText(WaitDialog.TYPE.SUCCESS);
```

There are also warning and error states to choose from:

```java
// Warning
TipDialog.show("Warning!", WaitDialog.TYPE.WARNING);
// Error
TipDialog.show("Error!", WaitDialog.TYPE.ERROR);
```

The tip dialog automatically disappears after 1.5 seconds by default. You can customize the display time (milliseconds) with this method:

```java
TipDialog.show("Success!", WaitDialog.TYPE.SUCCESS, 3500);
```

## Displaying a Progress Tip Dialog

Progress tips can visually display current process progress with a ring.

Because of accuracy requirements, progress tips do not have transition animations when they start.

Use the following code to display a progress dialog:

```java
WaitDialog.show("Loading...", 0.1f);
```

The second floating-point argument is the progress, ranging from 0f to 1f. It smoothly transitions from the previous progress to the next set progress and can also decrease in reverse.

#### 🚧 Implementing a Traditional Progress Bar Dialog

![image](https://user-images.githubusercontent.com/10115359/184623354-430f69db-ad88-4941-b3fc-eae31ffcba7a.png)

To display a traditional dialog progress bar (e.g., for downloading updates), please refer to [《Frequently Asked Questions: Q: How to implement a traditional progress bar dialog?》](https://github.com/kongzue/DialogX/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98#q%E5%A6%82%E4%BD%95%E5%AE%9E%E7%8E%B0%E4%BC%A0%E7%BB%9F%E7%9A%84%E8%BF%9B%E5%BA%A6%E6%9D%A1%E5%AF%B9%E8%AF%9D%E6%A1%86)

## Lifecycle Callbacks

WaitDialog and TipDialog can set lifecycle event callbacks with `.setDialogLifecycleCallback(...)`:

```java
TipDialog.show("Success!", WaitDialog.TYPE.SUCCESS)
        .setDialogLifecycleCallback(new DialogLifecycleCallback<WaitDialog>() {
    @Override
    public void onShow(WaitDialog dialog) {
        // Callback when the dialog starts
    }
    @Override
    public void onDismiss(WaitDialog dialog) {
        // Callback when the dialog closes
    }
});
```

WaitDialog/TipDialog also supports Lifecycle. You can use `.getLifecycle()` to get the Lifecycle object.

You can also use the methods `.onShow(DialogXRunnable)` and `.onDismiss(DialogXRunnable)` to handle lifecycle transactions, for example:

```java
WaitDialog.show("please wait...")
        .onShow(new DialogXRunnable<WaitDialog>() {
            @Override
            public void run(WaitDialog dialog) {
                //WaitDialog show!
            }
        })
        .onDismiss(new DialogXRunnable<WaitDialog>() {
            @Override
            public void run(WaitDialog dialog) {
                //WaitDialog dismiss!
            }
        });
```

## Back Button Listener

WaitDialog and TipDialog can set an event handler for when the user presses the system back button by using `.setDialogLifecycleCallback(...)`:

```java
WaitDialog.show("Please Wait!").setOnBackPressedListener(new OnBackPressedListener() {
    @Override
    public boolean onBackPressed() {
        toast("Back pressed");
        return false;
    }
});
```

From the above code, it's evident that the `onBackPressed()` method has a return value. When `return true`, it will automatically close the wait/tip dialog.

## Custom Layout

WaitDialog and TipDialog also support custom layouts, used in the same way as the basic message dialog:

```java
WaitDialog.show("Please Wait!").setCustomView(new OnBindView<WaitDialog>(R.layout.layout_custom_view) {
            @Override
            public void onBind(WaitDialog dialog, View v) {
            
            }
        });
```

After enabling a custom layout, the animations and layout of WaitDialog and TipDialog themselves will be hidden.

## Custom Entry and Exit Animations

#### For custom animations of dialogs shown once, use the following method:

```
WaitDialog.show("Please wait...")
        // Set entry and exit animation resources
        .setAnimResId(R.anim.anim_dialogx_bottom_enter, R.anim.anim_dialogx_bottom_exit);
```

To customize animation files, refer to: [Default dialog launch animation file](https://github.com/kongzue/DialogX/blob/master/DialogX/src/main/res/anim/anim_dialogx_default_enter.xml) and [Default dialog close animation file](https://github.com/kongzue/DialogX/blob/master/DialogX/src/main/res/anim/anim_dialogx_default_exit.xml)

Additionally, apart from `.setAnimResId(enterAnimResId, exitAnimResId)`, there are `.setEnterAnimResId(enterAnimResId)` and `.setExitAnimResId(enterAnimResId)` methods available. These methods only affect the dialog displayed once.

You can also set the duration of the entry animation with `setEnterAnimDuration([long])` and the exit animation with `.setExitAnimDuration([long])`.

#### Global animation modifications for WaitDialog and TipDialog:

You can modify the global animations for WaitDialog directly through static properties:

```
// Set global PopTip entry animation
WaitDialog.overrideEnterAnimRes = R.anim.anim_dialogx_bottom_enter;
// Set global PopTip exit animation
WaitDialog.overrideExitAnimRes = R.anim.anim_dialogx_bottom_exit;
// Set global PopTip entry animation duration
WaitDialog.overrideEnterDuration = 1000;
// Set global PopTip exit animation duration
WaitDialog.overrideExitDuration = 1000;
```

#### Modifications through custom themes

You can also fully customize the default animation effects of the global dialog boxes by referring to the custom theme interface. For details, please consult [《Custom DialogX Themes》](https://github.com/kongzue/DialogX/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89-DialogX-%E4%B8%BB%E9%A2%98)

Please note that these three settings have different priorities: The priority of modifications to animations for a single dialog display ＞ Global modifications for WaitDialog, TipDialog animations ＞ Custom theme modifications.

## Additional Methods

```java
// Force a refresh of the interface
.refreshUI();

// Close the dialog
.dismiss();

// Get the dialog instance object, you can customize the Dialog features more deeply through this method
.getDialogImpl()

// Get the custom layout instance
.getCustomView()
    
// Set the background color, forcibly dye the dialog background. Note that the parameter is an int type color value, not an R.color index
.setBackgroundColor(ColorInt);

// Set dialog corner radius (will crop content display)
.setRadius(float px)

// Check if it is currently displayed
.isShow()

// Front dialog box display hierarchy
.bringToFront()

// Specify the level of dialog display
.setThisOrderIndex(int)
```

TipDialog provides haptic feedback when showing tips, controlled by the following property:
```java
// Use haptic feedback
DialogX.useHaptic = true;
```

## Background Mask

WaitDialog supports modifying the background mask for added flexibility. To set the background mask, you can use the following code:

```
WaitDialog.show(...).setMaskColor(colorInt);
```

Please note, the parameter is a ColorInt value. You can use `Color.parseColor("#4D000000")` to set a HEX color value, or `getResources().getColor(R.color.black30)` to set a color resource value.


#### Set to trigger on clicking the background mask (translucent black area)
.setOnBackgroundMaskClickListener(OnBackgroundMaskClickListener);
```java
.setOnBackgroundMaskClickListener(new OnBackgroundMaskClickListener<WaitDialog>() {
    @Override
    public boolean onClick(WaitDialog dialog, View v) {
        return false;    //If the callback returns true, the operation is intercepted.
    }
});
```

## Animation Transition

By default, when using themes with Material animations, there is a waiting time from **wait state** to **tip state (success, warning, error)** to complete the animation transition, with the maximum duration depending on the progress of the current waiting animation. If you want to remove the animation

 transition effect for a faster response, you can use `NoArticulatedProgressView` to replace the default waiting tip animation:

When setting the DialogX theme, please override `overrideWaitTipRes` settings:

```java
DialogX.globalStyle = new MaterialStyle(){
    @Override
    public WaitTipRes overrideWaitTipRes() {
        return new WaitTipRes() {
            @Override
            public ProgressViewInterface overrideWaitView(Context context, boolean light) {
                return new NoArticulatedProgressView(context);  // Important!
            }
        };
    }
};
```

NoArticulatedProgressView is a built-in component, just import `import com.kongzue.dialogx.util.views.NoArticulatedProgressView;` to use it.