
# ลำดับการทำงานของ promise กับ microtask

ฟังก์ชัน (function) ที่เราส่งให้ `.then`, `.catch` หรือ `.finally` เรียกว่า *handler* ของ promise ฟังก์ชันเหล่านี้ทำงานแบบ asynchronous เสมอ คือ JavaScript จะเรียกในภายหลังเมื่อโค้ด (code) ที่กำลังทำงานอยู่จบแล้ว

ดังนั้นแม้ promise จะมีผลลัพธ์พร้อมอยู่แล้ว โค้ดที่เขียน *ต่อจาก* บรรทัดที่เรียก `.then`, `.catch` หรือ `.finally` ก็ยังทำงานก่อน handler

ลองดูตัวอย่างนี้

```js run
let promise = Promise.resolve();

promise.then(() => alert("promise done!"));

alert("code finished"); // alert นี้โผล่ขึ้นมาก่อน
```

เมื่อเรียกใช้โค้ดนี้ เราจะเห็น `code finished` ก่อน แล้วจึงเห็น `promise done!`

ในเมื่อ `Promise.resolve()` ทำให้เราได้ promise ที่สำเร็จแล้วตั้งแต่บรรทัดแรก ทำไม handler ของ `.then` ถึงทำงานทีหลัง `alert` บรรทัดสุดท้าย?

## คิวของ microtask (microtask queue)

JavaScript จัดลำดับงานที่ต้องทำในภายหลัง เช่น การเรียก handler ของ promise โดยนำงานเหล่านี้ไปเข้าคิว แต่ละงานในคิวนี้เรียกว่า *microtask*

มาตรฐาน ECMAScript ฉบับปี 2015 ใช้ชื่อ `PromiseJobs` สำหรับคิวงานของ promise ส่วนชื่อที่ใช้กันทั่วไปตาม V8 คือ *microtask queue* ลองดูหลักการจัดลำดับงานตาม[ข้อกำหนดของ ECMAScript](https://tc39.github.io/ecma262/#sec-jobs-and-job-queues)

- งานที่เข้าคิวก่อนจะได้ทำก่อน (first in, first out)
- งานในคิวจะเริ่มทำได้ก็ต่อเมื่อไม่มีโค้ดอื่นกำลังทำงานอยู่

เมื่อ promise พร้อมแล้ว งานที่ต้องเรียก handler ของ `.then`, `.catch` หรือ `.finally` จะเข้าคิวไว้ก่อน

พอเอนจิน JavaScript (JavaScript engine) ทำงานตามโค้ดปัจจุบันจนจบ จึงจะเริ่มนำงานออกจากคิวมาทำ

ในตัวอย่างข้างต้น พอเรียก `promise.then(...)` งานที่ต้องเรียก handler ก็เข้าคิว ระหว่างที่งานนั้นรออยู่ `alert` บรรทัดสุดท้ายจึงแสดง `code finished` ก่อน

![|alt="เมื่อเรียก promise.then(handler) งานที่ต้องเรียก handler จะไปเข้าคิว จากนั้น alert จะแสดง code finished เมื่อโค้ดปัจจุบันทำงานจบจึงถึงคิวของ handler"](promiseQueue.svg)

งานที่เรียก handler ของ promise จะผ่านคิวนี้เสมอ

ถ้าเราต่อ `.then`, `.catch` หรือ `.finally` กันหลายตัว handler แต่ละตัวก็ทำงานแบบ asynchronous เช่นกัน เมื่อถึงขั้นที่ต้องเรียก handler ตัวไหน งานนั้นก็จะเข้าคิวและรอให้โค้ดปัจจุบันกับงานที่เข้าคิวก่อนหน้าทำงานเสร็จก่อน

**ถ้าเราอยากให้ `code finished` แสดงหลัง `promise done!` ต้องทำอย่างไร?**

ให้ย้าย `alert` ที่แสดง `code finished` ไปไว้ใน handler ของ `.then` ที่ต่อท้ายอีกตัว

```js run
Promise.resolve()
  .then(() => alert("promise done!"))
  .then(() => alert("code finished"));
```

คราวนี้ handler ตัวแรกจะแสดง `promise done!` แล้วตัวที่สองจึงแสดง `code finished` ตามลำดับที่เราต้องการ

## เมื่อไม่มีใครจัดการข้อผิดพลาด (error) ใน promise

ยังจำอีเวนต์ (event) `unhandledrejection` จากบท <info:promise-error-handling> ได้ไหม?

คิวของ microtask ช่วยให้เราเข้าใจว่าเบราว์เซอร์ (browser) ตรวจหาข้อผิดพลาดใน promise ที่ไม่มีใครจัดการเมื่อไร

**เมื่อทำงานในคิวของ microtask จนหมดแล้ว ถ้า promise ที่ทำงานไม่สำเร็จยังไม่มี handler มารับข้อผิดพลาด เราเรียกกรณีนี้ว่า unhandled rejection**

ปกติถ้าคาดว่าอาจเกิดข้อผิดพลาด เราก็ต่อ `.catch` ไว้เพื่อจัดการ อย่างในตัวอย่างนี้เราจะเห็นแค่ `caught`

```js run
let promise = Promise.reject(new Error("Promise Failed!"));
*!*
promise.catch(err => alert('caught'));
*/!*

// ไม่รัน: error ถูกจัดการแล้ว
window.addEventListener('unhandledrejection', event => alert(event.reason));
```

ถ้าเราลืมต่อ `.catch` แบบในตัวอย่างถัดไป เมื่อคิวว่างแล้วเบราว์เซอร์จะแจ้งข้อผิดพลาดผ่านอีเวนต์ `unhandledrejection`

```js run
let promise = Promise.reject(new Error("Promise Failed!"));

// Promise Failed!
window.addEventListener('unhandledrejection', event => alert(event.reason));
```

แล้วถ้าเรารอประมาณหนึ่งวินาทีค่อยต่อ `.catch` ล่ะ?

```js run
let promise = Promise.reject(new Error("Promise Failed!"));
*!*
setTimeout(() => promise.catch(err => alert('caught')), 1000);
*/!*

// Error: Promise Failed!
window.addEventListener('unhandledrejection', event => alert(event.reason));
```

เมื่อเรียกใช้โค้ดนี้ เราจะเห็น `Error: Promise Failed!` ก่อน แล้วจึงเห็น `caught`

เราเขียน `.catch` ไว้แล้ว ทำไม handler ของ `unhandledrejection` ถึงยังทำงาน?

จุดสำคัญอยู่ที่เวลาที่เราต่อ `.catch` เมื่อทำงานในคิวของ microtask จนหมด เบราว์เซอร์จะตรวจดู promise ที่เข้าสู่สถานะ (state) rejected เพราะงานล้มเหลว แล้วเตรียมแจ้งอีเวนต์ `unhandledrejection` เฉพาะตัวที่ยังไม่มีใครจัดการข้อผิดพลาด

ในตัวอย่างนี้ ตอนที่คิวว่าง เรายังไม่ได้ต่อ `.catch` เพราะ `setTimeout` ยังไม่ถึงเวลาที่จะเรียกคอลแบ็ก (callback) เมื่อถึงเวลา `.catch` ก็รับข้อผิดพลาดและแสดง `caught` ได้ตามปกติ แต่ตอนนั้น `unhandledrejection` เกิดขึ้นไปแล้ว

## สรุปลำดับการทำงานของ microtask

handler ของ promise ทำงานแบบ asynchronous เสมอ เพราะงานที่เรียก handler ต้องผ่านคิวของ microtask

JavaScript จึงเรียก handler ของ `.then`, `.catch` และ `.finally` หลังจากโค้ดปัจจุบันทำงานจบแล้ว

ถ้าต้องการให้โค้ดบางส่วนทำงานหลัง handler ก่อนหน้าทำงานสำเร็จ ให้นำโค้ดนั้นไปไว้ใน `.then` อีกตัวที่ต่อท้าย

ในเอนจิน JavaScript ส่วนใหญ่ รวมถึงที่ใช้ในเบราว์เซอร์และ Node.js การจัดลำดับ microtask เกี่ยวข้องอย่างใกล้ชิดกับ event loop และ macrotask สองเรื่องนี้ไม่ได้เกี่ยวกับ promise โดยตรง เราจะเรียนกันในบท <info:event-loop>
