用于返回屏幕大小相关信息，方便你根据此来设计控件尺寸

## 概括

### 私有属性

| Param Name | Param Class |
| :-----: | :----- |
|  sRealSizes   | Array<Point?> |

### 私有方法

| Returns | Method |
| :-----: | :----- |
|  Int   | fun getScreenHeight(context: Context) <br> 读取 `DisplayMetrics` 的 `heightPixels` 参数                                            |
|  Int   | fun getScreenRealHeight(context: Context) |


### 公共方法

| Returns | Method |
| :-----: | :----- |
| Boolean | fun isAllScreenDevice(context: Context) <br> 在屏判断你的设备是否是全面屏 |
|  Int   | fun getMobileScreenWidth(context: Context) <br> 返回设备的屏幕宽度，单位是 `pixels` |
|  Unit | fun getMobileScreenHeight(context: Context) <br> 返回设备的屏幕高度，单位是 `pixels` |