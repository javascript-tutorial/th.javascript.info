
ทันทีที่งานใดงานหนึ่งล้มเหลว promise ที่ `Promise.all` คืนค่า (return) มาจะถูกปฏิเสธ (rejected) ด้วยข้อผิดพลาด (error) แรกที่ได้รับ แต่งานอื่นที่เริ่มไปแล้วยังทำงานต่อได้

ในตัวอย่างนี้ หลังจากผ่านไปประมาณ 200 มิลลิวินาที (millisecond) งานที่สองเรียก `database.query(false)` แล้วเกิด `Error: Query failed` เมื่อ `await` โยนข้อผิดพลาดนี้ออกมา `catch` ก็จับไว้และแสดง `Error handled (or was it?)` จากนั้น `run` จะเรียก `disconnect()` ซึ่งกำหนดให้ `database` เป็น `null`

ส่วนงานที่สาม *ยังรอให้ถึงเวลาที่ตั้งไว้* เมื่อครบประมาณ 300 มิลลิวินาที คอลแบ็ก (callback) ของ `setTimeout` จะเรียก `fn()` แต่พอพยายามอ่าน `database.query` จาก `null` ก็เกิด `TypeError` ก่อนจะเรียก `query` ได้ด้วยซ้ำ ข้อผิดพลาดนี้เกิดในคอลแบ็กหลังจากออกจาก `try...catch` ไปแล้ว จึงปรากฏในคอนโซล (console)

ถ้าเกิดข้อผิดพลาดที่ไม่มีใครจับไว้บนเซิร์ฟเวอร์ (server) เช่น ใน Node.js ก็อาจทำให้โพรเซส (process) หยุดทำงานได้

แล้วเราจะป้องกันปัญหานี้ได้อย่างไร?

ถ้ายกเลิกงานที่ยังไม่เสร็จได้ เราอาจยกเลิกงานที่เหลือทันทีที่งานหนึ่งล้มเหลว เพื่อไม่ให้งานเหล่านั้นพยายามใช้ฐานข้อมูล (database) หลังปิดการเชื่อมต่อ

แต่ถ้าเราเรียกบริการผ่านไลบรารี (library) ภายนอก เช่น เรียก `database.query` แล้วไลบรารีนั้นไม่รองรับการยกเลิก เราก็ใช้วิธีนี้ไม่ได้

ลองเขียนฟังก์ชัน (function) `customPromiseAll` ขึ้นมาเอง โดยใช้ `.then` และ `.catch` ติดตามผลของ promise แต่ละตัว เมื่อสำเร็จก็เก็บผลลัพธ์ไว้ตามลำดับที่ส่งเข้ามา เมื่อเกิดข้อผิดพลาดครั้งแรกก็ส่งต่อข้อผิดพลาดนั้น แล้วข้ามผลลัพธ์และข้อผิดพลาดที่ตามมา

```js
function customPromiseAll(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let resultsCount = 0;
    let hasError = false; // จะเซ็ตเป็น true เมื่อเจอ error ครั้งแรก

    promises.forEach((promise, index) => {
      promise
        .then(result => {
          if (hasError) return; // ละเว้น promise ถ้าเกิด error ไปแล้ว
          results[index] = result;
          resultsCount++;
          if (resultsCount === promises.length) {
            resolve(results); // เมื่อได้ผลลัพธ์ครบทุกตัว — สำเร็จ
          }
        })
        .catch(error => {
          if (hasError) return; // ละเว้น promise ถ้าเกิด error ไปแล้ว
          hasError = true; // โอ้โห มี error!
          reject(error); // reject ด้วย error นั้น
        });
    });
  });
}
```

วิธีนี้ยังมีปัญหาอยู่ การข้ามผลลัพธ์ไม่ได้ทำให้งานที่เหลือหยุดลง ถ้าใช้ `customPromiseAll` แทน `Promise.all` ในโจทย์ เราก็ยังเรียก `disconnect()` ก่อนงานที่สามเริ่มใช้ฐานข้อมูล จึงเกิด `TypeError` เช่นเดิม

บางครั้งเราต้องให้งานทุกงานทำจนเสร็จ โดยเฉพาะเมื่องานเหล่านั้นกำลังแก้ไขข้อมูลสำคัญ

ในกรณีนี้ เราควรรอจนรู้ผลของ promise ทุกตัว (settled) เสียก่อน ไม่ว่างานนั้นจะสำเร็จหรือล้มเหลว แล้วจึงปิดการเชื่อมต่อ

ฟังก์ชัน `customPromiseAllWait` ด้านล่างจะเก็บข้อผิดพลาดแรกไว้ใน `firstError` และนับจำนวนงานที่จบแล้วใน `.finally` เมื่อครบทุกงานจึงเรียก `reject` ด้วยข้อผิดพลาดแรกถ้ามี หรือเรียก `resolve` ด้วยผลลัพธ์ทั้งหมดถ้าทุกงานสำเร็จ

```js
function customPromiseAllWait(promises) {
  return new Promise((resolve, reject) => {
    const results = new Array(promises.length);
    let settledCount = 0;
    let firstError = null;

    promises.forEach((promise, index) => {
      Promise.resolve(promise)
        .then(result => {
          results[index] = result;
        })
        .catch(error => {
          if (firstError === null) {
            firstError = error;
          }
        })
        .finally(() => {
          settledCount++;
          if (settledCount === promises.length) {
            if (firstError !== null) {
              reject(firstError);
            } else {
              resolve(results);
            }
          }
        });
    });
  });
}
```

เมื่อใช้ `await customPromiseAllWait(...)` ในโจทย์ `run` จะรอจนครบทั้งสามงาน แม้งานที่สองจะล้มเหลวไปแล้วก็ตาม

งานที่สามจึงยังเรียก `database.query(false)` ได้ขณะที่การเชื่อมต่อเปิดอยู่ หลังจากงานนี้จบลง `catch` จึงจัดการข้อผิดพลาดแรก แล้ว `run` จึงเรียก `disconnect()`

ถ้าอยากจัดการข้อผิดพลาดทั้งหมด เราใช้ `Promise.allSettled` เพื่อดูผลของแต่ละงานได้ ตัวอย่างด้านล่างใช้เมธอด (method) นี้ในฟังก์ชัน `allOrAggregateError` ถ้าทุกงานสำเร็จ เราจะได้ผลลัพธ์ทั้งหมดตามลำดับเดิม แต่ถ้ามีงานใดล้มเหลว โค้ด (code) ใน `.then` จะรวบรวมข้อผิดพลาดทั้งหมดไว้ในออบเจ็กต์ (object) [AggregateError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/AggregateError) ตัวเดียวแล้วโยนออกมา ทำให้ promise ที่ `allOrAggregateError` คืนมาถูกปฏิเสธด้วย `AggregateError` นั้น

```js
// รอให้ promise ทั้งหมด settle
// คืนผลลัพธ์ถ้าไม่มี error
// โยน AggregateError พร้อม error ทั้งหมดถ้ามี
function allOrAggregateError(promises) {
  return Promise.allSettled(promises).then(results => {
    const errors = [];
    const values = [];

    results.forEach((res, i) => {
      if (res.status === 'fulfilled') {
        values[i] = res.value;
      } else {
        errors.push(res.reason);
      }
    });

    if (errors.length > 0) {
      throw new AggregateError(errors, 'One or more promises failed');
    }

    return values;
  });
}
```
