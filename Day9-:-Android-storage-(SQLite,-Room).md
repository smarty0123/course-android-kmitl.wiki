# RoomDatabase
### มีองค์ประกอบ 3 ส่วนคือ<br>
1.Entity คือ คลาสของฟิลด์ข้อมูลที่ต้องการจะเก็บลงในฐานข้อมูล ซึ่งจะอยู่ในรูปของ POJO นั้นเอง<br>
2.DAO คือ คลาสที่กำหนดการกระทำที่เกี่ยวข้องกับฐานข้อมูลเช่น การเพิ่ม/ลบ/อัพเดท และการ Query ของข้อมูล ซึ่งจะต้องใช้ Annotation ในการระบุการกระทำได้แก่ @Insert, @Delete, @Update และ @Query<br>
3.Database คือ คลาสที่เอาไว้สร้างฐานข้อมูล ซึ่งจะมีการกำหนดรายการ Entity, หมายเลขเวอร์ชันของฐานข้อมูล และรายการของ DAO<br>

# ศึกษาเพิ่มเติ่มได้ที่
[ANDROID Architecture Components EP. 1 Room Persistence Library (Google I/O ’17 )](https://blog.nextzy.me/android-architecture-components-ep-1-room-persistence-library-google-i-o-17-552f0ea4593f)
