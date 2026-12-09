importance: 5

---

# ข้อผิดพลาดเมื่อสร้างอินสแตนซ์ (instance)

ในตัวอย่างนี้ คลาส (class) `Rabbit` สืบทอดจาก `Animal`

เมื่อเรียก `new Rabbit("White Rabbit")` กลับเกิดข้อผิดพลาด ลองหาสาเหตุแล้วแก้โค้ดให้สร้างกระต่ายและแสดงชื่อของมันได้
```js run
class Animal {

  constructor(name) {
    this.name = name;
  }

}

class Rabbit extends Animal {
  constructor(name) {
    this.name = name;
    this.created = Date.now();
  }
}

*!*
let rabbit = new Rabbit("White Rabbit"); // ReferenceError
*/!*
alert(rabbit.name);
```
