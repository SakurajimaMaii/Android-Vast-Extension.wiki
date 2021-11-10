netstatelayout 扩展框架布局。您可以自定义视图以显示网络状态：加载、错误、加载完成。

<img src="https://github.com/xingliuhua/netStateLayout/blob/master/screenshot-1533289379486.jpg" height="330" width="190" ><img src="https://github.com/xingliuhua/netStateLayout/blob/master/screenshot-1533289408273.jpg" height="330" width="190" ><img src="https://github.com/xingliuhua/netStateLayout/blob/master/screenshot-1533289418975.jpg" height="330" width="190" >  

### 快速开始

#### 实现接口
实现 INetErrorView 和 INetLoadingView 来自定义您的 UI。当然，您可以使用 SimpleNetErrorView 和 SimpleNetLoadingView。
```java
public class MyNetErrorView implements INetErrorView {
   ...
}
```
```java
public class MyNetLoadingView implements INetLoadingView {
    ...
}
```
#### 设置View
您可以通过代码或 xml 设置视图
1. 通过代码设置View
```java
 mNetStateLayout.setNetErrorView(new MyNetErrorView());
 mNetStateLayout.setNetLoadingView(new MyNetLoadingView());
```
2.通过xml设置View

```xml
<com.gcode.vastnetstatelayout.view.NetStateLayout
        android:id="@+id/net_state_layout"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:net_error="com.gcode.vastnetstatelayout.view.MyNetErrorView"
        app:net_loading="com.gcode.vastnetstatelayout.view.MyNetLoadingView">

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:orientation="vertical">


            <TextView
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:text="by xml attr"/>

            <Button
                android:id="@+id/test"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:text="to second activity"/>
        </LinearLayout>
</com.gcode.vastnetstatelayout.view.NetStateLayout>
```
#### 切换界面
```java
public class MainActivity extends AppCompatActivity {
    private NetStateLayout mNetStateLayout;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        findViewById(R.id.test).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                startActivity(new Intent(MainActivity.this, SecondActivity.class));
            }
        });

        mNetStateLayout = (NetStateLayout) findViewById(R.id.net_state_layout);
        mNetStateLayout.setContentState(NetStateLayout.CONTENT_STATE_SHOW_LOADING);
        mNetStateLayout.setOnRetryClickListener(new INetErrorView.OnRetryClickListener() {
            @Override
            public void onRetryClicked() {
                mNetStateLayout.setContentState(NetStateLayout.CONTENT_STATE_HIDE);
            }
        });
        mHandler.sendEmptyMessageDelayed(0, 3000);

    }

    private Handler mHandler = new Handler(Looper.getMainLooper()) {
        @Override
        public void handleMessage(Message msg) {
            super.handleMessage(msg);
            mNetStateLayout.setContentState(NetStateLayout.CONTENT_STATE_SHOW_NET_ERROR);
        }
    };
}
```
