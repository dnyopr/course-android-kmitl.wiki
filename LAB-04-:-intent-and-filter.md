# Intent

เป็นคำสั่งในการเปิด activity อีกอันนึงง เอาdataจากactivityเดิมไปด้วย

ทั้งภายในแอพ และแอพอื่นๆ พวก youtube,fbอะไรเง้

เป็นการระบุว่าอยู่ที่activityไหน แล้วจะไปactivityไหน จะมีmethod `startactivity(intent);` เป็นคำสั่งที่ทำให้หน้าเปลี่ยน

***

## Lab 04

สร้างปุ่ม <open activity>

มา findByID ในหน้าjava


`finnish(); ` fininsh activity ปัจจุบัน แล้วย้อนกลับไปอันก่อนหน้า จะไม่ซ้อนทับบบบ

implicit intent

intent ไปยังแอพอื่นๆ ขึ้นอยู่กับเงื่อนไขที่แนบไปกับintent ว่าตรงกับแอพไหน แล้วจะเปิดแอพนั้นนน

แอนดรอยจะเข้าไปcheckใน AndroidManifest 

ถ้าเจอแอพที่ตรงกับเงื่อนไขมากกว่า1 userจะได้เลือกแอพเอง

`putExtra("key",value);` เพื่อแนบค่าไปยังactivity อีกอันนึง

### Serializable คือการแนบค่าแบบ object
**สร้าง java class ใน modelก่อนน**
 - implement Serializable
 - ทำ getter setter



### parcelable คือส่งแบบobjectเหมือนกัน แต่performanceดีกว่า100เท่า
**สร้าง java class **
 - implement parcelable
 - คลิกที่ชื่อ class
 - generate



ทั้งสามแบบเป็นการส่งแบบ one way ปลายทางแก้ไขค่าอะไรก็ได้ ต้นทางไม่เปลี่ยน


***

วิธี login แล้วหายไปปปป

`startIntent();`
`finish();` ตัวมันเองไปก่อนเลย

// homework share simple my dot's screenshot on Facebook