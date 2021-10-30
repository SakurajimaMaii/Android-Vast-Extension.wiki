用来获取App相关信息

### 公有方法

| Returns | Method |
| :-----: | :----- |
| String? | fun getAppName(context: Context) <br> 获取AppName |
| String? | fun getVersionName(context: Context) <br> 获取Version Name |
| Int | fun getVersionCodeApi28Above(context: Context) <br> 获取Version Code,**Api28**以上调用 |
| Int | fun getVersionCodeApi28Down(context: Context) <br> 获取Version Code,**Api28**以下调用 |
| String? | fun getPackageName(context: Context) <br> 获取Package Name|
| Bitmap? | fun getAppBitmap(context: Context) <br> 获取App图标 |
| Boolean | fun getAppDebug(context: Context) <br> 判断是否是Debug模式 |