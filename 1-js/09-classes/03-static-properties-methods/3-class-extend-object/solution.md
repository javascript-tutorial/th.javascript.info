เริ่มจากข้อผิดพลาดที่เกิดตอนสร้าง `rabbit` ในตัวอย่างที่สอง

เมื่อคลาส (class) `Rabbit` สืบทอดจาก `Object` คอนสตรักเตอร์ (constructor) ของ `Rabbit` ต้องเรียก `super()` ก่อนจึงจะใช้ `this` ได้ ในโจทย์ เราพยายามเขียน `this.name` ตั้งแต่ก่อนเรียก `super()`

แก้โดยเรียกคอนสตรักเตอร์ของคลาสแม่ (parent class) ก่อนบรรทัดที่ใช้ `this`

```js run
class Rabbit extends Object {
  constructor(name) {
*!*
    super(); // เรียกคอนสตรักเตอร์ของคลาสแม่ก่อนใช้ this
*/!*
    this.name = name;
  }
}

let rabbit = new Rabbit("Rab");

alert( rabbit.hasOwnProperty('name') ); // true
```

ตอนนี้ `rabbit.hasOwnProperty('name')` ให้ผลเป็น `true` ทั้งสองตัวอย่างแล้ว

ถึงอย่างนั้น `class Rabbit extends Object` กับ `class Rabbit` ก็ยังสืบทอดต่างกัน

เมื่อใช้ `extends` จะเกิดความเชื่อมโยงผ่านโปรโตไทป์ (prototype) สองแห่ง

1. `Rabbit.prototype` ของคลาสลูก (child class) สืบทอดจาก `Object.prototype` ของคลาสแม่ เส้นทางนี้ใช้หาเมธอด (method) ที่เรียกผ่านอินสแตนซ์ (instance)
2. ตัวคอนสตรักเตอร์ของคลาสลูกเองสืบทอดจากคอนสตรักเตอร์ของคลาสแม่ เส้นทางนี้ใช้หาเมธอดแบบสแตติก (static)

เมื่อตรวจทั้งสองเส้นทางใน `class Rabbit extends Object` จึงได้ผลดังนี้

```js run
class Rabbit extends Object {}

alert( Rabbit.prototype.__proto__ === Object.prototype ); // (1) true
alert( Rabbit.__proto__ === Object ); // (2) true
```

ตัวคลาส `Rabbit` จึงเรียกเมธอดแบบสแตติกของ `Object` ได้ เช่น `getOwnPropertyNames`

```js run
class Rabbit extends Object {}

*!*
// โดยปกติเราจะเรียก Object.getOwnPropertyNames
alert ( Rabbit.getOwnPropertyNames({a: 1, b: 2})); // a,b
*/!*
```

แล้วถ้าประกาศแค่ `class Rabbit` ล่ะ? คราวนี้ `Rabbit.__proto__` จะชี้ไปยัง `Function.prototype` โดยตรง

ลองตรวจเส้นทางเดิมทั้งสองแห่งอีกครั้ง

```js run
class Rabbit {}

alert( Rabbit.prototype.__proto__ === Object.prototype ); // (1) true
alert( Rabbit.__proto__ === Object ); // (2) false (!)
alert( Rabbit.__proto__ === Function.prototype ); // เช่นเดียวกับฟังก์ชันทั่วไป

*!*
// เกิดข้อผิดพลาด เพราะ Rabbit ไม่มีเมธอดนี้
alert ( Rabbit.getOwnPropertyNames({a: 1, b: 2})); // Error
*/!*
```

อินสแตนซ์ยังคงสืบทอดเมธอดจาก `Object.prototype` แต่ตัวคลาส `Rabbit` ในตัวอย่างนี้หาเมธอดแบบสแตติกของ `Object` ไม่เจอ

อย่างไรก็ตาม ทั้งสองคลาสใช้เมธอดของฟังก์ชัน (function) เช่น `call` และ `bind` ได้ เพราะเมธอดเหล่านี้อยู่บน `Function.prototype` แม้จะเขียน `extends Object` เส้นทางก็ยังไปถึงที่เดียวกัน เนื่องจาก `Object.__proto__ === Function.prototype`

ภาพนี้แสดงเส้นทางค้นหาเมธอดจากตัวคลาสทั้งสองแบบ

![|alt="ถ้าประกาศเพียง class Rabbit การค้นหาจะไปจาก Rabbit ถึง Function.prototype โดยตรง ถ้าใช้ extends Object จะผ่าน Object ก่อน"](rabbit-extends-object.svg)

สรุปความแตกต่างได้สองข้อ

| class Rabbit | class Rabbit extends Object  |
|--------------|------------------------------|
| เริ่มใช้ `this` ในคอนสตรักเตอร์ได้เลย | ต้องเรียก `super()` ก่อนใช้ `this` ในคอนสตรักเตอร์ |
| `Rabbit.__proto__ === Function.prototype` | `Rabbit.__proto__ === Object` |
