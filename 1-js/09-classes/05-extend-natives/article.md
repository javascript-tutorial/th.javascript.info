
# การสืบทอดจากคลาส (class) ที่ JavaScript มีให้

เราเขียนคลาสที่สืบทอดจากคลาสมาตรฐานของภาษา (built-in class) อย่าง `Array` หรือ `Map` ได้

ลองสร้าง `PowerArray` โดยสืบทอดจาก `Array` แล้วเพิ่มเมธอด (method) ชื่อ `isEmpty` ไว้ตรวจว่าอาร์เรย์ (array) ว่างหรือไม่

```js run
// ลองเพิ่มเมธอดหนึ่งตัว จะเพิ่มอีกก็ได้
class PowerArray extends Array {
  isEmpty() {
    return this.length === 0;
  }
}

let arr = new PowerArray(1, 2, 5, 10, 50);
alert(arr.isEmpty()); // false

let filteredArr = arr.filter(item => item >= 10);
alert(filteredArr); // 10,50
alert(filteredArr.isEmpty()); // false
```

สังเกตว่าแม้จะกรองข้อมูลไปแล้ว เรายังเรียก `filteredArr.isEmpty()` ได้ เพราะผลที่ได้จาก `filter` ยังเป็นออบเจ็กต์ (object) ของคลาสลูก (child class) `PowerArray` เมธอดอย่าง `filter` และ `map` เลือกคอนสตรักเตอร์ (constructor) ที่จะใช้สร้างอาร์เรย์ผลลัพธ์ผ่านพร็อพเพอร์ตี้ (property) `constructor` ของอาร์เรย์เดิม

ในตัวอย่างนี้
```js
arr.constructor === PowerArray
```

เมื่อเรียก `arr.filter(item => item >= 10)` เมธอดจะใช้ `PowerArray` สร้างอาร์เรย์ที่เก็บค่าซึ่งผ่านเงื่อนไข ผลลัพธ์จึงมีเมธอด `isEmpty` ให้เรียกต่อได้

ถ้าอยากเลือกเองว่าจะให้ผลลัพธ์เป็นอาร์เรย์ชนิดไหน เราก็กำหนดได้

เรากำหนดคอนสตรักเตอร์สำหรับผลลัพธ์ได้โดยเขียน getter แบบสแตติก (static getter) ด้วย `static get [Symbol.species]()` ในคลาส เมื่อ `map` หรือ `filter` สร้างอาร์เรย์ใหม่ จะใช้คอนสตรักเตอร์ที่ getter นี้คืนมา

ถ้าต้องการอาร์เรย์ธรรมดา ก็ให้ getter คืนค่า `Array` ดังตัวอย่าง

```js run
class PowerArray extends Array {
  isEmpty() {
    return this.length === 0;
  }

*!*
  // ให้เมธอดอย่าง filter ใช้ Array เป็นคอนสตรักเตอร์
  static get [Symbol.species]() {
    return Array;
  }
*/!*
}

let arr = new PowerArray(1, 2, 5, 10, 50);
alert(arr.isEmpty()); // false

// filter สร้างอาร์เรย์ใหม่ด้วยคอนสตรักเตอร์ที่ได้จาก arr.constructor[Symbol.species]
let filteredArr = arr.filter(item => item >= 10);

*!*
// filteredArr เป็นอาร์เรย์ธรรมดา จึงไม่มีเมธอด isEmpty ของ PowerArray
*/!*
alert(filteredArr.isEmpty()); // Error: filteredArr.isEmpty is not a function
```

คราวนี้ `filter` คืนอาร์เรย์ธรรมดา เมื่อเรียก `filteredArr.isEmpty()` จึงเกิดข้อผิดพลาด

```smart header="Symbol.species ใน Map และ Set"
คอลเลกชัน (collection) อย่าง `Map` และ `Set` ก็มี getter สำหรับ `Symbol.species` เช่นกัน แต่เมธอดมาตรฐานของ `Map` และ `Set` ใน ECMAScript 2026 ไม่ได้ใช้ getter นี้เลือกคอนสตรักเตอร์
```

## เมธอดแบบสแตติก (static method) ของคลาสมาตรฐาน

คลาสมาตรฐานมีเมธอดแบบสแตติกที่เราเรียกผ่านตัวคลาสได้ เช่น `Object.keys` และ `Array.isArray`

ในบทก่อนเราเห็นว่าคลาสมาตรฐานมีการสืบทอดระหว่างกัน เช่น อาร์เรย์สืบทอดเมธอดมาจาก `Object.prototype`

เมื่อเราเขียนคลาสลูกด้วย `extends` คลาสลูกจะสืบทอดทั้งเมธอดแบบสแตติกและเมธอดที่เรียกผ่านอินสแตนซ์ (instance) ดังที่เห็นในบท [](info:static-properties-methods#statics-and-inheritance)

แต่ในกรณีของคลาสมาตรฐานอย่าง `Array` หรือ `Date` การสืบทอดจาก `Object` เกิดขึ้นเฉพาะฝั่งอินสแตนซ์

ตัวอย่างเช่น อินสแตนซ์ของทั้ง `Array` และ `Date` เรียกเมธอดจาก `Object.prototype` ได้ แต่เมื่อดูที่ตัวคลาสเอง `Array.[[Prototype]]` ไม่ได้ชี้ไปที่ `Object` ตัว `Array` และ `Date` จึงไม่ได้รับเมธอดแบบสแตติกอย่าง `Object.keys` มาให้เรียกเป็น `Array.keys()` หรือ `Date.keys()`

ลองดูว่าโปรโตไทป์ (prototype) ของ `Date` เชื่อมกับ `Object.prototype` ตรงไหน

![|alt="Date.prototype สืบทอดจาก Object.prototype ส่วนคอนสตรักเตอร์ Date กับ Object ต่างก็แยกจากกัน"](object-date-inheritance.svg)

ในภาพ ลูกศรจาก `Date.prototype` ชี้ไปที่ `Object.prototype` แต่ตัวคอนสตรักเตอร์ `Date` เองไม่มีลูกศรชี้ไปที่ `Object`

ความต่างจากการเขียน `extends` อยู่ตรงนี้เอง เมื่อเราเขียนคลาสลูกด้วย `extends` ตัวคอนสตรักเตอร์ของคลาสลูกจะสืบทอดจากคอนสตรักเตอร์ของคลาสแม่ (parent class) ด้วย
