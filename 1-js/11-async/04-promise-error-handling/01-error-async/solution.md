**`.catch` จะไม่เรียก `alert`**

```js run
new Promise(function(resolve, reject) {
  setTimeout(() => {
    throw new Error("Whoops!");
  }, 1000);
}).catch(alert);
```

ฟังก์ชัน (function) ที่ส่งให้ `new Promise` หรือ executor ทำงานเสมือนมี `try...catch` ครอบอยู่ จึงจับข้อผิดพลาด (error) ที่เกิดขึ้นระหว่างที่ executor กำลังทำงานได้ นั่นคือข้อผิดพลาดที่เกิดขึ้นแบบ synchronous

ในตัวอย่างนี้ executor แค่ส่งคอลแบ็ก (callback) ให้ `setTimeout` แล้วก็จบการทำงาน พอผ่านไปประมาณหนึ่งวินาที คอลแบ็กจึงเริ่มทำงานและโยนข้อผิดพลาด `Error: Whoops!` ตอนนั้น `try...catch` ที่ครอบ executor จับข้อผิดพลาดนี้ไม่ได้แล้ว ข้อผิดพลาดจึงไปไม่ถึง `.catch` ของ promise
