用于返回屏幕大小相关信息，方便你根据此来设计控件尺寸

## 概括

### 私有属性

| Param Name | Param Class |
| :-----: | :----- |
|  sRealSizes   | Array<Point?> |

### 私有方法

| Returns | Method |
| :-----: | :----- |
|  Int   | fun getScreenHeight(context: Context)     |
|  Int   | fun getScreenRealHeight(context: Context) |


### 公有方法

| Returns | Method |
| :-----: | :----- |
| Boolean | fun isAllScreenDevice(context: Context) |
| Int | fun getMobileScreenWidth(context: Context) |
| Int | fun getMobileScreenHeight(context: Context) |

## 公有方法

### isAllScreenDevice

```kotlin
fun isAllScreenDevice(context: Context): Boolean
```

判断你的设备是否是全面屏

#### 参数

`context:Context`  函数所在的上下文

#### 返回值

`Boolean`  如果是全面屏返回 `true` ,否则返回 `false`

### getMobileScreenWidth

```kotlin
fun getMobileScreenWidth(context: Context):Int
```

返回设备的屏幕宽度

#### 参数

`context:Context`  函数所在的上下文

#### 返回值

`Int`  返回屏幕的宽度，单位是 `pixels` ,返回 `0` 代表获取失败

### getMobileScreenHeight

```kotlin
fun getMobileScreenHeight(context: Context):Int
```

返回设备的屏幕高度

#### 参数

`context:Context`
函数所在的上下文

#### 返回值

`Int`  返回屏幕的高度，单位是 `pixels` ,返回 `0` 代表获取失败