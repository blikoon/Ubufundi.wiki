* Quick Code
```java		 
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        WebView webview = new WebView(this);
        //Enable JavaScript support
        webview.getSettings().setJavaScriptEnabled(true);
        webview.loadUrl("http://www.imiziki.com/");
        setContentView(webview);
}
```
* Enable Javascript as shown in the snippet for better user experience
* Load in the URL.(This one is obvious isn't it...
* Relevant Files:
  * https://github.com/blikoon/Ubufundi/blob/master/App3.1.0/app/src/main/java/com/blikoon/app210/MainActivity.java
* Direct link to app:
  * https://github.com/blikoon/Ubufundi/tree/master/App3.1.0
