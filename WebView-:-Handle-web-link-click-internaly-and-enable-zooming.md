* MinSdk : 1
* The default behaviour of the webview is to pass the the click events to the default browser on your device
* This is because there is no web client attached to the webview by default
* Change that by attaching your own web client as shown below:
```java
     webview.setWebViewClient(new WebViewClient());
```
* Add zooming capabilities to the webview as follows:
```java
    webview.getSettings().setBuiltInZoomControls(true);
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.HONEYCOMB) {
            //Android 3.0+ has pinch-zoom, don't need buttons
            webview.getSettings().setDisplayZoomControls(false);
        }
```
* Relevant files:
  * https://github.com/blikoon/Ubufundi/blob/master/App3.2.0/app/src/main/java/com/blikoon/app320/MainActivity.java
* Direct link to app:
  * https://github.com/blikoon/Ubufundi/tree/master/App3.2.0          