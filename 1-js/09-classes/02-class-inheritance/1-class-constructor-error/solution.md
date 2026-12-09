คอนสตรักเตอร์ (constructor) ของคลาสลูก (derived class) ใช้ `this` ได้หลังจากที่เรียก `super(...)` แล้ว ในตัวอย่างนี้ `Animal` มีคอนสตรักเตอร์ที่กำหนด `this.name` ให้อยู่แล้ว

ให้ `Rabbit` เรียก `super(name)` เพื่อส่งชื่อให้ `Animal` จากนั้นจึงกำหนด `this.created` ได้

```js run
class Animal {

  constructor(name) {
    this.name = name;
  }

}

class Rabbit extends Animal {
  constructor(name) {
    *!*
    super(name);
    */!*
    this.created = Date.now();
  }
}

*!*
let rabbit = new Rabbit("White Rabbit"); // คราวนี้สร้างกระต่ายได้แล้ว
*/!*
alert(rabbit.name); // White Rabbit
```
