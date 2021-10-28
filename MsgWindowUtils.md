弹窗工具类，目前支持三种弹窗

## 概括

### 公共方法

| Returns | Method |
| :-----: | :----- |
|  Unit   | fun showShortMsg(context: Context, msg: String) <br> 在屏幕里面显示Short Toast                                            |
|  Unit   | fun showLongMsg(context: Context, msg: String) <br> 在屏幕里面显示Long Toast                                              |
|  Unit   | fun showDlgMsg(context: Context, msg: String, title: String = "提示消息") <br> 在屏幕里面显示 `Dialog` 默认标题是提示消息 |
