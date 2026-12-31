เรามาเตรียม HTML และ CSS กันก่อน

แยกชั่วโมง นาที และวินาทีไว้ใน `<span>` คนละตัว เพื่อให้เรากำหนดสีแต่ละส่วนได้

```html
<div id="clock">
  <span class="hour">hh</span>:<span class="min">mm</span>:<span class="sec">ss</span>
</div>
```

จากนั้นใช้ CSS กำหนดสีให้แต่ละส่วน

เราจะเขียนฟังก์ชัน (function) `update` ให้แสดงเวลาปัจจุบันบนนาฬิกา แล้วใช้ `setInterval` เรียกฟังก์ชันนี้ทุกวินาที

```js
function update() {
  let clock = document.getElementById('clock');
*!*
  let date = new Date(); // (*)
*/!*
  let hours = date.getHours();
  if (hours < 10) hours = '0' + hours;
  clock.children[0].innerHTML = hours;

  let minutes = date.getMinutes();
  if (minutes < 10) minutes = '0' + minutes;
  clock.children[1].innerHTML = minutes;

  let seconds = date.getSeconds();
  if (seconds < 10) seconds = '0' + seconds;
  clock.children[2].innerHTML = seconds;
}
```

สังเกตบรรทัด `(*)` เราอ่านวันและเวลาปัจจุบันใหม่ทุกครั้งที่เรียก `update` เพราะ `setInterval` อาจเรียกฟังก์ชันช้ากว่าเวลาที่กำหนด

ต่อไปเป็นฟังก์ชันที่ใช้เดินและหยุดนาฬิกา

```js
let timerId;

function clockStart() { // เริ่มเดินนาฬิกา
  if (!timerId) { // ตั้งเวลาใหม่เฉพาะเมื่อนาฬิกายังไม่เดิน
    timerId = setInterval(update, 1000);
  }
  update(); // (*)
}

function clockStop() {
  clearInterval(timerId);
  timerId = null; // (**)
}
```

นอกจากจะตั้งเวลาให้เรียก `update` ทุกวินาทีแล้ว `clockStart()` ยังเรียก `update()` ทันทีที่บรรทัด `(*)` ด้วย ถ้าขาดบรรทัดนี้ นาฬิกาจะยังไม่แสดงเวลาจริงจนกว่า `setInterval` จะเรียก `update` ครั้งแรก

ที่สำคัญ `clockStart()` ต้องตั้งตัวจับเวลา (timer) ใหม่เฉพาะตอนที่นาฬิกาหยุดอยู่ ถ้าเรากด Start หลายครั้งแล้วสร้างตัวจับเวลาใหม่ทุกครั้ง ก็จะมีหลายตัวทำงานพร้อมกัน แต่ `timerId` เก็บรหัสของตัวล่าสุดไว้ตัวเดียว เราจึงสั่งหยุดตัวก่อนหน้าไม่ได้ นาฬิกาก็จะเดินต่อแม้กด Stop แล้ว

เมื่อหยุดนาฬิกาด้วย `clearInterval(timerId)` อย่าลืมกำหนด `timerId` ให้เป็น `null` ที่บรรทัด `(**)` ครั้งต่อไปที่เรียก `clockStart()` เงื่อนไข `!timerId` จะเป็นจริง เราจึงเริ่มเดินนาฬิกาใหม่ได้
