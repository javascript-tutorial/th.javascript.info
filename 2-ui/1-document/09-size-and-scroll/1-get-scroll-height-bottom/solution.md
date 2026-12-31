คำนวณได้ดังนี้

```js
let scrollBottom = elem.scrollHeight - elem.scrollTop - elem.clientHeight;
```

เริ่มจากความสูงทั้งหมด `elem.scrollHeight` หักส่วนที่เลื่อนพ้นขอบบนไปแล้ว `elem.scrollTop` แล้วหักส่วนที่กำลังมองเห็น `elem.clientHeight` ก็จะเหลือความสูงของเนื้อหาที่ยังซ่อนอยู่ด้านล่าง

เมื่อเลื่อนลงไปจนสุด ระยะที่เหลือควรเป็น `0` แต่ `scrollTop` อาจมีทศนิยม ในขณะที่ `scrollHeight` และ `clientHeight` เป็นจำนวนเต็ม (integer) ผลลัพธ์ที่คำนวณได้จึงอาจต่างจากศูนย์เล็กน้อย
