
# หน่วงเวลาด้วย promise

ฟังก์ชัน (function) `setTimeout` ที่มีให้ใช้อยู่แล้วรับคอลแบ็ก (callback) ไว้เรียกเมื่อครบเวลา ลองเขียนฟังก์ชันหน่วงเวลาที่ใช้ promise ดูบ้าง

ให้ `delay(ms)` คืนค่า (return) เป็น promise ที่จะสำเร็จเมื่อผ่านไป `ms` มิลลิวินาที (millisecond) เราจะได้ใช้ `.then` ระบุสิ่งที่จะทำเมื่อครบเวลาได้อย่างในตัวอย่างนี้

```js
function delay(ms) {
  // โค้ดของเรา
}

delay(3000).then(() => alert('runs after 3 seconds'));
```
