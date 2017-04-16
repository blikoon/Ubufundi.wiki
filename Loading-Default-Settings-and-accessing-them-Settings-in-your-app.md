* Call PreferenceManager.setDefaultValues() to make sure the default settings are loaded in memory. The only other time they are loaded is when the user starts the Activity that subclasses PreferenceActivity or FragmentActivity:
```java
   PreferenceManager.setDefaultValues(this, R.xml.settings, false);
```
* Whenever you want to check the preferences and do something with them, do as follows:
```java
    SharedPreferences settings =
    PreferenceManager.getDefaultSharedPreferences(this);
    String name = settings.getString("namePref", "");//Do something with name
    boolean isMoreEnabled = settings.getBoolean("morePref", false);
    if (isMoreEnabled)
    { ... }
```