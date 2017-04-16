
* Quick Code:
```xml
<resources>

    <!-- Base application theme. -->
    <style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
        <!-- Customize your theme here. -->
        <item name="colorPrimary">@color/colorPrimary</item>
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item>
        <item name="colorAccent">@color/colorAccent</item>
        <item name="android:windowAnimationStyle">
            @style/ActivityAnimation</item>
    </style>

    <style name="ActivityAnimation"
        parent="@android:style/Animation.Activity">
        <item name="android:activityOpenEnterAnimation">
            @anim/activity_open_enter</item>
        <item name="android:activityOpenExitAnimation">
            @anim/activity_open_exit</item>
        <item name="android:activityCloseEnterAnimation">
            @anim/activity_close_enter</item>
        <item name="android:activityCloseExitAnimation">
            @anim/activity_close_exit</item>
    </style>

</resources>
```

* Animations are defined in res/anim
* Add the item:
```xml
   <item name="android:windowAnimationStyle">
            @style/ActivityAnimation</item>
```			
       to your theme
* The ActivityAnimation style contains the animations we defined
* With the theme applied in the manifest ,now every activity transition should be animated.  
* Relevant files:
  * https://github.com/blikoon/Ubufundi/blob/master/App1.13.1/app/src/main/res/values/styles.xml