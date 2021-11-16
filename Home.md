欢迎使用VastUtils

## 添加依赖

### VastNetStateLayout

```gradle
implementation 'io.github.sakurajimamaii:VastNetStateLayout:0.0.1'
```

#### 版本 0.0.2

将Retry接口独立出来，优化了 `VastNetStateLayout` 的 `mNetErrorView` 和 `mNetLoadingView` 获取的问题

#### 版本 0.0.1

2021年11月5号

发布第一个版本

### VastTools

```gradle
implementation 'io.github.sakurajimamaii:VastTools:0.0.3'
```

#### 版本 0.0.4

2021年11月11日

新增

1. `DateFormat` 添加了常用的时间格式以及GMT时区
2. `DateFormatString` `GmtFormatString` `YearFormatString` 注解用来判断DateUtils内的参数类型
3. BitMap合并工具类 `MergeBitmapUtils `
4. `SystemUtils`工具类

完善

1. `DateUtils` 方法和注释
2. 全面屏判断由 `isAllScreenDevice` 根据 **Build.VERSION.SDK_INT** 选择对应的API，`isAllScreenDeviceApi31` ， `isAllScreenDeviceApi30` ，`isAllScreenDeviceApi30Down` 不可从外部调用
3. 屏幕高度获取由 `getMobileScreenHeight` 根据 **Build.VERSION.SDK_INT** 选择对应的API， `getMobileScreenHeightApi31` ，`getMobileScreenHeightApi30` ， `getMobileScreenHeightApi30Down` 不可从外部调用

修复

1. 修复 `ScreenSizeUtils` 屏幕高度获取存在问题

删除

1. `NoMatchAspectRatio` 异常
2. `BuildVersionException` 异常
3. 附带的140种颜色

#### 版本 0.0.3

2021年11月6号

修复

1. 修复日志打印不全，避免产生日志内容被截断的问题
2. 修复日志打印堆栈信息有时候存在不匹配问题

新增

1. 支持定义更多的设备类型以及其对应的屏幕长宽比来判断全面屏

测试

1. `CameraUtils` 暂时可以使用 `getImageBitMapApi29Down` 方法

#### 版本 0.0.2

2021年11月2号

删除了Adapter部分

#### 版本 0.0.1

2021年11月2号

将原本的代码迁移至 mavencentral ，该版本还包含 `Adapter` 部分

### VastAdapter

```gradle
implementation 'io.github.sakurajimamaii:VastAdapter:0.0.2'
```

#### 版本 0.0.2

2021年11月9号

`BaseGcodeItem` 更名为 `BaseVastItem`,`BaseGcodeBindingAdapter` 更名为 `BaseVastBindingAdapter`,`BaseGcodeAdapter` 更名为 `BaseVastAdapter`

#### 版本 0.0.1

2021年11月2号

Adapter分离出来的第一个正式版
