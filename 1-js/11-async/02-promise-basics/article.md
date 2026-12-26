# รู้จัก promise

สมมติว่าคุณเป็นนักร้องชื่อดัง มีแฟนเพลงมาถามทั้งวันทั้งคืนว่าเมื่อไหร่จะได้ฟังเพลงใหม่

คุณเลยสัญญาว่า “พอเพลงออกแล้วจะส่งให้ฟังทันที” แล้วให้แฟนเพลงลงชื่อพร้อมที่อยู่อีเมล (email address) ไว้ เมื่อเพลงออก ทุกคนที่ลงชื่อไว้ก็จะได้รับเพลงทันที

ถึงจะเกิดเหตุไม่คาดฝันอย่างไฟไหม้ห้องอัดจนออกเพลงไม่ได้ คุณก็จะแจ้งให้ทุกคนในรายชื่อรู้เช่นกัน

แบบนี้ก็สบายใจทั้งสองฝ่าย คุณไม่ต้องคอยตอบคำถามเดิม ๆ ส่วนแฟนเพลงก็มั่นใจว่าจะไม่พลาดเพลงใหม่

เวลาเขียนโปรแกรม เรามักเจอสถานการณ์คล้ายกัน ลองเทียบดูว่าใครทำหน้าที่อะไร

1. **โค้ด (code) ที่สร้างผลลัพธ์** (producing code) เปรียบได้กับนักร้อง โค้ดส่วนนี้ทำงานที่ต้องใช้เวลา เช่น โหลดข้อมูลผ่านเครือข่าย (network)
2. **โค้ดที่รอใช้ผลลัพธ์** (consuming code) เปรียบได้กับแฟนเพลง เราอาจมีฟังก์ชัน (function) หลายตัวที่รอใช้ผลลัพธ์เดียวกันทันทีที่พร้อม
3. ***promise*** เปรียบได้กับรายชื่อแฟนเพลงที่ลงชื่อไว้ เป็นออบเจ็กต์ (object) พิเศษใน JavaScript ที่เชื่อมโค้ดสองส่วนนี้เข้าด้วยกัน

    ไม่ว่าโค้ดส่วนแรกจะใช้เวลานานแค่ไหน พอผลลัพธ์พร้อม promise ก็จะส่งผลลัพธ์นั้นให้ทุกฟังก์ชันที่ลงชื่อรอไว้

ตัวอย่างนี้ช่วยให้เห็นภาพเบื้องต้น แต่ก็เปรียบเทียบกันได้ไม่ทั้งหมด เพราะ promise มีทั้งความสามารถและข้อจำกัดที่ต่างไปจากรายชื่อแฟนเพลง

เราสร้าง promise ด้วยคอนสตรักเตอร์ (constructor) ได้แบบนี้

```js
let promise = new Promise(function(resolve, reject) {
  // executor (producing code, "นักร้อง")
});
```

ฟังก์ชันที่เราส่งให้ `new Promise` เรียกว่า *executor* พอเราสร้าง promise ขึ้นมา JavaScript จะเรียก executor ทันทีเพื่อเริ่มงานที่จะให้ผลลัพธ์ในภายหลัง ถ้าเทียบกับเรื่องข้างต้น executor ก็คือนักร้อง

JavaScript ส่งคอลแบ็ก (callback) สองตัวคือ `resolve` และ `reject` ให้ executor เป็นอาร์กิวเมนต์ (argument) เราเขียนแค่โค้ดใน executor ก็พอ

ไม่ว่าเราจะรู้ผลเร็วหรือช้า เมื่อรู้ผลแล้วให้เรียกคอลแบ็กตัวใดตัวหนึ่ง

- ถ้างานสำเร็จ ให้เรียก `resolve(value)` โดยส่งผลลัพธ์เป็น `value`
- ถ้าเกิดข้อผิดพลาด (error) ให้เรียก `reject(error)` โดยส่งออบเจ็กต์ที่บอกรายละเอียดของข้อผิดพลาดเป็น `error`

สรุปคือ executor เริ่มทำงานเองทันทีที่เราสร้าง promise แล้วแจ้งผลด้วย `resolve` เมื่อสำเร็จ หรือ `reject` เมื่อเกิดข้อผิดพลาด

ออบเจ็กต์ `promise` ที่ `new Promise` คืนค่า (return) มาให้มีพร็อพเพอร์ตี้ (property) ภายในสองตัวที่เราจะดูในบทนี้

- `state` บอกสถานะ (state) ของงาน เริ่มต้นที่ `"pending"` คือยังรอผลอยู่ เมื่องานสำเร็จจะเป็น `"fulfilled"` ถ้างานล้มเหลวจะเป็น `"rejected"`
- `result` เก็บผลของงาน เริ่มต้นเป็น `undefined` ถ้าเรียก `resolve(value)` ด้วยค่าธรรมดาอย่างข้อความหรือตัวเลข (number) ก็จะเก็บ `value` นั้นไว้ ถ้าเรียก `reject(error)` ก็จะเก็บ `error`

ลองดูว่าเมื่อ executor แจ้งผลแต่ละแบบแล้ว `state` และ `result` จะเปลี่ยนไปอย่างไร

![|alt="เริ่มที่ pending โดยมี result เป็น undefined เมื่อเรียก resolve ด้วยค่าธรรมดา สถานะจะเป็น fulfilled และ result จะเป็นค่านั้น ถ้าเรียก reject สถานะจะเป็น rejected และ result จะเป็นข้อผิดพลาด"](promise-resolve-reject.svg)

อีกสักครู่เราจะมาดูกันว่า “แฟนเพลง” จะลงชื่อรอรับผลเหล่านี้ได้อย่างไร

ก่อนอื่นลองสร้าง promise โดยให้ executor ใช้ `setTimeout` จำลองงานที่ใช้เวลา 1 วินาที

```js
let promise = new Promise(function(resolve, reject) {
  // ฟังก์ชันนี้รันอัตโนมัติตอนสร้าง promise

  // หลัง 1 วินาที แจ้งว่าทำเสร็จแล้ว พร้อมผลลัพธ์ "done"
  setTimeout(() => *!*resolve("done")*/!*, 1000);
});
```

ลองไล่ดูว่าเกิดอะไรขึ้นบ้างเมื่อรันโค้ดนี้

1. `new Promise` เรียก executor ทันทีโดยอัตโนมัติ
2. executor ได้รับอาร์กิวเมนต์สองตัวคือ `resolve` และ `reject` ทั้งคู่เป็นฟังก์ชันที่ JavaScript เตรียมไว้ให้แล้ว เราแค่เลือกเรียกตัวใดตัวหนึ่งเมื่อรู้ผล

    ในตัวอย่างนี้ เมื่อผ่านไป 1 วินาที คอลแบ็กที่เราส่งให้ `setTimeout` จะเรียก `resolve("done")` ทำให้ `promise` เปลี่ยนสถานะและเก็บผลลัพธ์ไว้ดังรูป

    ![|alt="เมื่อเรียก resolve ด้วยข้อความ done สถานะของ promise จะเปลี่ยนจาก pending เป็น fulfilled และ result จะเปลี่ยนจาก undefined เป็นข้อความ done"](promise-resolve-1.svg)

นี่คือตัวอย่างของ promise ที่งานสำเร็จ หรือ *fulfilled promise*

คราวนี้ลองดูกรณีที่ executor แจ้งว่าเกิดข้อผิดพลาดบ้าง

```js
let promise = new Promise(function(resolve, reject) {
  // หลัง 1 วินาที แจ้งว่าเกิด error
  setTimeout(() => *!*reject(new Error("Whoops!"))*/!*, 1000);
});
```

หลังจากผ่านไป 1 วินาที การเรียก `reject(...)` ทำให้ promise เปลี่ยนสถานะเป็น `"rejected"`

![|alt="เมื่อเรียก reject สถานะของ promise จะเปลี่ยนจาก pending เป็น rejected และ result จะเปลี่ยนจาก undefined เป็นออบเจ็กต์ข้อผิดพลาดที่ส่งให้ reject"](promise-reject-1.svg)

จะเห็นว่า executor มีหน้าที่เริ่มงานที่มักต้องใช้เวลาสักพัก แล้วเรียก `resolve` หรือ `reject` เพื่อแจ้งผลให้ promise

เมื่อ promise อยู่ในสถานะ fulfilled หรือ rejected เราเรียกว่า promise นั้น *settled* คือรู้ผลแน่นอนแล้ว ต่างจากตอนเริ่มต้นที่ยังเป็น pending และต้องรอผลอยู่

````smart header="promise หนึ่งตัวมีผลลัพธ์หรือข้อผิดพลาดได้เพียงอย่างเดียว"
executor ควรเลือกเรียก `resolve` หรือ `reject` เพียงครั้งเดียว เมื่อ promise เปลี่ยนจาก pending เป็น fulfilled หรือ rejected แล้ว สถานะจะไม่เปลี่ยนอีก

ต่อให้เรียก `resolve` หรือ `reject` ซ้ำอีกกี่ครั้งก็ไม่มีผล

```js
let promise = new Promise(function(resolve, reject) {
*!*
  resolve("done");
*/!*

  reject(new Error("…")); // ถูกเพิกเฉย
  setTimeout(() => resolve("…")); // ถูกเพิกเฉย
});
```

ในตัวอย่างนี้ `resolve("done")` มีผลเพียงครั้งเดียว promise จึงมีผลลัพธ์เป็น `"done"` ตลอดไป

ทั้ง `resolve` และ `reject` ใช้อาร์กิวเมนต์แค่ตัวแรก ถึงจะส่งมาหลายตัวก็ตาม หรือจะเรียกโดยไม่ส่งอาร์กิวเมนต์เลยก็ได้
````

```smart header="แนะนำให้ส่งออบเจ็กต์ `Error` ให้ `reject`"
เมื่อเกิดข้อผิดพลาด executor ควรเรียก `reject` เราส่งอาร์กิวเมนต์ชนิดใดให้ `reject` ก็ได้เช่นเดียวกับ `resolve` แต่แนะนำให้ใช้ออบเจ็กต์ `Error` หรือออบเจ็กต์ที่สืบทอด (inherit) จาก `Error` เราจะได้เห็นเหตุผลกันในภายหลัง
```

````smart header="เรียก `resolve` หรือ `reject` ได้ทันที"
โดยทั่วไป executor มักเริ่มงานแบบ asynchronous แล้วค่อยเรียก `resolve` หรือ `reject` ในภายหลัง แต่ถ้ารู้ผลอยู่แล้วก็เรียกได้ทันทีอย่างในตัวอย่างนี้

```js
let promise = new Promise(function(resolve, reject) {
  // ไม่รอเลย resolve ทันที
  resolve(123); // ส่งผลลัพธ์ทันที: 123
});
```

เราอาจเจอกรณีนี้เมื่อกำลังจะเริ่มงานแล้วพบว่าเคยทำงานนั้นเสร็จและเก็บผลลัพธ์ไว้ในแคช (cache) แล้ว

เราจึงใช้ผลลัพธ์นั้นได้เลย ในตัวอย่างนี้ promise จะเป็น fulfilled ทันที โดยมีผลลัพธ์เป็น `123`
````

```smart header="`state` และ `result` เป็นพร็อพเพอร์ตี้ภายใน"
`state` และ `result` มีไว้ใช้ภายในออบเจ็กต์ promise เราอ่านค่าโดยตรงไม่ได้ ถ้าอยากให้โค้ดทำงานเมื่อรู้ผล เราใช้เมธอด (method) `.then`, `.catch` และ `.finally` ได้ดังที่จะอธิบายต่อไป
```

## รับผลด้วย then และ catch

กลับมาที่เรื่องนักร้องอีกครั้ง ถ้า promise เชื่อม executor หรือนักร้องเข้ากับแฟนเพลง แล้วแฟนเพลงจะลงชื่อไว้ตรงไหน?

เราใช้เมธอด `.then` หรือ `.catch` เพื่อลงทะเบียนฟังก์ชันที่รอรับผลลัพธ์หรือข้อผิดพลาด ฟังก์ชันที่เราลงทะเบียนไว้เพื่อจัดการกับผลที่ได้เรียกว่า *handler*

### then

เมธอดพื้นฐานที่สำคัญที่สุดคือ `.then`

เราเรียก `.then` ได้แบบนี้

```js
promise.then(
  function(result) { *!*/* จัดการกรณีสำเร็จ */*/!* },
  function(error) { *!*/* จัดการกรณี error */*/!* }
);
```

อาร์กิวเมนต์ตัวแรกของ `.then` คือฟังก์ชันที่จะทำงานเมื่อ promise เป็น fulfilled โดยได้รับผลลัพธ์ของงาน

อาร์กิวเมนต์ตัวที่สองคือฟังก์ชันที่จะทำงานเมื่อ promise เป็น rejected โดยได้รับข้อผิดพลาดที่เกิดขึ้น

ลองดูตัวอย่างกรณีที่งานสำเร็จ

```js run
let promise = new Promise(function(resolve, reject) {
  setTimeout(() => resolve("done!"), 1000);
});

// resolve จะรันฟังก์ชันแรกใน .then
promise.then(
*!*
  result => alert(result), // แสดง "done!" หลัง 1 วินาที
*/!*
  error => alert(error) // ไม่รัน
);
```

หลังจากผ่านไป 1 วินาที `resolve("done!")` ทำให้ฟังก์ชันแรกได้รับข้อความ `done!` แล้วแสดงข้อความนั้นด้วย `alert`

ถ้างานล้มเหลว ฟังก์ชันที่สองจะทำงานแทน ในตัวอย่างนี้เราจะเห็นข้อความ `Error: Whoops!` หลังจากผ่านไป 1 วินาที

```js run
let promise = new Promise(function(resolve, reject) {
  setTimeout(() => reject(new Error("Whoops!")), 1000);
});

// reject จะรันฟังก์ชันที่สองใน .then
promise.then(
  result => alert(result), // ไม่รัน
*!*
  error => alert(error) // แสดง "Error: Whoops!" หลัง 1 วินาที
*/!*
);
```

ถ้าสนใจเฉพาะกรณีที่งานสำเร็จ ก็ส่งฟังก์ชันตัวแรกให้ `.then` เพียงตัวเดียวได้เลย

```js run
let promise = new Promise(resolve => {
  setTimeout(() => resolve("done!"), 1000);
});

*!*
promise.then(alert); // แสดง "done!" หลัง 1 วินาที
*/!*
```

### catch

ถ้าเราต้องการจัดการเฉพาะข้อผิดพลาด ก็ส่ง `null` เป็นอาร์กิวเมนต์ตัวแรกของ `.then` ได้ เช่น `.then(null, errorHandlingFunction)` หรือจะเขียนเป็น `.catch(errorHandlingFunction)` ก็ได้ผลเหมือนกัน


```js run
let promise = new Promise((resolve, reject) => {
  setTimeout(() => reject(new Error("Whoops!")), 1000);
});

*!*
// .catch(f) เหมือนกับ promise.then(null, f)
promise.catch(alert); // แสดง "Error: Whoops!" หลัง 1 วินาที
*/!*
```

พูดอีกอย่างคือ `.catch(f)` เป็นรูปย่อของ `.then(null, f)`

## เก็บกวาดงานด้วย finally

เราเคยใช้ `finally` ใน `try {...} catch {...}` มาแล้ว ใน promise ก็มี `.finally` ให้ใช้เช่นกัน

`.finally(f)` คล้ายกับ `.then(f, f)` ตรงที่ `f` จะทำงานเสมอเมื่อ promise นั้น settled ไม่ว่างานจะสำเร็จหรือล้มเหลว

เราใช้ `.finally` เพื่อลงทะเบียน handler ที่ทำหน้าที่เก็บกวาด (cleanup) เมื่องานก่อนหน้าจบลง

เช่น หยุดแสดงสัญลักษณ์ว่ากำลังโหลด หรือปิดการเชื่อมต่อ (connection) ที่ไม่ต้องใช้แล้ว

ลองนึกถึงงานเลี้ยง ไม่ว่างานจะสนุกหรือกร่อย มีเพื่อนมากันกี่คน พองานเลิกเราก็ต้องเก็บกวาดอยู่ดี

โค้ดตัวอย่างต่อไปนี้แสดงแนวคิดว่าเราจะหยุดแสดงสัญลักษณ์ว่ากำลังโหลดก่อนแสดงผลลัพธ์หรือข้อผิดพลาดได้อย่างไร

```js
new Promise((resolve, reject) => {
  /* ทำงานบางอย่างที่ใช้เวลา แล้วเรียก resolve หรือ reject */
})
*!*
  // รันเมื่อ promise settled ไม่สนว่าสำเร็จหรือพัง
  .finally(() => stop loading indicator)
  // loading indicator จะหยุดก่อนเสมอ แล้วค่อยไปต่อ
*/!*
  .then(result => show result, err => show error)
```

แม้ `.finally(f)` กับ `.then(f, f)` จะคล้ายกัน แต่ก็มีข้อแตกต่างสำคัญอยู่สามข้อ

1. handler ของ `.finally` ไม่ได้รับอาร์กิวเมนต์ จึงไม่รู้ว่างานสำเร็จหรือไม่ ปกติเรื่องนี้ไม่มีปัญหา เพราะงานเก็บกวาดมักเหมือนกันทั้งสองกรณี

    ในตัวอย่างข้างต้น เราหยุดแสดงสัญลักษณ์ว่ากำลังโหลดใน `.finally` แล้วค่อยให้ handler ใน `.then` ถัดไปจัดการกับผลของงาน
2. เมื่อ handler ของ `.finally` ทำงานจบตามปกติ ผลลัพธ์หรือข้อผิดพลาดเดิมจะผ่านไปถึง handler ตัวถัดไปที่รับผลนั้นได้

    ลองดูตัวอย่างที่ผลลัพธ์ผ่าน `.finally` ไปถึง `.then`

    ```js run
    new Promise((resolve, reject) => {
      setTimeout(() => resolve("value"), 2000);
    })
      .finally(() => alert("Promise ready")) // รันก่อน
      .then(result => alert(result)); // <-- .then แสดง "value"
    ```

    เมื่อผ่านไป 2 วินาที `.finally` จะแสดง `Promise ready` ก่อน จากนั้น `.then` จะแสดง `value` ซึ่งเป็นผลลัพธ์จาก promise ตัวแรก

    เราจึงใช้ `.finally` เก็บกวาดงานได้โดยไม่ต้องคอยส่งผลลัพธ์เดิมต่อเอง

    ส่วนตัวอย่างนี้ ข้อผิดพลาดจะผ่าน `.finally` ไปถึง `.catch` เราจึงเห็น `Promise ready` ก่อน แล้วตามด้วย `Error: error`

    ```js run
    new Promise((resolve, reject) => {
      throw new Error("error");
    })
      .finally(() => alert("Promise ready")) // รันก่อน
      .catch(err => alert(err));  // <-- .catch แสดง error
    ```

3. โดยทั่วไป handler ของ `.finally` ไม่จำเป็นต้องคืนค่า ถ้าคืนค่าธรรมดาออกมา ค่านั้นจะไม่มีผลต่อผลลัพธ์เดิม

    แต่ถ้า handler ของ `.finally` ใช้ `throw` โยนข้อผิดพลาดออกมา ข้อผิดพลาดใหม่นี้จะถูกส่งต่อไปแทนผลเดิมของงาน

สรุปการทำงานของ `.finally` ได้ดังนี้

- handler ของ `.finally` ไม่ได้รับผลจากขั้นก่อนหน้าเป็นอาร์กิวเมนต์ โดยปกติผลนั้นจะผ่านไปยัง handler ตัวถัดไปที่รับผลนั้นได้
- ค่าธรรมดาที่ handler ของ `.finally` คืนมาจะไม่ถูกนำไปใช้
- ถ้า handler ของ `.finally` โยนข้อผิดพลาดออกมา การทำงานจะไปต่อที่ handler ตัวแรกถัดจากนั้นที่จัดการข้อผิดพลาดได้

พฤติกรรมเหล่านี้ช่วยให้เราเขียนโค้ดเก็บกวาดไว้ที่เดียวใน `.finally` ได้ ไม่ว่างานจะสำเร็จหรือล้มเหลว

````smart header="เพิ่ม handler หลังจาก promise รู้ผลแล้วก็ได้"
ถ้า promise ยังเป็น pending อยู่ handler ที่ลงทะเบียนผ่าน `.then`, `.catch` หรือ `.finally` ต้องรอจนกว่า promise จะรู้ผล

แต่บางครั้งตอนที่เราเพิ่ม handler เข้าไป promise อาจเป็น settled อยู่แล้ว

ในกรณีนี้ JavaScript จะนำ handler เข้าคิว (queue) ทันที พอโค้ดที่กำลังทำงานอยู่จบลง ก็เรียก handler ได้โดยไม่ต้องรอผลของงานอีก

```js run
// promise resolved ทันทีตอนสร้าง
let promise = new Promise(resolve => resolve("done!"));

promise.then(alert); // done! (แสดงทันที)
```

ในชีวิตจริง ถ้าเราลงชื่อหลังจากนักร้องส่งเพลงให้แฟน ๆ ไปแล้ว เราก็คงพลาดเพลงนั้นไป แต่กับ promise เราจะเพิ่ม handler เมื่อไหร่ก็ได้ ถึงงานจะเสร็จไปแล้ว เราก็ยังรับผลของงานได้
````

## ตัวอย่างการใช้ promise กับ loadScript [#loadscript]

มาดูกันว่า promise ช่วยให้เราเขียนโค้ดแบบ asynchronous ได้อย่างไร

ลองกลับไปดูฟังก์ชัน `loadScript` สำหรับโหลดสคริปต์ (script) จากบทที่แล้ว

ฟังก์ชันเดิมที่ใช้คอลแบ็กเขียนไว้แบบนี้

```js
function loadScript(src, callback) {
  let script = document.createElement('script');
  script.src = src;

  script.onload = () => callback(null, script);
  script.onerror = () => callback(new Error(`Script load error for ${src}`));

  document.head.append(script);
}
```

คราวนี้ลองเขียน `loadScript` ใหม่โดยใช้ promise

เราไม่ต้องส่งคอลแบ็กให้ `loadScript` แล้ว ฟังก์ชันนี้จะสร้างและคืนค่าเป็น promise ที่จะเป็น fulfilled เมื่อโหลดสคริปต์สำเร็จ หรือเป็น rejected ถ้าโหลดไม่สำเร็จ โค้ดที่เรียก `loadScript` จึงใช้ `.then` เพิ่ม handler ให้ promise นั้นได้

```js run
function loadScript(src) {
  return new Promise(function(resolve, reject) {
    let script = document.createElement('script');
    script.src = src;

    script.onload = () => resolve(script);
    script.onerror = () => reject(new Error(`Script load error for ${src}`));

    document.head.append(script);
  });
}
```

ตัวอย่างนี้เรียก `loadScript` ครั้งเดียว แล้วเรียก `.then` สองครั้งกับ promise ที่ได้มา

```js run
let promise = loadScript("https://cdnjs.cloudflare.com/ajax/libs/lodash.js/4.17.11/lodash.js");

promise.then(
  script => alert(`${script.src} is loaded!`),
  error => alert(`Error: ${error.message}`)
);

promise.then(script => alert('Another handler...'));
```

ลองเทียบวิธีใช้ `loadScript` ทั้งสองแบบ

| แบบใช้ promise | แบบใช้คอลแบ็ก |
|----------|-----------|
| เราเริ่มโหลดสคริปต์ด้วย `loadScript(src)` ก่อนได้ แล้วค่อยใช้ `.then` ระบุว่าจะทำอะไรกับผลลัพธ์ | เราต้องเตรียมฟังก์ชัน `callback` ไว้ให้พร้อมตอนเรียก `loadScript(src, callback)` จึงต้องรู้ *ก่อน* เรียกว่าจะทำอะไรกับผลลัพธ์ |
| เราเรียก `.then` กับ promise ตัวเดิมได้หลายครั้ง แต่ละครั้งก็เหมือนเพิ่มแฟนเพลงอีกคนในรายชื่อ เราจะได้เห็นตัวอย่างในบท <info:promise-chaining> | `loadScript` แบบนี้รับคอลแบ็กได้เพียงตัวเดียว |

จะเห็นว่า promise ช่วยให้เราเขียนโค้ดตามลำดับที่อยากทำ และยืดหยุ่นขึ้นเมื่อต้องใช้ผลลัพธ์เดียวกันหลายที่ ในบทต่อ ๆ ไปเราจะได้เห็นว่า promise ยังทำอะไรได้อีกบ้าง
