# พิกัด (coordinates) มุมด้านนอก

เราอ่านพิกัดมุมด้านนอกได้จาก [elem.getBoundingClientRect()](https://developer.mozilla.org/en-US/docs/DOM/element.getBoundingClientRect) ในโค้ด (code) ต่อไปนี้ ให้ถือว่า `elem` กับ `field` อ้างถึงองค์ประกอบ (element) สนามตัวเดียวกัน

ถ้าลองในไฟล์ (file) เริ่มต้นของโจทย์ ให้เขียน `let elem = field;` ก่อนโค้ดข้างล่าง แล้วครอบทั้งส่วนที่คำนวณด้วยบล็อก (block) `{ ... }` เพื่อให้ตัวแปร (variable) `coords` ใช้ได้เฉพาะในบล็อกนั้น ชื่อนี้จะได้ไม่ชนกับ `id="coords"` ที่หน้าเว็บใช้แสดงพิกัดเมื่อเราคลิก

ให้ `answer1` เก็บพิกัดมุมซ้ายบน และ `answer2` เก็บพิกัดมุมขวาล่าง

```js
let coords = elem.getBoundingClientRect();

let answer1 = [coords.left, coords.top];
let answer2 = [coords.right, coords.bottom];
```

# มุมซ้ายบนด้านใน

ในตัวอย่างนี้ มุมด้านในอยู่ถัดจากมุมด้านนอกเข้ามาเท่ากับความหนาของเส้นขอบ (border) เราอ่านระยะจากขอบซ้ายและขอบบนได้จาก `clientLeft` และ `clientTop` ตามลำดับ

```js
let answer3 = [coords.left + field.clientLeft, coords.top + field.clientTop];
```

# มุมขวาล่างด้านใน

คราวนี้เราต้องลบความหนาของเส้นขอบออกจากพิกัดด้านนอก

วิธีหนึ่งคืออ่านความหนาของเส้นขอบขวาและเส้นขอบล่างจาก CSS

```js
let answer4 = [
  coords.right - parseInt(getComputedStyle(field).borderRightWidth),
  coords.bottom - parseInt(getComputedStyle(field).borderBottomWidth)
];
```

อีกวิธีที่สะดวกกว่าคือเริ่มจากพิกัดมุมซ้ายบนด้านใน แล้วบวกความกว้าง `clientWidth` ในแนวนอน และบวกความสูง `clientHeight` ในแนวตั้ง

```js
let answer4 = [
  coords.left + elem.clientLeft + elem.clientWidth,
  coords.top + elem.clientTop + elem.clientHeight
];
```
