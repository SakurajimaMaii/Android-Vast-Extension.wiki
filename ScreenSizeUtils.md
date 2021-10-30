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
|  Int   | fun getScreenRealHeightApi30Above(context: Context) <br>Api 30 以上推荐使用 |
|  Int   | fun getScreenRealHeightApi30Down(context: Context) <br>Api 30 以下推荐使用 |


### 公有方法

| Returns | Method |
| :-----: | :----- |
| Boolean | fun isAllScreenDeviceApi31(context: Context) <br>Api 31 推荐使用 |
| Boolean | fun isAllScreenDeviceApi30(context: Context) <br>Api 30 推荐使用 |
| Boolean | fun isAllScreenDeviceApi30Down(context: Context) <br>Api 30 以下推荐使用 |
| Int | fun getMobileScreenWidth(context: Context) |
| Int | fun getMobileScreenHeightApi31(context: Context) <br>Api 31 推荐使用 |
| Int | fun getMobileScreenHeightApi30(context: Context) <br>Api 30 推荐使用 |
| Int | fun getMobileScreenHeightApi30Down(context: Context) <br>Api 30 以下推荐使用 |

## 公有方法

### isAllScreenDeviceApi30Above

```kotlin
fun isAllScreenDeviceApi30Above(context: Context): Boolean
```

判断你的设备是否是全面屏

#### 参数

`context:Context`  函数所在的上下文

#### 返回值

`Boolean`  如果是全面屏返回 `true` ,否则返回 `false`

### isAllScreenDeviceApi30Down

```kotlin
fun isAllScreenDeviceApi30Above(context: Context): Boolean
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

### getMobileScreenHeightApi30Above

```kotlin
fun getMobileScreenHeightApi30Above(context: Context):Int
```

返回设备的屏幕高度

#### 参数

`context:Context`
函数所在的上下文

#### 返回值

`Int`  返回屏幕的高度，单位是 `pixels` ,返回 `0` 代表获取失败

### getMobileScreenHeightApi30Down

```kotlin
fun getMobileScreenHeightApi30Down(context: Context):Int
```

返回设备的屏幕高度

#### 参数

`context:Context`
函数所在的上下文

#### 返回值

`Int`  返回屏幕的高度，单位是 `pixels` ,返回 `0` 代表获取失败