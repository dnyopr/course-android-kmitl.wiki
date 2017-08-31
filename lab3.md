## MVC 
**[model]** ที่ใส่data


**[view]** ส่วนที่เอาข้อมูลจาก **[model]** มาแสดงผล แต่ไม่แสดงด้วยตัวเองนะ ตัดสินใจแสดงมั้ย/แสดงเมื่อไหร่ ไม่ได้

ต้องมีevent/actionจากคนใช้ เพื่อเปิดเครื่องงงงงง ต้องมี **[controller]** มารับ(ดักจับ)event/actionที่เกิดขึ้น

และทำงานตามนั้น คือเป็นผู้สั่งให้viewทำงาน refeshตัวเอง (invalidate)

android studio
`<SDK manager> `
copy directory
go CMD 
`cd <directory>`
`cd tools`
`cd bin`
`./uiautomatorviewer`
เพื่อเรียนรู้แอพอื่นๆ :)


## view
มีสองกลุ่ม
* widgets อะไรก็ตามที่โชว์บนจอ
* container เป็นตู้ของview มีviewอยู่เยอะแยะแต่ไม่ได้แสดงผล ส่วนมากเป็นlayoutต่างๆ


***


## workshop
_option_+_ent_

_command_ + [click] to create method

`dotView = (DotView) findViewById(R.id.dotView);` เพื่อเรียกใช้IDจากหน้าview 

_**ระวัง!!!**_ ไฟล์ R เสีย นะจ๊ะ

 `dotView.getHeight()` `dotView.getWidth()`
สามารถเรียกว่าค่าสูง ความยาวมาจากหน้าจอได้

`.invalidate();` คือการรีเซ็ตหน้าจอ แล้วเรียกค่าปัจจุบันมาแสดงผล

`private Paint paint;` จะมีพวกคำสั่งเกี่ยวกับการสร้างภาพ ลงสีตั่งต่าง
เช่น

`paint.setColor(Color.rgb(255,255,255));`
คือการตั้งค่าสีเป็นแบบ RGB แต่ก็สามารถทำแบบอื่นได้

`<array>.clear();` คือการล้างค่าarray

ใช้ **Listener** เพื่อดักจับ action ที่เกิดขึ้นนนนนน

***

## หลักการทำงาน
**MainActivity**
* onTouchEvent เพื่อดัก action ที่เป็นการกดลงที่หน้าจอ และเก็บค่า x y ที่กดมา
* onRandomDot สร้างตัวแปรต่างๆ สร้างตำแหน่งโดยการrandomค่าX,Y และ new Object ชื่อ Dot ขึ้นมาเก็บค่า listener, x, y, รีศมี, ค่าสี RGB
* ClearDots ทำหน้าที่ลบ dot ทั้งหมดบนหน้า
* onDotChanged เอาค่า dot ใหม่ไปแทนอันเดิม เพื่อแสดงผลตอนresetหน้าจอ

**DotView**
* มีการสร้าง array ที่นี่
* onDraw เป็นmethod ที่ใช้วาดวงกลม >> `canvas.drawCircle(d.getCenterX(), d.getCenterY(), 50, paint);`

**Dot**
* set get นู่นนั่นนี่ :)