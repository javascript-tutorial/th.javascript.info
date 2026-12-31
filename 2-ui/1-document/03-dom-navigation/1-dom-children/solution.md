เราเข้าถึงโหนด (node) ที่โจทย์ถามได้หลายวิธี ลองดูตัวอย่างต่อไปนี้


เริ่มจาก `<div>` ซึ่งเป็นลูกตัวแรกของ `<body>` เมื่อนับเฉพาะองค์ประกอบ (element)

```js
document.body.firstElementChild
// หรือ
document.body.children[0]
// หรือใช้ตำแหน่งที่สอง เพราะโหนดแรกเป็นข้อความที่มีแต่การขึ้นบรรทัดใหม่และช่องว่าง
document.body.childNodes[1]
```

ส่วน `<ul>` เป็นองค์ประกอบลูกตัวที่สองและเป็นตัวสุดท้ายของ `<body>` ในหน้านี้

```js
document.body.lastElementChild
// หรือ
document.body.children[1]
```

ถ้าต้องการ `<li>` ตัวที่สองที่มีข้อความว่า `Pete` ให้เริ่มจาก `<ul>` แล้วหาลูกตัวสุดท้ายที่เป็นองค์ประกอบ

```js
// เข้าถึง <ul> ก่อน แล้วจึงไปยังองค์ประกอบลูกตัวสุดท้าย
document.body.lastElementChild.lastElementChild
```
