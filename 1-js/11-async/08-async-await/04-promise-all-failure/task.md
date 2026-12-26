
# ข้อควรระวังเมื่อใช้ Promise.all

เมื่อเราส่งคำขอ (request) ไปยังหลายบริการพร้อมกัน เราใช้ `Promise.all` รอผลของทุกคำขอได้

แต่ถ้ามีงานหนึ่งล้มเหลวระหว่างที่งานอื่นยังไม่เสร็จ เราต้องระวังอะไรบ้าง? ลองดูตัวอย่างนี้แล้วหาวิธีป้องกันปัญหาที่เกิดขึ้น

สมมติว่าเราต้องเชื่อมต่อกับบริการที่อยู่อีกเครื่องหนึ่ง เช่น ฐานข้อมูล (database)

เรามีฟังก์ชัน (function) `connect()` สำหรับเปิดการเชื่อมต่อ และ `disconnect()` สำหรับปิดการเชื่อมต่อ

เมื่อเชื่อมต่อแล้ว เราส่งคำสั่ง (query) ไปยังฐานข้อมูลได้ด้วย `database.query(...)` ซึ่งเป็นฟังก์ชันแบบ `async` ปกติเราจะได้รับผลลัพธ์จากฐานข้อมูล แต่บางครั้งฟังก์ชันนี้อาจโยนข้อผิดพลาด (error) ออกมา

ตัวอย่างนี้จำลองสองกรณี โดยส่ง `true` เมื่ออยากให้ทำงานสำเร็จ และส่ง `false` เมื่ออยากให้เกิดข้อผิดพลาด

```js
let database;

function connect() {
  database = {
    async query(isOk) {
      if (!isOk) throw new Error('Query failed');
    }
  };
}

function disconnect() {
  database = null;
}

// วิธีใช้ที่ตั้งใจไว้:
// connect()
// ...
// database.query(true) เพื่อจำลองการเรียกที่สำเร็จ
// database.query(false) เพื่อจำลองการเรียกที่พัง
// ...
// disconnect()
```

ทีนี้ลองดูว่าเกิดอะไรขึ้นเมื่อเราส่งหลายคำสั่ง

โค้ด (code) ด้านล่างเปิดการเชื่อมต่อ เริ่มงานสามงานพร้อมกัน แล้วจึงปิดการเชื่อมต่อ เราใช้ `delay` จำลองจังหวะที่แต่ละงานเข้าถึงฐานข้อมูล โดยตั้งเวลาให้เรียก `database.query` หลังผ่านไป 100, 200 และ 300 มิลลิวินาที (millisecond) ตามลำดับ

```js
// ฟังก์ชัน helper สำหรับเรียก async function `fn` หลังจาก `ms` มิลลิวินาที
function delay(fn, ms) {
  return new Promise((resolve, reject) => {
    setTimeout(() => fn().then(resolve, reject), ms);
  });
}

async function run() {
  connect();

  try {
    await Promise.all([
      // 3 งานที่รันพร้อมกัน ใช้เวลา 100, 200 และ 300 ms ตามลำดับ
      // ใช้ `delay` helper เพื่อจำลองเวลา
*!*
      delay(() => database.query(true), 100),
      delay(() => database.query(false), 200),
      delay(() => database.query(false), 300)
*/!*
    ]);
  } catch(error) {
    console.log('Error handled (or was it?)');
  }

  disconnect();
}

run();
```

เรากำหนดให้สองงานหลังล้มเหลว แต่ก็ครอบ `await Promise.all(...)` ไว้ด้วย `try...catch` แล้ว

เมื่อรันตัวอย่างนี้ เราเห็น `Error handled (or was it?)` ในคอนโซล (console) แล้วก็ยังมีข้อผิดพลาดที่ไม่มีใครจับไว้อีกครั้ง

ข้อผิดพลาดนั้นเกิดขึ้นได้อย่างไร และเราจะป้องกันได้อย่างไร?
