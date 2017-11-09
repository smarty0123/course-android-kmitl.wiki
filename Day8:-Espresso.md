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
### ส่วนการเขียนมี 3 ขั้นตอนหลักๆคือ
- **Find :** หาตัว view ที่เราจะสั่งการหรือตรวจสอบ
- **Perform :** สั่งการทำงานให้กับ view ตัวนั้น
- **Check :** ตรวจสอบการแสดงผลของ view<br>
# สิ่งที่ได้เรียนรู้จากการบ้าน
การเทสRecyclerViewด้วย Espresso<br>
ซึ่งเรียนรู้จาก [Espresso – Testing RecyclerViews at Specific Positions โดย PATRICK BACON](https://spin.atomicobject.com/2016/04/15/espresso-testing-recyclerviews/)
## แหล่งเรียนรู้เพิ่มเติม
- [บทความEspresso :: UI Test สำหรับ Android application](http://www.somkiat.cc/android-ui-test-with-espresso/)
- [Slide ในคลาสเรียน](https://github.com/up1/course-android-kmitl/blob/master/slide/day08/espresso-android.pdf)