# Proxy และ Reflect

เราใช้ `Proxy` ห่อออบเจ็กต์ (object) อีกตัวไว้เพื่อดักการทำงานต่าง ๆ เช่น การอ่านหรือเขียนพร็อพเพอร์ตี้ (property) พร็อกซี (proxy) จะจัดการเองก็ได้ หรือจะส่งต่อให้ออบเจ็กต์เดิมจัดการเหมือนที่เคยทำก็ได้

ไลบรารี (library) หลายตัวและเฟรมเวิร์ก (framework) บางตัวที่ทำงานในเบราว์เซอร์ (browser) ใช้พร็อกซี ในบทนี้เราจะลองใช้พร็อกซีแก้ปัญหาที่พบได้จริงหลายแบบ

## Proxy

เราสร้างพร็อกซีได้แบบนี้

```js
let proxy = new Proxy(target, handler)
```

- `target` คือออบเจ็กต์ที่เราต้องการห่อ จะเป็นออบเจ็กต์ชนิดไหนก็ได้ รวมถึงฟังก์ชัน (function) ด้วย
- `handler` คือออบเจ็กต์ที่กำหนดว่าพร็อกซีจะดักการทำงานอะไรบ้าง เราเขียนเมธอด (method) สำหรับดักการทำงานแต่ละอย่างไว้ในนี้ เรียกเมธอดแบบนี้ว่า *trap* เช่น `get` ดักการอ่านพร็อพเพอร์ตี้ของ `target` ส่วน `set` ดักการเขียนค่าให้พร็อพเพอร์ตี้ของ `target`

เมื่อเราทำอะไรกับ `proxy` ถ้า `handler` มี trap ที่ตรงกับสิ่งที่เราทำ JavaScript จะเรียก trap นั้นให้จัดการ ถ้าไม่มีก็จะส่งต่อไปให้ `target` ทำงานตามปกติ

ลองเริ่มจากสร้างพร็อกซีที่ไม่มี trap เลย

```js run
let target = {};
let proxy = new Proxy(target, {}); // ใช้ handler ว่าง

proxy.test = 5; // เขียนค่าผ่าน proxy (1)
alert(target.test); // 5 มีพร็อพเพอร์ตี้ test เพิ่มขึ้นมาใน target แล้ว!

alert(proxy.test); // 5 อ่านค่าผ่าน proxy ก็ได้เช่นกัน (2)

for(let key in proxy) alert(key); // test วนดูชื่อพร็อพเพอร์ตี้ได้ด้วย (3)
```

เมื่อไม่มี trap เลย `proxy` ก็ส่งต่อทุกอย่างไปให้ `target`

1. เมื่อเราเขียน `proxy.test = 5` ค่าที่เขียนจะไปอยู่ที่ `target.test`
2. เมื่อเราอ่าน `proxy.test` เราจะได้ค่าจาก `target.test`
3. เมื่อเราใช้ `for..in` วนดูชื่อพร็อพเพอร์ตี้ของ `proxy` เราจะได้ชื่อพร็อพเพอร์ตี้ของ `target`

จะเห็นว่าเมื่อไม่มี trap แม้ `proxy` จะห่อ `target` ไว้ เราก็อ่าน เขียน และวนดูพร็อพเพอร์ตี้ได้เหมือนทำกับ `target` โดยตรง

![|alt="เมื่ออ่าน proxy.test พร็อกซีจะอ่านค่า test จาก target แล้วส่งค่า 5 กลับมา"](proxy.svg)

`Proxy` เป็นออบเจ็กต์ชนิดพิเศษที่เรียกว่า *exotic object* ตัวพร็อกซีไม่ได้เก็บพร็อพเพอร์ตี้แยกไว้เอง ถ้า `handler` ว่าง พร็อกซีก็ส่งต่อทุกอย่างไปให้ `target` โดยไม่เข้าไปเปลี่ยนการทำงาน

ถ้าอยากให้พร็อกซีทำอะไรได้มากกว่านี้ เราต้องเพิ่ม trap

แล้วเราดักการทำงานอะไรได้บ้าง?

สำหรับการทำงานส่วนใหญ่ที่เกี่ยวข้องกับออบเจ็กต์ ข้อกำหนดของ JavaScript จะอธิบายขั้นตอนระดับพื้นฐานไว้ในรูปของ *เมธอดภายใน* (internal method) เช่น `[[Get]]` ใช้อ่านพร็อพเพอร์ตี้ ส่วน `[[Set]]` ใช้เขียนพร็อพเพอร์ตี้ ชื่อเหล่านี้ใช้ในข้อกำหนดภาษาเท่านั้น เราเขียนโค้ด (code) เรียกเมธอดภายในด้วยชื่อเหล่านี้โดยตรงไม่ได้

trap ของพร็อกซีดักการเรียกเมธอดภายในเหล่านี้ได้ ดูรายชื่อได้ใน[ข้อกำหนดของ Proxy](https://tc39.es/ecma262/#sec-proxy-object-internal-methods-and-internal-slots) หรือในตารางด้านล่าง

ตารางนี้จับคู่เมธอดภายในแต่ละตัวกับชื่อ trap ถ้าอยากดักการทำงานในคอลัมน์ขวา ให้เพิ่มเมธอดชื่อเดียวกับในคอลัมน์กลางลงในออบเจ็กต์ที่ส่งให้พารามิเตอร์ (parameter) `handler` ของ `new Proxy`

| เมธอดภายใน | เมธอดของ `handler` | ทำงานเมื่อ |
|-----------------|----------------|-------------|
| `[[Get]]` | `get` | อ่านพร็อพเพอร์ตี้ |
| `[[Set]]` | `set` | เขียนค่าให้พร็อพเพอร์ตี้ |
| `[[HasProperty]]` | `has` | ใช้ตัวดำเนินการ (operator) `in` |
| `[[Delete]]` | `deleteProperty` | ใช้ตัวดำเนินการ `delete` |
| `[[Call]]` | `apply` | เรียกฟังก์ชัน |
| `[[Construct]]` | `construct` | ใช้ตัวดำเนินการ `new` |
| `[[GetPrototypeOf]]` | `getPrototypeOf` | [Object.getPrototypeOf](mdn:/JavaScript/Reference/Global_Objects/Object/getPrototypeOf) |
| `[[SetPrototypeOf]]` | `setPrototypeOf` | [Object.setPrototypeOf](mdn:/JavaScript/Reference/Global_Objects/Object/setPrototypeOf) |
| `[[IsExtensible]]` | `isExtensible` | [Object.isExtensible](mdn:/JavaScript/Reference/Global_Objects/Object/isExtensible) |
| `[[PreventExtensions]]` | `preventExtensions` | [Object.preventExtensions](mdn:/JavaScript/Reference/Global_Objects/Object/preventExtensions) |
| `[[DefineOwnProperty]]` | `defineProperty` | [Object.defineProperty](mdn:/JavaScript/Reference/Global_Objects/Object/defineProperty), [Object.defineProperties](mdn:/JavaScript/Reference/Global_Objects/Object/defineProperties) |
| `[[GetOwnProperty]]` | `getOwnPropertyDescriptor` | [Object.getOwnPropertyDescriptor](mdn:/JavaScript/Reference/Global_Objects/Object/getOwnPropertyDescriptor), `for..in`, `Object.keys/values/entries` |
| `[[OwnPropertyKeys]]` | `ownKeys` | [Object.getOwnPropertyNames](mdn:/JavaScript/Reference/Global_Objects/Object/getOwnPropertyNames), [Object.getOwnPropertySymbols](mdn:/JavaScript/Reference/Global_Objects/Object/getOwnPropertySymbols), `for..in`, `Object.keys/values/entries` |

```warn header="เงื่อนไขที่ต้องเป็นจริงเสมอ (invariants)"
JavaScript มีกฎบางข้อที่ทั้งเมธอดภายในและ trap ต้องทำตามเสมอ

กฎส่วนใหญ่กำหนดว่าเมธอดภายในต้องคืนค่า (return) อะไร เช่น
- `[[Set]]` ต้องคืนค่า `true` ถ้าเขียนค่าสำเร็จ และ `false` ถ้าเขียนไม่สำเร็จ
- `[[Delete]]` ต้องคืนค่า `true` ถ้าลบพร็อพเพอร์ตี้สำเร็จ และ `false` ถ้าลบไม่สำเร็จ
- ยังมีกฎข้ออื่น ๆ อีก เราจะได้เห็นในตัวอย่างถัด ๆ ไป

กฎบางข้อขึ้นอยู่กับสถานะของออบเจ็กต์ด้วย เช่น
- ถ้า `target` ไม่อนุญาตให้เพิ่มพร็อพเพอร์ตี้อีกแล้ว การเรียก `[[GetPrototypeOf]]` กับพร็อกซีต้องคืนค่าเดียวกับที่เรียกกับ `target` โดยตรง กล่าวคือ ในกรณีนี้เมื่ออ่านโปรโตไทป์ (prototype) ผ่านพร็อกซี เราต้องได้โปรโตไทป์ของ `target` เสมอ

เราเขียน trap เพื่อดักการทำงานเหล่านี้ได้ แต่ก็ต้องทำตามกฎด้วย

กฎเหล่านี้ช่วยให้ส่วนต่าง ๆ ของภาษาทำงานได้ถูกต้องและสอดคล้องกัน ดูกฎทั้งหมดได้ใน[ข้อกำหนดของภาษา](https://tc39.es/ecma262/#sec-proxy-object-internal-methods-and-internal-slots) ถ้าใช้งานทั่วไป เราก็แทบไม่มีโอกาสทำผิดกฎเหล่านี้
```

ลองมาดูว่าเราจะใช้ trap ทำอะไรได้บ้าง

## กำหนดค่าเริ่มต้น (default value) ด้วย trap `get`

trap ที่เราใช้กันบ่อยที่สุดคือ trap ที่ดักการอ่านและเขียนพร็อพเพอร์ตี้

ถ้าต้องการดักการอ่าน ให้เพิ่มเมธอด `get(target, property, receiver)` ไว้ใน `handler`

เมื่อมีการอ่านพร็อพเพอร์ตี้ JavaScript จะเรียกเมธอดนี้พร้อมอาร์กิวเมนต์ (argument) ต่อไปนี้

- `target` คือออบเจ็กต์ที่เราส่งเป็นอาร์กิวเมนต์ตัวแรกให้ `new Proxy`
- `property` คือชื่อพร็อพเพอร์ตี้ที่กำลังอ่าน
- `receiver` คือออบเจ็กต์ที่จะเป็น `this` ถ้าพร็อพเพอร์ตี้ที่อ่านมี getter โดยปกติจะเป็นตัว `proxy` เอง หรืออาจเป็นออบเจ็กต์ที่สืบทอด (inherit) จาก `proxy` ถ้าเราอ่านพร็อพเพอร์ตี้ผ่านออบเจ็กต์นั้น ตอนนี้เรายังไม่ต้องใช้ `receiver` แล้วเราจะกลับมาดูรายละเอียดกันอีกที

ลองใช้ `get` กำหนดค่าเริ่มต้นเมื่ออ่านพร็อพเพอร์ตี้ที่ไม่มีอยู่ในออบเจ็กต์

เราจะสร้างอาร์เรย์ (array) ที่เก็บตัวเลข (number) และคืนค่า `0` เมื่ออ่านสมาชิกในตำแหน่งที่ไม่มีอยู่

ปกติถ้าเราอ่านสมาชิกที่ไม่มีอยู่ในอาร์เรย์ เราจะได้ `undefined` ลองใช้พร็อกซีห่ออาร์เรย์ธรรมดาไว้ แล้วดักการอ่านเพื่อคืนค่า `0` เมื่อหาพร็อพเพอร์ตี้นั้นไม่เจอ

```js run
let numbers = [0, 1, 2];

numbers = new Proxy(numbers, {
  get(target, prop) {
    if (prop in target) {
      return target[prop];
    } else {
      return 0; // ค่าเริ่มต้น
    }
  }
});

*!*
alert( numbers[1] ); // 1
alert( numbers[123] ); // 0 (ไม่มีสมาชิกที่ตำแหน่งนี้)
*/!*
```

พอมี trap `get` เราก็ได้ `0` เมื่ออ่าน `numbers[123]` ส่วน `numbers[1]` ยังให้ค่า `1` ตามเดิม

เราจะให้ `Proxy` เลือกค่าเริ่มต้นตามเงื่อนไขอื่นก็ได้

สมมติว่าเรามีพจนานุกรมที่เก็บข้อความพร้อมคำแปลไว้เป็นคู่ ๆ

```js run
let dictionary = {
  'Hello': 'Hola',
  'Bye': 'Adiós'
};

alert( dictionary['Hello'] ); // Hola
alert( dictionary['Welcome'] ); // undefined
```

ตอนนี้ถ้าเราค้นข้อความที่ไม่มีใน `dictionary` เราจะได้ `undefined` เวลาใช้งานจริง การแสดงข้อความเดิมที่ยังไม่ได้แปลมักจะดีกว่าการแสดง `undefined` งั้นเราลองให้พจนานุกรมคืนข้อความเดิมเมื่อหาคำแปลไม่เจอกัน

เราจะใช้พร็อกซีห่อ `dictionary` ไว้แล้วดักการอ่านแบบนี้

```js run
let dictionary = {
  'Hello': 'Hola',
  'Bye': 'Adiós'
};

dictionary = new Proxy(dictionary, {
*!*
  get(target, phrase) { // ดักการอ่านพร็อพเพอร์ตี้ของ dictionary
*/!*
    if (phrase in target) { // ถ้ามีข้อความนี้อยู่ในพจนานุกรม
      return target[phrase]; // ให้คืนคำแปล
    } else {
      // ถ้าไม่มี ให้คืนข้อความเดิม
      return phrase;
    }
  }
});

// ลองค้นข้อความอะไรก็ได้ในพจนานุกรม
// ถ้าไม่มีคำแปล อย่างน้อยเราก็ยังได้ข้อความเดิม
alert( dictionary['Hello'] ); // Hola
*!*
alert( dictionary['Welcome to Proxy']); // Welcome to Proxy (ไม่มีคำแปล)
*/!*
```

````smart
สังเกตว่าเรานำพร็อกซีไปเก็บทับค่าเดิมของตัวแปร (variable) `dictionary`

```js
dictionary = new Proxy(dictionary, ...);
```

เมื่อห่อออบเจ็กต์แล้ว เราควรใช้พร็อกซีแทนออบเจ็กต์เดิมทุกที่ ถ้ายังมีโค้ดส่วนไหนอ้างถึงออบเจ็กต์เดิมโดยตรง ส่วนนั้นก็จะอ่านค่าโดยไม่ผ่าน trap จึงอาจได้ผลต่างกันจนสับสนได้
````

## ตรวจสอบค่าก่อนเขียนด้วย trap `set`

สมมติว่าเราต้องการอาร์เรย์ที่เก็บได้เฉพาะตัวเลข ถ้าใครพยายามเพิ่มค่าชนิดอื่น ให้เกิดข้อผิดพลาด (error)

เมื่อมีการเขียนค่าให้พร็อพเพอร์ตี้ JavaScript จะเรียก trap `set`

`set(target, property, value, receiver)` รับอาร์กิวเมนต์ดังนี้

- `target` คือออบเจ็กต์ที่เราส่งเป็นอาร์กิวเมนต์ตัวแรกให้ `new Proxy`
- `property` คือชื่อพร็อพเพอร์ตี้ที่จะเขียน
- `value` คือค่าที่จะเขียนให้พร็อพเพอร์ตี้นั้น
- `receiver` ทำหน้าที่คล้ายกับใน trap `get` ถ้าพร็อพเพอร์ตี้มี setter เมื่อเรียก setter จะใช้ `receiver` เป็น `this`

trap `set` ควรคืนค่า `true` ถ้าเขียนสำเร็จ และ `false` ถ้าเขียนไม่สำเร็จ ในตัวอย่างต่อไปนี้ ถ้า `set` คืนค่า `false` จะเกิด `TypeError`

ลองใช้ `set` ตรวจค่าที่จะเพิ่มลงในอาร์เรย์กัน

```js run
let numbers = [];

numbers = new Proxy(numbers, { // (*)
*!*
  set(target, prop, val) { // ดักการเขียนค่าให้พร็อพเพอร์ตี้
*/!*
    if (typeof val == 'number') {
      target[prop] = val;
      return true;
    } else {
      return false;
    }
  }
});

numbers.push(1); // เพิ่มสำเร็จ
numbers.push(2); // เพิ่มสำเร็จ
alert("Length is: " + numbers.length); // 2

*!*
numbers.push("test"); // TypeError ('set' on proxy returned false)
*/!*

alert("This line is never reached (error in the line above)");
```

สังเกตว่าอาร์เรย์ยังทำงานได้ตามปกติ `push` ยังเพิ่มสมาชิกได้ และ `length` ก็เพิ่มขึ้นเองเมื่อเราเพิ่มสมาชิก พร็อกซีที่เราเขียนไม่ขัดขวางการทำงานเหล่านี้

เราไม่จำเป็นต้องเขียนเมธอดที่เพิ่มสมาชิกอย่าง `push` หรือ `unshift` ขึ้นมาใหม่ทีละตัวเพื่อแทรกขั้นตอนตรวจค่า เพราะภายในเมธอดเหล่านี้มีการเรียก `[[Set]]` ซึ่งพร็อกซีของเราดักไว้แล้ว

เราจึงเขียนโค้ดตรวจค่าไว้ที่เดียวได้กระชับและอ่านง่าย

```warn header="อย่าลืมคืนค่า `true`"
ยังจำกฎเรื่องค่าที่เมธอดภายในต้องคืนได้ไหม?

เมื่อเขียนค่าสำเร็จ ให้ trap `set` คืนค่า `true`

ถ้าเราลืมคืนค่า หรือคืนค่าที่เมื่อแปลงเป็นบูลีน (boolean) แล้วได้ `false` การเขียนด้วย `push` อย่างในตัวอย่างจะทำให้เกิด `TypeError` เช่นเดียวกับการกำหนดค่าโดยตรงใน strict mode
```

## วนดูพร็อพเพอร์ตี้ด้วย `ownKeys` และ `getOwnPropertyDescriptor`

ทั้ง `Object.keys` ลูป (loop) `for..in` และเมธอดส่วนใหญ่ที่ใช้วนดูพร็อพเพอร์ตี้ของออบเจ็กต์ ต่างก็เรียกเมธอดภายใน `[[OwnPropertyKeys]]` เพื่อขอรายชื่อพร็อพเพอร์ตี้ เราดักขั้นตอนนี้ได้ด้วย trap `ownKeys`

แต่ละวิธีเลือกรายการที่จะใช้ต่างกัน
- `Object.getOwnPropertyNames(obj)` คืนรายการคีย์ (key) ที่เป็นสตริง (string) จึงไม่รวมคีย์ที่เป็น symbol
- `Object.getOwnPropertySymbols(obj)` คืนเฉพาะคีย์ที่เป็น symbol
- `Object.keys/values()` เลือกเฉพาะพร็อพเพอร์ตี้ที่มีคีย์เป็นสตริงและตั้งแฟล็ก (flag) `enumerable` เป็น `true` โดย `Object.keys` คืนรายการคีย์ ส่วน `Object.values` คืนรายการค่า (เราเคยพูดถึงแฟล็กของพร็อพเพอร์ตี้ไว้ในบท <info:property-descriptors>)
- `for..in` วนดูคีย์ที่เป็นสตริงและมี `enumerable: true` เช่นกัน รวมถึงคีย์ที่สืบทอดมาจากโปรโตไทป์ด้วย

แม้จะเลือกต่างกัน แต่ทุกวิธีก็เริ่มจากรายชื่อที่ได้จาก `[[OwnPropertyKeys]]`

ตัวอย่างนี้ใช้ trap `ownKeys` กรองชื่อที่ขึ้นต้นด้วยขีดล่าง `_` ออก เมื่อเราใช้ `for..in` วนดูพร็อพเพอร์ตี้ของ `user` หรือเรียก `Object.keys` และ `Object.values` ก็จะข้ามพร็อพเพอร์ตี้เหล่านั้นไป

```js run
let user = {
  name: "John",
  age: 30,
  _password: "***"
};

user = new Proxy(user, {
*!*
  ownKeys(target) {
*/!*
    return Object.keys(target).filter(key => !key.startsWith('_'));
  }
});

// ownKeys กรอง _password ออก
for(let key in user) alert(key); // name แล้วตามด้วย age

// ทั้งสองเมธอดนี้ก็ข้าม _password เช่นกัน
alert( Object.keys(user) ); // name,age
alert( Object.values(user) ); // John,30
```

ถึงตรงนี้ทุกอย่างทำงานได้ตามที่เราต้องการ

แต่ถ้า `ownKeys` คืนคีย์ที่ไม่มีอยู่ในออบเจ็กต์ล่ะ? ปรากฏว่า `Object.keys` จะไม่แสดงคีย์เหล่านั้น

```js run
let user = { };

user = new Proxy(user, {
*!*
  ownKeys(target) {
*/!*
    return ['a', 'b', 'c'];
  }
});

alert( Object.keys(user) ); // <empty>
```

ทำไมถึงเป็นอย่างนั้น? เพราะ `Object.keys` ต้องการเฉพาะคีย์ของพร็อพเพอร์ตี้ที่มี `enumerable: true` จึงเรียกเมธอดภายใน `[[GetOwnProperty]]` ทีละคีย์เพื่อขอ[ข้อมูลกำกับพร็อพเพอร์ตี้ (descriptor)](info:property-descriptors) มาตรวจ ในตัวอย่างนี้ออบเจ็กต์ไม่มีพร็อพเพอร์ตี้ตามคีย์ที่ส่งมา จึงหา descriptor ไม่เจอ `Object.keys` เลยข้ามคีย์เหล่านี้ไปทั้งหมด

ถ้าอยากให้ `Object.keys` คืนคีย์ใด ออบเจ็กต์ต้องมีพร็อพเพอร์ตี้ตามคีย์นั้นและตั้ง `enumerable` เป็น `true` หรือเราจะใช้ trap `getOwnPropertyDescriptor` ดักการเรียก `[[GetOwnProperty]]` แล้วคืน descriptor ที่มี `enumerable: true` ก็ได้

ลองดูวิธีที่สองกัน

```js run
let user = { };

user = new Proxy(user, {
  ownKeys(target) { // เรียกครั้งเดียวเพื่อขอรายชื่อพร็อพเพอร์ตี้
    return ['a', 'b', 'c'];
  },

  getOwnPropertyDescriptor(target, prop) { // เรียกทีละครั้งสำหรับแต่ละคีย์
    return {
      enumerable: true,
      configurable: true
      /* ...อาจมีแฟล็กอื่น ๆ และ "value:..." ด้วย */
    };
  }

});

alert( Object.keys(user) ); // a, b, c
```

ในตัวอย่างนี้ที่เราต้องดัก `[[GetOwnProperty]]` ด้วย ก็เพราะออบเจ็กต์ไม่มีพร็อพเพอร์ตี้ตามคีย์ที่เราต้องการให้แสดง

## ป้องกันการเข้าถึงพร็อพเพอร์ตี้ด้วย `deleteProperty` และ trap อื่น ๆ

หลายคนใช้ขีดล่าง `_` นำหน้าชื่อพร็อพเพอร์ตี้และเมธอดเพื่อบอกว่าเอาไว้ใช้ภายในออบเจ็กต์เท่านั้น โค้ดภายนอกไม่ควรเข้าถึง

แต่ถ้าลองอ่านจากภายนอก เราก็ยังอ่านได้

```js run
let user = {
  name: "John",
  _password: "secret"
};

alert(user._password); // secret
```

เราลองใช้พร็อกซีป้องกันไม่ให้โค้ดภายนอกเข้าถึงพร็อพเพอร์ตี้ที่ขึ้นต้นด้วย `_` ผ่านวิธีต่อไปนี้กัน

เราจะใช้ trap สี่ตัว
- `get` โยนข้อผิดพลาดเมื่อมีใครพยายามอ่านพร็อพเพอร์ตี้เหล่านี้
- `set` โยนข้อผิดพลาดเมื่อพยายามเขียนค่า
- `deleteProperty` โยนข้อผิดพลาดเมื่อพยายามลบ
- `ownKeys` กรองชื่อที่ขึ้นต้นด้วย `_` ออก เพื่อให้ `for..in` และเมธอดอย่าง `Object.keys` ข้ามพร็อพเพอร์ตี้เหล่านี้ไป

เมื่อนำมารวมกันก็จะได้โค้ดแบบนี้

```js run
let user = {
  name: "John",
  _password: "***"
};

user = new Proxy(user, {
*!*
  get(target, prop) {
*/!*
    if (prop.startsWith('_')) {
      throw new Error("Access denied");
    }
    let value = target[prop];
    return (typeof value === 'function') ? value.bind(target) : value; // (*)
  },
*!*
  set(target, prop, val) { // ดักการเขียนค่าให้พร็อพเพอร์ตี้
*/!*
    if (prop.startsWith('_')) {
      throw new Error("Access denied");
    } else {
      target[prop] = val;
      return true;
    }
  },
*!*
  deleteProperty(target, prop) { // ดักการลบพร็อพเพอร์ตี้
*/!*
    if (prop.startsWith('_')) {
      throw new Error("Access denied");
    } else {
      delete target[prop];
      return true;
    }
  },
*!*
  ownKeys(target) { // ดักการขอรายชื่อพร็อพเพอร์ตี้
*/!*
    return Object.keys(target).filter(key => !key.startsWith('_'));
  }
});

// get ไม่อนุญาตให้อ่าน _password
try {
  alert(user._password); // Error: Access denied
} catch(e) { alert(e.message); }

// set ไม่อนุญาตให้เขียนค่าให้ _password
try {
  user._password = "test"; // Error: Access denied
} catch(e) { alert(e.message); }

// deleteProperty ไม่อนุญาตให้ลบ _password
try {
  delete user._password; // Error: Access denied
} catch(e) { alert(e.message); }

// ownKeys กรอง _password ออก
for(let key in user) alert(key); // name
```

มีจุดสำคัญอยู่ที่บรรทัด `(*)` ใน trap `get`

```js
get(target, prop) {
  // ...
  let value = target[prop];
*!*
  return (typeof value === 'function') ? value.bind(target) : value; // (*)
*/!*
}
```

ทำไมเมื่อ `value` เป็นฟังก์ชัน เราจึงต้องเรียก `value.bind(target)` ด้วย?

เพราะเมธอดของออบเจ็กต์เอง เช่น `user.checkPassword()` ยังต้องเข้าถึง `_password` ได้

```js
user = {
  // ...
  checkPassword(value) {
    // เมธอดของออบเจ็กต์ต้องอ่าน _password ได้
    return value === this._password;
  }
}
```


ถ้าเราไม่ได้ผูก `this` ไว้ ตอนเรียก `user.checkPassword()` ออบเจ็กต์หน้าจุดจะเป็น `this` ซึ่งตอนนี้ `user` เป็นพร็อกซี ดังนั้นพอเมธอดอ่าน `this._password` ก็จะไปเรียก trap `get` ที่ดักการอ่านทุกครั้ง และ trap นี้จะโยนข้อผิดพลาด

นี่คือเหตุผลที่บรรทัด `(*)` ใช้ `bind` ผูก `this` ของเมธอดไว้กับออบเจ็กต์เดิมคือ `target` เมื่อเรียกเมธอดในภายหลัง `this` จะเป็น `target` เมธอดจึงอ่านพร็อพเพอร์ตี้ได้โดยไม่ผ่าน trap

วิธีนี้มักใช้ได้ผล แต่ก็มีข้อเสีย ถ้าเมธอดส่งออบเจ็กต์เดิมไปให้โค้ดส่วนอื่น เราอาจสับสนว่าส่วนไหนกำลังใช้ออบเจ็กต์เดิม ส่วนไหนกำลังใช้พร็อกซี

ยิ่งไปกว่านั้น เราอาจใช้พร็อกซีห่อออบเจ็กต์เดียวกันหลายชั้น โดยแต่ละชั้นปรับการทำงานคนละอย่าง ถ้าเมธอดได้รับออบเจ็กต์ที่ไม่มีพร็อกซีห่ออยู่เลย ผลที่ได้ก็อาจผิดไปจากที่คาดไว้

เราจึงควรเลือกใช้พร็อกซีแบบนี้เฉพาะเมื่อเหมาะกับงาน

```smart header="พร็อพเพอร์ตี้ส่วนตัว (private property) ของคลาส (class)"
JavaScript สมัยใหม่รองรับพร็อพเพอร์ตี้ส่วนตัวในคลาสอยู่แล้ว เพียงใช้ `#` นำหน้าชื่อก็กำหนดให้เป็นส่วนตัวได้โดยไม่ต้องใช้พร็อกซี ดูรายละเอียดได้ในบท <info:private-protected-properties-methods>

แต่พร็อพเพอร์ตี้แบบนี้ก็มีข้อจำกัดของตัวเอง โดยเฉพาะเรื่องการสืบทอด คลาสลูกใช้ชื่อส่วนตัวที่ประกาศไว้ในคลาสแม่โดยตรงไม่ได้
```

## ตรวจว่าตัวเลขอยู่ในช่วงที่กำหนดหรือไม่ด้วย trap `has`

ลองดูอีกตัวอย่างหนึ่ง

สมมติว่าเรามีออบเจ็กต์ `range` ที่กำหนดจุดเริ่มต้นและจุดสิ้นสุดของช่วงตัวเลขไว้

```js
let range = {
  start: 1,
  end: 10
};
```

เราอยากใช้ตัวดำเนินการ `in` ตรวจว่าตัวเลขอยู่ในช่วง `range` หรือไม่

เราดักการทำงานของ `in` ได้ด้วย trap `has`

`has(target, property)`

- `target` คือออบเจ็กต์ที่เราส่งเป็นอาร์กิวเมนต์ตัวแรกให้ `new Proxy`
- `property` คือชื่อพร็อพเพอร์ตี้ที่ต้องการตรวจ

ลองดูโค้ดนี้

```js run
let range = {
  start: 1,
  end: 10
};

range = new Proxy(range, {
*!*
  has(target, prop) {
*/!*
    return prop >= target.start && prop <= target.end;
  }
});

*!*
alert(5 in range); // true
alert(50 in range); // false
*/!*
```

ด้วยโค้ดสั้น ๆ เราก็เขียน `5 in range` ได้ตรงกับความหมายที่ต้องการ โดยนับทั้ง `start` และ `end` ว่าอยู่ในช่วงด้วย

## ห่อฟังก์ชันแล้วดักการเรียกด้วย apply [#proxy-apply]

เราใช้พร็อกซีห่อฟังก์ชันได้เช่นกัน

เมื่อเราเรียกพร็อกซีเหมือนเรียกฟังก์ชัน JavaScript จะเรียก trap `apply(target, thisArg, args)`

- `target` คือฟังก์ชันที่เราห่อไว้ (ใน JavaScript ฟังก์ชันก็เป็นออบเจ็กต์)
- `thisArg` คือค่าของ `this`
- `args` คือรายการอาร์กิวเมนต์ที่ส่งมาตอนเรียกฟังก์ชัน

ลองนึกถึง decorator ชื่อ `delay(f, ms)` ที่เราเคยเขียนไว้ในบท <info:call-apply-decorators>

ตอนนั้นเรายังไม่ได้ใช้พร็อกซี เมื่อเรียก `delay(f, ms)` เราจะได้ฟังก์ชันใหม่กลับมา ทุกครั้งที่เรียกฟังก์ชันใหม่นี้ ฟังก์ชันจะรอ `ms` มิลลิวินาที (millisecond) แล้วจึงเรียก `f` ให้

นี่คือโค้ดเดิมที่ใช้ฟังก์ชันห่อฟังก์ชันอีกที

```js run
function delay(f, ms) {
  // คืนฟังก์ชันที่รอให้ครบเวลาแล้วจึงเรียก f
  return function() { // (*)
    setTimeout(() => f.apply(this, arguments), ms);
  };
}

function sayHi(user) {
  alert(`Hello, ${user}!`);
}

// พอห่อแล้ว ทุกครั้งที่เรียก sayHi จะต้องรอ 3 วินาที
sayHi = delay(sayHi, 3000);

sayHi("John"); // Hello, John! (หลังจาก 3 วินาที)
```

อย่างที่เราเคยเห็น วิธีนี้ใช้ได้ในกรณีทั่วไป ฟังก์ชันที่ใช้ห่อในบรรทัด `(*)` จะเรียกฟังก์ชันเดิมเมื่อครบเวลา

แต่ฟังก์ชันที่ใช้ห่อนี้ส่งต่อเฉพาะการเรียกฟังก์ชัน การอ่านหรือเขียนพร็อพเพอร์ตี้และการทำงานอื่น ๆ จะไม่ถูกส่งต่อไปด้วย หลังจากห่อแล้ว เราจึงเข้าถึงพร็อพเพอร์ตี้ของฟังก์ชันเดิมอย่าง `name` หรือ `length` ผ่านชื่อเดิมไม่ได้

```js run
function delay(f, ms) {
  return function() {
    setTimeout(() => f.apply(this, arguments), ms);
  };
}

function sayHi(user) {
  alert(`Hello, ${user}!`);
}

*!*
alert(sayHi.length); // 1 (ฟังก์ชันนี้ประกาศพารามิเตอร์ไว้หนึ่งตัว)
*/!*

sayHi = delay(sayHi, 3000);

*!*
alert(sayHi.length); // 0 (ฟังก์ชันที่ใช้ห่อไม่ได้ประกาศพารามิเตอร์ไว้เลย)
*/!*
```

`Proxy` ทำได้มากกว่านั้น เพราะส่งต่อการทำงานทุกอย่างไปยังออบเจ็กต์เดิมได้

ลองเปลี่ยนมาใช้ `Proxy` ห่อฟังก์ชันกัน

```js run
function delay(f, ms) {
  return new Proxy(f, {
    apply(target, thisArg, args) {
      setTimeout(() => target.apply(thisArg, args), ms);
    }
  });
}

function sayHi(user) {
  alert(`Hello, ${user}!`);
}

sayHi = delay(sayHi, 3000);

*!*
alert(sayHi.length); // 1 (*) พร็อกซีส่งต่อการอ่าน length ไปยังฟังก์ชันเดิม
*/!*

sayHi("John"); // Hello, John! (หลังจาก 3 วินาที)
```

เราเห็นคำทักทายหลังจาก 3 วินาทีเหมือนเดิม คราวนี้ trap `apply` จัดการเรื่องหน่วงเวลาเรียกฟังก์ชัน ส่วนการทำงานอื่น ๆ พร็อกซีส่งต่อไปยังฟังก์ชันเดิมทั้งหมด เมื่ออ่าน `sayHi.length` ในบรรทัด `(*)` เราจึงยังได้ค่า `1` แม้จะห่อฟังก์ชันไปแล้ว

เท่านี้เราก็หน่วงเวลาเรียกฟังก์ชันได้โดยยังใช้พร็อพเพอร์ตี้เดิมได้ด้วย

ยังมี trap อื่น ๆ อีก ดูรายชื่อทั้งหมดได้จากตารางต้นบท แต่ละตัวมีวิธีใช้คล้ายกับที่เราเห็นในตัวอย่าง

## Reflect

`Reflect` เป็นออบเจ็กต์ที่ JavaScript มีให้ในตัว ช่วยให้เราเขียน `Proxy` ได้สะดวกขึ้น

เราเพิ่งเห็นไปว่าเมธอดภายในอย่าง `[[Get]]` และ `[[Set]]` มีชื่อไว้ใช้อธิบายในข้อกำหนดภาษาเท่านั้น เราเรียกเมธอดเหล่านี้โดยตรงไม่ได้

แต่เราพอจะเรียกใช้ผ่าน `Reflect` ได้ เพราะแต่ละเมธอดของ `Reflect` ทำหน้าที่ห่อเมธอดภายในไว้อีกทีโดยเพิ่มขั้นตอนเพียงเล็กน้อย

ตารางนี้แสดงตัวอย่างการทำงาน เมธอดของ `Reflect` ที่สอดคล้องกัน และเมธอดภายในที่ทั้งสองวิธีเรียกใช้

| การทำงาน | วิธีเรียก `Reflect` | เมธอดภายใน |
|-----------------|----------------|-------------|
| `obj[prop]` | `Reflect.get(obj, prop)` | `[[Get]]` |
| `obj[prop] = value` | `Reflect.set(obj, prop, value)` | `[[Set]]` |
| `delete obj[prop]` | `Reflect.deleteProperty(obj, prop)` | `[[Delete]]` |
| `new F(value)` | `Reflect.construct(F, value)` | `[[Construct]]` |
| ... | ... | ... |

สังเกตแถว `new` ว่า `value` ทางซ้ายคืออาร์กิวเมนต์หนึ่งตัว ส่วน `value` ที่ส่งให้ `Reflect.construct` ทางขวาต้องเป็นรายการอาร์กิวเมนต์ ถ้าต้องการส่งค่าเดียวเหมือนทางซ้าย ให้ใส่ค่านั้นไว้ในอาร์เรย์ก่อน ส่วนโค้ดต่อไปนี้แสดงวิธีเขียนค่าด้วย `Reflect.set`

```js run
let user = {};

Reflect.set(user, 'name', 'John');

alert(user.name); // John
```

อย่างในตัวอย่าง `Reflect.set` กำหนดค่าให้ `user.name` ได้ และเรายังใช้ `Reflect` เรียกการทำงานของตัวดำเนินการอย่าง `new` และ `delete` ในรูปฟังก์ชันได้ด้วย เช่น `Reflect.construct` และ `Reflect.deleteProperty` แต่สิ่งที่เราจะใช้ประโยชน์ในที่นี้คือความสัมพันธ์ระหว่าง `Reflect` กับ `Proxy`

**เมธอดภายในทุกตัวที่ `Proxy` ดักได้จะมีเมธอดของ `Reflect` ที่ชื่อตรงกับ trap นั้นและรับอาร์กิวเมนต์เหมือนกัน**

เราจึงใช้ `Reflect` ส่งต่อการทำงานไปยังออบเจ็กต์เดิมได้

ในตัวอย่างนี้ trap `get` และ `set` จะแสดงข้อความให้เรารู้ว่ากำลังอ่านหรือเขียนอะไร แล้วส่งต่อการอ่านหรือเขียนไปให้ออบเจ็กต์ทำงานตามปกติเหมือนไม่มี trap

```js run
let user = {
  name: "John",
};

user = new Proxy(user, {
  get(target, prop, receiver) {
    alert(`GET ${prop}`);
*!*
    return Reflect.get(target, prop, receiver); // (1)
*/!*
  },
  set(target, prop, val, receiver) {
    alert(`SET ${prop}=${val}`);
*!*
    return Reflect.set(target, prop, val, receiver); // (2)
*/!*
  }
});

let name = user.name; // แสดง "GET name"
user.name = "Pete"; // แสดง "SET name=Pete"
```

ลองดูว่าทั้งสองบรรทัดทำอะไร

- ที่ `(1)` เมธอด `Reflect.get` อ่านค่าพร็อพเพอร์ตี้ของออบเจ็กต์
- ที่ `(2)` เมธอด `Reflect.set` เขียนค่าให้พร็อพเพอร์ตี้ของออบเจ็กต์ ถ้าเขียนสำเร็จจะคืนค่า `true` ถ้าไม่สำเร็จจะคืนค่า `false`

ดังนั้นถ้าอยากให้ trap ส่งต่อการทำงานไปยังออบเจ็กต์ เราก็แค่เรียก `Reflect.<method>` โดยส่งอาร์กิวเมนต์ชุดเดียวกับที่ trap ได้รับ

หลายครั้งเราเขียนให้ได้ผลเหมือนกันโดยไม่ต้องใช้ `Reflect` เช่น เราอาจอ่านพร็อพเพอร์ตี้ด้วย `target[prop]` แทน `Reflect.get(target, prop, receiver)` ได้ แต่สองวิธีนี้มีจุดต่างสำคัญอยู่

### อ่านค่าจาก getter ผ่านพร็อกซี

ตัวอย่างต่อไปนี้จะแสดงให้เห็นว่า `Reflect.get` มีข้อดีอย่างไร และทำไม trap `get` กับ `set` ถึงรับ `receiver` เป็นอาร์กิวเมนต์ตัวสุดท้าย ทั้งที่เรายังไม่ได้ใช้เลยในตัวอย่างช่วงต้นบท

เรามีออบเจ็กต์ `user` ที่เก็บชื่อไว้ในพร็อพเพอร์ตี้ `_name` และมี getter ชื่อ `name` ไว้อ่านค่านั้น

ลองใช้พร็อกซีห่อ `user` ไว้

```js run
let user = {
  _name: "Guest",
  get name() {
    return this._name;
  }
};

*!*
let userProxy = new Proxy(user, {
  get(target, prop, receiver) {
    return target[prop];
  }
});
*/!*

alert(userProxy.name); // Guest
```

ในตัวอย่างนี้ trap `get` แค่คืนค่าพร็อพเพอร์ตี้ที่อ่านจากออบเจ็กต์เดิม เท่านี้ก็เพียงพอแล้ว

ทุกอย่างดูเหมือนจะเรียบร้อย ทีนี้ลองเพิ่มความซับซ้อนขึ้นอีกนิด

ถ้าเราสร้างออบเจ็กต์ `admin` ให้สืบทอดจาก `user` ผ่าน `userProxy` เราจะเริ่มเห็นปัญหา

```js run
let user = {
  _name: "Guest",
  get name() {
    return this._name;
  }
};

let userProxy = new Proxy(user, {
  get(target, prop, receiver) {
    return target[prop]; // (*) target = user
  }
});

*!*
let admin = {
  __proto__: userProxy,
  _name: "Admin"
};

// ค่าที่คาดไว้คือ Admin
alert(admin.name); // ที่แสดงกลับเป็น Guest (?!?)
*/!*
```

เมื่ออ่าน `admin.name` เราควรได้ `"Admin"` แต่ทำไมถึงได้ `"Guest"`?

หรือเรากำหนดการสืบทอดผิดตรงไหน?

ถ้าเอาพร็อกซีออกแล้วให้ `admin` สืบทอดจาก `user` โดยตรง ทุกอย่างกลับทำงานได้อย่างที่คาดไว้

ต้นเหตุอยู่ที่บรรทัด `(*)` ในพร็อกซี ลองไล่ดูทีละขั้น

1. เมื่อเราอ่าน `admin.name` ออบเจ็กต์ `admin` ไม่มีพร็อพเพอร์ตี้ `name` เป็นของตัวเอง JavaScript จึงไปค้นต่อที่โปรโตไทป์
2. โปรโตไทป์ของ `admin` คือ `userProxy`
3. เมื่ออ่าน `name` จากพร็อกซี trap `get` จะทำงานและคืนค่าที่อ่านจากออบเจ็กต์เดิมด้วย `target[prop]` ในบรรทัด `(*)`

    เมื่อพร็อพเพอร์ตี้ที่อ่านมี getter การเขียน `target[prop]` จะทำให้ getter ทำงานโดยใช้ `target` เป็น `this` ดังนั้น `this._name` จึงเป็นชื่อที่เก็บอยู่ใน `target` ซึ่งก็คือ `user` เราจึงได้ `"Guest"`

วิธีแก้คือต้องใช้ `receiver` ซึ่งเป็นอาร์กิวเมนต์ตัวที่สามของ trap `get` เพราะ `receiver` เก็บออบเจ็กต์ที่ควรเป็น `this` ของ getter เอาไว้ ในกรณีนี้ก็คือ `admin`

แล้วเราจะกำหนด `this` ให้ getter ได้อย่างไร? ถ้าเป็นฟังก์ชันทั่วไปเราคงใช้ `call/apply` ได้ แต่เวลาใช้ getter เราแค่อ่านพร็อพเพอร์ตี้ ไม่ได้เรียกฟังก์ชันเอง

`Reflect.get` ช่วยส่ง `receiver` ไปเป็น `this` ให้ getter ได้พอดี

โค้ดที่แก้แล้วเป็นแบบนี้

```js run
let user = {
  _name: "Guest",
  get name() {
    return this._name;
  }
};

let userProxy = new Proxy(user, {
  get(target, prop, receiver) { // receiver = admin
*!*
    return Reflect.get(target, prop, receiver); // (*)
*/!*
  }
});


let admin = {
  __proto__: userProxy,
  _name: "Admin"
};

*!*
alert(admin.name); // Admin
*/!*
```

ตอนนี้ `receiver` อ้างถึง `admin` เมื่อเราเรียก `Reflect.get` ที่บรรทัด `(*)` โดยส่ง `receiver` ไปด้วย getter จึงใช้ `admin` เป็น `this` และคืนค่า `"Admin"` ได้ถูกต้อง

เรายังเขียน trap นี้ให้สั้นลงได้อีก

```js
get(target, prop, receiver) {
  return Reflect.get(*!*...arguments*/!*);
}
```


ที่เขียนแบบนี้ได้ก็เพราะ `Reflect` ออกแบบมาให้แต่ละเมธอดมีชื่อและรับอาร์กิวเมนต์ตรงกับ trap ที่คู่กัน

ดังนั้นถ้าจะส่งต่อการทำงาน เราเขียน `return Reflect...` แล้วส่งอาร์กิวเมนต์ทั้งหมดไปด้วย `...arguments` ได้เลย จะได้ไม่เผลอลืมตัวไหนไป

## ข้อจำกัดของ Proxy

พร็อกซีเปิดโอกาสให้เราปรับการทำงานของออบเจ็กต์ที่มีอยู่แล้วได้ถึงระดับเมธอดภายใน แต่ก็ยังมีข้อจำกัดบางอย่าง

### ช่องเก็บข้อมูลภายใน (internal slot) ของออบเจ็กต์ที่มีมาในภาษา

ออบเจ็กต์หลายชนิดที่ JavaScript มีให้ในตัว เช่น `Map`, `Set`, `Date` และ `Promise` ใช้สิ่งที่เรียกว่า "ช่องเก็บข้อมูลภายใน"

ช่องเหล่านี้คล้ายพร็อพเพอร์ตี้ แต่ข้อกำหนดภาษาสงวนไว้ให้กลไกภายในใช้เท่านั้น เช่น `Map` เก็บข้อมูลไว้ในช่อง `[[MapData]]` เมธอดที่มากับ `Map` เข้าถึงช่องนี้โดยตรงโดยไม่ผ่านเมธอดภายใน `[[Get]]/[[Set]]` ดังนั้น `Proxy` จึงดักการเข้าถึงนี้ไม่ได้

ในเมื่อเป็นเรื่องภายใน แล้วเกี่ยวอะไรกับโค้ดที่เราเขียน?

ปัญหาคือเมื่อเราใช้พร็อกซีห่อออบเจ็กต์แบบนี้ ตัวพร็อกซีเองไม่มีช่องเก็บข้อมูลที่เมธอดเหล่านั้นต้องใช้ ถ้าเราเรียกเมธอดผ่านพร็อกซีจึงอาจเกิดข้อผิดพลาด

ลองดูตัวอย่าง `Map`

```js run
let map = new Map();

let proxy = new Proxy(map, {});

*!*
proxy.set('test', 1); // Error
*/!*
```

`Map` เก็บข้อมูลทั้งหมดไว้ในช่อง `[[MapData]]` ซึ่งพร็อกซีไม่มี เมื่อเราเรียก `proxy.set('test', 1)` [เมธอด `Map.prototype.set`](https://tc39.es/ecma262/#sec-map.prototype.set) จะพยายามเข้าถึง `this.[[MapData]]` แต่ตอนนี้ `this` คือ `proxy` จึงหาช่องนั้นไม่เจอและเกิดข้อผิดพลาด

เราแก้ปัญหานี้ได้ด้วยวิธีที่เคยใช้มาแล้ว

```js run
let map = new Map();

let proxy = new Proxy(map, {
  get(target, prop, receiver) {
    let value = Reflect.get(...arguments);
*!*
    return typeof value == 'function' ? value.bind(target) : value;
*/!*
  }
});

proxy.set('test', 1);
alert(proxy.get('test')); // 1 (ใช้ได้แล้ว!)
```

คราวนี้ trap `get` ตรวจดูว่าค่าที่อ่านได้เป็นฟังก์ชันหรือไม่ ถ้าใช่ เช่น `map.set` ก็ใช้ `bind` ผูกฟังก์ชันนั้นไว้กับออบเจ็กต์เดิมคือ `map`

พอเรียก `proxy.set(...)` ค่า `this` ภายในเมธอดจึงเป็น `map` ตัวเดิม คราวนี้ `set` เลยเข้าถึงช่อง `this.[[MapData]]` ได้สำเร็จ

```smart header="`Array` ไม่ต้องใช้ช่องเก็บข้อมูลภายในเฉพาะสำหรับสมาชิก"
`Array` ที่มีมาในภาษาเป็นข้อยกเว้นที่น่าสนใจ อาร์เรย์มีอยู่ใน JavaScript มานานแล้วและใช้พร็อพเพอร์ตี้เก็บสมาชิก จึงไม่ต้องใช้ช่องเก็บข้อมูลเฉพาะแบบ `[[MapData]]`

เมื่อใช้พร็อกซีห่ออาร์เรย์ เราจึงไม่เจอปัญหาแบบเดียวกับ `Map`
```

### ฟิลด์ส่วนตัว (private field)

ปัญหาคล้ายกันนี้เกิดขึ้นกับฟิลด์ส่วนตัวของคลาสได้ด้วย

ตัวอย่างเช่น เมธอด `getName()` ต้องอ่านฟิลด์ส่วนตัว `#name` พอใช้พร็อกซีห่อออบเจ็กต์แล้ว การเรียกเมธอดนี้ก็ทำให้เกิดข้อผิดพลาด

```js run
class User {
  #name = "Guest";

  getName() {
    return this.#name;
  }
}

let user = new User();

user = new Proxy(user, {});

*!*
alert(user.getName()); // Error
*/!*
```

เหตุผลคือ JavaScript ใช้ช่องเก็บข้อมูลภายในสำหรับฟิลด์ส่วนตัว จึงเข้าถึงฟิลด์เหล่านี้โดยไม่ผ่าน `[[Get]]/[[Set]]`

ตอนเรียก `user.getName()` ค่า `this` คือพร็อกซีที่ตอนนี้เก็บอยู่ใน `user` แต่ฟิลด์ส่วนตัว `#name` อยู่ในออบเจ็กต์เดิม พร็อกซีจึงไม่มีฟิลด์นี้ให้อ่าน

เราใช้ `bind` ผูกเมธอดไว้กับออบเจ็กต์เดิมเพื่อแก้ปัญหาได้อีกเช่นกัน

```js run
class User {
  #name = "Guest";

  getName() {
    return this.#name;
  }
}

let user = new User();

user = new Proxy(user, {
  get(target, prop, receiver) {
    let value = Reflect.get(...arguments);
    return typeof value == 'function' ? value.bind(target) : value;
  }
});

alert(user.getName()); // Guest
```

อย่างไรก็ตาม วิธีนี้ยังมีข้อเสียอย่างที่กล่าวไว้ก่อนหน้านี้ เมธอดเข้าถึงออบเจ็กต์เดิมได้โดยตรง จึงอาจส่งออบเจ็กต์นั้นต่อไปที่อื่น ทำให้โค้ดส่วนอื่นข้ามการทำงานที่เรากำหนดไว้ในพร็อกซีได้

### พร็อกซีกับ `target` เป็นคนละออบเจ็กต์กัน

ถึงพร็อกซีจะทำงานแทนออบเจ็กต์เดิมได้หลายอย่าง ทั้งคู่ก็ยังเป็นคนละออบเจ็กต์กัน

ดังนั้นถ้าเราใช้ออบเจ็กต์เดิมเป็นคีย์ แล้วใช้พร็อกซีไปค้นหาแทน ก็จะหาไม่เจอ ลองดูตัวอย่างที่เก็บออบเจ็กต์ไว้ใน `Set`

```js run
let allUsers = new Set();

class User {
  constructor(name) {
    this.name = name;
    allUsers.add(this);
  }
}

let user = new User("John");

alert(allUsers.has(user)); // true

user = new Proxy(user, {});

*!*
alert(allUsers.has(user)); // false
*/!*
```

หลังจากห่อออบเจ็กต์แล้ว `user` ก็อ้างถึงพร็อกซี ส่วน `allUsers` ยังเก็บออบเจ็กต์เดิมไว้ พอเรียก `allUsers.has(user)` อีกครั้ง เราจึงได้ `false`

```warn header="พร็อกซีดักการเปรียบเทียบแบบเคร่งครัด (strict equality) ด้วย `===` ไม่ได้"
พร็อกซีดักการทำงานของตัวดำเนินการได้หลายตัว เช่น ใช้ `construct` ดัก `new` ใช้ `has` ดัก `in` และใช้ `deleteProperty` ดัก `delete`

แต่เราไม่มีทางดักการเปรียบเทียบออบเจ็กต์ด้วย `===` ได้ ออบเจ็กต์จะเท่ากับตัวเองเท่านั้นเมื่อเปรียบเทียบด้วยวิธีนี้

ดังนั้นการทำงานและคลาสที่มีมาในภาษาซึ่งต้องตรวจว่าออบเจ็กต์สองตัวเป็นตัวเดียวกันหรือไม่ ย่อมแยกพร็อกซีออกจากออบเจ็กต์เดิมได้เสมอ เราจึงใช้พร็อกซีแทนกันในกรณีนี้ไม่ได้
```

## พร็อกซีที่เพิกถอนสิทธิ์ได้ (revocable proxy)

เราสามารถ*ปิดการใช้งาน*พร็อกซีชนิดนี้ได้

สมมติว่าเรามีทรัพยากรที่อยากให้โค้ดส่วนอื่นเข้าถึงได้ แต่เราต้องปิดทางเข้าถึงนั้นได้ทุกเมื่อ

เราใช้พร็อกซีที่เพิกถอนสิทธิ์ได้ห่อทรัพยากรนั้นไว้โดยไม่ต้องกำหนด trap พร็อกซีจะส่งต่อการทำงานทั้งหมดไปยังออบเจ็กต์ และเราจะปิดการใช้งานพร็อกซีเมื่อไรก็ได้

วิธีสร้างพร็อกซีแบบนี้เขียนได้ดังนี้

```js
let {proxy, revoke} = Proxy.revocable(target, handler)
```

เมื่อเรียก `Proxy.revocable` เราจะได้ออบเจ็กต์ที่มีทั้ง `proxy` กับฟังก์ชัน `revoke` สำหรับปิดการใช้งานพร็อกซีนั้น

ลองดูตัวอย่าง

```js run
let object = {
  data: "Valuable data"
};

let {proxy, revoke} = Proxy.revocable(object, {});

// ส่ง proxy ไปให้โค้ดส่วนอื่นใช้แทน object
alert(proxy.data); // Valuable data

// เมื่อถึงเวลาที่ต้องการปิดการเข้าถึง
revoke();

// ตอนนี้เราเพิกถอนสิทธิ์แล้ว พร็อกซีจึงใช้งานไม่ได้อีก
alert(proxy.data); // Error
```

เมื่อเราเรียก `revoke()` พร็อกซีจะล้างการอ้างอิงทั้งหมดที่มีไปยังออบเจ็กต์เดิม ทั้งสองจึงไม่มีส่วนเชื่อมถึงกันอีก

ที่ `revoke` แยกออกจาก `proxy` ตั้งแต่แรกก็เพื่อให้เราส่ง `proxy` ไปให้โค้ดส่วนอื่นใช้ได้ โดยเก็บ `revoke` ไว้ในสโคป (scope) ปัจจุบัน

ถ้าอยากให้พร็อกซีมีเมธอด `revoke` ด้วย เราก็กำหนด `proxy.revoke = revoke` ได้

อีกวิธีคือสร้าง `WeakMap` แล้วใช้ `proxy` เป็นคีย์และใช้ฟังก์ชัน `revoke` ของพร็อกซีตัวนั้นเป็นค่า พอต้องการปิดการใช้งานพร็อกซีตัวไหน เราก็หาฟังก์ชัน `revoke` ที่คู่กันได้ทันที

```js run
*!*
let revokes = new WeakMap();
*/!*

let object = {
  data: "Valuable data"
};

let {proxy, revoke} = Proxy.revocable(object, {});

revokes.set(proxy, revoke);

// ในโค้ดอีกส่วนหนึ่ง
revoke = revokes.get(proxy);
revoke();

alert(proxy.data); // Error (เพิกถอนสิทธิ์แล้ว)
```

ในตัวอย่างนี้เราเลือกใช้ `WeakMap` แทน `Map` เพราะ `WeakMap` ไม่ขัดขวางการเก็บกวาดหน่วยความจำ (garbage collection) เมื่อโค้ดเข้าถึงพร็อกซีไม่ได้อีกแล้ว เช่น ไม่มีตัวแปรใดอ้างถึงพร็อกซีอีก ระบบก็คืนหน่วยความจำที่พร็อกซีใช้ได้ พร้อมกับลบฟังก์ชัน `revoke` ที่คู่กันเมื่อไม่มีใครใช้อีก

## แหล่งอ้างอิงเรื่อง Proxy และ Reflect

- [ข้อกำหนดของ Proxy](https://tc39.es/ecma262/#sec-proxy-object-internal-methods-and-internal-slots)
- [เอกสารเรื่อง Proxy บน MDN](mdn:/JavaScript/Reference/Global_Objects/Proxy)

## สรุปเรื่อง Proxy และ Reflect

เราใช้ `Proxy` ห่อออบเจ็กต์เพื่อส่งต่อการทำงานไปยังออบเจ็กต์นั้น โดยเลือกดักการทำงานบางอย่างได้

เราห่อออบเจ็กต์ชนิดไหนก็ได้ รวมถึงคลาสและฟังก์ชัน

รูปแบบการเขียนเป็นดังนี้

```js
let proxy = new Proxy(target, {
  /* เขียน trap ที่นี่ */
});
```

จากนั้นเราควรใช้ `proxy` แทน `target` ทุกที่ พร็อกซีไม่ได้เก็บพร็อพเพอร์ตี้หรือเมธอดแยกไว้เอง ถ้าเรากำหนด trap สำหรับการทำงานใดไว้ พร็อกซีจะเรียก trap นั้น ส่วนการทำงานที่ไม่มี trap พร็อกซีจะส่งต่อไปให้ `target`

ตัวอย่างการทำงานที่เราดักได้
- การอ่าน (`get`) เขียน (`set`) และลบ (`deleteProperty`) พร็อพเพอร์ตี้ แม้แต่พร็อพเพอร์ตี้ที่ไม่มีอยู่
- การเรียกฟังก์ชัน (trap `apply`)
- การใช้ตัวดำเนินการ `new` (trap `construct`)
- การทำงานอื่น ๆ อีกมาก ดูรายชื่อทั้งหมดได้ที่ต้นบทและใน[เอกสารเรื่อง Proxy บน MDN](mdn:/JavaScript/Reference/Global_Objects/Proxy)

เราจึงสร้างพร็อพเพอร์ตี้และเมธอดเสมือน (virtual) กำหนดค่าเริ่มต้น สร้างออบเจ็กต์ที่แจ้งเมื่อมีการเปลี่ยนแปลง เขียน decorator สำหรับฟังก์ชัน และทำอย่างอื่นได้อีกมาก

เรายังใช้พร็อกซีหลายตัวห่อออบเจ็กต์เดียวกันซ้อนกันได้ โดยให้แต่ละชั้นเสริมการทำงานคนละอย่าง

API ของ [Reflect](mdn:/JavaScript/Reference/Global_Objects/Reflect) ออกแบบมาให้ใช้คู่กับ [Proxy](mdn:/JavaScript/Reference/Global_Objects/Proxy) ทุก trap ของ `Proxy` มีเมธอดของ `Reflect` ที่รับอาร์กิวเมนต์ตรงกัน เราจึงควรใช้เมธอดเหล่านี้เมื่อต้องการส่งต่อการทำงานไปยังออบเจ็กต์เดิม

พร็อกซีมีข้อจำกัดที่ควรจำไว้

- ออบเจ็กต์บางชนิดที่มีมาในภาษาใช้ช่องเก็บข้อมูลภายใน พร็อกซีดักการเข้าถึงช่องเหล่านี้ไม่ได้ ดูวิธีแก้ได้จากตัวอย่าง `Map` ด้านบน
- ฟิลด์ส่วนตัวของคลาสก็ใช้ช่องเก็บข้อมูลภายในเช่นกัน ถ้าเราเรียกเมธอดผ่านพร็อกซีแล้วต้องการให้เมธอดเข้าถึงฟิลด์ส่วนตัวของออบเจ็กต์เดิมได้ เราต้องให้ `this` เป็นออบเจ็กต์เดิม
- เราดักการเปรียบเทียบออบเจ็กต์ด้วย `===` ไม่ได้
- ผลทดสอบประสิทธิภาพ (performance) ขึ้นอยู่กับเอนจิน (engine) ที่ใช้ แม้จะเป็นพร็อกซีแบบพื้นฐาน การอ่านพร็อพเพอร์ตี้ผ่านพร็อกซีก็อาจใช้เวลานานกว่าการอ่านโดยตรงหลายเท่า ในทางปฏิบัติมักมีผลเฉพาะกับออบเจ็กต์ที่การเข้าถึงเป็นคอขวด (bottleneck) ของโปรแกรม
