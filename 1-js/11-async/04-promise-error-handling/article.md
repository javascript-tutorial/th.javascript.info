
# การจัดการข้อผิดพลาด (error) ใน promise

เมื่อต่อ promise กันเป็นสาย (promise chain) เราจัดการข้อผิดพลาดจากหลายขั้นตอนได้ในที่เดียว ถ้างานใดล้มเหลวและ promise เข้าสู่สถานะ (state) rejected ข้อผิดพลาดจะส่งต่อไปยังฟังก์ชัน (function) ถัดไปในสายที่รอรับข้อผิดพลาด เราเรียกฟังก์ชันนี้ว่า *rejection handler*

ในตัวอย่างนี้ URL ที่ส่งให้ `fetch` ชี้ไปยังเซิร์ฟเวอร์ (server) ที่ไม่มีอยู่จริง ลองดูว่า `.catch` รับข้อผิดพลาดได้อย่างไร

```js run
*!*
fetch('https://no-such-server.blabla') // rejects
*/!*
  .then(response => response.json())
  .catch(err => alert(err)) // TypeError: failed to fetch (ข้อความอาจต่างกัน)
```

ข้อผิดพลาดจาก `fetch` ข้าม `.then` ที่รอรับผลสำเร็จมาถึง `.catch` ได้ แม้จะมี `.then` แบบนี้คั่นอยู่หลายตัวก็ตาม

ถ้าเซิร์ฟเวอร์ตอบกลับตามปกติ แต่ข้อมูลที่ได้มีรูปแบบ JSON ไม่ถูกต้องล่ะ? วิธีที่ง่ายที่สุดในการรับข้อผิดพลาดจากทุกขั้นตอนคือเติม `.catch` ไว้ท้ายสาย

```js run
fetch('/article/promise-chaining/user.json')
  .then(response => response.json())
  .then(user => fetch(`https://api.github.com/users/${user.name}`))
  .then(response => response.json())
  .then(githubUser => new Promise((resolve, reject) => {
    let img = document.createElement('img');
    img.src = githubUser.avatar_url;
    img.className = "promise-avatar-example";
    document.body.append(img);

    setTimeout(() => {
      img.remove();
      resolve(githubUser);
    }, 3000);
  }))
*!*
  .catch(error => alert(error.message));
*/!*
```

ถ้าทุกขั้นตอนสำเร็จ ฟังก์ชันที่เราส่งให้ `.catch` จะไม่ทำงานเลย แต่ถ้า promise ตัวใดตัวหนึ่งข้างต้นเข้าสู่สถานะ rejected ไม่ว่าจะเพราะเครือข่าย (network) มีปัญหา ข้อมูล JSON ผิดรูปแบบ หรือสาเหตุอื่น `.catch` ตัวนี้ก็จะรับข้อผิดพลาดมาแสดง

## `try...catch` ที่ทำงานให้โดยอัตโนมัติ

ถ้าเราใช้ `throw` โยนข้อผิดพลาดในฟังก์ชันที่ส่งให้ `new Promise` หรือที่เรียกว่า *executor* จะเกิดอะไรขึ้น?

ทั้ง executor และฟังก์ชันที่รับผลจาก promise หรือ *handler* ทำงานเสมือนมี `try...catch` ครอบอยู่ ถ้าเกิดข้อยกเว้น (exception) ขณะฟังก์ชันทำงาน JavaScript จะจับไว้แล้วใช้เป็นเหตุให้ promise เข้าสู่สถานะ rejected

ลองดูโค้ด (code) ที่ใช้ `throw` ใน executor

```js run
new Promise((resolve, reject) => {
*!*
  throw new Error("Whoops!");
*/!*
}).catch(alert); // Error: Whoops!
```

ในตัวอย่างนี้ การใช้ `throw` ให้ผลเหมือนกับการเรียก `reject` โดยตรง

```js run
new Promise((resolve, reject) => {
*!*
  reject(new Error("Whoops!"));
*/!*
}).catch(alert); // Error: Whoops!
```

ในตัวอย่างแรก `try...catch` ที่ครอบ executor อยู่โดยอัตโนมัติจะจับข้อผิดพลาดไว้ ทั้งสองตัวอย่างจึงได้ promise ที่อยู่ในสถานะ rejected และ `.catch(alert)` แสดง `Error: Whoops!` เหมือนกัน

หลักการเดียวกันนี้ใช้กับ handler ด้วย ลองดูตัวอย่างที่ promise ตัวแรกสำเร็จด้วยค่า `"ok"` แต่ handler ของ `.then` ใช้ `throw` โยนข้อผิดพลาดออกมา คราวนี้ promise ตัวใหม่ที่ `.then` คืนค่า (return) มาจะเข้าสู่สถานะ rejected และข้อผิดพลาดจะส่งต่อไปยัง `.catch` ที่อยู่ถัดไป

```js run
new Promise((resolve, reject) => {
  resolve("ok");
}).then((result) => {
*!*
  throw new Error("Whoops!"); // rejects the promise
*/!*
}).catch(alert); // Error: Whoops!
```

แม้เราไม่ได้เขียน `throw` เอง กลไกนี้ก็จับข้อผิดพลาดที่เกิดจากการเขียนโค้ดผิดได้ เช่น การเรียกฟังก์ชัน `blabla` ที่ไม่มีอยู่

```js run
new Promise((resolve, reject) => {
  resolve("ok");
}).then((result) => {
*!*
  blabla(); // ไม่มีฟังก์ชันนี้
*/!*
}).catch(alert); // ReferenceError: blabla is not defined
```

ดังนั้น `.catch` ท้ายสายจึงรับได้ทั้งข้อผิดพลาดที่เราจงใจส่งผ่าน `reject` หรือ `throw` และข้อผิดพลาดที่เกิดขึ้นโดยไม่ตั้งใจใน handler ก่อนหน้า

## การโยนข้อผิดพลาดต่อ (rethrowing)

การใช้ `.catch` ท้ายสายคล้ายกับการใช้ `try...catch` เราต่อ `.then` กันกี่ตัวก็ได้ แล้วใช้ `.catch` เพียงตัวเดียวที่ท้ายสายเพื่อรับข้อผิดพลาดจากทุกขั้นตอน

ใน `try...catch` เราตรวจดูข้อผิดพลาดที่จับได้ แล้วโยนต่อถ้าจัดการเองไม่ได้ เราทำแบบเดียวกันกับ promise ได้

ถ้าใช้ `throw` ใน handler ของ `.catch` ข้อผิดพลาดจะส่งต่อไปยัง handler ถัดไปที่รับจัดการข้อผิดพลาด แต่ถ้า handler นี้จัดการข้อผิดพลาดได้และทำงานจบตามปกติ handler ของ `.then` ตัวถัดไปที่รอรับผลสำเร็จก็จะทำงานต่อ

ลองดูกรณีที่ `.catch` จัดการข้อผิดพลาดได้

```js run
// การทำงาน: catch -> then
new Promise((resolve, reject) => {

  throw new Error("Whoops!");

}).catch(function(error) {

  alert("The error is handled, continue normally");

}).then(() => alert("Next successful handler runs"));
```

เมื่อ handler ของ `.catch` แสดง `The error is handled, continue normally` แล้วจบตามปกติ handler ของ `.then` ถัดไปก็แสดง `Next successful handler runs`

คราวนี้ handler ที่ `(*)` จัดการได้เฉพาะ `URIError` แต่ข้อผิดพลาดที่จับได้เป็น `Error` จึงต้องโยนต่อ

```js run
// การทำงาน: catch -> catch
new Promise((resolve, reject) => {

  throw new Error("Whoops!");

}).catch(function(error) { // (*)

  if (error instanceof URIError) {
    // จัดการได้
  } else {
    alert("Can't handle such error");

*!*
    throw error; // โยน error นี้หรือ error อื่นต่อไปยัง catch ถัดไป
*/!*
  }

}).then(function() {
  /* ไม่ทำงานตรงนี้ */
}).catch(error => { // (**)

  alert(`The unknown error has occurred: ${error}`);
  // ไม่ return อะไร => การทำงานเดินต่อตามปกติ

});
```

เมื่อ `.catch` ตัวแรกที่ `(*)` ใช้ `throw error` ข้อผิดพลาดจะข้าม `.then` ที่รอรับผลสำเร็จไปยัง `.catch` ตัวที่สองที่ `(**)`

## เมื่อไม่มีใครจัดการข้อผิดพลาดใน promise (unhandled rejection)

จะเกิดอะไรขึ้นถ้าเราลืมต่อ `.catch` ท้ายสาย แล้วไม่มี handler ตัวไหนรับจัดการข้อผิดพลาดเลย?

```js untrusted run refresh
new Promise(function() {
  noSuchFunction(); // เกิด error ตรงนี้ (ไม่มีฟังก์ชันนี้)
})
  .then(() => {
    // handler ที่สำเร็จ หนึ่งตัวหรือมากกว่า
  }); // ไม่มี .catch ตอนท้าย!
```

เมื่อเรียก `noSuchFunction()` แล้วเกิดข้อผิดพลาด promise จะเข้าสู่สถานะ rejected ปกติข้อผิดพลาดจะส่งต่อไปยัง rejection handler ตัวถัดไป แต่ที่นี่ `.then` มีแค่ handler ที่รอรับผลสำเร็จ ข้อผิดพลาดจึงไปถึงท้ายสายโดยไม่มีใครจัดการ

เช่นเดียวกับข้อผิดพลาดทั่วไปที่ไม่มีใครจัดการ นี่เป็นสัญญาณว่าโปรแกรมอาจมีปัญหาร้ายแรง

ปกติถ้าเกิดข้อผิดพลาดแล้วไม่มี `try...catch` จับไว้ สคริปต์ (script) จะหยุดทำงานและเราจะเห็นข้อความในคอนโซล (console)

เราจะเห็นข้อความคล้ายกันเมื่อเกิดข้อผิดพลาดใน promise แล้วไม่มีใครจัดการ เพราะเอนจิน JavaScript (JavaScript engine) ติดตามข้อผิดพลาดเหล่านี้และช่วยให้เรารับแจ้งได้จากจุดเดียวทั้งโปรแกรม ลองเปิดคอนโซลแล้วเรียกใช้ตัวอย่างด้านบนดู

ในเบราว์เซอร์ (browser) เรารับแจ้งข้อผิดพลาดเหล่านี้ได้ทางอีเวนต์ (event) `unhandledrejection`

```js run
*!*
window.addEventListener('unhandledrejection', function(event) {
  // event object มีสองพร็อพเพอร์ตี้พิเศษ:
  alert(event.promise); // [object Promise] - promise ที่ทำให้เกิด error
  alert(event.reason); // Error: Whoops! - ออบเจ็กต์ error ที่ไม่มีใครจัดการ
});
*/!*

new Promise(function() {
  throw new Error("Whoops!");
}); // ไม่มี catch มารับ error
```

อีเวนต์นี้เป็นส่วนหนึ่งของ[มาตรฐาน HTML](https://html.spec.whatwg.org/multipage/webappapis.html#unhandled-promise-rejections)

ในตัวอย่างนี้ไม่มี `.catch` รับข้อผิดพลาด เบราว์เซอร์จึงเรียก handler ของ `unhandledrejection` พร้อมส่งออบเจ็กต์ (object) `event` มาให้ เราดูได้จากพร็อพเพอร์ตี้ (property) `event.promise` ว่าเกิดปัญหากับ promise ตัวไหน และดูสาเหตุได้จาก `event.reason`

เมื่อมาถึงจุดนี้ โปรแกรมมักทำงานต่อจากจุดที่เกิดข้อผิดพลาดไม่ได้แล้ว ทางที่ดีควรแจ้งปัญหาให้ผู้ใช้ทราบ และอาจส่งรายงานไปยังเซิร์ฟเวอร์ด้วย

ถ้าใช้ JavaScript นอกเบราว์เซอร์ เช่น ใน Node.js ก็มีวิธีอื่นให้ติดตามข้อผิดพลาดที่ไม่มีใครจัดการเช่นกัน

## สรุปการจัดการข้อผิดพลาดใน promise

- `.catch` รับข้อผิดพลาดใน promise ได้ทุกแบบ ทั้งจากการเรียก `reject()` และจากข้อผิดพลาดที่เกิดขึ้นใน handler
- `.then` ก็รับข้อผิดพลาดได้ถ้าเราส่งฟังก์ชันจัดการข้อผิดพลาดให้เป็นอาร์กิวเมนต์ (argument) ตัวที่สอง
- ควรวาง `.catch` ไว้ตรงที่เราต้องการจัดการข้อผิดพลาดและรู้วิธีจัดการ ให้ handler ตรวจดูว่าเป็นข้อผิดพลาดชนิดใด การสร้างคลาส (class) ข้อผิดพลาดขึ้นเองช่วยให้แยกชนิดได้ง่ายขึ้น ถ้าเจอข้อผิดพลาดที่ไม่รู้จักก็ควรโยนต่อ เพราะอาจเกิดจากการเขียนโค้ดผิด
- ถ้าไม่มีวิธีทำให้โปรแกรมกลับมาทำงานต่อได้หลังเกิดข้อผิดพลาด จะไม่ใช้ `.catch` เลยก็ได้
- ไม่ว่าจะใช้ `.catch` หรือไม่ ในเบราว์เซอร์เราควรมี handler สำหรับ `unhandledrejection` เสมอ ถ้าทำงานนอกเบราว์เซอร์ก็ควรใช้กลไกที่เทียบเท่ากัน เพื่อติดตามข้อผิดพลาดที่หลุดรอดไป แจ้งให้ผู้ใช้ทราบ และอาจส่งรายงานไปยังเซิร์ฟเวอร์ด้วย โปรแกรมจะได้ไม่หยุดทำงานไปโดยไม่มีใครรู้
