ลองวางโค้ด (code) ทั้งสองแบบไว้ในฟังก์ชัน (function) แล้วดูว่าเกิดอะไรขึ้นถ้าฟังก์ชันจบการทำงานก่อนจะถึงบรรทัดที่เขียนต่อท้าย `try...catch`

**ไม่ว่า `try...catch` จะจบลงอย่างไร JavaScript จะทำงานใน `finally` เสมอ** จากนั้นจึงทำงานบรรทัดถัดไปหรือกลับไปยังผู้เรียก (caller)

ในตัวอย่างแรก `f()` แสดง `start` แล้วมาถึงคำสั่ง (statement) `return "result"` ใน `try` ตรงนี้ JavaScript จะเข้าไปทำงานใน `finally` เพื่อแสดง `cleanup!` ก่อนที่ฟังก์ชันจะคืนค่า (return) `"result"` ให้ผู้เรียก

```js run
function f() {
  try {
    alert('start');
*!*
    return "result";
*/!*
  } catch (err) {
    /// ...
  } finally {
    alert('cleanup!');
  }
}

f(); // cleanup!
```

อีกกรณีหนึ่งคือเมื่อ `catch` จัดการข้อผิดพลาด (error) ไม่ได้ จึงใช้ `throw err` โยนข้อผิดพลาดเดิมต่อไป ในตัวอย่างนี้เราจะเห็น `start` ตามด้วย `cleanup!` เช่นกัน แล้วผู้เรียกจึงได้รับข้อผิดพลาดนั้น

```js run
function f() {
  try {
    alert('start');
    throw new Error("an error");
  } catch (err) {
    // ...
    if("can't handle the error") {
*!*
      throw err;
*/!*
    }

  } finally {
    alert('cleanup!')
  }
}

f(); // cleanup!
```

ถ้าย้ายโค้ดสำหรับเก็บกวาด (cleanup) ไปไว้หลัง `try...catch` ภายใน `f` ทั้ง `return` ในตัวอย่างแรกและ `throw err` ในตัวอย่างที่สองจะทำให้เราออกจากฟังก์ชันก่อนถึงโค้ดส่วนนั้น
