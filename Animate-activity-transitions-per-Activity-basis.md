* Quick Code:
```java  
  @Override
    public void onClick(View v) {
        Intent i = new Intent(this, MainActivity.class);
        startActivity(i);
        overridePendingTransition(R.anim.activity_open_enter, R.anim.activity_open_exit);
    }

    @Override
    public void onBackPressed() {
        super.onBackPressed();
        overridePendingTransition(R.anim.activity_close_enter, R.anim.activity_close_exit);
    }
```
* Animate activity transitions per activity basis
* Call overridePendingTransition right after you call startActivity() or finish() and the animations you pass in the arguments are applied
* Animations are defined in resources : res/anim/
* Animations can also be applied per application.This is done at the theme level.App1.13.1 shows that.
* Relevant files :
  * https://github.com/blikoon/Ubufundi/blob/master/App1.13.0/app/src/main/java/com/blikoon/app113/MainActivity.java 