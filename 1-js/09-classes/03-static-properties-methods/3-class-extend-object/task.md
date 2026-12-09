importance: 3

---

# ถ้าเขียนให้คลาส (class) สืบทอดจาก Object จะต่างกันอย่างไร?

โดยปกติ ออบเจ็กต์ (object) สืบทอดจาก `Object.prototype` จึงเรียกเมธอด (method) ที่ใช้ได้กับออบเจ็กต์ทั่วไป เช่น `hasOwnProperty` ได้

ลองดูตัวอย่างของ `Rabbit`

```js run
class Rabbit {
  constructor(name) {
    this.name = name;
  }
}

let rabbit = new Rabbit("Rab");

*!*
// เมธอด hasOwnProperty สืบทอดมาจาก Object.prototype
alert( rabbit.hasOwnProperty('name') ); // true
*/!*
```

ถ้าเปลี่ยนจาก `class Rabbit` เป็น `class Rabbit extends Object` ผลจะยังเหมือนเดิมไหม?

ลองอธิบายว่าคลาสสองแบบนี้ต่างกันตรงไหน

โค้ดด้านล่างนี้เกิดข้อผิดพลาด ลองหาสาเหตุแล้วแก้ให้บรรทัดสุดท้ายแสดง `true` ได้เหมือนตัวอย่างแรก

```js
class Rabbit extends Object {
  constructor(name) {
    this.name = name;
  }
}

let rabbit = new Rabbit("Rab"); // เกิดข้อผิดพลาดขณะสร้างกระต่าย

alert( rabbit.hasOwnProperty('name') );
```
