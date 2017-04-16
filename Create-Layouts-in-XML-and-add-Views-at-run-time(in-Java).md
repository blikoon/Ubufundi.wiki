* Quick Code:
```java
	LinearLayout layout = (LinearLayout)getLayoutInflater()
           .inflate(R.layout.activity_main, null);
    //Add a new button.Here you can also add complex ui structures
    Button reset = new Button(this);
    reset.setText("Reset Form");
    layout.addView(reset,
                new LinearLayout.LayoutParams(ActionBar.LayoutParams.MATCH_PARENT,
                        ActionBar.LayoutParams.WRAP_CONTENT));
```
						
* Relevant files :
  * https://github.com/blikoon/Ubufundi/blob/master/App1.3.1/app/src/main/java/com/blikoon/app131/MainActivity.java
  * https://github.com/blikoon/Ubufundi/blob/master/App1.3.1/app/src/main/res/layout/activity_main.xml