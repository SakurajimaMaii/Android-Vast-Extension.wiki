用于尺寸转换

## 概括

### 公有方法

| Returns | Method |
| :-----: | :----- |
| Float | fun px2dp(pxValue: Float) |
| Float | fun dp2px(dpValue: Float) |
| Float | fun px2sp(dpValue: Float) |
| Float | fun sp2px(dpValue: Float) |
| Float | fun dp2sp(dpValue: Float) |
| Float | Float.dp |
| Float | Float.sp |

## 公有方法

### Float.dp

将 dp 值转换为浮点数（以像素为单位）

如果你使用java，`Float.dp` 和 `dp2px` 的结果是一样的。所以选择你喜欢的方法就好

#### 使用

```java
//Use in java
DensityUtils.INSTANCE.getDp(50f);
```

```kotlin
//Use in kotlin
50f.dp
```

### Float.sp

将 sp 值转换为浮点数（以像素为单位）

如果你使用java，`Float.sp` 和 `sp2px` 的结果是一样的。所以选择你喜欢的方法就好

```java
//Use in java
DensityUtils.INSTANCE.getSp(50f);
```

```kotlin
//Use in kotlin
50f.sp
```