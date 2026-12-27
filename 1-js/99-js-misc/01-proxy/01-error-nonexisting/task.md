# ให้เกิดข้อผิดพลาด (error) เมื่ออ่านพร็อพเพอร์ตี้ (property) ที่ไม่มีอยู่

ปกติถ้าเราอ่านพร็อพเพอร์ตี้ที่ไม่มีอยู่ เราจะได้ค่า `undefined`

ลองสร้างพร็อกซี (proxy) ที่โยนข้อผิดพลาดเมื่อพยายามอ่านพร็อพเพอร์ตี้ที่ไม่มีอยู่

วิธีนี้ช่วยให้เรารู้ตัวได้เร็วขึ้นเมื่อเขียนโค้ด (code) ผิด

ให้เขียนฟังก์ชัน (function) `wrap(target)` ที่รับออบเจ็กต์ (object) `target` แล้วคืนค่า (return) เป็นพร็อกซีที่ทำงานตามเงื่อนไขนี้

เมื่อเขียนเสร็จแล้ว โค้ดควรทำงานได้ดังตัวอย่าง

```js
let user = {
  name: "John"
};

function wrap(target) {
  return new Proxy(target, {
*!*
      /* เขียนโค้ดตรงนี้ */
*/!*
  });
}

user = wrap(user);

alert(user.name); // John
*!*
alert(user.age); // ReferenceError: Property doesn't exist: "age"
*/!*
```
