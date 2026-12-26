
# ขยายวงกลมด้วย promise

ปรับฟังก์ชัน (function) `showCircle` ในเฉลยของโจทย์ <info:task/animate-circle-callback> จากเดิมที่รับคอลแบ็ก (callback) ให้คืนค่า (return) เป็น promise

เมื่อวงกลมขยายจนได้ขนาดที่กำหนดแล้ว ฟังก์ชันที่ส่งให้ `.then` ควรได้รับ `div` ของวงกลมเพื่อใส่ข้อความได้แบบนี้

```js
showCircle(150, 150, 100).then(div => {
  div.classList.add('message-ball');
  div.append("Hello, world!");
});
```

เริ่มจากโค้ด (code) ในเฉลยของโจทย์ <info:task/animate-circle-callback> ได้เลย
