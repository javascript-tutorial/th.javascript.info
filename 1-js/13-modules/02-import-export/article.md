# การใช้ export และ import

เวลาเขียนโมดูล (module) เราใช้ `export` เพื่อให้โมดูลอื่นนำสิ่งที่เราสร้างไว้ไปใช้ได้ ส่วนฝั่งที่ต้องการใช้งานก็ใช้ `import`

บทที่แล้วเราเห็นวิธีใช้เบื้องต้นกันไปแล้ว คราวนี้มาดูกันว่าไวยากรณ์ (syntax) ของ `export` และ `import` มีรูปแบบไหนอีกบ้าง

## วาง export ไว้หน้าการประกาศ (declaration)

ถ้าอยากให้โมดูลอื่นใช้ตัวแปร (variable) ฟังก์ชัน (function) หรือคลาส (class) ที่เราประกาศไว้ได้ ก็วาง `export` ไว้หน้าการประกาศนั้นได้เลย

ลองดูตัวอย่างที่เรา export อาร์เรย์ (array) `months` ค่าคงที่ (constant) `MODULES_BECAME_STANDARD_YEAR` และคลาส `User`

```js
// export อาร์เรย์
*!*export*/!* let months = ['Jan', 'Feb', 'Mar','Apr', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'];

// export ค่าคงที่
*!*export*/!* const MODULES_BECAME_STANDARD_YEAR = 2015;

// export คลาส
*!*export*/!* class User {
  constructor(name) {
    this.name = name;
  }
}
```

````smart header="ไม่ต้องใส่เครื่องหมายอัฒภาค (semicolon) หลัง `export class` หรือ `export function`"
เมื่อเราเติม `export` หน้า `function` ก็ยังเป็นการประกาศฟังก์ชัน (function declaration) ตามเดิม ตรงนี้ต่างจากการเขียน[นิพจน์ฟังก์ชัน (function expression)](info:function-expressions) ส่วน `export class` ก็ยังเป็นการประกาศคลาสเช่นกัน

คู่มือการเขียนโค้ด (code) JavaScript ส่วนใหญ่แนะนำให้ละเครื่องหมายอัฒภาคหลังการประกาศฟังก์ชันและคลาส

เมื่อใช้ `export class` หรือ `export function` ก็ทำแบบเดียวกันได้ สังเกตท้ายบรรทัดที่มี `}` ในตัวอย่างนี้

```js
export function sayHi(user) {
  alert(`Hello, ${user}!`);
} *!* // ไม่มี ; ท้ายบรรทัด */!*
```

````

## แยก export ออกจากการประกาศ

เราเขียน `export` แยกออกมาได้ด้วย เช่น ในไฟล์ (file) `say.js` เราประกาศ `sayHi` กับ `sayBye` ไว้ก่อน แล้วค่อย export ทั้งสองฟังก์ชันพร้อมกัน

```js
// 📁 say.js
function sayHi(user) {
  alert(`Hello, ${user}!`);
}

function sayBye(user) {
  alert(`Bye, ${user}!`);
}

*!*
export {sayHi, sayBye}; // รายการฟังก์ชันที่จะ export
*/!*
```

จะย้ายบรรทัด `export {sayHi, sayBye}` ไปไว้ก่อนการประกาศทั้งสองฟังก์ชันก็ได้เช่นกัน

## ใช้ import * เพื่อรับทุกอย่างที่โมดูล export

โดยปกติเราจะระบุชื่อที่ต้องการ import ไว้ในวงเล็บปีกกา (curly braces) `{...}` เช่น ถ้าต้องการใช้ทั้ง `sayHi` และ `sayBye` ใน `main.js` ก็เขียนได้แบบนี้

```js
// 📁 main.js
*!*
import {sayHi, sayBye} from './say.js';
*/!*

sayHi('John'); // Hello, John!
sayBye('John'); // Bye, John!
```

ถ้ามีหลายชื่อ เราจะใช้ `import * as <obj>` เพื่อรวมทุกอย่างที่โมดูล export ไว้ในออบเจ็กต์ (object) เดียวก็ได้ ในตัวอย่างนี้เราตั้งชื่อออบเจ็กต์ว่า `say` แล้วเรียกฟังก์ชันผ่าน `say.sayHi` กับ `say.sayBye`

```js
// 📁 main.js
*!*
import * as say from './say.js';
*/!*

say.sayHi('John');
say.sayBye('John');
```

ในเมื่อ `import *` เขียนสั้นและได้ครบทุกชื่อ แล้วทำไมเรายังต้องระบุชื่อทีละตัวด้วยล่ะ?

การระบุชื่อมีข้อดีอยู่สองอย่าง

1. เวลาเรียกฟังก์ชัน เราเขียนแค่ `sayHi()` ได้เลย แทนที่จะต้องเขียน `say.sayHi()`
2. แค่อ่านบรรทัด `import` เราก็เห็นว่าไฟล์นี้ใช้ชื่ออะไรจากโมดูลไหนบ้าง จึงดูแลและปรับโครงสร้างโค้ด (refactoring) ได้ง่ายขึ้น

```smart header="ใช้ `import *` แล้วต้องโหลดโค้ดทั้งหมดหรือเปล่า?"
เครื่องมือสร้างโปรแกรม (build tool) อย่าง [webpack](https://webpack.js.org/) ช่วยรวมโมดูลเข้าด้วยกันและปรับโค้ดให้โหลดได้เร็วขึ้น ทั้งยังตัดโค้ดที่ไม่ได้ใช้ออกได้ด้วย

เช่น ถ้าเราใช้ `import * as library` กับไลบรารี (library) ขนาดใหญ่ แต่เรียกใช้เพียงไม่กี่เมธอด (method) เมื่อ webpack ตรวจได้ว่าตัดส่วนที่เหลือออกได้อย่างปลอดภัย [ไฟล์รวม (bundle) ที่ได้ก็จะไม่มีโค้ดส่วนนั้น](https://github.com/webpack/webpack/tree/main/examples/harmony-unused#examplejs)
```

## ตั้งชื่อใหม่ตอน import ด้วย as

เราใช้ `as` เพื่อเลือกชื่อที่จะใช้ในโมดูลของเราได้ โดยชื่อที่โมดูลต้นทาง export ไว้ยังคงเดิม

เช่น ถ้าต้องการเรียกฟังก์ชันด้วยชื่อสั้น ๆ ใน `main.js` ก็ import `sayHi` มาใช้ในชื่อ `hi` และ `sayBye` ในชื่อ `bye`

```js
// 📁 main.js
*!*
import {sayHi as hi, sayBye as bye} from './say.js';
*/!*

hi('John'); // Hello, John!
bye('John'); // Bye, John!
```

## ตั้งชื่อใหม่ตอน export ด้วย as

ฝั่งที่ export ก็ใช้ `as` ได้เหมือนกัน

คราวนี้ลองเปลี่ยน `say.js` ให้ export ฟังก์ชัน `sayHi` กับ `sayBye` ออกไปในชื่อ `hi` กับ `bye`

```js
// 📁 say.js
...
export {sayHi as hi, sayBye as bye};
```

ตอนนี้ชื่อที่โมดูลอื่น import ได้คือ `hi` และ `bye` เมื่อ `main.js` ใช้ `import * as say` เราจึงเรียกทั้งสองฟังก์ชันได้ด้วย `say.hi()` และ `say.bye()`

```js
// 📁 main.js
import * as say from './say.js';

say.*!*hi*/!*('John'); // Hello, John!
say.*!*bye*/!*('John'); // Bye, John!
```

## กำหนด default export ด้วย export default

เวลาเขียนโปรแกรม เรามักเจอโมดูลสองแบบ

1. โมดูลที่รวมฟังก์ชันหลายตัวไว้เป็นไลบรารี เช่น `say.js` ที่เราเพิ่งใช้กัน
2. โมดูลที่ประกาศและ export เพียงอย่างเดียว เช่น `user.js` ที่ export เฉพาะคลาส `User`

หลายคนนิยมแบบที่สอง เพราะแยกแต่ละส่วนไว้ในโมดูลของตัวเองได้ชัดเจน

แม้จะมีไฟล์มากขึ้น แต่ถ้าตั้งชื่อไฟล์ให้สื่อความหมายและจัดไฟล์เป็นหมวดหมู่ในโฟลเดอร์ (folder) ก็จะหาโค้ดที่ต้องการได้ง่ายขึ้น

สำหรับโมดูลที่มีสิ่งหลักเพียงอย่างเดียวให้โมดูลอื่นใช้ เราใช้ `export default` กำหนดให้สิ่งนั้นเป็น *default export* ของโมดูลได้

เช่น ถ้าต้องการให้คลาส `User` เป็น default export ของ `user.js` ก็วาง `export default` ไว้หน้า `class User`

```js
// 📁 user.js
export *!*default*/!* class User { // แค่เพิ่ม "default"
  constructor(name) {
    this.name = name;
  }
}
```

แต่ละโมดูลมี default export ได้เพียงหนึ่งเดียว

เวลา import คลาสนี้มาใช้ใน `main.js` เราจึงเขียนชื่อ `User` ได้เลยโดยไม่ต้องใส่วงเล็บปีกกา

```js
// 📁 main.js
import *!*User*/!* from './user.js'; // ไม่ใช่ {User} แต่เป็น User

new User('John');
```

การเขียน `import` แบบนี้ดูกระชับ แต่พอเริ่มใช้โมดูล เราอาจเผลอลืมวงเล็บปีกกาในกรณีที่ต้องใช้ ลองเทียบสองแบบนี้ ถ้า import โดยระบุชื่อที่โมดูล export ไว้ (*named export*) ให้ใส่ชื่อนั้นใน `{...}` ส่วน default export ใช้รูปแบบสั้นที่ไม่ต้องใส่ `{...}` ได้

| export แบบระบุชื่อ (named export) | export แบบค่าเริ่มต้น (default export) |
|--------------|----------------|
| `export class User {...}` | `export default class User {...}` |
| `import {User} from ...` | `import User from ...`|

เรามีทั้ง default export และ named export ในโมดูลเดียวกันได้ แต่ในทางปฏิบัติมักเลือกใช้แบบใดแบบหนึ่ง

เมื่อไฟล์หนึ่งมี default export ได้เพียงอย่างเดียว เราจึงละชื่อคลาสหรือฟังก์ชันที่ export แบบนี้ได้

ตัวอย่างต่อไปนี้แสดงวิธีเขียน default export สามแบบ แต่ละแบบอยู่คนละไฟล์

```js
export default class { // ไม่มีชื่อคลาส
  constructor() { ... }
}
```

```js
export default function(user) { // ไม่มีชื่อฟังก์ชัน
  alert(`Hello, ${user}!`);
}
```

```js
// export ค่าเดียว โดยไม่ต้องสร้างตัวแปร
export default ['Jan', 'Feb', 'Mar','Apr', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'];
```

ทั้งสามตัวอย่างนี้เราเลือกชื่อเองตอน import ได้เลย เพราะเมื่อเขียน `import` ตามด้วยชื่อแล้วต่อด้วย `from` อย่างใน `import User from './user.js'` JavaScript จะนำ default export ของโมดูลนั้นมาให้เราใช้ในชื่อที่เลือก

แต่ถ้าเอา `default` ออกจากตัวอย่างคลาสที่ไม่มีชื่อ จะเกิดข้อผิดพลาด (error) เพราะการประกาศคลาสด้วย `export class` ต้องระบุชื่อคลาสด้วย

```js
export class { // Error! (named export ต้องมีชื่อ)
  constructor() {}
}
```

### ใช้ชื่อ default อ้างถึง default export

บางครั้งเราใช้คีย์เวิร์ด (keyword) `default` ตรงตำแหน่งที่ปกติจะเขียนชื่อที่ export

เช่น ถ้าประกาศฟังก์ชัน `sayHi` ไว้แล้ว เราเขียน `export {sayHi as default}` แยกออกมาเพื่อให้ฟังก์ชันนี้เป็น default export ได้

```js
function sayHi(user) {
  alert(`Hello, ${user}!`);
}

// เหมือนกับใส่ "export default" ไว้หน้าฟังก์ชัน
export {sayHi as default};
```

อีกกรณีหนึ่งคือโมดูลที่ใช้ export ทั้งสองแบบร่วมกัน แม้จะพบได้ไม่บ่อยนัก ลองดู `user.js` ที่มีคลาส `User` เป็น default export และฟังก์ชัน `sayHi` เป็น named export

```js
// 📁 user.js
export default class User {
  constructor(name) {
    this.name = name;
  }
}

export function sayHi(user) {
  alert(`Hello, ${user}!`);
}
```

เมื่อต้องการ import ทั้งสองอย่างพร้อมกัน เราเขียน `default as User` ในวงเล็บปีกกาเพื่อรับ default export มาใช้ในชื่อ `User` แล้วระบุ `sayHi` ต่อท้ายได้เลย

```js
// 📁 main.js
import {*!*default as User*/!*, sayHi} from './user.js';

new User('John');
```

ถ้าใช้ `import * as user` เราก็เข้าถึง default export ได้ทางพร็อพเพอร์ตี้ (property) `default` ของออบเจ็กต์ `user` ในตัวอย่างนี้ `user.default` จึงเป็นคลาส `User`

```js
// 📁 main.js
import * as user from './user.js';

let User = user.default; // default export
new User('John');
```

### ข้อเสียของ default export

ข้อดีของ named export คือพออ่านบรรทัด `import` ก็รู้ทันทีว่าเรากำลังขอชื่อไหนจากโมดูลต้นทาง

สมมติว่า `user.js` มี named export ชื่อ `User` เราต้องระบุชื่อ `User` ให้ตรง แม้จะใช้ `as` ตั้งชื่อใหม่ในไฟล์ของเราได้ แต่จะเขียน `{MyUser}` เลยไม่ได้

```js
import {User} from './user.js';
// import {MyUser} ไม่ได้ ต้องใช้ {User} เท่านั้น
```

ทีนี้ถ้า `user.js` ให้คลาสเดียวกันนี้เป็น default export เราเลือกชื่อได้เองตอน import จะเรียกว่า `User` หรือ `MyUser` ก็ได้

```js
import User from './user.js'; // โอเค
import MyUser from './user.js'; // โอเคเหมือนกัน
// จะ import Anything... ก็ยังได้
```

คนในทีมจึงอาจเรียกคลาสเดียวกันด้วยชื่อที่ต่างกันไปในแต่ละไฟล์ ทำให้ตามอ่านโค้ดได้ยากขึ้น

วิธีหนึ่งที่นิยมใช้กันคือกำหนดให้ชื่อที่เลือกตอน import สอดคล้องกับชื่อไฟล์ เช่น ใช้ `User` กับ `user.js` และ `LoginForm` กับ `loginForm.js`

```js
import User from './user.js';
import LoginForm from './loginForm.js';
import func from '/path/to/func.js';
...
```

บางทีมมองว่าเรื่องนี้เป็นข้อเสียสำคัญ จึงใช้ named export เสมอ แม้โมดูลนั้นจะ export เพียงอย่างเดียวก็ตาม

การใช้ named export ยังช่วยให้เรา export ต่อไปยังโมดูลอื่น (re-export) ได้ง่ายขึ้นด้วย ลองดูตัวอย่างกัน

## ส่งต่อสิ่งที่โมดูลอื่น export ไว้ด้วย re-export

ถ้าต้องการส่งต่อสิ่งที่โมดูลอื่น export ไว้ เราเขียน `export ... from ...` ได้เลย จะเปลี่ยนชื่อตอนส่งต่อด้วยก็ได้ ตัวอย่างนี้กลับมาใช้ `say.js` ฉบับแรกที่ export ชื่อ `sayHi` และใช้ `user.js` ที่มีคลาส `User` เป็น default export

```js
export {sayHi} from './say.js'; // re-export sayHi

export {default as User} from './user.js'; // re-export default
```

เราจะใช้วิธีนี้เมื่อไร? ลองดูตัวอย่างที่พบได้ในการเขียนโปรแกรมจริง

สมมติว่าเรากำลังเขียนแพ็กเกจ (package) ที่รวมหลายโมดูลไว้ในโฟลเดอร์เดียวกัน เราอยากเปิดให้คนอื่นใช้ความสามารถบางส่วนของแพ็กเกจ ส่วนโมดูลที่เหลือมีไว้ช่วยงานภายในเท่านั้น ถ้าต้องการเผยแพร่แพ็กเกจให้คนอื่นใช้ก็ทำได้ผ่านเครื่องมืออย่าง npm แต่จะใช้ภายในโครงการของเราเองก็ได้

โครงสร้างไฟล์ของแพ็กเกจนี้อาจเป็นแบบนี้
```
auth/
    index.js
    user.js
    helpers.js
    tests/
        login.js
    providers/
        github.js
        facebook.js
        ...
```

เราอยากให้คนที่ใช้แพ็กเกจเข้าถึงความสามารถต่าง ๆ ได้จากจุดเดียว (entry point)

จึงกำหนดให้ `auth/index.js` เป็นไฟล์หลัก ผู้ใช้แพ็กเกจจะได้ import จากไฟล์นี้เพียงไฟล์เดียว

ตัวอย่างนี้สมมติว่าเราได้ตั้งค่าให้ระบบรู้แล้วว่าชื่อ `auth/index.js` ตรงกับไฟล์ไหน เช่น ในเบราว์เซอร์ (browser) เราใช้ import map จับคู่ชื่อนี้กับ URL ของไฟล์ได้

```js
import {login, logout} from 'auth/index.js'
```

เราให้ `auth/index.js` เป็นที่รวมทุกชื่อที่ต้องการ export ให้ผู้ใช้แพ็กเกจ

ผู้ใช้จึงไม่ต้องรู้ว่า `login` หรือ `logout` อยู่ในไฟล์ไหนภายในแพ็กเกจ แค่ดูว่า `auth/index.js` เปิดให้ใช้อะไรบ้างก็พอ ส่วนที่ใช้กันเองภายในเราก็ไม่ต้อง export ผ่านไฟล์นี้

ถ้าฟังก์ชันและคลาสที่ต้องการเปิดให้ใช้อยู่กระจายกันหลายไฟล์ เราก็ import เข้ามาใน `auth/index.js` แล้ว export ต่อได้

```js
// 📁 auth/index.js

// import login/logout แล้ว export ออกไปทันที
import {login, logout} from './helpers.js';
export {login, logout};

// import default เป็น User แล้ว export
import User from './user.js';
export {User};
...
```

เท่านี้ผู้ใช้แพ็กเกจก็เขียน `import {login} from "auth/index.js"` ได้แล้ว

ถ้าเพียงแค่ต้องการส่งต่อ เราเขียนให้สั้นลงได้ด้วย `export ... from ...`

```js
// 📁 auth/index.js
// re-export login/logout
export {login, logout} from './helpers.js';

// re-export default export เป็น User
export {default as User} from './user.js';
...
```

จุดสำคัญคือ `export ... from ...` **ไม่ได้สร้างชื่อให้ใช้ในไฟล์ที่ส่งต่อ** เช่น ใน `auth/index.js` แบบหลัง เราส่งต่อ `login` และ `logout` ให้คนอื่น import ได้ แต่ถ้าอยากเรียกสองฟังก์ชันนี้ใน `auth/index.js` เอง ก็ต้อง import เข้ามาด้วย

### วิธีส่งต่อ default export

ถ้าจะส่งต่อ default export เราต้องระบุให้ชัดว่าจะส่งต่อในชื่ออะไร

สมมติว่าเราต้องการส่งต่อคลาส `User` ซึ่งเป็น default export ของ `user.js`

```js
// 📁 user.js
export default class User {
  // ...
}
```

มีสองจุดที่ต้องระวัง

1. ถ้าเขียน `export User from './user.js'` จะเกิดข้อผิดพลาดทางไวยากรณ์ (syntax error)

    ถ้าอยากให้โมดูลอื่น import คลาสนี้ในชื่อ `User` ให้เขียน `export {default as User} from './user.js'` เหมือนตัวอย่างก่อนหน้า

2. `export * from './user.js'` ส่งต่อเฉพาะ named export จึงข้าม default export ไป

    ถ้าต้องการส่งต่อ named export ทั้งหมดพร้อมกับคง default export ไว้ด้วย เราใช้สองคำสั่ง (statement) ร่วมกันได้แบบนี้
    ```js
    export * from './user.js'; // re-export named exports
    export {default} from './user.js'; // re-export default export
    ```

บางคนจึงเลือกใช้ named export เพื่อให้ส่งต่อได้สะดวกโดยไม่ต้องจัดการ default export แยกต่างหาก

## สรุปการใช้ export และ import

ต่อไปนี้คือรูปแบบของ `export` ที่เราได้เรียนกันในบทนี้และบทก่อนหน้า

ลองอ่านแต่ละแบบแล้วนึกดูว่าใช้ทำอะไร ในโครงร่างด้านล่าง วงเล็บเหลี่ยม (square brackets) `[...]` ครอบส่วนที่เลือกใส่ได้

- วาง `export` หน้าการประกาศ ถ้าเป็นการประกาศคลาสหรือฟังก์ชันจะใส่ `default` ด้วยก็ได้ ส่วนการประกาศตัวแปรด้วย `let`, `const` หรือ `var` ให้ใช้ `export` โดยไม่มี `default`
  - `export [default] class/function/variable ...`
- เขียน `export` แยกจากการประกาศ
  - `export {x [as y], ...}`
- ส่งต่อสิ่งที่โมดูลอื่น export ไว้
  - `export {x [as y], ...} from "module"`
  - `export * from "module"` ส่งต่อเฉพาะ named export
  - `export {default [as y]} from "module"` ส่งต่อ default export

ส่วน `import` มีรูปแบบที่เราได้เรียนกันดังนี้

- import ตามชื่อที่โมดูล export ไว้
  - `import {x [as y], ...} from "module"`
- import สิ่งที่เป็น default export
  - `import x from "module"`
  - `import {default as x} from "module"`
- import ทุกอย่างที่โมดูล export ไว้มาใช้ผ่านออบเจ็กต์ `obj`
  - `import * as obj from "module"`
- import โมดูลเพื่อให้โค้ดในโมดูลทำงาน โดยไม่รับชื่อใดมาใช้
  - `import "module"`

เราวาง `import` และ `export` แบบที่เห็นในบทนี้ไว้ตอนต้นหรือตอนท้ายไฟล์ก็ได้ ขอแค่ให้อยู่ที่ระดับบนสุด (top level) ของโมดูล

ในตัวอย่างนี้ เราเรียก `sayHi()` ได้แม้จะเขียน `import` ไว้ท้ายไฟล์ เพราะชื่อที่ import มาใช้ได้ทั่วทั้งโมดูล ถ้าใช้ `say.js` ฉบับแรกที่ export ชื่อ `sayHi` จะเห็น `Hello, undefined!` เพราะครั้งนี้เราเรียกฟังก์ชันโดยไม่ส่งอาร์กิวเมนต์ (argument) ให้
```js
sayHi();

// ...

import {sayHi} from './say.js'; // import ที่ท้ายไฟล์
```

ในทางปฏิบัติ เรามักวาง `import` ไว้ต้นไฟล์เพื่อให้ดูได้สะดวกว่าไฟล์นี้ต้องใช้โมดูลไหนบ้าง

**ข้อสำคัญคือเราวาง `import` และ `export` แบบนี้ไว้ในบล็อก (block) `{...}` ไม่ได้**

เช่น ถ้าเราเขียน `import` ไว้ใน `if` แบบนี้ จะเกิดข้อผิดพลาดทางไวยากรณ์
```js
if (something) {
  import {sayHi} from "./say.js"; // Error: import ต้องอยู่ระดับบนสุด
}
```

แล้วถ้าเราอยาก import เฉพาะเมื่อเงื่อนไขเป็นจริง หรืออยากรอให้มีคนขอใช้โมดูลก่อนค่อยโหลด จะทำอย่างไร?

บทถัดไปเราจะมาดูวิธีโหลดโมดูลเมื่อต้องการด้วย *dynamic import* กัน
