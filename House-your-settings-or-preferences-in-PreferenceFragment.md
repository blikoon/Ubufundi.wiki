* Have a Fragment extend PreferenceFragment and call the addPreferencesFromResource method:
```java
   public class SettingsFragment extends PreferenceFragment {

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        //Load preference data from XML
        addPreferencesFromResource(R.xml.settings);
    }
}
```
* Load the fragment when necessary:
```java
    @Override
    public void onClick(View v) {
        FragmentTransaction ft = getFragmentManager().beginTransaction();
        ft.replace(android.R.id.content, new SettingsFragment());
        ft.addToBackStack(null);
        ft.commit();
}
```
* Ofcourse make sure the settings.xml file is hosted at /res/xml/settings.xml

* Relevant files:
  * https://github.com/blikoon/Ubufundi/blob/master/App5.1.2/app/src/main/java/com/blikoon/app512/HomeFragment.java
  * https://github.com/blikoon/Ubufundi/blob/master/App5.1.2/app/src/main/java/com/blikoon/app512/SettingsFragment.java
* Direct link to app:
  * https://github.com/blikoon/Ubufundi/tree/master/App5.1.2