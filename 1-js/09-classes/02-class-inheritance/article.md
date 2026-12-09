
# การสืบทอดคลาส (class inheritance)

สมมติว่าเรามีคลาสที่เขียนไว้แล้ว และอยากสร้างอีกคลาสหนึ่งให้ทำสิ่งเดียวกันได้ การสืบทอดช่วยให้คลาสใหม่ใช้สิ่งที่คลาสเดิมมีอยู่แล้วได้

จากนั้นเราก็เพิ่มความสามารถเฉพาะของคลาสใหม่ได้เลย

## คีย์เวิร์ด (keyword) `extends`

ลองเริ่มจากคลาส `Animal` ที่มีเมธอด (method) สำหรับให้สัตว์วิ่งและหยุด

```js
class Animal {
  constructor(name) {
    this.speed = 0;
    this.name = name;
  }
  run(speed) {
    this.speed = speed;
    alert(`${this.name} runs with speed ${this.speed}.`);
  }
  stop() {
    this.speed = 0;
    alert(`${this.name} stands still.`);
  }
}

let animal = new Animal("My animal");
```

เมื่อเรียก `new Animal("My animal")` เราจะได้ออบเจ็กต์ (object) ที่ตัวแปร (variable) `animal` อ้างถึง รูปนี้แสดงว่าเมธอดของมันอยู่บนโปรโตไทป์ (prototype)

![|alt="ออบเจ็กต์ animal มีชื่อ My animal และมี Animal.prototype เป็นโปรโตไทป์ซึ่งเก็บเมธอด run และ stop"](rabbit-animal-independent-animal.svg)

ทีนี้เราต้องการสร้างคลาส `Rabbit` สำหรับกระต่าย

กระต่ายเป็นสัตว์ชนิดหนึ่ง เราจึงอยากให้กระต่ายวิ่งและหยุดได้เหมือนสัตว์อื่น ถ้าให้ `Rabbit` สืบทอดจาก `Animal` กระต่ายก็ใช้เมธอดของ `Animal` ได้ทันที

รูปแบบการเขียนคือ `class Child extends Parent` โดย `Child` เป็นคลาสลูก (child class) ส่วน `Parent` เป็นคลาสแม่ (parent class)

ลองใช้รูปแบบนี้สร้างคลาส `Rabbit` แล้วเพิ่มเมธอดให้กระต่ายซ่อนตัวได้

```js
*!*
class Rabbit extends Animal {
*/!*
  hide() {
    alert(`${this.name} hides!`);
  }
}

let rabbit = new Rabbit("White Rabbit");

rabbit.run(5); // White Rabbit runs with speed 5.
rabbit.hide(); // White Rabbit hides!
```

ตอนนี้ `rabbit.hide()` เรียกเมธอดที่เราเขียนไว้ใน `Rabbit` ส่วน `rabbit.run(5)` เรียกเมธอดที่สืบทอดมาจาก `Animal`

เบื้องหลัง `extends` ใช้กลไกของโปรโตไทป์ โดยกำหนดให้ `Rabbit.prototype.[[Prototype]]` ชี้ไปที่ `Animal.prototype` เมื่อ JavaScript หาเมธอดใน `Rabbit.prototype` ไม่พบ ก็จะหาต่อใน `Animal.prototype`

![|alt="สายโปรโตไทป์เชื่อมจากกระต่ายไปยัง Rabbit.prototype ซึ่งมี hide แล้วต่อไปยัง Animal.prototype ซึ่งมี run และ stop"](animal-rabbit-extends.svg)

เมื่อเราเรียก `rabbit.run(5)` ตัว JavaScript จะค้นหา `run` ตามลำดับจากล่างขึ้นบนในรูป
1. เริ่มที่ตัวออบเจ็กต์ `rabbit` ซึ่งไม่มี `run`
2. ตามไปที่ `Rabbit.prototype` ซึ่งมี `hide` แต่ไม่มี `run`
3. การใช้ `extends` ทำให้ค้นหาต่อไปถึง `Animal.prototype` และพบเมธอด `run` ที่นี่

ออบเจ็กต์ที่มีมาให้ใน JavaScript ก็สืบทอดผ่านโปรโตไทป์ (prototypal inheritance) แบบนี้เช่นกัน ดังที่เห็นในบท <info:native-prototypes> ตัวอย่างเช่น `Date.prototype.[[Prototype]]` ชี้ไปที่ `Object.prototype` ออบเจ็กต์วันที่จึงเรียกเมธอดที่ออบเจ็กต์ทั่วไปใช้ได้ด้วย

````smart header="หลัง `extends` ใส่นิพจน์ (expression) ได้"
ถ้านิพจน์ให้ผลเป็นคลาสที่เราต้องการสืบทอด เราเขียนนิพจน์นั้นหลัง `extends` แทนชื่อคลาสได้

ตัวอย่างเช่น เราเรียกฟังก์ชัน (function) ให้สร้างคลาสแม่ได้

```js run
function f(phrase) {
  return class {
    sayHi() { alert(phrase); }
  };
}

*!*
class User extends f("Hello") {}
*/!*

new User().sayHi(); // Hello
```
ในที่นี้ `f("Hello")` คืนค่าคลาสหนึ่งออกมา `User` จึงสืบทอดจากคลาสนั้น และเมื่อเรียก `sayHi()` ก็จะเห็นข้อความ `Hello`

วิธีนี้มีประโยชน์เมื่อคลาสแม่ขึ้นอยู่กับหลายเงื่อนไข เราให้ฟังก์ชันสร้างคลาสตามเงื่อนไขเหล่านั้น แล้วให้คลาสลูกสืบทอดจากผลที่ได้
````

## การเขียนเมธอดทับ (overriding)

ถ้าเราไม่ได้เขียนเมธอดใดไว้ใน `Rabbit` กระต่ายจะใช้เมธอดชื่อนั้นที่สืบทอดมาจาก `Animal`

แต่ถ้าเราเขียน `stop()` ไว้ใน `Rabbit` ด้วย เมื่อเรียก `rabbit.stop()` ก็จะได้เมธอดที่เขียนใน `Rabbit`

```js
class Rabbit extends Animal {
  stop() {
    // เมื่อเรียก rabbit.stop() จะเข้ามาทำงานตรงนี้
    // แทนที่จะเรียก stop() ของ Animal
  }
}
```

บางครั้งเรายังต้องการให้เมธอดของคลาสแม่ทำงานเหมือนเดิม เพียงแต่อยากให้คลาสลูกทำอะไรเพิ่ม เราเขียนเมธอดชื่อเดิมในคลาสลูก แล้วเลือกได้ว่าจะเรียกเมธอดของคลาสแม่ก่อน ระหว่าง หรือหลังการทำงานส่วนที่เพิ่มเข้ามา

คีย์เวิร์ดที่ใช้คือ `super`

- `super.method(...)` เรียกเมธอดของคลาสแม่
- `super(...)` เรียกคอนสตรักเตอร์ (constructor) ของคลาสแม่ ใช้รูปแบบนี้ได้ภายในคอนสตรักเตอร์ของคลาสลูกเท่านั้น

ตัวอย่างนี้ให้กระต่ายหยุดด้วยวิธีเดิมของ `Animal` แล้วซ่อนตัวทันทีที่หยุด

```js run
class Animal {

  constructor(name) {
    this.speed = 0;
    this.name = name;
  }

  run(speed) {
    this.speed = speed;
    alert(`${this.name} runs with speed ${this.speed}.`);
  }

  stop() {
    this.speed = 0;
    alert(`${this.name} stands still.`);
  }

}

class Rabbit extends Animal {
  hide() {
    alert(`${this.name} hides!`);
  }

*!*
  stop() {
    super.stop(); // ให้กระต่ายหยุดด้วยเมธอดของคลาสแม่
    this.hide(); // แล้วค่อยซ่อนตัว
  }
*/!*
}

let rabbit = new Rabbit("White Rabbit");

rabbit.run(5); // White Rabbit runs with speed 5.
rabbit.stop(); // White Rabbit stands still. White Rabbit hides!
```

ทีนี้เมื่อเรียก `rabbit.stop()` เมธอดของ `Rabbit` จะเรียก `super.stop()` ให้กระต่ายหยุดก่อน แล้วจึงเรียก `this.hide()` ให้กระต่ายซ่อนตัว

````smart header="arrow function ไม่มี `super` ของตัวเอง"
ดังที่เราเห็นในบท <info:arrow-functions> เมื่อเขียน `super` ใน arrow function ค่าที่ใช้จะมาจากฟังก์ชันที่ครอบมันอยู่

ตัวอย่างนี้ส่ง arrow function ให้ `setTimeout` เรียกเมธอดของคลาสแม่หลังจากผ่านไปหนึ่งวินาที

```js
class Rabbit extends Animal {
  stop() {
    setTimeout(() => super.stop(), 1000); // เรียก stop ของคลาสแม่ในอีก 1 วินาที
  }
}
```

แม้จะเรียกภายหลัง แต่ `super` ใน arrow function ก็ยังหมายถึง `super` ในเมธอด `stop()` ถ้าเปลี่ยนเป็นฟังก์ชันธรรมดาอย่างในตัวอย่างถัดไป การเขียน `super.stop()` ตรงนี้จะทำให้เกิดข้อผิดพลาด (error)

```js
// Unexpected super
setTimeout(function() { super.stop() }, 1000);
```
````

## การเขียนคอนสตรักเตอร์ในคลาสลูก

ถ้าเมธอดที่ต้องการเขียนทับคือคอนสตรักเตอร์ จะมีขั้นตอนเพิ่มขึ้นมาอีกหน่อย

สังเกตว่าเราเรียก `new Rabbit("White Rabbit")` ได้ทั้งที่ยังไม่ได้เขียน `constructor` ใน `Rabbit` เลย

[ข้อกำหนดของ JavaScript](https://tc39.github.io/ecma262/#sec-runtime-semantics-classdefinitionevaluation) ระบุว่า ถ้าคลาสลูกไม่มี `constructor` ของตัวเอง จะได้คอนสตรักเตอร์ที่ทำงานเสมือนเราเขียนไว้ดังนี้

```js
class Rabbit extends Animal {
  // คลาสลูกที่ไม่ได้เขียนคอนสตรักเตอร์เองจะทำงานแบบนี้
*!*
  constructor(...args) {
    super(...args);
  }
*/!*
}
```

คอนสตรักเตอร์ที่ได้จะรับอาร์กิวเมนต์ (argument) ทั้งหมดที่ส่งมา แล้วส่งต่อให้คอนสตรักเตอร์ของคลาสแม่ผ่าน `super(...args)`

คราวนี้ลองเขียนคอนสตรักเตอร์ให้ `Rabbit` เอง เพื่อให้เรากำหนดได้ทั้งชื่อ `name` และความยาวหู `earLength`

```js run
class Animal {
  constructor(name) {
    this.speed = 0;
    this.name = name;
  }
  // ...
}

class Rabbit extends Animal {

*!*
  constructor(name, earLength) {
    this.speed = 0;
    this.name = name;
    this.earLength = earLength;
  }
*/!*

  // ...
}

*!*
// สร้างกระต่ายไม่ได้
let rabbit = new Rabbit("White Rabbit", 10); // ReferenceError เพราะใช้ this ก่อนเรียก super()
*/!*
```

เมื่อเรียก `new Rabbit("White Rabbit", 10)` โค้ดกลับเกิดข้อผิดพลาด ทำไมเราถึงสร้างกระต่ายไม่ได้?

ปัญหาอยู่ที่ลำดับการทำงานในคอนสตรักเตอร์ของ `Rabbit`

- **คอนสตรักเตอร์ของคลาสลูกต้องเรียก `super(...)` *ก่อน* ใช้ `this`**

ทำไมลำดับนี้จึงสำคัญ?

ลองดูว่าเมื่อเราใช้ `new` ออบเจ็กต์ที่ `this` จะอ้างถึงมาจากไหน

JavaScript แยกคอนสตรักเตอร์ของคลาสลูก (derived constructor) ออกจากฟังก์ชันทั่วไป ด้วยพร็อพเพอร์ตี้ (property) ภายในชื่อ `[[ConstructorKind]]` ซึ่งมีค่า `"derived"` สำหรับคอนสตรักเตอร์ของคลาสลูก

ค่านี้กำหนดว่าเมื่อเรียกด้วย `new` จะเกิดอะไรขึ้น

- เมื่อใช้ `new` กับฟังก์ชันธรรมดาที่ใช้เป็นคอนสตรักเตอร์ JavaScript จะสร้างออบเจ็กต์ว่างให้ `this` อ้างถึง
- แต่คอนสตรักเตอร์ของคลาสลูกจะรอให้คอนสตรักเตอร์ของคลาสแม่สร้างออบเจ็กต์ให้

ดังนั้นถ้ายังไม่ได้เรียกคอนสตรักเตอร์ของคลาสแม่ผ่าน `super(...)` ก็จะยังไม่มีออบเจ็กต์ให้ `this` อ้างถึง การใช้ `this` ตอนนั้นจึงทำให้เกิดข้อผิดพลาด

เราแก้คอนสตรักเตอร์ของ `Rabbit` ได้โดยเรียก `super(name)` ให้คลาสแม่กำหนดชื่อและความเร็วให้เรียบร้อย แล้วค่อยกำหนด `this.earLength`

```js run
class Animal {

  constructor(name) {
    this.speed = 0;
    this.name = name;
  }

  // ...
}

class Rabbit extends Animal {

  constructor(name, earLength) {
*!*
    super(name);
*/!*
    this.earLength = earLength;
  }

  // ...
}

*!*
// คราวนี้สร้างกระต่ายได้แล้ว
let rabbit = new Rabbit("White Rabbit", 10);
alert(rabbit.name); // White Rabbit
alert(rabbit.earLength); // 10
*/!*
```

### ข้อควรสังเกตเมื่อเขียนฟิลด์ของคลาส (class field) ทับ

```warn header="สำหรับผู้ที่เคยใช้คลาสมาแล้ว"
หัวข้อนี้เหมาะกับคนที่เคยใช้คลาสมาบ้าง จะเป็นคลาสในภาษาอื่นก็ได้

เราจะดูรายละเอียดที่ช่วยให้เข้าใจ JavaScript ลึกขึ้น และอธิบายสาเหตุของข้อผิดพลาดที่พบได้เป็นครั้งคราว

ถ้ายังตามตัวอย่างไม่ทัน ข้ามไปอ่านหัวข้อถัดไปแล้วค่อยกลับมาได้
```

นอกจากเมธอดแล้ว คลาสลูกยังกำหนดฟิลด์ชื่อเดียวกับฟิลด์ของคลาสแม่ได้

จุดที่ชวนสับสนคือ ถ้าคอนสตรักเตอร์ของคลาสแม่อ่านฟิลด์นั้น จะได้ค่าใด? JavaScript จัดการกรณีนี้ต่างจากภาษาอื่นหลายภาษา

ลองดูว่าโค้ดนี้แสดงชื่ออะไร

```js run
class Animal {
  name = 'animal';

  constructor() {
    alert(this.name); // (*)
  }
}

class Rabbit extends Animal {
  name = 'rabbit';
}

new Animal(); // animal
*!*
new Rabbit(); // animal
*/!*
```

`Rabbit` สืบทอดจาก `Animal` และกำหนดฟิลด์ `name` ของตัวเองให้มีค่าเป็น `'rabbit'`

เพราะ `Rabbit` ไม่ได้เขียนคอนสตรักเตอร์ไว้ คอนสตรักเตอร์ที่ได้จึงเรียกของ `Animal` ต่อ

ทั้งตอนที่เรียก `new Animal()` และ `new Rabbit()` บรรทัด `(*)` แสดงคำเดียวกันคือ `animal`

**เมื่อคอนสตรักเตอร์ของคลาสแม่อ่าน `this.name` ในตัวอย่างนี้ จะยังเห็นค่าที่คลาสแม่กำหนดไว้**

แล้วถ้าเมื่อสร้างกระต่าย คอนสตรักเตอร์เดียวกันนี้เรียกเมธอดที่คลาสลูกเขียนทับล่ะ?

ลองเปรียบเทียบผลกับตัวอย่างถัดไป

เราจะเปลี่ยนจากการอ่านฟิลด์ `this.name` มาเป็นการเรียกเมธอด `this.showName()`

```js run
class Animal {
  showName() {  // ใช้เมธอดนี้แทน this.name = 'animal'
    alert('animal');
  }

  constructor() {
    this.showName(); // เรียกเมธอดแทน alert(this.name);
  }
}

class Rabbit extends Animal {
  showName() {
    alert('rabbit');
  }
}

new Animal(); // animal
*!*
new Rabbit(); // rabbit
*/!*
```

คราวนี้ `new Animal()` แสดง `animal` ส่วน `new Rabbit()` แสดง `rabbit`

เมื่อสร้างกระต่าย คอนสตรักเตอร์ของ `Animal` เรียก `this.showName()` แล้วได้เมธอดที่ `Rabbit` เขียนทับไว้

แต่ในตัวอย่างก่อนหน้า คอนสตรักเตอร์เดียวกันอ่านฟิลด์ `this.name` แล้วได้ค่าของ `Animal`

เหตุใดเมธอดของ `Rabbit` จึงพร้อมให้เรียกใช้แล้ว แต่ฟิลด์ของ `Rabbit` ยังไม่มีค่าเป็น `'rabbit'`?

คำตอบอยู่ที่จังหวะที่ JavaScript กำหนดค่าเริ่มต้นให้ฟิลด์
- ในคลาสฐาน (base class) ที่ไม่ได้สืบทอดจากคลาสอื่น JavaScript กำหนดค่าฟิลด์ *ก่อน* เริ่มทำงานตามโค้ดในคอนสตรักเตอร์
- ในคลาสลูก (derived class) JavaScript กำหนดค่าฟิลด์ *ทันทีที่* `super()` ทำงานเสร็จ

`Rabbit` เป็นคลาสลูกที่ไม่ได้เขียน `constructor()` เอง คอนสตรักเตอร์ของมันจึงทำงานเหมือนเรียกเพียง `super(...args)`

เมื่อเราเรียก `new Rabbit()` คอนสตรักเตอร์ของ `Animal` จึงทำงานให้เสร็จก่อน ตอนที่มันอ่าน `this.name` มีเพียงฟิลด์ที่ `Animal` กำหนดไว้ หลังจาก `super()` ทำงานเสร็จ JavaScript จึงกำหนดค่า `name` ตามที่เขียนไว้ใน `Rabbit`

นี่เป็นรายละเอียดของ JavaScript ที่ทำให้ฟิลด์กับเมธอดให้ผลต่างกัน

เราจะสังเกตเห็นความต่างนี้เมื่อคอนสตรักเตอร์ของคลาสแม่ใช้ฟิลด์ที่คลาสลูกเขียนทับ จึงเป็นกรณีที่พบไม่บ่อยนัก

ถ้าต้องการให้คลาสลูกกำหนดผลที่ได้ตั้งแต่ในคอนสตรักเตอร์ของคลาสแม่ เราอาจเปลี่ยนไปใช้เมธอด หรือใช้ getter/setter สำหรับอ่านและเขียนค่าแทนฟิลด์

## `super` หาเมธอดได้อย่างไรด้วย [[HomeObject]]

```warn header="รายละเอียดเพิ่มเติม"
ถ้าเพิ่งอ่านบทนี้เป็นครั้งแรก จะข้ามหัวข้อนี้ไปก่อนก็ได้

เราจะดูว่า JavaScript จัดการการสืบทอดและการเรียก `super` ภายในอย่างไร
```

ที่ผ่านมาเราใช้ `super` เรียกเมธอดของคลาสแม่ได้ ทีนี้ลองนึกดูว่า JavaScript รู้ได้อย่างไรว่าต้องเริ่มหาเมธอดที่ไหน

ความรู้เรื่อง `this` และโปรโตไทป์ที่เรามีอยู่ยังตอบคำถามนี้ได้ไม่ครบ

เมื่อเมธอดทำงาน `this` จะอ้างถึงออบเจ็กต์ที่เราใช้เรียกเมธอด ถ้าภายในเมธอดมี `super.method()` อยู่ด้วย JavaScript จะรู้ได้อย่างไรว่าต้องเลือก `method` จากโปรโตไทป์ตัวไหน?

เราอาจนึกถึง `this.__proto__.method` เพราะรู้จักทั้ง `this` และโปรโตไทป์ของมัน แต่เมื่อมีการสืบทอดหลายชั้น วิธีนี้จะเกิดปัญหา

ลองใช้ออบเจ็กต์ธรรมดาแสดงให้เห็นว่าเกิดอะไรขึ้น จะได้ไม่ต้องนึกถึงคลาสไปพร้อมกัน

ถ้าสนใจเพียงว่า JavaScript ใช้วิธีไหนจริง ๆ ข้ามไปดูหัวข้อ `[[HomeObject]]` ด้านล่างได้เลย

ในตัวอย่างนี้ `rabbit.__proto__` คือ `animal` เราจะลองเรียก `animal.eat` จากใน `rabbit.eat()` โดยค้นหาผ่าน `this.__proto__`

```js run
let animal = {
  name: "Animal",
  eat() {
    alert(`${this.name} eats.`);
  }
};

let rabbit = {
  __proto__: animal,
  name: "Rabbit",
  eat() {
*!*
    // ลองสมมติว่า super.eat() ทำงานแบบนี้
    this.__proto__.eat.call(this); // (*)
*/!*
  }
};

rabbit.eat(); // Rabbit eats.
```

บรรทัด `(*)` หา `eat` เจอบน `animal` แล้วใช้ `.call(this)` เพื่อให้ `this` ในเมธอดยังเป็น `rabbit` ถ้าเรียกตรง ๆ ว่า `this.__proto__.eat()` ค่า `this` ในเมธอดจะกลายเป็น `animal`

วิธีนี้ใช้ได้ในตัวอย่างแรก เราจึงเห็นข้อความ `Rabbit eats.`

แต่จะเกิดอะไรขึ้นเมื่อเพิ่มออบเจ็กต์ `longEar` ให้สืบทอดจาก `rabbit` อีกชั้นหนึ่ง?

```js run
let animal = {
  name: "Animal",
  eat() {
    alert(`${this.name} eats.`);
  }
};

let rabbit = {
  __proto__: animal,
  eat() {
    // ...ทำสิ่งที่กระต่ายต้องทำ แล้วเรียกเมธอดของ animal
    this.__proto__.eat.call(this); // (*)
  }
};

let longEar = {
  __proto__: rabbit,
  eat() {
    // ...ทำสิ่งที่เกี่ยวกับหูยาว แล้วเรียกเมธอดของ rabbit
    this.__proto__.eat.call(this); // (**)
  }
};

*!*
longEar.eat(); // Error: Maximum call stack size exceeded
*/!*
```

คราวนี้ `longEar.eat()` เรียกเมธอดซ้ำจนเกิดข้อผิดพลาด

ลองไล่จากจุดที่เรียก `longEar.eat()` ค่า `this` ในเมธอดคือ `longEar` และเมื่อใช้ `.call(this)` เราก็ส่งออบเจ็กต์ตัวเดิมต่อไป ทั้งที่บรรทัด `(**)` และที่บรรทัด `(*)` ค่า `this` จึงเป็น `longEar` เหมือนกัน

ทั้งสองบรรทัดจึงได้ `rabbit` จาก `this.__proto__` แล้วเรียก `rabbit.eat` ซ้ำ โดยไม่มีโอกาสขึ้นไปถึง `animal.eat`

รูปนี้แสดงจุดที่การเรียกเมธอดวนกลับมาที่เดิม

![|alt="longEar.eat เรียก rabbit.eat โดยที่ this ยังเป็น longEar เมื่อ rabbit.eat ตามโปรโตไทป์ของ this จึงกลับมาเรียกตัวเอง"](this-super-loop.svg)

1. ใน `longEar.eat()` บรรทัด `(**)` เรียก `rabbit.eat` และส่ง `longEar` ให้เป็น `this`
    ```js
    // ใน longEar.eat() ค่า this คือ longEar
    this.__proto__.eat.call(this) // (**)
    // จึงเท่ากับ
    longEar.__proto__.eat.call(this)
    // หรือก็คือ
    rabbit.eat.call(this);
    ```
2. ใน `rabbit.eat` บรรทัด `(*)` เราตั้งใจจะเรียกเมธอดจากโปรโตไทป์ที่สูงขึ้นไปอีกชั้น แต่เพราะ `this` ยังเป็น `longEar` เมื่ออ่าน `this.__proto__.eat` จึงได้ `rabbit.eat` อีกครั้ง

    ```js
    // ใน rabbit.eat() ค่า this ยังเป็น longEar
    this.__proto__.eat.call(this) // (*)
    // จึงเท่ากับ
    longEar.__proto__.eat.call(this)
    // กลับมาเรียกเมธอดเดิมอีกครั้ง
    rabbit.eat.call(this);
    ```

3. `rabbit.eat` จึงเรียกตัวเองซ้ำไปเรื่อย ๆ จนเกิดข้อผิดพลาด

ค่าของ `this` เพียงอย่างเดียวจึงไม่พอให้เราหาเมธอดที่ถูกต้อง

### `[[HomeObject]]`

JavaScript แก้ปัญหานี้ด้วยพร็อพเพอร์ตี้ภายในของฟังก์ชันที่ชื่อว่า `[[HomeObject]]`

ถ้าเราเขียน `eat() { ... }` ในออบเจ็กต์ `rabbit` ค่า `[[HomeObject]]` ของเมธอดจะชี้ไปที่ `rabbit` ถ้าเขียนเมธอดเดียวกันในคลาส `Rabbit` ค่านี้จะชี้ไปที่ `Rabbit.prototype` ซึ่งเป็นที่เก็บเมธอดนั้น

`super` จะเริ่มค้นหาเมธอดที่โปรโตไทป์ของออบเจ็กต์ที่ `[[HomeObject]]` อ้างถึง

ลองดูอีกครั้งกับออบเจ็กต์ธรรมดาสามตัวเดิม

```js run
let animal = {
  name: "Animal",
  eat() {         // animal.eat.[[HomeObject]] == animal
    alert(`${this.name} eats.`);
  }
};

let rabbit = {
  __proto__: animal,
  name: "Rabbit",
  eat() {         // rabbit.eat.[[HomeObject]] == rabbit
    super.eat();
  }
};

let longEar = {
  __proto__: rabbit,
  name: "Long Ear",
  eat() {         // longEar.eat.[[HomeObject]] == longEar
    super.eat();
  }
};

*!*
// คราวนี้เรียกเมธอดต่อกันได้ครบ
longEar.eat();  // Long Ear eats.
*/!*
```

ใน `longEar.eat` ค่า `[[HomeObject]]` คือ `longEar` ดังนั้น `super.eat()` จึงไปที่ `rabbit.eat` ส่วนใน `rabbit.eat` ค่า `[[HomeObject]]` คือ `rabbit` จึงหาเมธอดเจอที่ `animal` การเลือกว่าจะหาเมธอดที่ไหนไม่ต้องอาศัย `this` ส่วน `this.name` ในเมธอดที่แสดงข้อความยังเป็นชื่อของ `longEar` เราจึงเห็น `Long Ear eats.`

### เมธอดจำได้ว่าเรานิยามไว้ที่ไหน

ปกติแล้วฟังก์ชันใน JavaScript ไม่ได้ผูกติดอยู่กับออบเจ็กต์ใดออบเจ็กต์หนึ่ง เราจึงนำฟังก์ชันเดียวกันไปใช้เป็นเมธอดของออบเจ็กต์อื่น แล้วเรียกด้วยค่า `this` ที่ต่างออกไปได้

แต่เมธอดมี `[[HomeObject]]` ที่จดจำว่าเรานิยามเมธอดไว้ที่ไหน เราเปลี่ยนค่านี้ภายหลังไม่ได้ แม้จะนำเมธอดไปใช้กับออบเจ็กต์อีกตัว

ส่วนของภาษาที่ใช้ `[[HomeObject]]` คือ `super` ถ้าในเมธอดไม่มี `super` เราก็นำไปใช้กับออบเจ็กต์อื่นได้ตามปกติ แต่ถ้ามี `super` ผลที่ได้อาจผิดจากที่คาด

ตัวอย่างนี้นำเมธอดของกระต่ายไปใช้กับต้นไม้ ลองทายดูว่าต้นไม้จะทักทายว่าอะไร

```js run
let animal = {
  sayHi() {
    alert(`I'm an animal`);
  }
};

// rabbit สืบทอดจาก animal
let rabbit = {
  __proto__: animal,
  sayHi() {
    super.sayHi();
  }
};

let plant = {
  sayHi() {
    alert("I'm a plant");
  }
};

// tree สืบทอดจาก plant
let tree = {
  __proto__: plant,
*!*
  sayHi: rabbit.sayHi // (*)
*/!*
};

*!*
tree.sayHi();  // I'm an animal (?!?)
*/!*
```

แม้ `tree` จะสืบทอดจาก `plant` แต่เมื่อเรียก `tree.sayHi()` กลับเห็นข้อความ `I'm an animal`

ลองไล่ดูว่า `super` ในเมธอดนั้นหา `sayHi` เจอที่ไหน
- บรรทัด `(*)` กำหนดให้ `tree.sayHi` ใช้เมธอดเดียวกับ `rabbit.sayHi` เพื่อจะได้ไม่ต้องเขียนเมธอดซ้ำ
- เมธอดนี้นิยามไว้ใน `rabbit` ค่า `[[HomeObject]]` ของมันจึงเป็น `rabbit` และยังเป็นตัวเดิมแม้จะเรียกเมธอดผ่าน `tree`
- เมื่อถึง `super.sayHi()` JavaScript จึงค้นหาที่โปรโตไทป์ของ `rabbit` แล้วพบเมธอดของ `animal`

รูปนี้แสดงความสัมพันธ์ระหว่างออบเจ็กต์ทั้งสี่กับเมธอดที่ใช้ร่วมกัน

![|alt="tree กับ rabbit ใช้เมธอด sayHi เดียวกัน ซึ่งมี rabbit เป็น HomeObject การเรียก super.sayHi() จึงไปถึง animal แม้ tree จะสืบทอดจาก plant"](super-homeobject-wrong.svg)

### รูปแบบการเขียนเมธอดมีผลต่อ `super`

ทั้งเมธอดของคลาสและเมธอดของออบเจ็กต์ธรรมดามี `[[HomeObject]]` สำหรับออบเจ็กต์ธรรมดา เราต้องประกาศเมธอดด้วยรูปแบบ `method() { ... }` จึงจะได้คุณสมบัตินี้

การเขียน `method: function() { ... }` ก็ดูเหมือนจะให้ผลคล้ายกัน เพราะเราได้พร็อพเพอร์ตี้ที่มีค่าเป็นฟังก์ชันเหมือนกัน แต่ JavaScript แยกสองรูปแบบนี้ออกจากกัน

ในตัวอย่างนี้ `eat: function() { ... }` ไม่ได้กำหนด `[[HomeObject]]` ให้ฟังก์ชัน การเขียน `super.eat()` ภายในฟังก์ชันนี้จึงเป็นข้อผิดพลาดทางไวยากรณ์ (syntax error)

```js run
let animal = {
  eat: function() { // ลองเขียนแบบนี้แทนรูปแบบเมธอด eat() { ... }
    // ...
  }
};

let rabbit = {
  __proto__: animal,
  eat: function() {
    super.eat();
  }
};

*!*
rabbit.eat();  // ใช้ super ไม่ได้ เพราะฟังก์ชันนี้ไม่มี [[HomeObject]]
*/!*
```

## สรุป

1. เขียน `class Child extends Parent` เพื่อให้คลาสลูกสืบทอดจากคลาสแม่
    - `Child.prototype.__proto__` จะชี้ไปที่ `Parent.prototype` อินสแตนซ์ (instance) ของ `Child` จึงใช้เมธอดของ `Parent` ได้
2. เมื่อเขียนคอนสตรักเตอร์ในคลาสลูก
    - เรียกคอนสตรักเตอร์ของคลาสแม่ด้วย `super(...)` ก่อนใช้ `this`
3. เมื่อเขียนเมธอดอื่นทับในคลาสลูก
    - ใช้ `super.method()` ภายในเมธอดของ `Child` เพื่อเรียกเมธอดของ `Parent`
4. เมธอดจำตำแหน่งที่นิยามไว้
    - `[[HomeObject]]` อ้างถึงออบเจ็กต์ที่นิยามเมธอดไว้ `super` จึงรู้ว่าจะเริ่มค้นหาที่โปรโตไทป์ของออบเจ็กต์ใด
    - ถ้านำเมธอดที่ใช้ `super` ไปใช้กับออบเจ็กต์อื่น `super` ยังเริ่มค้นหาจากที่เดิม ผลที่ได้จึงอาจต่างจากที่คาด

สำหรับ arrow function
- ทั้ง `this` และ `super` มาจากบริบทที่ครอบ arrow function อยู่ เราจึงเรียก `super` ใน arrow function ที่เขียนไว้ภายในเมธอดได้
