* Api level 9
* Quick Code:
You create a subclass of some Preference class:
```java
    public class ColorPreference extends DialogPreference {
```
and override necessary methods.Then you use your custom preference in some preference xml file:
```xml
   <?xml version="1.0" encoding="utf-8"?>
<PreferenceScreen xmlns:android="http://schemas.android.com/apk/res/android">
    <CheckBoxPreference
        android:key="dummyPref"
        android:title="CheckBox Select"
        android:summary="Standard preference element"
        android:defaultValue="false"/>
    <com.blikoon.app520.ColorPreference
        android:key="customColorPref"
        android:title="Select Color"
        android:defaultValue="@android:color/black"/>
</PreferenceScreen>
```
* When Preference elements provided by the framework are not flexible enough, you may need to add a more
specific UI for modifying the value.
* Two objectives when building custom preferences for your app:
  * Provide an interface for users to modify the prefs
  * Persisting the changes the user applies
* For the interface ui you many need to override some of the methods below depending on your implementation
  * onCreateView(): Construct a new layout to be used for this preference element in the list.
  * onBindView(): Attach the data for this current preference to the view constructed in onCreateView(), which is passed into this method as a parameter. This will be called every time the preference is about to be displayed.
  *  getSummary(): Override the summary value displayed in the standard UI layout. This is useful only if you don’t override onCreateView()/onBindView().
  * onClick(): Handle an event when the user taps this item in the list.
* To persist the changes, the overides below are in play:
  * onGetDefaultValue()
  * onSetInitialValue()
*This example subclasses preferenceDialog to provide a Dialog for the user to choose a color by manipulating a set of three sliders(seekbars)
* Relevant files:
  * https://github.com/blikoon/Ubufundi/blob/master/App5.2.0/app/src/main/res/xml/settings.xml
  * https://github.com/blikoon/Ubufundi/blob/master/App5.2.0/app/src/main/java/com/blikoon/app520/ColorPreference.java
  * https://github.com/blikoon/Ubufundi/blob/master/App5.2.0/app/src/main/java/com/blikoon/app520/MainActivity.java
* Direct link to app:
  * https://github.com/blikoon/Ubufundi/tree/master/App5.2.0

