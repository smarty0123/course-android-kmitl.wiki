# สิ่งที่ได้เรียนรู้ในห้องเรียน
การเทสตั้งแต่เริ่มต้นนั้นสำคัญมาก หากทำการเทสตอนท้ายๆจะลำบาก<br>
### Espresso
1.Set Up Espresso Lib
```gradle
dependencies {
    //Other dependencies
    androidTestCompile('com.android.support.test.espresso:espresso-core:2.2.2'
}
```
2.Set Up Instrument Runner
```gradle
android {
    defaultConfig {
        //Other defaultConfig
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
    }
}
```