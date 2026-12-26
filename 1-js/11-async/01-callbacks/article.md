
# รู้จักคอลแบ็ก (callback)

```warn header="ตัวอย่างในบทนี้ใช้เมธอด (method) ของเบราว์เซอร์ (browser)"
เราจะใช้เมธอดของเบราว์เซอร์โหลดสคริปต์ (script) และปรับเนื้อหาบนหน้าเว็บ เพื่อให้เห็นว่าคอลแบ็กและ promise ทำงานอย่างไร

ถ้ายังไม่คุ้นกับเมธอดเหล่านี้และตามตัวอย่างไม่ทัน ลองอ่านสักสองสามบทใน[ภาคถัดไปว่าด้วยการจัดการหน้าเว็บ](/document) ก่อนก็ได้

แต่ถ้าอยากอ่านบทนี้ต่อเลยก็ได้ เราจะอธิบายไปทีละขั้นและใช้แค่เมธอดพื้นฐานของเบราว์เซอร์
```

สภาพแวดล้อมที่ใช้รัน JavaScript (host environment) เช่น เบราว์เซอร์ มีฟังก์ชัน (function) หลายตัวที่ให้เราสั่งงานแบบ *asynchronous* ได้ เราสั่งให้เริ่มงานตอนนี้ แล้วระหว่างที่งานนั้นยังไม่เสร็จ โค้ด (code) ส่วนถัดไปก็ทำงานต่อได้

ตัวอย่างหนึ่งที่เรารู้จักกันแล้วคือ `setTimeout`

งานอีกอย่างที่มักทำแบบ asynchronous คือการโหลดสคริปต์หรือโมดูล (module) เราจะได้เรียนเรื่องโมดูลกันในบทหลัง ๆ

ลองดูฟังก์ชัน `loadScript(src)` ที่โหลดสคริปต์จากที่อยู่ที่ระบุใน `src`

```js
function loadScript(src) {
  // สร้าง tag <script> แล้วแปะไว้ในหน้า
  // พอแปะแล้ว browser จะเริ่มโหลด script ทันที และรันเมื่อโหลดเสร็จ
  let script = document.createElement('script');
  script.src = src;
  document.head.append(script);
}
```

`loadScript` สร้างแท็ก (tag) `<script src="…">` ตามค่า `src` ที่เราส่งให้ แล้วแทรกแท็กนั้นลงในหน้าเว็บ เบราว์เซอร์จะเริ่มโหลดสคริปต์ให้เอง และเรียกใช้สคริปต์เมื่อโหลดเสร็จ

ลองเรียก `loadScript` แบบนี้

```js
// โหลดและรัน script จาก path ที่กำหนด
loadScript('/my/script.js');
```

สคริปต์นี้ทำงานแบบ asynchronous เบราว์เซอร์เริ่มโหลดสคริปต์ตอนที่เราเรียก `loadScript` แต่กว่าจะเริ่มรันสคริปต์ ฟังก์ชัน `loadScript` ก็จบการทำงานไปแล้ว

โค้ดที่อยู่ต่อจาก `loadScript(…)` จึงทำงานต่อไปโดยไม่รอให้โหลดสคริปต์เสร็จ

```js
loadScript('/my/script.js');
// โค้ดที่อยู่ต่อจาก loadScript
// ไม่รอให้ script โหลดเสร็จ
// ...
```

สมมติว่าสคริปต์ที่กำลังโหลดประกาศฟังก์ชัน `newFunction` ไว้ และเราต้องการเรียกใช้ทันทีที่สคริปต์พร้อม

ถ้าเรียก `newFunction()` ต่อจาก `loadScript(…)` เลย จะเกิดอะไรขึ้น?

```js
loadScript('/my/script.js'); // ใน script มี "function newFunction() {…}"

*!*
newFunction(); // ไม่มีฟังก์ชันนี้!
*/!*
```

พอมาถึงบรรทัด `newFunction()` เบราว์เซอร์ยังไม่ทันรันสคริปต์ จึงยังไม่มีฟังก์ชันชื่อนี้ให้เรียก ตอนนี้ `loadScript` แค่เริ่มโหลดสคริปต์แล้วจบการทำงาน เราจะรู้ได้อย่างไรว่าเมื่อไหร่ถึงจะใช้ฟังก์ชันและตัวแปร (variable) ที่สคริปต์ประกาศไว้ได้?

เราส่งฟังก์ชันให้ `loadScript` เป็นอาร์กิวเมนต์ (argument) ตัวที่สองได้ แล้วให้ `loadScript` เรียกฟังก์ชันนั้นเมื่อโหลดสคริปต์เสร็จ ฟังก์ชันที่เราส่งไปให้เรียกในภายหลังนี้เองคือ *คอลแบ็ก*

```js
function loadScript(src, *!*callback*/!*) {
  let script = document.createElement('script');
  script.src = src;

*!*
  script.onload = () => callback(script);
*/!*

  document.head.append(script);
}
```

เมื่อเบราว์เซอร์โหลดและรันสคริปต์เสร็จ จะเกิดอีเวนต์ (event) `load` เบราว์เซอร์จึงเรียกฟังก์ชันที่เรากำหนดไว้ใน `script.onload` ซึ่งจะเรียก `callback(script)` อีกที ดูรายละเอียดได้ในบท <info:onload-onerror#loading-a-script>

ทีนี้เราก็เรียก `newFunction()` ในคอลแบ็กได้แล้ว

```js
loadScript('/my/script.js', function() {
  // callback รันหลัง script โหลดเสร็จ
  newFunction(); // ตอนนี้ใช้ได้แล้ว
  ...
});
```

อาร์กิวเมนต์ตัวที่สองจึงเป็นฟังก์ชันที่ทำงานเมื่องานที่สั่งไว้เสร็จแล้ว เรามักเขียนเป็นฟังก์ชันไม่มีชื่อ (anonymous function) เหมือนในตัวอย่าง

ลองรันตัวอย่างนี้ดู เมื่อโหลดสคริปต์ของ Lodash เสร็จ คอลแบ็กจะแสดงที่อยู่ของสคริปต์ แล้วแสดงฟังก์ชัน `_` ที่สคริปต์ประกาศไว้

```js run
function loadScript(src, callback) {
  let script = document.createElement('script');
  script.src = src;
  script.onload = () => callback(script);
  document.head.append(script);
}

*!*
loadScript('https://cdnjs.cloudflare.com/ajax/libs/lodash.js/3.2.0/lodash.js', script => {
  alert(`Cool, the script ${script.src} is loaded`);
  alert( _ ); // _ คือฟังก์ชันที่ประกาศไว้ใน script ที่เพิ่งโหลดมา
});
*/!*
```

การเขียนโค้ดแบบ asynchronous โดยใช้คอลแบ็ก (callback-based programming) มีหลักอยู่ว่า ฟังก์ชันที่เริ่มงานจะรับคอลแบ็กไว้ แล้วเรียกคอลแบ็กนั้นเมื่องานเสร็จ

เราเพิ่งใช้วิธีนี้กับ `loadScript` และยังนำไปใช้กับงานอื่น ๆ ได้ด้วย

## เรียก loadScript ซ้อนกันด้วยคอลแบ็ก

ถ้าต้องการโหลดสคริปต์สองไฟล์ (file) ตามลำดับ โดยรอให้ไฟล์แรกพร้อมก่อนค่อยเริ่มโหลดไฟล์ที่สอง จะเขียนอย่างไร?

เราก็เรียก `loadScript` ครั้งที่สองในคอลแบ็กที่ส่งให้ `loadScript` ครั้งแรกได้เลย

```js
loadScript('/my/script.js', function(script) {

  alert(`Cool, the ${script.src} is loaded, let's load one more`);

*!*
  loadScript('/my/script2.js', function(script) {
    alert(`Cool, the second script is loaded`);
  });
*/!*

});
```

เมื่อเบราว์เซอร์โหลดและรัน `script.js` เสร็จ คอลแบ็กชั้นนอกจะแสดงข้อความ แล้วเรียก `loadScript` เพื่อเริ่มโหลด `script2.js`

แล้วถ้าอยากโหลดไฟล์ที่สามต่อจากไฟล์ที่สองด้วยล่ะ?

```js
loadScript('/my/script.js', function(script) {

  loadScript('/my/script2.js', function(script) {

*!*
    loadScript('/my/script3.js', function(script) {
      // ...ทำต่อหลังจากทุก script โหลดเสร็จ
    });
*/!*

  });

});
```

จะเห็นว่าทุกครั้งที่เพิ่มงานอีกขั้น เราต้องเขียนโค้ดไว้ในคอลแบ็กของขั้นก่อนหน้า ถ้ามีแค่ไม่กี่ขั้นก็ยังอ่านง่าย แต่ถ้าต้องทำต่อกันหลายขั้น เราจะลองหาวิธีอื่นกัน

## จัดการข้อผิดพลาด (error)

ที่ผ่านมาเราคิดถึงแต่กรณีที่โหลดสคริปต์สำเร็จ ถ้าโหลดไม่สำเร็จล่ะ? คอลแบ็กของเราควรรับมือกับกรณีนี้ได้ด้วย

ลองปรับ `loadScript` ให้แจ้งคอลแบ็กเมื่อเกิดข้อผิดพลาดระหว่างโหลดสคริปต์

```js
function loadScript(src, callback) {
  let script = document.createElement('script');
  script.src = src;

*!*
  script.onload = () => callback(null, script);
  script.onerror = () => callback(new Error(`Script load error for ${src}`));
*/!*

  document.head.append(script);
}
```

เมื่อโหลดสำเร็จ ฟังก์ชันที่กำหนดไว้ใน `script.onload` จะเรียก `callback(null, script)` ถ้าโหลดไม่สำเร็จ ฟังก์ชันใน `script.onerror` จะเรียก `callback(error)` โดยส่งข้อผิดพลาดไปให้

เราจึงตรวจค่า `error` ในคอลแบ็กเพื่อแยกสองกรณีนี้ได้
```js
loadScript('/my/script.js', function(error, script) {
  if (error) {
    // จัดการ error
  } else {
    // script โหลดสำเร็จ
  }
});
```

วิธีที่เราใช้กับ `loadScript` พบได้บ่อยจนมีชื่อเรียกว่า *error-first callback* เพราะเรากันอาร์กิวเมนต์ตัวแรกไว้สำหรับข้อผิดพลาด

ข้อตกลงในการเรียกคอลแบ็กแบบนี้มีอยู่สองข้อ
1. ถ้าเกิดข้อผิดพลาด ให้เรียก `callback(err)` โดยส่งข้อผิดพลาดเป็นอาร์กิวเมนต์ตัวแรก
2. ถ้างานสำเร็จ ให้เรียก `callback(null, result1, result2…)` โดยส่ง `null` เป็นอาร์กิวเมนต์ตัวแรก แล้วส่งผลลัพธ์ตั้งแต่ตัวที่สองเป็นต้นไป

เราจึงใช้คอลแบ็กตัวเดียวกันได้ทั้งเพื่อแจ้งข้อผิดพลาดและส่งผลลัพธ์กลับไป

## เมื่อคอลแบ็กซ้อนกันหลายชั้น (pyramid of doom)

ถ้าเขียนคอลแบ็กซ้อนกันแค่ชั้นสองชั้น วิธีนี้ก็ใช้ได้ดี

แต่ลองดูว่าโค้ดจะเป็นอย่างไรเมื่อเราต้องทำงานแบบ asynchronous หลายขั้นต่อกัน

```js
loadScript('1.js', function(error, script) {

  if (error) {
    handleError(error);
  } else {
    // ...
    loadScript('2.js', function(error, script) {
      if (error) {
        handleError(error);
      } else {
        // ...
        loadScript('3.js', function(error, script) {
          if (error) {
            handleError(error);
          } else {
  *!*
            // ...ทำต่อหลังจากทุก script โหลดเสร็จ (*)
  */!*
          }
        });

      }
    });
  }
});
```

ลองไล่ดูว่าโค้ดนี้ทำงานอย่างไร
1. เริ่มโหลด `1.js` ถ้าไม่มีข้อผิดพลาดก็ไปขั้นถัดไป
2. โหลด `2.js` ถ้าไม่มีข้อผิดพลาดก็ไปขั้นถัดไป
3. โหลด `3.js` ถ้าไม่มีข้อผิดพลาดจึงทำงานต่อที่ `(*)`

ยิ่งคอลแบ็กซ้อนกันหลายชั้น โค้ดก็ยิ่งอ่านและแก้ไขยาก ลองนึกดูว่าถ้าตรง `...` เป็นโค้ดจริงที่อาจมีทั้งลูป (loop) และคำสั่งเงื่อนไข (conditional statement) อย่าง `if/else` จะตามลำดับการทำงานยากขึ้นแค่ไหน

เรามักเรียกปัญหานี้ว่า “callback hell” หรือ “pyramid of doom”

<!--
loadScript('1.js', function(error, script) {
  if (error) {
    handleError(error);
  } else {
    // ...
    loadScript('2.js', function(error, script) {
      if (error) {
        handleError(error);
      } else {
        // ...
        loadScript('3.js', function(error, script) {
          if (error) {
            handleError(error);
          } else {
            // ...
          }
        });
      }
    });
  }
});
-->

![|alt="โค้ดที่โหลด 1.js, 2.js และ 3.js ซ้อนลึกเข้าไปทีละชั้น โดยแต่ละชั้นจะเริ่มโหลดไฟล์ถัดไปเมื่อไฟล์ก่อนหน้าโหลดสำเร็จ"](callback-hell.svg)

ทุกครั้งที่เพิ่มงานแบบ asynchronous อีกขั้น เราต้องเยื้องโค้ดเข้าไปทางขวาอีกชั้น จนโค้ดมีรูปร่างคล้ายพีระมิดที่ขยายออกไปทางขวา

ถ้ามีหลายขั้น เราคงไม่อยากเขียนโค้ดแบบนี้ต่อไป

วิธีหนึ่งที่ช่วยลดการซ้อนกันได้คือแยกคอลแบ็กแต่ละขั้นออกมาเป็นฟังก์ชันของตัวเอง

```js
loadScript('1.js', step1);

function step1(error, script) {
  if (error) {
    handleError(error);
  } else {
    // ...
    loadScript('2.js', step2);
  }
}

function step2(error, script) {
  if (error) {
    handleError(error);
  } else {
    // ...
    loadScript('3.js', step3);
  }
}

function step3(error, script) {
  if (error) {
    handleError(error);
  } else {
    // ...ทำต่อหลังจากทุก script โหลดเสร็จ (*)
  }
}
```

โค้ดนี้ยังโหลดสคริปต์ตามลำดับเดิม แต่เราไม่ต้องเขียนคอลแบ็กซ้อนกันหลายชั้นแล้ว เพราะประกาศ `step1`, `step2` และ `step3` ไว้ที่ระดับนอกสุด (top level) ทั้งหมด

ทีนี้โค้ดแต่ละขั้นกลับแยกกันอยู่คนละที่ เวลาอ่านถึง `loadScript('2.js', step2)` เราต้องไล่หาว่า `step2` อยู่ตรงไหน แล้วทำอย่างนี้อีกทุกครั้งที่ไปขั้นถัดไป คนที่เพิ่งเห็นโค้ดชุดนี้ครั้งแรกยิ่งตามได้ยาก

ฟังก์ชัน `step*` แต่ละตัวก็ใช้แค่ครั้งเดียว เราแยกฟังก์ชันเหล่านี้ออกมาเพียงเพื่อเลี่ยงการซ้อนคอลแบ็ก จึงมีชื่อเพิ่มขึ้นในเนมสเปซ (namespace) ทั้งที่เราไม่ได้ใช้ชื่อเหล่านี้ที่อื่นเลย

จะมีวิธีที่อ่านตามได้ง่ายกว่านี้ไหม?

เรายังมีวิธีอื่นที่ช่วยเลี่ยงการซ้อนคอลแบ็กได้ หนึ่งในวิธีที่ได้ผลดีคือการใช้ promise ซึ่งเราจะได้รู้จักกันในบทถัดไป
