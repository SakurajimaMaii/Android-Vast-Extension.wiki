用来打印日志

## 概括

### 私有属性

| Param Name | Param Class |
| :-----: | :-----: |
| logEnabled | Boolean |
| logContent | LogContent? |

### 私有方法

| Returns | Method |
| :-----: | :----- |
| Unit | fun logPrint(priority: Int,@Nullable key: String?,@Nullable content: String?,@Nullable clz: Class<*>?) |


### 公有方法

| Returns | Method |
| :-----: | :----- |
| Unit | fun i(@Nullable clz: Class<*>?, @Nullable key: String?, @Nullable content: String?) |
| Unit | fun v(@Nullable clz: Class<*>?, @Nullable key: String?, @Nullable content: String?) |
| Unit | fun w(@Nullable clz: Class<*>?, @Nullable key: String?, @Nullable content: String?) |
| Unit | fun e(@Nullable clz: Class<*>?, @Nullable key: String?, @Nullable content: String?) |
| Unit | fun d(@Nullable clz: Class<*>?, @Nullable key: String?, @Nullable content: String?) |
| Unit | fun setLogEnabled(logEnabled: Boolean) |
| Unit | fun setLogContentFormat(logContent: LogContent) |

## 私有属性

### logEnabled

`true` 表示打印日志， `false` 表示不打印日志

### logContent

用来自定义输出内容格式，设置方法见 `setLogContentFormat`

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