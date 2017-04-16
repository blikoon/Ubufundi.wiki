
* Quick Code:
```java 
@Override
    public Animation onCreateAnimation(int transit, boolean enter, int nextAnim) {
        switch (transit) {
            case FragmentTransaction.TRANSIT_FRAGMENT_FADE:
                if (enter) {
                    return AnimationUtils.loadAnimation(getActivity(), android.R.anim.fade_in);
                } else {
                    return AnimationUtils.loadAnimation(getActivity(), android.R.anim.fade_out);
                }
            case FragmentTransaction.TRANSIT_FRAGMENT_CLOSE:
                if (enter) {
                    return AnimationUtils.loadAnimation(getActivity(), R.anim.activity_close_enter);
                } else {
                    return AnimationUtils.loadAnimation(getActivity(), R.anim.activity_close_exit);
                }
            case FragmentTransaction.TRANSIT_FRAGMENT_OPEN:
            default:
                if (enter) {
                    return AnimationUtils.loadAnimation(getActivity(), R.anim.activity_open_enter);
                } else {
                    return AnimationUtils.loadAnimation(getActivity(), R.anim.activity_open_exit);
                }
        }
    }
```
* Bundle your animation logic inside the onCreateAnimation() override.
* WARNING : The animations we see here only work with the support library version of fragments.Note that our imports are android.support.v4.app.Fragment;
* Relevant files:
  * https://github.com/blikoon/Ubufundi/blob/master/App1.13.3/app/src/main/java/com/blikoon/app1133/MainActivity.java
  * https://github.com/blikoon/Ubufundi/blob/master/App1.13.3/app/src/main/java/com/blikoon/app1133/SupportFragment.java