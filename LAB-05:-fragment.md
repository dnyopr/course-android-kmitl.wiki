## FRAGMENT
คืออออออ สิ่งที่ช่วยในการจัดหน้าจออ
เวลาเปลี่ยนหน้าจะมี bundle จัดการเรื่อง memory แต่ fragment มีการจัดการตัวเอง ว่าviewโดนบังจะถูก kill แล้วเก็บข้อมูลไปไว้ใน bundle
 พอbackกลับไปถึงหน้าที่ตายแล้ว ก็จะดึงข้อมูลจาก bundle มาใส่ใน actiivity ไม่ได้เขียนใหม่ แค่ configนิดโหน่ย

**life cycle ของfragment **
* attach สร้าง fragment ขึ้นมา
* create วาดขึ้นมาแต่ยังไม่โชว์
* createView โชว์แล้วว
* onStart จุดที่ fragment เริ่มแสดงบนหน้าจออออ คู่กับ onStop

