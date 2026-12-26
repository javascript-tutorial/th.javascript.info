
จุดสำคัญคือ `wait` เป็นฟังก์ชัน (function) แบบ `async` เมื่อเรียก `wait()` เราจึงได้ promise กลับมา

ใน `f` เราต่อ `.then` กับ promise นั้นได้เลย เมื่อผ่านไปประมาณ 1 วินาที ฟังก์ชันที่ส่งให้ `.then` จะได้รับค่า `10` แล้วใช้ `alert` แสดงค่านั้น

```js run
async function wait() {
  await new Promise(resolve => setTimeout(resolve, 1000));

  return 10;
}

function f() {
  // แสดง 10 หลังจาก 1 วินาที
*!*
  wait().then(result => alert(result));
*/!*
}

f();
```
