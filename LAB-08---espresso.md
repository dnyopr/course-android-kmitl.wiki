### UI testing

แก้ใน grade(app)

```
dependencies {
    //Other dependencies
    androidTestCompile('com.android.support.test.espresso:espresso-core:2.2.2'
}
```
```
android {
    defaultConfig {
        //Other defaultConfig
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
    }
}
```

