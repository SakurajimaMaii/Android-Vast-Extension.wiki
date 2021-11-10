欢迎使用VastUtils

## 添加依赖

### VastNetStateLayout

```gradle
implementation 'io.github.sakurajimamaii:VastNetStateLayout:0.0.1'
```

#### 版本 0.0.1

2021年11月5号

发布第一个版本

### VastTools

```gradle
implementation 'io.github.sakurajimamaii:VastTools:0.0.3'
```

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
