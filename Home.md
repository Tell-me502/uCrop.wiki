## 引入 uCrop 库
```
allprojects {
  repositories {
    jcenter()
    maven { url "https://jitpack.io" }
  }
}

```
`implementation 'com.github.yalantis:ucrop:2.2.4'` -轻巧的通用解决方案。  
`implementation 'com.github.yalantis:ucrop:2.2.4-native'` - 获得本机代码的功能以保持图像质量（apk 大小约为 1.5 MB）。  

## 将 UCropActivity 添加到您的 AndroidManifest.xml 中  
```
<activity
  android:name="com.yalantis.ucrop.UCropActivity"
  android:screenOrientation="portrait"
  android:theme="@style/Theme.AppCompat.Light.NoActionBar"/>
```

## 使用构建器模式配置 uCrop  
```
UCrop.of(sourceUri, destinationUri)
  .withAspectRatio(16, 9)
  .withMaxResultSize(maxWidth, maxHeight)
  .start(context);
```

## 覆盖onActivityResult方法并处理 uCrop 结果  
```
@Override
public void onActivityResult(int requestCode, int resultCode, Intent data) {
  if (resultCode == RESULT_OK && requestCode == UCrop.REQUEST_CROP) {
    final Uri resultUri = UCrop.getOutput(data);
  } else if (resultCode == UCrop.RESULT_ERROR) {
    final Throwable cropError = UCrop.getError(data);
  }
}
```

## 混淆配置
```
-dontwarn com.yalantis.ucrop**
-keep class com.yalantis.ucrop** { *; }
-keep interface com.yalantis.ucrop** { *; }
```