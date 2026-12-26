# เปลี่ยนจากคอลแบ็ก (callback) มาใช้ promise

การแปลงฟังก์ชัน (function) ที่รับคอลแบ็กให้เป็นฟังก์ชันที่คืนค่า (return) เป็น promise มีชื่อเรียกยาวสักหน่อยว่า *promisification*

เวลาเขียนโค้ด (code) เรามักเจอฟังก์ชันและไลบรารี (library) ที่ส่งผลลัพธ์กลับมาทางคอลแบ็ก ถ้าโค้ดของเราใช้ promise ได้สะดวกกว่า เราก็แปลงฟังก์ชันเหล่านี้ให้ใช้กับ promise ได้

ลองดูตัวอย่างจากฟังก์ชัน `loadScript(src, callback)` ที่เราเคยเห็นในบท <info:callbacks>

```js run
function loadScript(src, callback) {
  let script = document.createElement('script');
  script.src = src;

  script.onload = () => callback(null, script);
  script.onerror = () => callback(new Error(`Script load error for ${src}`));

  document.head.append(script);
}

// การใช้งาน:
// loadScript('path/script.js', (err, script) => {...})
```

ฟังก์ชันนี้โหลดสคริปต์ (script) จาก `src` ที่กำหนด ถ้าเกิดข้อผิดพลาด (error) ก็เรียก `callback(err)` ถ้าโหลดสำเร็จก็เรียก `callback(null, script)` นี่เป็นวิธีเรียกคอลแบ็กที่ใช้กันแพร่หลายอย่างที่เราเคยเห็นมาแล้ว

ทีนี้มาลองแปลง `loadScript` ให้ใช้กับ promise ได้บ้าง

เราจะสร้างฟังก์ชันใหม่ชื่อ `loadScriptPromise(src)` ที่โหลดสคริปต์เหมือนเดิม แต่คราวนี้ผู้เรียกส่งแค่ `src` เข้าไปแล้วได้ promise กลับมา โดยไม่ต้องส่งคอลแบ็กให้ด้วย

ถ้าโหลดสำเร็จ promise จะเข้าสู่สถานะ (state) fulfilled และได้ `script` เป็นผลลัพธ์ ถ้าโหลดไม่สำเร็จ promise จะเข้าสู่สถานะ rejected พร้อมข้อผิดพลาดที่เกิดขึ้น

```js
let loadScriptPromise = function(src) {
  return new Promise((resolve, reject) => {
    loadScript(src, (err, script) => {
      if (err) reject(err);
      else resolve(script);
    });
  });
};

// การใช้งาน:
// loadScriptPromise('path/script.js').then(...)
```

`loadScriptPromise` เป็นฟังก์ชันที่ครอบฟังก์ชันเดิมไว้ (wrapper) เมื่อเราเรียก `loadScriptPromise(src)` ฟังก์ชันนี้จะเรียก `loadScript` แล้วส่งคอลแบ็กของตัวเองให้ด้วย ถ้าคอลแบ็กได้รับข้อผิดพลาดก็จะเรียก `reject(err)` ถ้าโหลดสำเร็จก็จะเรียก `resolve(script)`

ถ้าอยากใช้ promise แทนคอลแบ็ก เราก็เรียก `loadScriptPromise` แล้วต่อ `.then` ได้เลย ในบทต่อ ๆ ไปเราจะเห็นข้อดีของการใช้ promise เพิ่มขึ้นอีก

เมื่อมีหลายฟังก์ชันให้แปลง เราเขียนฟังก์ชันช่วย (helper function) ไว้ใช้ซ้ำได้

เราจะตั้งชื่อฟังก์ชันนี้ว่า `promisify` เมื่อเรียก `promisify(f)` โดยส่งฟังก์ชันที่ต้องการแปลงเข้าไป เราจะได้ฟังก์ชันใหม่ที่ครอบ `f` กลับมา

```js
function promisify(f) {
  return function (...args) { // คืน wrapper-function กลับไป (*)
    return new Promise((resolve, reject) => {
      function callback(err, result) { // callback ที่เราสร้างเองสำหรับ f (**)
        if (err) {
          reject(err);
        } else {
          resolve(result);
        }
      }

      args.push(callback); // เอา callback ของเราต่อท้ายอาร์กิวเมนต์ของ f

      f.call(this, ...args); // เรียกฟังก์ชันต้นฉบับ
    });
  };
}

// การใช้งาน:
let loadScriptPromise = promisify(loadScript);
loadScriptPromise(...).then(...);
```

แม้โค้ดจะดูซับซ้อนขึ้น แต่หลักการก็เหมือนตอนที่เราเขียน `loadScriptPromise` คราวนี้เราใช้วิธีเดียวกันกับฟังก์ชันอื่น ๆ ได้ด้วย

ลองไล่ดูทีละขั้น เมื่อเรียก `promisify(f)` เราจะได้ฟังก์ชันตรง `(*)` กลับมา พอเราเรียกฟังก์ชันใหม่นี้ ฟังก์ชันก็จะสร้าง promise แล้วเรียก `f` โดยส่งคอลแบ็กตรง `(**)` เป็นอาร์กิวเมนต์ (argument) ตัวสุดท้าย

ฟังก์ชันใหม่คืนค่าเป็น promise ให้ผู้เรียก ส่วน `f` ยังคงส่งผลกลับมาทางคอลแบ็กตามเดิม คอลแบ็กจะเรียก `reject(err)` ถ้าเกิดข้อผิดพลาด หรือ `resolve(result)` ถ้างานสำเร็จ

เราเขียน `promisify` โดยสมมติว่า `f` เรียกคอลแบ็กด้วยอาร์กิวเมนต์สองตัวคือ `(err, result)` นี่เป็นรูปแบบที่พบบ่อยที่สุดและตรงกับคอลแบ็กที่เราเขียนไว้พอดี

แล้วถ้า `f` ส่งผลลัพธ์หลายค่ามาให้คอลแบ็ก เช่น `callback(err, res1, res2, ...)` ล่ะ?

เราปรับ `promisify` ให้เลือกได้สองแบบ

- เรียก `promisify(f)` จะได้ฟังก์ชันที่ทำงานเหมือนเดิม คือใช้ผลลัพธ์ค่าแรกที่คอลแบ็กได้รับต่อจาก `err`
- เรียก `promisify(f, true)` จะได้ฟังก์ชันที่คืนค่าเป็น promise โดยเมื่อทำงานสำเร็จ ผลลัพธ์จะเป็น *อาร์เรย์ (array)* ที่รวมค่าทั้งหมดที่คอลแบ็กได้รับต่อจาก `err`

```js
// promisify(f, true) เพื่อรับผลลัพธ์เป็นอาร์เรย์
function promisify(f, manyArgs = false) {
  return function (...args) {
    return new Promise((resolve, reject) => {
      function *!*callback(err, ...results*/!*) { // callback ที่เราสร้างเองสำหรับ f
        if (err) {
          reject(err);
        } else {
          // resolve ด้วยผลลัพธ์ทั้งหมด ถ้ากำหนด manyArgs ไว้
          *!*resolve(manyArgs ? results : results[0]);*/!*
        }
      }

      args.push(callback);

      f.call(this, ...args);
    });
  };
}

// การใช้งาน:
f = promisify(f, true);
f(...).then(arrayOfResults => ..., err => ...);
```

จุดที่เปลี่ยนไปคือค่าที่ส่งให้ `resolve` ถ้า `manyArgs` มีค่าที่ถือว่าเป็นจริงเมื่อใช้เป็นเงื่อนไข (truthy) เราจะส่ง `results` ทั้งอาร์เรย์ให้ `resolve` ในกรณีอื่นเราจะส่งเฉพาะค่าแรกคือ `results[0]`

ถ้าฟังก์ชันเดิมเรียกคอลแบ็กในรูปแบบอื่น เช่น `callback(result)` ที่ไม่มี `err` เลย เราก็เขียนฟังก์ชันครอบเองได้โดยไม่ต้องใช้ `promisify`

นอกจากนี้ยังมีโมดูล (module) ที่ช่วยแปลงฟังก์ชันได้ยืดหยุ่นกว่าในตัวอย่าง เช่น [es6-promisify](https://github.com/digitaldesignlabs/es6-promisify) ส่วนใน Node.js มีฟังก์ชัน `util.promisify` ให้ใช้อยู่แล้ว

```smart
การแปลงฟังก์ชันให้คืนค่าเป็น promise มีประโยชน์มาก โดยเฉพาะเมื่อใช้ `async/await` ที่เราจะเรียนกันในบท <info:async-await> แต่เราใช้วิธีนี้แทนคอลแบ็กไม่ได้ทุกกรณี

อย่าลืมว่า promise รับผลได้เพียงครั้งเดียว แต่ฟังก์ชันเดิมอาจเรียกคอลแบ็กซ้ำหลายครั้งได้

วิธีนี้จึงเหมาะกับฟังก์ชันที่เรียกคอลแบ็กเพียงครั้งเดียวเท่านั้น ถ้าเรียกซ้ำ promise จะไม่รับผลจากการเรียกครั้งต่อ ๆ ไป
```
