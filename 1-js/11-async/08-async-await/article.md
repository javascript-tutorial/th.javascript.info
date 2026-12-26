# รอผลจาก promise ด้วย async/await

เวลาทำงานหลายขั้นตอน เรามักต้องรอผลจากขั้นหนึ่งก่อนจึงจะทำขั้นต่อไปได้ ไวยากรณ์ (syntax) `async/await` ช่วยให้เราเขียนโค้ด (code) ที่ใช้ promise เรียงตามลำดับขั้นตอนนั้นได้เลย

## ฟังก์ชัน (function) แบบ async

เริ่มจากการใส่คีย์เวิร์ด (keyword) `async` ไว้หน้า `function`

```js
async function f() {
  return 1;
}
```

เมื่อประกาศฟังก์ชันด้วย `async` แล้ว ฟังก์ชันนั้นจะคืนค่า (return) เป็น promise เสมอ แม้เราจะเขียน `return 1` ไว้ข้างใน JavaScript ก็จะห่อค่า `1` ไว้ใน promise ให้เอง

ลองเรียก `f()` แล้วส่ง `alert` ให้ `.then` ดู เราจะเห็น `1` เพราะนี่คือผลลัพธ์ของ promise ที่ `f()` คืนมา

```js run
async function f() {
  return 1;
}

f().then(alert); // 1
```

ถ้าเราเขียน `return Promise.resolve(1)` เพื่อระบุ promise เอง `alert` ก็จะแสดง `1` เช่นกัน

```js run
async function f() {
  return Promise.resolve(1);
}

f().then(alert); // 1
```

นอกจากจะทำให้ฟังก์ชันคืน promise เสมอแล้ว `async` ยังทำให้เราใช้คีย์เวิร์ด `await` ในฟังก์ชันนั้นได้ด้วย

## การรอผลด้วย await

ถ้าต้องการรอผลของ promise ให้เขียน `await` ไว้ข้างหน้า

```js
// ใช้ได้แค่ภายใน async function เท่านั้น
let value = await promise;
```

เมื่อทำงานมาถึง `await` ฟังก์ชันจะหยุดรอจนกว่า promise จะรู้ผล (settled) ถ้างานสำเร็จ เราก็นำผลลัพธ์มาใช้ต่อได้ ส่วนกรณีที่งานล้มเหลว เราจะดูวิธีจัดการกันในหัวข้อถัดไป

ลองดูตัวอย่างที่เรียก `resolve("done!")` หลังจากผ่านไปประมาณ 1 วินาที

```js run
async function f() {

  let promise = new Promise((resolve, reject) => {
    setTimeout(() => resolve("done!"), 1000)
  });

*!*
  let result = await promise; // รอจนกว่า promise จะ resolve (*)
*/!*

  alert(result); // "done!"
}

f();
```

เมื่อเรียก `f()` ฟังก์ชันจะสร้าง promise แล้วหยุดรอที่บรรทัด `(*)` เมื่อถึงเวลาที่ตั้งไว้ `resolve("done!")` จะทำให้ promise สำเร็จ (fulfilled) จากนั้น `f()` จึงทำงานต่อโดยเก็บค่า `"done!"` ไว้ในตัวแปร (variable) `result` แล้วแสดง `done!`

**ระหว่างที่ `f()` หยุดรอ JavaScript ยังทำงานอื่นได้** เอนจิน JavaScript (JavaScript engine) ไม่ต้องคอยวนตรวจว่าได้ผลหรือยัง จึงใช้เวลานั้นทำงานอื่น เช่น รันสคริปต์ (script) อื่นหรือจัดการอีเวนต์ (event)

เราใช้ `await` รับผลของ promise ได้เช่นเดียวกับที่ใช้ `promise.then` ข้อดีคือเขียนขั้นตอนถัดไปต่อจากบรรทัดที่รอผลได้เลย จึงอ่านลำดับการทำงานได้ง่ายขึ้น

````warn header="ใช้ `await` ในฟังก์ชันธรรมดาไม่ได้"
ถ้าใช้ `await` ในฟังก์ชันที่ไม่ได้ประกาศด้วย `async` อย่างในตัวอย่างนี้ จะเกิดข้อผิดพลาดทางไวยากรณ์ (syntax error)

```js run
function f() {
  let promise = Promise.resolve(1);
*!*
  let result = await promise; // Syntax error
*/!*
}
```

ถ้าเจอ `SyntaxError` แบบนี้ ให้ตรวจดูก่อนว่าลืมใส่ `async` หน้าฟังก์ชันที่ใช้ `await` หรือเปล่า
````

ลองนำตัวอย่าง `showAvatar()` จากบท <info:promise-chaining> มาเขียนใหม่ด้วย `async/await` โดยปรับสองจุด

1. ใช้ `await` ตรงจุดที่เคยเรียก `.then` เพื่อรอผล
2. ใส่ `async` หน้า `function` เพื่อให้ใช้ `await` ใน `showAvatar` ได้

```js run
async function showAvatar() {

  // อ่าน JSON
  let response = await fetch('/article/promise-chaining/user.json');
  let user = await response.json();

  // อ่านข้อมูล github user
  let githubResponse = await fetch(`https://api.github.com/users/${user.name}`);
  let githubUser = await githubResponse.json();

  // แสดงรูป avatar
  let img = document.createElement('img');
  img.src = githubUser.avatar_url;
  img.className = "promise-avatar-example";
  document.body.append(img);

  // รอ 3 วินาที
  await new Promise((resolve, reject) => setTimeout(resolve, 3000));

  img.remove();

  return githubUser;
}

showAvatar();
```

ลองไล่ดูทีละขั้น เราอ่านชื่อจาก `user.json` แล้วใช้ชื่อนั้นขอข้อมูลผู้ใช้จาก GitHub จากนั้นจึงนำรูปประจำตัวมาแสดง รอ 3 วินาที แล้วเอารูปออก สุดท้าย `return githubUser` กำหนดให้ข้อมูลผู้ใช้เป็นผลลัพธ์ของ promise ที่ `showAvatar()` คืนมา

````smart header="ใช้ `await` ที่ระดับบนสุดของโมดูล (module) ได้"
ในเบราว์เซอร์ (browser) ที่รองรับ top-level `await` เราเขียน `await` ที่ระดับบนสุดของโมดูลได้เลย แม้จะอยู่นอกฟังก์ชัน `async` เราจะเรียนเรื่องโมดูลกันในบท <info:modules-intro>

ตัวอย่างนี้รอข้อมูลจาก `fetch` แล้วอ่าน JSON และแสดงข้อมูลผู้ใช้ในคอนโซล (console)

```js run module
// สมมติโค้ดนี้รันที่ระดับบนสุดของ module
let response = await fetch('/article/promise-chaining/user.json');
let user = await response.json();

console.log(user);
```

ถ้าใช้สคริปต์ธรรมดา หรือจำเป็นต้องรองรับ[เบราว์เซอร์ที่ยังใช้ top-level `await` ไม่ได้](https://caniuse.com/mdn-javascript_operators_await_top_level) แต่ใช้ `async/await` ได้แล้ว เราก็เขียนโค้ดส่วนนี้ไว้ในฟังก์ชัน `async` ที่ไม่มีชื่อ (anonymous function) แล้วเรียกทันทีได้

```js
(async () => {
  let response = await fetch('/article/promise-chaining/user.json');
  let user = await response.json();
  ...
})();
```

````

````smart header="ใช้ `await` กับ thenable ได้ด้วย"
เราเรียกออบเจ็กต์ (object) ที่มีเมธอด (method) `then` ว่า *thenable* ออบเจ็กต์จากไลบรารี (library) ภายนอกก็เป็น thenable ได้ แม้จะไม่ได้สร้างจาก `Promise`

เราเคยเห็นแล้วว่า ถ้าฟังก์ชันที่ส่งให้ `.then` คืนค่าเป็น thenable ขั้นถัดไปจะรอผลจาก thenable นั้น เราใช้ `await` รอผลจาก thenable ได้เช่นกัน

ตัวอย่างนี้ใช้ `await` กับอินสแตนซ์ (instance) ของคลาส (class) `Thenable`

```js run
class Thenable {
  constructor(num) {
    this.num = num;
  }
  then(resolve, reject) {
    alert(resolve);
    // resolve ด้วย this.num*2 หลังจาก 1000ms
    setTimeout(() => resolve(this.num * 2), 1000); // (*)
  }
}

async function f() {
  // รอ 1 วินาที แล้ว result กลายเป็น 2
  let result = await new Thenable(1);
  alert(result);
}

f();
```

เมื่อเราใช้ `await` กับ thenable ที่ไม่ใช่ promise อย่างในตัวอย่างนี้ JavaScript จะเรียกเมธอด `then` ของออบเจ็กต์นั้น โดยเตรียมฟังก์ชัน `resolve` และ `reject` แล้วส่งให้เป็นอาร์กิวเมนต์ (argument) เหมือนตอนเรียก executor ของ `Promise` จากนั้น `await` จะรอผลจากการเรียก `resolve` หรือ `reject`

เมื่อทำงานถึง `await new Thenable(1)` เราจะเห็น `alert` แรกแสดงตัวฟังก์ชัน `resolve` จากนั้นบรรทัด `(*)` ตั้งเวลาให้เรียก `resolve` ด้วยค่า `1 * 2` เมื่อผ่านไปประมาณ 1 วินาที `f()` จึงทำงานต่อและแสดง `2`
````

````smart header="เมธอด async ในคลาส"
ถ้าต้องการประกาศเมธอดแบบ `async` ให้ใส่ `async` ไว้หน้าชื่อเมธอด

```js run
class Waiter {
*!*
  async wait() {
*/!*
    return await Promise.resolve(1);
  }
}

new Waiter()
  .wait()
  .then(alert); // 1 (เหมือนกับ (result => alert(result)))
```
เมธอด `wait` จึงใช้ `await` ได้และคืนค่าเป็น promise เสมอ ในตัวอย่างนี้ `.then(alert)` รับผลลัพธ์จาก promise นั้นแล้วแสดง `1`

````
## จัดการข้อผิดพลาด (error) ด้วย try...catch

ถ้า promise สำเร็จ `await promise` จะให้ผลลัพธ์ของงานนั้น แต่ถ้า promise ถูกปฏิเสธ (rejected) JavaScript จะโยนสาเหตุที่ทำให้ promise ถูกปฏิเสธออกมา เหมือนมีคำสั่ง (statement) `throw` อยู่ที่บรรทัดนั้น

เช่น เมื่อเรียก `f()` ในตัวอย่างนี้

```js
async function f() {
*!*
  await Promise.reject(new Error("Whoops!"));
*/!*
}
```

เราจะได้ promise ที่ถูกปฏิเสธด้วย `Error` ที่มีข้อความ `Whoops!` เช่นเดียวกับการเขียนแบบนี้

```js
async function f() {
*!*
  throw new Error("Whoops!");
*/!*
}
```

ในงานจริง promise อาจใช้เวลาสักพักกว่าจะถูกปฏิเสธ `await` จะรอจนถึงตอนนั้นแล้วจึงโยนข้อผิดพลาดออกมา

เราใช้ `try...catch` จับข้อผิดพลาดที่เกิดตรง `await` ได้เหมือนกับที่จับข้อผิดพลาดจาก `throw` ลองดูกรณีที่ `fetch` ติดต่อปลายทางไม่ได้

```js run
async function f() {

  try {
    let response = await fetch('http://no-such-url');
  } catch(err) {
*!*
    alert(err); // TypeError: failed to fetch
*/!*
  }
}

f();
```

เมื่อ `await` โยนข้อผิดพลาด JavaScript จะไปทำงานในบล็อก (block) `catch` ทันที เราเขียน `await` หลายบรรทัดไว้ใน `try` เดียวกันได้ เช่น ให้ `catch` จัดการทั้งกรณีที่ `fetch` ส่งคำขอ (request) ไม่สำเร็จและกรณีที่ `response.json()` อ่านข้อมูลไม่ได้

```js run
async function f() {

  try {
    let response = await fetch('/no-user-here');
    let user = await response.json();
  } catch(err) {
    // ดักจับ error จากทั้ง fetch และ response.json
    alert(err);
  }
}

f();
```

ถ้าเกิดข้อผิดพลาดแล้วไม่มี `try...catch` จับไว้ใน `f` ตัว promise ที่ `f()` คืนมาจะถูกปฏิเสธ เราจึงจัดการข้อผิดพลาดจากภายนอกได้ด้วยการต่อ `.catch` ท้าย `f()`

```js run
async function f() {
  let response = await fetch('http://no-such-url');
}

// f() กลายเป็น rejected promise
*!*
f().catch(alert); // TypeError: failed to fetch // (*)
*/!*
```

ถ้าเราลืมต่อ `.catch` และไม่มีโค้ดส่วนอื่นจัดการ เบราว์เซอร์มักรายงานในคอนโซลว่ามี promise ที่ถูกปฏิเสธโดยไม่มีใครจัดการ เรารับแจ้งได้ด้วยการกำหนดฟังก์ชันที่ทำงานเมื่อเกิดอีเวนต์ `unhandledrejection` ที่ `window` ตามที่อธิบายในบท <info:promise-error-handling>


```smart header="เมื่อไรควรใช้ `async/await` และเมื่อไรควรใช้ `.then` หรือ `.catch`"
เมื่อใช้ `async/await` เราแทบไม่ต้องเขียน `.then` เพราะ `await` รอผลให้แล้ว และเรายังใช้ `try...catch` จัดการข้อผิดพลาดแทน `.catch` ได้ด้วย วิธีนี้มักเขียนได้สะดวกกว่า แต่ก็ขึ้นอยู่กับสถานการณ์

ตัวอย่างหนึ่งคือที่ระดับบนสุดของสคริปต์ธรรมดาที่ไม่ได้เป็นโมดูล ตรงนั้นใช้ `await` ไม่ได้ เราจึงมักต่อ `.then` เพื่อรับผลลัพธ์สุดท้าย หรือต่อ `.catch` เพื่อจัดการข้อผิดพลาดที่ส่งต่อออกมาอย่างที่บรรทัด `(*)` ในตัวอย่างข้างบน
```

````smart header="รอหลายงานพร้อมกันด้วย `async/await` และ `Promise.all`"
ถ้าต้องรอผลจากหลายงานพร้อมกัน เราส่ง promise ของแต่ละงานให้ `Promise.all` แล้วใช้ `await` รอรับอาร์เรย์ (array) ที่เก็บผลลัพธ์ของทุกงานได้

```js
// รอผลลัพธ์จากอาร์เรย์ทั้งหมด
let results = await Promise.all([
  fetch(url1),
  fetch(url2),
  ...
]);
```

ถ้า promise ตัวใดตัวหนึ่งถูกปฏิเสธ `Promise.all` จะส่งต่อสาเหตุแรกที่ได้รับ แล้ว `await` จะโยนสาเหตุนั้นออกมาเป็นข้อยกเว้น (exception) ที่เราจับได้ด้วย `try...catch`

````

## สรุปการใช้ async/await

การใส่ `async` หน้าฟังก์ชันมีผลสองอย่าง

1. ฟังก์ชันคืนค่าเป็น promise เสมอ
2. เราใช้ `await` ภายในฟังก์ชันนั้นได้

เมื่อเขียน `await` หน้า promise ฟังก์ชันจะหยุดรอจนกว่า promise จะรู้ผล แล้วทำงานต่อได้สองทาง

1. ถ้า promise ถูกปฏิเสธ `await` จะโยนสาเหตุออกมา เหมือนมีคำสั่ง `throw error` อยู่ตรงนั้น
2. ถ้า promise สำเร็จ `await` จะให้ค่าที่เป็นผลลัพธ์ของ promise

เมื่อใช้สองคำนี้ร่วมกัน เราจะเขียนโค้ดที่ทำงานแบบ asynchronous ให้อ่านตามลำดับขั้นตอนได้ง่ายขึ้น

แม้จะใช้ `.then` และ `.catch` น้อยลง แต่ `async/await` ก็ยังทำงานผ่าน promise เราจึงยังใช้เมธอดทั้งสองได้เมื่อจำเป็น เช่น ที่ระดับบนสุดของสคริปต์ธรรมดา และถ้าต้องรอหลายงานพร้อมกันก็ใช้ `Promise.all` ร่วมกับ `await` ได้
