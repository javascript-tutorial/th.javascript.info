# รู้จัก generator

ปกติเมื่อเราเรียกฟังก์ชัน (function) หนึ่งครั้ง ฟังก์ชันจะคืนค่า (return) ได้เพียงค่าเดียว ถ้าไม่ได้ระบุค่าที่จะคืน เราจะได้ `undefined`

แล้วถ้าเราอยากขอค่าทีละค่าล่ะ? เราใช้ *generator* ได้ generator ใช้ `yield` ส่งค่าออกมาทีละค่าเมื่อเราขอ วิธีนี้จึงเหมาะกับการสร้าง[ข้อมูลที่วนซ้ำได้ (iterable)](info:iterable) และการส่งข้อมูลมาเป็นลำดับอย่างต่อเนื่อง (data stream)

## ฟังก์ชัน generator (generator function)

เราสร้าง generator ด้วยฟังก์ชันชนิดพิเศษที่เรียกว่า *ฟังก์ชัน generator* สังเกตเครื่องหมาย `*` ในไวยากรณ์ (syntax) `function*`

ลองดูฟังก์ชัน `generateSequence` นี้

```js
function* generateSequence() {
  yield 1;
  yield 2;
  return 3;
}
```

เมื่อเรียก `generateSequence()` เราจะได้ออบเจ็กต์ (object) พิเศษที่เรียกว่า *ออบเจ็กต์ generator* (generator object) กลับมาทันที เราใช้ออบเจ็กต์นี้ควบคุมว่าเมื่อไรจะให้โค้ด (code) ในฟังก์ชันเริ่มทำงานหรือทำงานต่อ

ลองดูว่า `alert` จะแสดงอะไร

```js run
function* generateSequence() {
  yield 1;
  yield 2;
  return 3;
}

// "generator function" สร้าง "generator object"
let generator = generateSequence();
*!*
alert(generator); // [object Generator]
*/!*
```

เราเห็น `[object Generator]` เพราะ `generateSequence()` สร้างออบเจ็กต์ generator ให้เราแล้ว แต่โค้ดในฟังก์ชันยังไม่เริ่มทำงาน

![|alt="หลังเรียก generateSequence() เราได้ออบเจ็กต์ generator ที่ยังไม่ได้เริ่มทำงาน"](generateSequence-1.svg)

เมธอด (method) หลักของ generator คือ `next()` เมื่อเราเรียกเมธอดนี้ โค้ดจะทำงานไปจนถึง `yield <value>` ถัดไป แล้วหยุดพักตรงนั้นพร้อมส่งค่า `value` ออกมา ถ้าเขียนแค่ `yield` โดยไม่ระบุค่า ค่าที่ส่งออกมาจะเป็น `undefined`

เมื่อ `next()` ทำงานสำเร็จ เราจะได้ออบเจ็กต์ที่มีพร็อพเพอร์ตี้ (property) สองตัว
- `value` คือค่าที่ `yield` ส่งออกมา หรือค่าที่ฟังก์ชันคืนเมื่อจบการทำงาน
- `done` บอกว่าฟังก์ชันทำงานจบหรือยัง ถ้าจบแล้วจะเป็น `true` ถ้ายังทำงานไม่จบจะเป็น `false`

ลองสร้าง generator แล้วเรียก `next()` เพื่อขอค่าแรก

```js run
function* generateSequence() {
  yield 1;
  yield 2;
  return 3;
}

let generator = generateSequence();

*!*
let one = generator.next();
*/!*

alert(JSON.stringify(one)); // {value: 1, done: false}
```

`generator.next()` ครั้งแรกทำให้โค้ดทำงานมาถึง `yield 1` เราจึงได้ `1` มาเก็บไว้ใน `one.value` ส่วน `one.done` เป็น `false` เพราะฟังก์ชันแค่หยุดพักอยู่ที่บรรทัดนี้

![|alt="เรียก next() ครั้งแรกแล้วหยุดที่ yield 1 ได้ value เป็น 1 และ done เป็น false"](generateSequence-2.svg)

พอเราเรียก `generator.next()` อีกครั้ง โค้ดจะทำงานต่อจากจุดที่หยุดไว้จนถึง `yield 2` แล้วหยุดพักอีกครั้ง

```js
let two = generator.next();

alert(JSON.stringify(two)); // {value: 2, done: false}
```

![|alt="เรียก next() ครั้งที่สองแล้วหยุดที่ yield 2 ได้ value เป็น 2 และ done เป็น false"](generateSequence-3.svg)

เมื่อเรียกครั้งที่สาม โค้ดจะทำงานต่อไปถึงคำสั่ง (statement) `return 3` แล้วจบการทำงาน

```js
let three = generator.next();

alert(JSON.stringify(three)); // {value: 3, *!*done: true*/!*}
```

![|alt="เรียก next() ครั้งที่สามแล้วฟังก์ชันจบที่ return 3 ได้ value เป็น 3 และ done เป็น true"](generateSequence-4.svg)

ครั้งนี้ `done` เป็น `true` จึงรู้ว่า generator ทำงานจบแล้ว และ `value` ที่ได้คือผลลัพธ์สุดท้าย `3`

ถ้าเรียก `generator.next()` อีกหลังจากนั้น จะได้ `{value: undefined, done: true}` ทุกครั้ง เพราะไม่มีค่าให้ส่งออกมาอีกแล้ว

```smart header="`function* f(…)` หรือ `function *f(…)`?"
ทั้งสองแบบเขียนได้ถูกต้อง

แต่เรามักเขียน `function* f(…)` ให้เครื่องหมาย `*` ติดกับคีย์เวิร์ด (keyword) `function` เพราะเครื่องหมายนี้บอกชนิดของฟังก์ชัน ส่วนชื่อฟังก์ชันยังเป็น `f` เหมือนเดิม
```

## วนอ่านค่าจาก generator ด้วย for..of

นอกจากจะขอค่าทีละค่าด้วย `next()` ได้แล้ว ออบเจ็กต์ generator ยังเป็น [iterable](info:iterable) ด้วย

เราจึงใช้ลูป (loop) `for..of` วนดูค่าที่ generator ส่งออกมาได้เลย

```js run
function* generateSequence() {
  yield 1;
  yield 2;
  return 3;
}

let generator = generateSequence();

for(let value of generator) {
  alert(value); // 1 แล้วก็ 2
}
```

วิธีนี้ช่วยให้เราไม่ต้องเขียน `.next().value` เพื่อขอค่าเองทีละค่า

แต่สังเกตไหมว่า `alert` แสดงแค่ `1` แล้วก็ `2` ส่วน `3` หายไปไหน?

เมื่อลูป `for..of` ได้ผลที่มี `done: true` ก็จะหยุดทันทีโดยไม่นำ `value` ในผลนั้นมาใช้ จึงไม่มี `3` จาก `return 3` ให้เห็น ถ้าอยากให้ลูปแสดงครบทั้งสามค่า ให้เปลี่ยนบรรทัดสุดท้ายเป็น `yield 3`

```js run
function* generateSequence() {
  yield 1;
  yield 2;
*!*
  yield 3;
*/!*
}

let generator = generateSequence();

for(let value of generator) {
  alert(value); // 1 แล้วก็ 2 แล้วก็ 3
}
```

เราจึงใช้ generator ได้ทุกที่ที่รับ iterable เช่น ใช้กับไวยากรณ์ spread (`...`) ได้แบบนี้

```js run
function* generateSequence() {
  yield 1;
  yield 2;
  yield 3;
}

let sequence = [0, ...generateSequence()];

alert(sequence); // 0, 1, 2, 3
```

ในตัวอย่างนี้ `...generateSequence()` นำค่าที่ generator ส่งออกมาทีละค่ามาใส่ต่อจาก `0` ในอาร์เรย์ (array) `sequence` เราจึงได้ `[0, 1, 2, 3]` ดูวิธีใช้ `...` ได้ในหัวข้อ [spread syntax](info:rest-parameters-spread#spread-syntax)

## สร้าง iterable ด้วย generator

ในบท [](info:iterable) เราเคยสร้างออบเจ็กต์ `range` ที่วนซ้ำได้ โดยให้ค่าตั้งแต่ `from` ไปจนถึง `to`

ลองทบทวนโค้ดเดิมกันก่อน

```js run
let range = {
  from: 1,
  to: 5,

  // for..of range เรียกเมธอดนี้แค่ครั้งเดียวตอนเริ่ม
  [Symbol.iterator]() {
    // ...มันคืนค่าเป็น iterator object:
    // จากนั้น for..of จะทำงานกับออบเจ็กต์นั้น โดยเรียกขอค่าถัดไปเรื่อยๆ
    return {
      current: this.from,
      last: this.to,

      // next() ถูกเรียกในแต่ละรอบของ for..of loop
      next() {
        // ต้องคืนค่าในรูปแบบออบเจ็กต์ {done:.., value :...}
        if (this.current <= this.last) {
          return { done: false, value: this.current++ };
        } else {
          return { done: true };
        }
      }
    };
  }
};

// การวนลูปผ่าน range คืนค่าตัวเลขตั้งแต่ range.from ถึง range.to
alert([...range]); // 1,2,3,4,5
```

คราวนี้ลองใช้ฟังก์ชัน generator เป็นเมธอด `[Symbol.iterator]` ของ `range` ดูบ้าง

เราจะเขียน `range` ให้ทำงานเหมือนเดิมได้สั้นลงแบบนี้

```js run
let range = {
  from: 1,
  to: 5,

  *[Symbol.iterator]() { // ย่อมาจาก [Symbol.iterator]: function*()
    for(let value = this.from; value <= this.to; value++) {
      yield value;
    }
  }
};

alert( [...range] ); // 1,2,3,4,5
```

เมื่อเรียก `range[Symbol.iterator]()` เราจะได้ generator ที่ทำหน้าที่เป็น iterator ให้ `for..of` ได้พอดี
- generator มีเมธอด `next()` สำหรับขอค่าถัดไป
- เมื่อเรียก `next()` เราจะได้ออบเจ็กต์ในรูป `{value: ..., done: true/false}`

ที่ใช้ร่วมกันได้พอดีก็เพราะ JavaScript ออกแบบ generator มาเพื่อให้เราสร้าง iterator ได้ง่ายขึ้น

ดังนั้น `[...range]` จึงยังได้ค่า `1` ถึง `5` ครบเหมือนเดิม โดยเราไม่ต้องเขียน `next()` เอง

```smart header="generator สร้างลำดับที่ไม่มีวันสิ้นสุดได้"
ตัวอย่างที่ผ่านมาให้ค่าออกมาจำนวนจำกัด แต่เราก็เขียน generator ให้ส่งค่าออกมาได้เรื่อย ๆ เช่น สร้างลำดับเลขสุ่มเทียม (pseudo-random numbers) ที่ไม่มีวันสิ้นสุด

ถ้าใช้ `for..of` กับ generator แบบนี้ อย่าลืมกำหนดว่าจะออกจากลูปด้วย `break` หรือออกจากฟังก์ชันด้วย `return` เมื่อไร ไม่อย่างนั้นลูปจะทำงานไม่สิ้นสุดจนโปรแกรมค้าง
```

## ประกอบ generator เข้าด้วยกัน (generator composition)

การประกอบ generator ช่วยให้เรานำลำดับค่าจาก generator หลายตัวมาต่อกันได้ ผู้เรียกจึงอ่านค่าทั้งหมดได้เหมือนเป็นลำดับเดียวกัน

สมมติว่าเรามีฟังก์ชัน `generateSequence(start, end)` ที่ให้ตัวเลข (number) ตั้งแต่ `start` ถึง `end`

```js
function* generateSequence(start, end) {
  for (let i = start; i <= end; i++) yield i;
}
```

เราอยากใช้ฟังก์ชันนี้สร้างรหัสอักขระ (character code) สามช่วงต่อกันตามลำดับ
- ตัวเลข `0` ถึง `9` ใช้รหัส `48` ถึง `57`
- ตัวอักษรพิมพ์ใหญ่ `A` ถึง `Z` ใช้รหัส `65` ถึง `90`
- ตัวอักษรพิมพ์เล็ก `a` ถึง `z` ใช้รหัส `97` ถึง `122`

เราอาจเลือกอักขระจากลำดับนี้ไปสร้างรหัสผ่าน และจะเพิ่มอักขระพิเศษเข้าไปด้วยก็ได้ ตอนนี้มาลองสร้างลำดับกันก่อน

ถ้าใช้ฟังก์ชันธรรมดา วิธีหนึ่งคือเรียกแต่ละฟังก์ชัน เก็บผลลัพธ์เอาไว้ แล้วค่อยนำมารวมกันตอนท้าย

สำหรับ generator เราใช้ `yield*` ให้ generator ตัวหนึ่งส่งต่อค่าจากอีกตัวได้เลย

ลองดูว่า `generatePasswordCodes` ใช้ `yield*` ต่อทั้งสามช่วงเข้าด้วยกันอย่างไร

```js run
function* generateSequence(start, end) {
  for (let i = start; i <= end; i++) yield i;
}

function* generatePasswordCodes() {

*!*
  // 0..9
  yield* generateSequence(48, 57);

  // A..Z
  yield* generateSequence(65, 90);

  // a..z
  yield* generateSequence(97, 122);
*/!*

}

let str = '';

for(let code of generatePasswordCodes()) {
  str += String.fromCharCode(code);
}

alert(str); // 0..9A..Za..z
```

`yield* gen` คือการ*มอบหมาย* (delegation) ให้ generator `gen` ทำงานแทนชั่วคราว แต่ละค่าที่ `gen` ส่งออกมาจะไปถึงผู้เรียกโดยตรง เหมือนกับว่า generator ตัวนอกเป็นผู้ส่งเอง พอ `gen` ทำงานจบ ตัวนอกก็จะทำงานต่อจาก `yield*`

ในตัวอย่างนี้ `String.fromCharCode(code)` แปลงรหัสแต่ละตัวเป็นอักขระ แล้วเรานำมาต่อกันใน `str` จึงเห็นตัวเลข ตามด้วยตัวพิมพ์ใหญ่และตัวพิมพ์เล็กครบทุกตัว ผลที่ได้เหมือนกับเขียนลูปทั้งสามไว้ใน generator ตัวเดียวแบบนี้

```js run
function* generateSequence(start, end) {
  for (let i = start; i <= end; i++) yield i;
}

function* generateAlphaNum() {

*!*
  // yield* generateSequence(48, 57);
  for (let i = 48; i <= 57; i++) yield i;

  // yield* generateSequence(65, 90);
  for (let i = 65; i <= 90; i++) yield i;

  // yield* generateSequence(97, 122);
  for (let i = 97; i <= 122; i++) yield i;
*/!*

}

let str = '';

for(let code of generateAlphaNum()) {
  str += String.fromCharCode(code);
}

alert(str); // 0..9A..Za..z
```

ข้อดีของการประกอบ generator คือเรานำลำดับที่มีอยู่แล้วมาใช้ต่อกันได้ โดยไม่ต้องเก็บค่าทั้งหมดของแต่ละช่วงไว้ในหน่วยความจำก่อน

## ส่งค่าออกและรับค่ากลับด้วย yield

ที่ผ่านมาเราใช้ generator สร้างค่าทีละค่าเพื่อให้โค้ดภายนอกวนอ่านได้เหมือนกับ iterable ทั่วไป แต่ generator ยังทำได้มากกว่านั้น

`yield` ทำงานได้สองทาง ตอนที่ generator หยุดพัก `yield` จะส่งค่าออกไปให้ผู้เรียก พอ generator กลับมาทำงานต่อ `yield` ตรงจุดเดิมก็รับค่าจากผู้เรียกได้ด้วย

วิธีส่งค่ากลับเข้าไปคือเรียก `generator.next(arg)` อาร์กิวเมนต์ (argument) `arg` ที่ส่งเข้าไปจะกลายเป็นค่าของนิพจน์ (expression) `yield` ที่กำลังหยุดรออยู่

ลองให้ generator ส่งคำถามออกมา แล้วให้โค้ดภายนอกส่งคำตอบกลับไป

```js run
function* gen() {
*!*
  // ส่งคำถามออกไปให้โค้ดข้างนอก แล้วรอคำตอบ
  let result = yield "2 + 2 = ?"; // (*)
*/!*

  alert(result);
}

let generator = gen();

let question = generator.next().value; // <-- yield คืนค่าออกมา

generator.next(4); // --> ส่งผลลัพธ์กลับเข้าไปใน generator  
```

![|alt="generator ส่งคำถาม 2 + 2 = ? ออกมาให้เก็บใน question เมื่อเรียก next(4) คำตอบ 4 จะกลับเข้าไปเป็นค่าของ result"](genYield2.svg)

1. เราเรียก `generator.next()` ครั้งแรกโดยไม่ส่งอาร์กิวเมนต์ เพราะตอนนี้ยังไม่มี `yield` รอรับค่าอยู่ ถึงส่งไปก็ไม่มีผล การเรียกครั้งนี้ทำให้โค้ดเริ่มทำงานจนถึง `yield "2 + 2 = ?"` แล้วหยุดพักที่บรรทัด `(*)`
2. โค้ดภายนอกอ่านคำถาม `"2 + 2 = ?"` จาก `.value` แล้วเก็บไว้ในตัวแปร (variable) `question`
3. เมื่อเรียก `generator.next(4)` ฟังก์ชันจะทำงานต่อโดยใช้ `4` เป็นค่าของนิพจน์ `yield` เหมือนเขียน `let result = 4` แล้ว `alert(result)` จะแสดง `4`

โค้ดภายนอกจะใช้เวลาคิดคำตอบนานเท่าไรก็ได้ เพราะ generator จะหยุดรออยู่ตรง `yield` จนกว่าเราจะสั่งให้ทำงานต่อ

เช่น ถ้าอยากรอสัก 1 วินาทีก่อนตอบ เราก็เปลี่ยนบรรทัดที่เรียก `generator.next(4)` เป็นแบบนี้ได้

```js
// ค่อยส่งค่ากลับเข้า generator ทีหลัง
setTimeout(() => generator.next(4), 1000);
```

จะเห็นว่า generator กับโค้ดที่เรียกใช้แลกเปลี่ยนค่ากันผ่าน `next` และ `yield` ได้ระหว่างที่ฟังก์ชันยังทำงานไม่จบ

คราวนี้ลองให้ generator ถามสองข้อ แล้วดูว่า `next` แต่ละครั้งส่งค่าอะไรเข้าไปและได้อะไรกลับมา

```js run
function* gen() {
  let ask1 = yield "2 + 2 = ?";

  alert(ask1); // 4

  let ask2 = yield "3 * 3 = ?"

  alert(ask2); // 9
}

let generator = gen();

alert( generator.next().value ); // "2 + 2 = ?"

alert( generator.next(4).value ); // "3 * 3 = ?"

alert( generator.next(9).done ); // true
```

ลองไล่ดูตามลูกศรในภาพ

![|alt="generator ถาม 2 + 2 = ? แล้วรับ 4 ผ่าน next(4) จากนั้นถาม 3 * 3 = ? แล้วรับ 9 ผ่าน next(9) ก่อนจบการทำงาน"](genYield2-2.svg)

1. `generator.next()` ครั้งแรกทำให้โค้ดทำงานมาถึง `yield` ตัวแรก
2. generator ส่งคำถาม `"2 + 2 = ?"` ออกมาให้ `alert` ด้านนอกแสดง
3. `generator.next(4)` ส่ง `4` กลับเข้าไปเป็นค่าของ `yield` ตัวแรก `ask1` จึงมีค่าเป็น `4` แล้ว `alert(ask1)` ก็แสดง `4`
4. โค้ดทำงานต่อจนถึง `yield` ตัวที่สอง จึงได้คำถาม `"3 * 3 = ?"` กลับมาใน `generator.next(4).value` แล้ว `alert` ด้านนอกก็แสดงคำถามนี้
5. `generator.next(9)` ส่ง `9` เข้าไปเป็นค่าของ `yield` ตัวที่สอง `alert(ask2)` จึงแสดง `9` จากนั้นฟังก์ชันก็ทำงานจบ `alert` ด้านนอกจึงแสดงค่า `done` ซึ่งเป็น `true`

ลองนึกถึงการตีปิงปองโต้กัน หลังจากเริ่มด้วย `next()` ครั้งแรกแล้ว ทุกครั้งที่เราเรียก `next(value)` เราจะส่งค่าเข้าไปให้ `yield` ที่กำลังรออยู่ แล้วรับค่าจาก `yield` ถัดไปหรือผลสุดท้ายเมื่อฟังก์ชันจบ

## โยนข้อผิดพลาด (error) เข้าไปด้วย generator.throw

จากตัวอย่างก่อนหน้า เมื่อ generator หยุดที่ `yield` เราส่งคำตอบกลับเข้าไปด้วย `next` ได้

แต่ผลของการหาคำตอบอาจเป็นข้อผิดพลาดก็ได้ ถ้าหาคำตอบไม่พบ เราก็ส่งข้อผิดพลาดกลับเข้าไปให้ generator จัดการได้เช่นกัน

เมื่อเราเรียก `generator.throw(err)` ก็เหมือนกับว่าโค้ดใน generator โยน `err` ออกมาตรง `yield` ที่กำลังหยุดรออยู่

ตัวอย่างนี้ generator ถามว่า `"2 + 2 = ?"` แต่โค้ดภายนอกหาคำตอบไม่พบ

```js run
function* gen() {
  try {
    let result = yield "2 + 2 = ?"; // (1)

    alert("The execution does not reach here, because the exception is thrown above");
  } catch(e) {
    alert(e); // แสดง error
  }
}

let generator = gen();

let question = generator.next().value;

*!*
generator.throw(new Error("The answer is not found in my database")); // (2)
*/!*
```

เมื่อเรียก `generator.throw(...)` ที่บรรทัด `(2)` ก็เหมือนกับเกิดข้อยกเว้น (exception) ขึ้นตรง `yield` ที่บรรทัด `(1)` โค้ดจึงข้าม `alert` ใน `try` ไปทำงานใน `catch` แล้วแสดง `Error: The answer is not found in my database`

ถ้า generator ไม่ได้จับข้อผิดพลาดไว้ ข้อผิดพลาดนั้นก็จะส่งต่อออกไปยังโค้ดที่เรียก generator

เราจึงจับข้อผิดพลาดที่จุดเรียก `generator.throw(...)` ในโค้ดภายนอกได้ด้วย ลองย้าย `try...catch` ออกมาไว้ตรงนั้นดู

```js run
function* generate() {
  let result = yield "2 + 2 = ?"; // Error ที่บรรทัดนี้
}

let generator = generate();

let question = generator.next().value;

*!*
try {
  generator.throw(new Error("The answer is not found in my database"));
} catch(e) {
  alert(e); // แสดง error
}
*/!*
```

ถ้าไม่ได้จับข้อผิดพลาดไว้ตรงนี้อีก ข้อผิดพลาดก็จะส่งต่อไปยังผู้เรียกชั้นถัดไป ถ้าไม่มีใครจับไว้เลย สคริปต์ (script) จะหยุดทำงาน

## จบการทำงานด้วย generator.return

ถ้าได้ค่าที่ต้องการครบแล้ว เราเรียก `generator.return(value)` เพื่อขอให้ generator จบการทำงานพร้อมคืนค่าที่กำหนดได้ ลองดูตัวอย่างที่เราหยุดหลังจากได้รับค่าแรก

```js
function* gen() {
  yield 1;
  yield 2;
  yield 3;
}

const g = gen();

g.next();        // { value: 1, done: false }
g.return('foo'); // { value: "foo", done: true }
g.next();        // { value: undefined, done: true }
```

เมื่อเรียก `g.return('foo')` ในตัวอย่างนี้ generator จะจบการทำงานโดยให้ผลเป็น `{value: "foo", done: true}` จึงไม่มีการส่ง `2` หรือ `3` ออกมาอีก ถ้าเรียก `g.next()` ต่อก็จะได้ `value` เป็น `undefined`

แล้วถ้าเรียก `return` อีกครั้งหลังจาก generator จบไปแล้วล่ะ? `done` จะยังเป็น `true` ส่วน `value` จะเป็นค่าที่ส่งให้ `return` ในครั้งนั้น ถ้าเรียก `g.return()` โดยไม่ส่งอาร์กิวเมนต์ ก็จะได้ `value` เป็น `undefined` ดูรายละเอียดได้ใน[คำอธิบายเมธอด `return()` บน MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Generator/return)

ปกติเรามักอยากอ่านค่าจาก generator ให้ครบ จึงไม่ค่อยได้เรียกเมธอดนี้ แต่ถ้ามีเงื่อนไขที่ทำให้เราอยากหยุดก่อน ก็ใช้ `return` ได้

## สรุปการใช้ generator

- เราสร้าง generator โดยเรียกฟังก์ชัน generator ที่ประกาศด้วย `function* f(…) {…}`
- เราใช้ตัวดำเนินการ (operator) `yield` ได้เฉพาะในฟังก์ชัน generator
- generator กับโค้ดที่เรียกใช้แลกเปลี่ยนค่ากันได้ผ่าน `next` และ `yield`

แม้เราอาจไม่ได้ใช้ generator บ่อยนักเวลาเขียน JavaScript แต่ถ้าต้องการให้ฟังก์ชันรับส่งข้อมูลกับผู้เรียกระหว่างทำงาน หรืออยากสร้างออบเจ็กต์ที่วนซ้ำได้ generator ก็ช่วยให้เขียนโค้ดได้สะดวกขึ้น

ในบทถัดไปเราจะรู้จัก *async generator* ที่ใช้กับลูป `for await...of` เพื่ออ่านข้อมูลที่ทยอยมาถึงแบบ asynchronous เช่น ข้อมูลที่ต้องดึงผ่านเครือข่าย (network) ทีละหน้า

เวลาเขียนโปรแกรมบนเว็บ เรามักต้องจัดการข้อมูลที่ทยอยมาถึงแบบนี้ นี่จึงเป็นอีกงานสำคัญที่เราใช้ async generator ได้
