# ข้อผิดพลาด (error) ใน setTimeout

เมื่อเกิดข้อผิดพลาดในตัวอย่างนี้ `.catch` จะเรียก `alert` ไหม? อธิบายเหตุผลด้วย

```js
new Promise(function(resolve, reject) {
  setTimeout(() => {
    throw new Error("Whoops!");
  }, 1000);
}).catch(alert);
```
