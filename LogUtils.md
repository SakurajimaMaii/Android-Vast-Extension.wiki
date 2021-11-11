安卓日志工具类，以避免出现日志打印不全的状况

## 概括

### 私有属性

|      Param Name      | Param Class |
| :------------------: | :---------: |
|      logContent      | LogContent? |
|  defaultByteLength   |     Int     |
| defaultMaxPrintTimes |     Int     |

### 公有属性

|  Param Name   | Param Class |
| :-----------: | :---------: |
|  logEnabled   |   Boolean   |
| maxPrintTimes |     Int     |

### 私有方法

| Returns | Method                                                                                                 |
| :-----: | :----------------------------------------------------------------------------------------------------- |
|  Unit   | fun logPrint(priority: Int,@Nullable key: String?,@Nullable content: String?,@Nullable clz: Class<*>?) |
|  Unit   | fun print(priority: Int, tag: String, content: String)                                                 |
| String? | fun cutStr(bytes: ByteArray?)                                                                          |


### 公有方法

| Returns | Method                                                                              |
| :-----: | :---------------------------------------------------------------------------------- |
|  Unit   | fun i(@Nullable clz: Class<*>?, @Nullable key: String?, @Nullable content: String?) |
|  Unit   | fun v(@Nullable clz: Class<*>?, @Nullable key: String?, @Nullable content: String?) |
|  Unit   | fun w(@Nullable clz: Class<*>?, @Nullable key: String?, @Nullable content: String?) |
|  Unit   | fun e(@Nullable clz: Class<*>?, @Nullable key: String?, @Nullable content: String?) |
|  Unit   | fun d(@Nullable clz: Class<*>?, @Nullable key: String?, @Nullable content: String?) |
|  Unit   | fun setLogEnabled(logEnabled: Boolean)                                              |
|  Unit   | fun setLogContentFormat(logContent: LogContent)                                     |

## 私有属性

### logContent

用来自定义输出内容格式，设置方法见 `setLogContentFormat`

### defaultByteLength

一次打印的最大字节数。

### defaultMaxPrintTimes

默认最大打印重复次数

## 公有属性

### logEnabled

`true` 表示打印日志， `false` 表示不打印日志

### maxPrintTimes

最大打印重复次数

## 私有方法

### print

```kotlin
/**
* Print the log(In order to solve the length limit)
*
* @param priority The priority/type of this log message
* @param tag Used to identify the source of a log message.It usually identifies
*            the class or activity where the log call occurs.
* @param content The message you would like logged.
*/
fun print(priority: Int, tag: String, content: String)
```

打印日志（为了解决长度限制）

### cutStr

```kotlin
/**
* Truncate the byte array as a string according to [defaultByteLength].
*
* @param bytes byte array
* @return The string obtained by [defaultByteLength]
*/
fun cutStr(bytes: ByteArray?): String?
```

根据 **defaultByteLength** 将字节数组截断为字符串。

## 公有方法

### setLogEnabled

```kotlin
fun setLogEnabled(logEnabled: Boolean)
```

设置是否打印日志

#### 参数

`logEnabled: Boolean`  **true** 表示打印日志， **false** 表示不打印日志

#### 使用

```java
//Use in java
LogUtils.INSTANCE.setLogEnabled(true);
```

```kotlin
//Use in Kotlin
LogUtils.setLogEnabled(true)
```

### setLogContentFormat

```kotlin
fun setLogContentFormat(logContent: LogContent)
```

通过实现 `LogContent` 定义您的日志格式

#### 使用

```java
//Use in java
LogUtils.INSTANCE.setLogContentFormat(new LogContent() {
    @NonNull
    @Override
    public String logContentFormat(@NonNull String s, @Nullable String s1, @Nullable String s2) {
        return s1+s2;
    }
});
```

```kotlin
//Use in Kotlin
LogUtils.setLogContentFormat(object :LogContent{
    override fun logContentFormat(methodName: String, key: String?, content: String?): String {
        return super.logContentFormat(methodName, key, content)
    }
})
```