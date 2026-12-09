# ตรวจสอบคลาส (class) ด้วย instanceof

ตัวดำเนินการ (operator) `instanceof` ใช้ตรวจว่าออบเจ็กต์ (object) เป็นอินสแตนซ์ (instance) ของคลาสที่ระบุหรือไม่ ตามปกติ ออบเจ็กต์ที่สร้างจากคลาสลูก (child class) จะผ่านการตรวจทั้งกับคลาสลูกและกับคลาสแม่ (parent class)

เรานำผลนี้ไปใช้ได้ เช่น เมื่อเขียนฟังก์ชัน (function) ที่รับอาร์กิวเมนต์ (argument) ได้หลายชนิดและเลือกวิธีจัดการตามชนิดที่ได้รับ ฟังก์ชันที่ทำงานได้หลายรูปแบบเช่นนี้เรียกว่า *polymorphic function*

## ตัวดำเนินการ instanceof [#ref-instanceof]

เราเขียนออบเจ็กต์ที่จะตรวจไว้ทางซ้าย และคลาสไว้ทางขวา
```js
obj instanceof Class
```

ในการตรวจตามปกติ ถ้า `obj` เป็นอินสแตนซ์ของ `Class` หรือของคลาสที่สืบทอดจาก `Class` นิพจน์ (expression) นี้จะคืนค่า `true`

ลองตรวจออบเจ็กต์ที่สร้างจากคลาส `Rabbit`

```js run
class Rabbit {}
let rabbit = new Rabbit();

// rabbit เป็นอินสแตนซ์ของ Rabbit หรือไม่?
*!*
alert( rabbit instanceof Rabbit ); // true
*/!*
```

ถ้าใช้ฟังก์ชันคอนสตรักเตอร์ (constructor function) สร้างออบเจ็กต์ ก็ตรวจได้เหมือนกัน

```js run
*!*
// คราวนี้ประกาศฟังก์ชันแทนคลาส
function Rabbit() {}
*/!*

alert( new Rabbit() instanceof Rabbit ); // true
```

เรายังใช้ `instanceof` กับคลาสมาตรฐานของภาษา (built-in class) อย่าง `Array` ได้ด้วย

```js run
let arr = [1, 2, 3];
alert( arr instanceof Array ); // true
alert( arr instanceof Object ); // true
```

อาร์เรย์ (array) `arr` ให้ผล `true` ทั้งสองครั้ง เพราะโปรโตไทป์ (prototype) ของอาร์เรย์สืบทอดจาก `Object.prototype` อีกทอดหนึ่ง

ตามปกติ `instanceof` จะไล่ดูสายโปรโตไทป์ (prototype chain) แต่เรากำหนดวิธีตรวจเองได้ด้วยเมธอดแบบสแตติก (static method) ที่ใช้ `Symbol.hasInstance` เป็นชื่อ

ลองไล่ดูว่า `obj instanceof Class` ตัดสินผลอย่างไร

1. ถ้าคลาสมีเมธอด `[Symbol.hasInstance]` ที่กำหนดวิธีตรวจไว้เป็นพิเศษ ไม่ว่าจะเขียนไว้ในคลาสนั้นหรือสืบทอดมา `instanceof` จะเรียก `Class[Symbol.hasInstance](obj)` แล้วใช้ผลนั้นตัดสินว่าเป็น `true` หรือ `false` เราจึงเขียนเงื่อนไขการตรวจไว้ในเมธอดนี้ได้

    ตัวอย่างนี้ใช้ค่าของพร็อพเพอร์ตี้ (property) ชื่อ `canEat` ตัดสินว่าออบเจ็กต์เป็นสัตว์หรือไม่

    ```js run
    // กำหนดวิธีตรวจสำหรับ instanceof เอง
    // ถ้าค่า canEat ทำให้เงื่อนไขเป็นจริง ให้ถือว่าเป็นสัตว์
    class Animal {
      static [Symbol.hasInstance](obj) {
        if (obj.canEat) return true;
      }
    }

    let obj = { canEat: true };

    alert(obj instanceof Animal); // true เพราะเรียก Animal[Symbol.hasInstance](obj)
    ```

2. คลาสส่วนใหญ่ใช้เมธอด `[Symbol.hasInstance]` มาตรฐาน ซึ่งตรวจว่าในสายโปรโตไทป์ของ `obj` มีออบเจ็กต์ที่ตรงกับ `Class.prototype` หรือไม่

    ให้เริ่มจากโปรโตไทป์ของ `obj` แล้วไล่ขึ้นไปทีละชั้น
    ```js
    obj.__proto__ === Class.prototype?
    obj.__proto__.__proto__ === Class.prototype?
    obj.__proto__.__proto__.__proto__ === Class.prototype?
    ...
    // ถ้าพบออบเจ็กต์ที่ตรงกัน ให้คืนค่า true
    // ถ้าถึงปลายสายแล้วยังไม่พบ ให้คืนค่า false
    ```

    ในตัวอย่างแรก `rabbit.__proto__ === Rabbit.prototype` จึงพบออบเจ็กต์ที่ตรงกันตั้งแต่ชั้นแรก

    ถ้า `Rabbit` สืบทอดจาก `Animal` แล้วเราตรวจด้วย `rabbit instanceof Animal` คราวนี้จะพบออบเจ็กต์ที่ตรงกันในชั้นที่สอง

    ```js run
    class Animal {}
    class Rabbit extends Animal {}

    let rabbit = new Rabbit();
    *!*
    alert(rabbit instanceof Animal); // true
    */!*

    // rabbit.__proto__ === Animal.prototype (ยังไม่ตรง)
    *!*
    // rabbit.__proto__.__proto__ === Animal.prototype (ตรงกัน)
    */!*
    ```

ภาพนี้แสดงโปรโตไทป์แต่ละชั้นที่ `rabbit instanceof Animal` นำมาเทียบกับ `Animal.prototype`

![|alt="จาก rabbit ไล่ขึ้นไปจะพบ Rabbit.prototype ก่อน แล้วจึงพบ Animal.prototype ในชั้นถัดไป"](instanceof.svg)

เมธอด [objA.isPrototypeOf(objB)](mdn:js/object/isPrototypeOf) ก็ใช้ตรวจความสัมพันธ์นี้ได้ ถ้า `objA` อยู่ในสายโปรโตไทป์ของ `objB` เมธอดจะคืนค่า `true` ดังนั้นเมื่อใช้วิธีตรวจตามปกติ `obj instanceof Class` จึงให้ผลเหมือน `Class.prototype.isPrototypeOf(obj)`

สังเกตว่าการตรวจแบบนี้ไม่ต้องย้อนดูว่าคอนสตรักเตอร์ตัวไหนสร้างออบเจ็กต์ ขอเพียงพบ `Class.prototype` ในสายโปรโตไทป์ก็พอ

ด้วยเหตุนี้ ถ้าเปลี่ยนค่า `prototype` ของฟังก์ชันคอนสตรักเตอร์หลังจากสร้างออบเจ็กต์ไปแล้ว ผลของ `instanceof` ก็อาจเปลี่ยนได้

ตัวอย่างนี้ `rabbit` ยังชี้ไปที่โปรโตไทป์เดิม ส่วน `Rabbit.prototype` เปลี่ยนไปชี้ที่ออบเจ็กต์ใหม่แล้ว

```js run
function Rabbit() {}
let rabbit = new Rabbit();

// ให้ Rabbit.prototype ชี้ไปที่ออบเจ็กต์ใหม่
Rabbit.prototype = {};

// คราวนี้ตรวจไม่พบ Rabbit.prototype ในสายของ rabbit
*!*
alert( rabbit instanceof Rabbit ); // false
*/!*
```

## ตรวจชนิดข้อมูลด้วย Object.prototype.toString

เรารู้แล้วว่าเมื่อแปลงออบเจ็กต์ธรรมดาเป็นสตริง (string) จะได้ `[object Object]`

```js run
let obj = {};

alert(obj); // [object Object]
alert(obj.toString()); // [object Object] เหมือนกัน
```

นี่คือผลจากเมธอด `toString` ที่ออบเจ็กต์ธรรมดาได้รับมา เมธอดเดียวกันนี้ยังบอกชนิดของค่าได้ละเอียดกว่า `typeof` ในบางกรณี และใช้เป็นอีกทางเลือกหนึ่งเมื่อเราต้องการทราบชนิดโดยไม่ต้องตรวจทีละคลาสด้วย `instanceof`

แล้วเราจะใช้เมธอดของออบเจ็กต์ธรรมดาตรวจค่าชนิดอื่นได้อย่างไร?

ตาม[ข้อกำหนดของ JavaScript](https://tc39.github.io/ecma262/#sec-object.prototype.tostring) เรานำ `Object.prototype.toString` มาเรียกโดยกำหนดให้ `this` เป็นค่าใดก็ได้ เมธอดจะคืนสตริงที่ขึ้นอยู่กับค่านั้น

- ถ้าเป็นตัวเลข (number) จะได้ `[object Number]`
- ถ้าเป็นบูลีน (boolean) จะได้ `[object Boolean]`
- ถ้าเป็น `null` จะได้ `[object Null]`
- ถ้าเป็น `undefined` จะได้ `[object Undefined]`
- ถ้าเป็นอาร์เรย์ จะได้ `[object Array]`
- ค่าชนิดอื่นก็มีชื่อที่ใช้แสดงผล และเรากำหนดชื่อนี้เองได้ด้วย

ลองใช้เมธอดนี้ตรวจอาร์เรย์

```js run
// เก็บเมธอด toString ไว้ในตัวแปร (variable) เพื่อให้เรียกใช้ได้สะดวก
let objectToString = Object.prototype.toString;

// arr เป็นข้อมูลชนิดไหน?
let arr = [];

alert( objectToString.call(arr) ); // [object *!*Array*/!*]
```

เราใช้ [call](mdn:js/function/call) ตามที่เรียนในบท [](info:call-apply-decorators) เพื่อเรียกฟังก์ชัน `objectToString` โดยให้ `this` มีค่าเป็น `arr`

เมื่อเปลี่ยนค่าที่ใช้เป็น `this` เมธอด `toString` จะตรวจค่านั้นแล้วคืนสตริงที่สอดคล้องกัน ลองเปรียบเทียบผลทั้งสามบรรทัด

```js run
let s = Object.prototype.toString;

alert( s.call(123) ); // [object Number]
alert( s.call(null) ); // [object Null]
alert( s.call(alert) ); // [object Function]
```

### Symbol.toStringTag

ถ้าอยากกำหนดชื่อที่ `Object.prototype.toString` ใช้แสดงออบเจ็กต์ของเรา ให้ใส่ชื่อไว้ในพร็อพเพอร์ตี้ `[Symbol.toStringTag]`

ตัวอย่างนี้กำหนดให้แสดงชื่อ `User`

```js run
let user = {
  [Symbol.toStringTag]: "User"
};

alert( {}.toString.call(user) ); // [object User]
```

ออบเจ็กต์ส่วนใหญ่ที่สภาพแวดล้อมการทำงานมีให้ก็กำหนดชื่อนี้ไว้ เช่น `window` และ `XMLHttpRequest` ในเบราว์เซอร์ (browser)

```js run
// อ่านชื่อที่เบราว์เซอร์กำหนดไว้ให้ออบเจ็กต์และคลาสเหล่านี้
alert( window[Symbol.toStringTag]); // Window
alert( XMLHttpRequest.prototype[Symbol.toStringTag] ); // XMLHttpRequest

alert( {}.toString.call(window) ); // [object Window]
alert( {}.toString.call(new XMLHttpRequest()) ); // [object XMLHttpRequest]
```

ถ้าค่าของ `[Symbol.toStringTag]` เป็นสตริง เมธอดจะใช้สตริงนั้นเป็นชื่อในผลลัพธ์รูปแบบ `[object ...]`

วิธีนี้จึงบอกได้ทั้งชนิดของค่าพื้นฐาน (primitive) และชื่อของออบเจ็กต์มาตรฐาน รวมถึงชื่อที่เรากำหนดเอง

เมื่อต้องการชื่อชนิดของออบเจ็กต์มาตรฐานเป็นสตริง เราจึงใช้ `{}.toString.call` ได้ ส่วน `instanceof` ใช้ตอบคำถามเจาะจงว่าออบเจ็กต์เป็นอินสแตนซ์ของคลาสหนึ่งหรือไม่

## สรุป

วิธีตรวจแต่ละแบบให้คำตอบคนละรูปแบบ

| วิธีตรวจ | ใช้ตรวจ | ค่าที่คืน |
|---------------|-------------|---------------|
| `typeof` | แยกชนิดของค่าพื้นฐานส่วนใหญ่ และบอกได้ว่าค่าเป็นฟังก์ชันหรือไม่ | สตริง เช่น `"number"` หรือ `"function"` |
| `Object.prototype.toString.call(value)` | ดูชื่อชนิดหรือชื่อที่กำหนดด้วย `Symbol.toStringTag` | สตริง เช่น `"[object Array]"` |
| `value instanceof Class` | ตรวจว่าค่าผ่านเงื่อนไขของคลาสหรือไม่ โดยปกติดูจากสายโปรโตไทป์ | `true` หรือ `false` |

ตัวอย่างเช่น `typeof null` และ `typeof []` ต่างก็ได้ `"object"` แต่เมื่อเรียก `Object.prototype.toString` ด้วย `call` จะได้ `[object Null]` กับ `[object Array]` ตามลำดับ

ถ้าคำถามคือออบเจ็กต์เป็นอินสแตนซ์ของคลาสที่สนใจหรือไม่ ให้ใช้ `instanceof` เพราะการตรวจตามปกติจะนับรวมคลาสที่สืบทอดมาด้วย
