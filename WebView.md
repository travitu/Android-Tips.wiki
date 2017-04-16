### JavaからWebView内のJavascriptメソッドを呼び出し、戻り値を受け取る & webView内のjavascriptからJavaのメソッドを呼び出す実装例
* Java
```Java
public class MainActivity extends AppCompatActivity {

    private static final String TEST_URL = "http://www...";

    private WebView mWebView;
    private WebJavascriptInterface mJavascriptInterface = new WebJavascriptInterface();

    @SuppressLint("SetJavaScriptEnabled")
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        mWebView = (WebView)findViewById(webView);
        mWebView.getSettings().setJavaScriptEnabled(true);
        mWebView.loadUrl(TEST_URL);

        mWebView.setWebViewClient(new WebViewClient(){
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
                return true;
            }

            @Override
            public void onReceivedError(WebView view, WebResourceRequest request, WebResourceError error) {
                super.onReceivedError(view, request, error);
            }

            @Override
            public void onPageStarted(WebView view, String url, Bitmap favicon) {
                super.onPageStarted(view, url, favicon);
                mWebView.addJavascriptInterface(mJavascriptInterface, "android");
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
            }
        });

        Button button = (Button)findViewById(R.id.getJsonButton);
        button.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                mWebView.loadUrl("javascript:android.doSomething2(getJsonString())");
            }
        });
    }

    /**
     * javascriptから呼び出されるクラス
     */
    private class WebJavascriptInterface {
        // JavaScriptから呼び出されるメソッド
        @JavascriptInterface
        public void doSomething(String message) {
            System.out.println(message);
        }

        @JavascriptInterface
        public void doSomething2(String jsonString) {
            System.out.println("getJsonString:" + jsonString);
            doSomethingOnUiThread(jsonString);
        }
    }

    /**
     * JavascriptInterfaceのメソッドは別スレッドで呼ばれるため、このメソッド内でUIの操作をする場合はUIスレッドで行う
     */
    private void doSomethingOnUiThread(final String string) {
        runOnUiThread(new Runnable() {
            @Override
            public void run() {
                System.out.println(Thread.currentThread().getName());
                try {
                    JSONObject json = new JSONObject(string);
                    System.out.println("result_int:" + json.getInt("intValue"));
                    System.out.println("result_string:" + json.getString("stringValue"));
                } catch (JSONException e) {
                    e.printStackTrace();
                }
            }
        });
    }
}

```

* html
```Html
<!DOCTYPE html>
<html>
<head>
	<title>travitu test site/webview & javascript test</title>
	<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<script type="text/javascript">
	function doSomething() {
		<!-- アプリ側で定義したメソッドへのアクセス -->
		android.doSomething("Did called from html.");
	}
	function getJsonString() {
		return "{\"intValue\" : 12345, \"stringValue\" : \"sample value\"}";
	}
</script>
</head>
<body>
	<H2>A sample of a test that invokes the javascript method on webview and recieves the return value on the Native side.</H2>
	<button onclick="doSomething()">doSomething</botton>
</body>
</html>

```