
# การวนซ้ำแบบ asynchronous (asynchronous iteration) และ async generator

สมมติว่าเรากำลังดาวน์โหลด (download) ข้อมูลผ่านเครือข่าย (network) ข้อมูลทยอยมาทีละส่วน (chunk) เราอยากเริ่มใช้ส่วนแรกได้เลย แล้วค่อยขอส่วนถัดไปเมื่อพร้อมจะใช้

การวนซ้ำแบบ asynchronous ช่วยให้เราทำแบบนี้ได้ แม้จะต้องรอข้อมูลในแต่ละรอบ และถ้าใช้ async generator เราก็เขียนโค้ด (code) ได้กระชับขึ้นอีก

ลองดูวิธีเขียนจากตัวอย่างสั้น ๆ ก่อน แล้วค่อยนำไปใช้กับข้อมูลจริงกัน

## ทบทวนเรื่องข้อมูลที่วนซ้ำได้ (iterable)

ก่อนจะดูวิธีวนซ้ำแบบ asynchronous ลองทบทวนกันก่อนว่า iterable ทำงานอย่างไร

สมมติว่าเรามีออบเจ็กต์ (object) ชื่อ `range`

```js
let range = {
  from: 1,
  to: 5
};
```

เราอยากใช้ลูป (loop) `for..of` กับ `range` เพื่อรับค่าตั้งแต่ `1` ถึง `5` ทีละค่า นั่นคือเราต้องทำให้ `range` *เป็น iterable*

วิธีหนึ่งคือเพิ่มเมธอด (method) พิเศษที่ใช้ `Symbol.iterator` เป็นชื่อ

- เมื่อเริ่มลูป `for..of` จะเรียกเมธอดนี้ครั้งเดียว เมธอดต้องคืนค่า (return) เป็นออบเจ็กต์ที่มีเมธอด `next` เราเรียกออบเจ็กต์ที่ได้ว่า iterator
- ในแต่ละรอบ ลูปจะเรียก `next()` เพื่อขอค่าถัดไป
- `next()` จะคืนออบเจ็กต์ที่บอกผลของรอบนั้น เช่น `{done: false, value: 1}` หมายถึงได้ค่า `1` ส่วน `{done: true}` หมายถึงไม่มีค่าให้วนต่อแล้ว

เมื่อเขียนให้ `range` เป็น iterable ตามนี้ เราจะได้โค้ดดังตัวอย่าง

```js run
let range = {
  from: 1,
  to: 5,

*!*
  [Symbol.iterator]() { // เรียกครั้งเดียว ตอนเริ่ม for..of
*/!*
    return {
      current: this.from,
      last: this.to,

*!*
      next() { // เรียกทุกรอบ เพื่อดึงค่าถัดไป
*/!*
        if (this.current <= this.last) {
          return { done: false, value: this.current++ };
        } else {
          return { done: true };
        }
      }
    };
  }
};

for(let value of range) {
  alert(value); // 1 แล้วก็ 2, 3, 4, 5
}
```

ในตัวอย่างนี้ `current` เริ่มที่ `1` ตราบใดที่ `current` ยังไม่เกิน `5` นิพจน์ (expression) `this.current++` จะให้ค่าเดิมของ `current` เป็น `value` แล้วเพิ่ม `current` ขึ้นหนึ่ง เมื่อ `current` เป็น `6` เมธอด `next()` จะคืน `{done: true}` ลูปจึงจบลง อ่านรายละเอียดได้ในบท [](info:iterable)

## ข้อมูลที่วนซ้ำแบบ asynchronous ได้ (async iterable)

บางครั้ง `next()` ยังให้ค่าถัดไปไม่ได้ทันที เช่น ต้องรอให้ครบเวลาที่ตั้งไว้ด้วย `setTimeout`

กรณีที่พบบ่อยที่สุดคือออบเจ็กต์ต้องส่งคำขอผ่านเครือข่าย (network request) เพื่อดึงข้อมูลมาก่อน เราจะได้เห็นตัวอย่างจริงกันในช่วงท้ายบท

ถ้าอยากให้ลูปรอข้อมูลในแต่ละรอบได้ เราเขียนให้ `range` เป็น *async iterable* ได้ดังนี้

1. ใช้ `Symbol.asyncIterator` แทน `Symbol.iterator`
2. ให้เมธอด `next()` คืนค่าเป็น promise เมื่อ promise สำเร็จ เราจะได้ออบเจ็กต์ที่บอกผลของรอบนั้น
    - ถ้าใช้คีย์เวิร์ด (keyword) `async` เขียนเมธอดเป็น `async next()` เมธอดนี้จะคืนค่าเป็น promise ให้เอง
3. ใช้ลูป `for await (let item of iterable)` เพื่อรับค่าทีละรอบ
    - สังเกตว่ามี `await` ต่อจาก `for`

ลองปรับ `range` จากตัวอย่างก่อนให้รอประมาณ 1 วินาทีก่อนส่งแต่ละค่าออกมา

```js run
let range = {
  from: 1,
  to: 5,

*!*
  [Symbol.asyncIterator]() { // (1)
*/!*
    return {
      current: this.from,
      last: this.to,

*!*
      async next() { // (2)
*/!*

*!*
        // หมายเหตุ: ใช้ "await" ใน async next ได้เลย:
        await new Promise(resolve => setTimeout(resolve, 1000)); // (3)
*/!*

        if (this.current <= this.last) {
          return { done: false, value: this.current++ };
        } else {
          return { done: true };
        }
      }
    };
  }
};

(async () => {

*!*
  for await (let value of range) { // (4)
    alert(value); // 1,2,3,4,5
  }
*/!*

})()
```

โครงสร้างยังคล้ายกับตัวอย่างแรก ลองไล่ดูว่าแต่ละจุดเปลี่ยนไปอย่างไร

1. ตรง `(1)` เรากำหนดเมธอด `[Symbol.asyncIterator]()` เพื่อให้ `range` เป็น async iterable
2. เมธอดนี้คืนค่าเป็น async iterator ซึ่งมีเมธอด `next()` ที่คืน promise ตรง `(2)`
3. เราจะเขียน `next()` เป็นเมธอดธรรมดาที่คืน promise ก็ได้ แต่พอใช้ `async` เราก็เขียน `await` ในเมธอดได้ด้วย ตัวอย่างนี้ใช้ `await` รอประมาณ 1 วินาทีตรง `(3)` ก่อนตรวจว่า `current` เกิน `last` หรือยัง จึงต้องรอแม้แต่ในรอบสุดท้ายที่ได้ `done: true`
4. ลูป `for await (let value of range)` ตรง `(4)` เรียก `range[Symbol.asyncIterator]()` ครั้งเดียวตอนเริ่มลูป จากนั้นแต่ละรอบจะเรียก `next()` ของ async iterator ที่ได้มา แล้วรอผลก่อนนำ `value` ไปใช้ พอได้ `done: true` ลูปก็จบลง

ลองเทียบ iterator ทั้งสองแบบในตารางนี้

|       | iterator แบบปกติ | async iterator |
|-------|-----------|-----------------|
| เมธอดที่เรียกเพื่อขอ iterator | `Symbol.iterator` | `Symbol.asyncIterator` |
| ค่าที่ `next()` คืน | ออบเจ็กต์ที่บอกผลของรอบนั้น | promise ที่ให้ผลเป็นออบเจ็กต์แบบเดียวกัน |
| ลูปที่ใช้ในตัวอย่าง | `for..of` | `for await..of` |

````warn header="ทำไมใช้ `[...range]` ไม่ได้เมื่อมีแค่ `Symbol.asyncIterator`?"
ไวยากรณ์ (syntax) ที่ต้องใช้ iterator แบบปกติ (synchronous iterator) จะใช้กับ `range` ในตัวอย่างล่าสุดไม่ได้

เช่น ถ้าลองใช้ spread เพื่อรวบรวมค่าไว้ในอาร์เรย์ (array) จะเกิดข้อผิดพลาด (error)

```js
alert( [...range] ); // Error, no Symbol.iterator
```

เพราะ `[...range]` ต้องเรียก `range[Symbol.iterator]()` แต่ `range` ตัวนี้มีแค่ `[Symbol.asyncIterator]()`

ลูป `for..of` ที่ไม่มี `await` ก็ต้องใช้ `Symbol.iterator` เช่นกัน
````

## ทบทวนการใช้ generator

เวลาอยากทำให้ออบเจ็กต์เป็น iterable เรามักใช้ generator เพื่อให้โค้ดสั้นลง

ถ้าจำกันได้จากบท [](info:generators) เมื่อเรียกฟังก์ชัน (function) แบบ generator เราจะได้ออบเจ็กต์ที่ส่งค่าออกมาให้เราทีละค่า

เราใช้ `function*` ประกาศฟังก์ชันแบบนี้ สังเกตเครื่องหมาย `*` หลัง `function` ส่วนในฟังก์ชันเราใช้ `yield` ส่งค่าออกมาให้ลูป `for..of` รับไปใช้

ตัวอย่างนี้ใช้ `generateSequence(start, end)` สร้างลำดับค่าตั้งแต่ `start` ถึง `end` ลูป `for..of` รับค่าทีละค่าจาก generator ที่ได้เมื่อเรียก `generateSequence(1, 5)` แล้ว `alert(value)` ก็แสดง `1` ถึง `5` ตามลำดับ

```js run
function* generateSequence(start, end) {
  for (let i = start; i <= end; i++) {
    yield i;
  }
}

for(let value of generateSequence(1, 5)) {
  alert(value); // 1, แล้วก็ 2, 3, 4, 5
}
```

ก่อนหน้านี้เราทำให้ `range` เป็น iterable โดยเพิ่มเมธอด `[Symbol.iterator]()` ที่คืนออบเจ็กต์ซึ่งมีเมธอด `next` ดังโครงร่างนี้

```js
let range = {
  from: 1,
  to: 5,
*!*
  [Symbol.iterator]() {
    return <object with next to make range iterable>
  }
*/!*
}
```

วิธีที่นิยมกันคือเขียน `[Symbol.iterator]()` เป็นเมธอดแบบ generator โดยเติม `*` ไว้ข้างหน้า เมื่อเรียกเมธอดนี้เราก็จะได้ generator ที่มี `next()` อยู่แล้ว เราจึงเขียนแค่ลูปที่ใช้ `yield` ส่งค่าออกมาทีละค่าได้เลย

```js run
let range = {
  from: 1,
  to: 5,

  *[Symbol.iterator]() { // ย่อจาก [Symbol.iterator]: function*()
    for(let value = this.from; value <= this.to; value++) {
      yield value;
    }
  }
};

for(let value of range) {
  alert(value); // 1, แล้วก็ 2, 3, 4, 5
}
```

อ่านรายละเอียดของวิธีนี้ได้ในบท [](info:generators)

แต่ในฟังก์ชันแบบ generator ปกติเราใช้ `await` ไม่ได้ เมื่อ `for..of` ขอค่าถัดไป `next()` ต้องคืนออบเจ็กต์ที่บอกผลของรอบนั้นทันที

แล้วถ้าต้องส่งคำขอผ่านเครือข่ายและรอข้อมูลก่อนจึงจะส่งค่าถัดไปได้ล่ะ?

ตรงนี้เองที่ async generator เข้ามาช่วย

## ส่งค่าทีละค่าด้วย async generator

เวลาต้องสร้างออบเจ็กต์ที่ทยอยส่งค่าออกมาแบบ asynchronous เรามักใช้ async generator ได้

วิธีเขียนคือเติม `async` หน้า `function*` เราก็จะได้ฟังก์ชันแบบ async generator

จากนั้นใช้ `for await..of` วนรับค่าจาก generator ที่ได้ ดังตัวอย่างนี้

```js run
*!*async*/!* function* generateSequence(start, end) {

  for (let i = start; i <= end; i++) {

*!*
    // เจ๋งมาก ใช้ await ได้เลย!
    await new Promise(resolve => setTimeout(resolve, 1000));
*/!*

    yield i;
  }

}

(async () => {

  let generator = generateSequence(1, 5);
  for *!*await*/!* (let value of generator) {
    alert(value); // 1, แล้วก็ 2, 3, 4, 5 (มีดีเลย์ระหว่างแต่ละค่า)
  }

})();
```

คราวนี้เราใช้ `await` ในฟังก์ชันแบบ async generator ได้แล้ว แต่ละรอบจึงรอให้ promise สำเร็จก่อนจะถึง `yield i` ตัวอย่างนี้รอประมาณ 1 วินาทีก่อนส่งแต่ละค่าออกมา ในงานจริงเราจะใช้ `await` รอผลจากคำขอผ่านเครือข่ายก็ได้

````smart header="`generator.next()` คืนค่าอะไร?"
ลองดูว่าเกิดอะไรขึ้นถ้าเราเรียก `next()` เอง

สำหรับ generator ปกติ เราเขียน `result = generator.next()` ก็จะได้ออบเจ็กต์ที่บอกผลของรอบนั้นทันที

แต่สำหรับ async generator เมธอด `generator.next()` จะคืน promise เราจึงต้องรอผลด้วย `await` ถ้าอยากให้ออบเจ็กต์นั้นอยู่ใน `result`

```js
result = await generator.next(); // result = {value: ..., done: true/false}
```

ลูป `for await..of` รอผลให้เราทุกครั้งที่เรียก `next()` จึงใช้กับ async generator ได้
````

### ใช้ async generator กับ range

เราเคยเขียนเมธอด `[Symbol.iterator]()` เป็น generator เพื่อให้โค้ดสั้นลงมาแล้ว

ในทำนองเดียวกัน เราเขียนเมธอด `[Symbol.asyncIterator]()` เป็น async generator ได้

ลองปรับ `range` ให้รอประมาณ 1 วินาทีก่อนส่งแต่ละค่าอีกครั้ง คราวนี้ใช้ `async *[Symbol.asyncIterator]()` แทน `*[Symbol.iterator]()` แล้วใส่ `await` ไว้ก่อน `yield`

```js run
let range = {
  from: 1,
  to: 5,

  // บรรทัดนี้เหมือนกับ [Symbol.asyncIterator]: async function*() {
*!*
  async *[Symbol.asyncIterator]() {
*/!*
    for(let value = this.from; value <= this.to; value++) {

      // หน่วงระหว่างค่าแต่ละตัว รอก่อน
      await new Promise(resolve => setTimeout(resolve, 1000));

      yield value;
    }
  }
};

(async () => {

  for *!*await*/!* (let value of range) {
    alert(value); // 1, แล้วก็ 2, 3, 4, 5
  }

})();
```

เรายังได้ค่า `1` ถึง `5` ตามลำดับ โดยรอประมาณ 1 วินาทีก่อนส่งแต่ละค่าเหมือนเดิม คราวนี้เราไม่ต้องเขียนเมธอด `next()` เอง

```smart
เรากำหนดทั้ง `Symbol.iterator` และ `Symbol.asyncIterator` ไว้ในออบเจ็กต์เดียวกันได้ เมื่อใช้ `for..of` ลูปจะเรียกเมธอดแรก ส่วน `for await..of` จะเรียกเมธอดที่สอง

ในทางปฏิบัติ เราไม่ค่อยต้องกำหนดทั้งสองเมธอดพร้อมกัน
```

## ตัวอย่างการดึงข้อมูลแบบแบ่งหน้า (paginated data) จาก GitHub

ลองนำสิ่งที่เราเพิ่งเรียนมาใช้กับงานที่มักเจอเวลาเรียก API กัน

บริการออนไลน์หลายแห่งส่งข้อมูลกลับมาทีละหน้า เช่น ถ้าเราขอรายชื่อผู้ใช้ เราอาจได้รายชื่อมาครั้งละ 100 คน นับเป็นหนึ่งหน้า พร้อม URL สำหรับขอหน้าถัดไป

วิธีแบ่งข้อมูลเป็นหน้า ๆ แบบนี้เรียกว่า *pagination* และใช้ได้กับข้อมูลหลายประเภท

ตัวอย่างเช่น เราขอรายการคอมมิต (commit) จาก GitHub ได้ทีละหน้า

- เรียก `fetch` เพื่อส่งคำขอไปที่ `https://api.github.com/repos/<repo>/commits`
- โดยปกติ GitHub จะส่งข้อมูลกลับมาในรูป JSON หน้าละไม่เกิน 30 คอมมิต ถ้ามีหน้าถัดไปก็จะให้ลิงก์ (link) ไปหน้านั้นมาในส่วนหัว (header) ชื่อ `Link` ของการตอบกลับ (response)
- เราใช้ลิงก์นั้นขอคอมมิตหน้าถัดไปได้ แล้วทำแบบนี้ต่อไปตราบเท่าที่ต้องการข้อมูลเพิ่มและยังมีหน้าถัดไป

ถ้าเราแค่อยากอ่านคอมมิตทีละรายการ คงสะดวกกว่าถ้าไม่ต้องคอยดูว่าอ่านถึงหน้าไหนแล้ว

ลองเขียนฟังก์ชัน `fetchCommits(repo)` ให้จัดการเรื่องการแบ่งหน้าทั้งหมด โดยส่งคำขอเมื่อจำเป็นต้องใช้ข้อมูลหน้าใหม่เท่านั้น ส่วนโค้ดที่เรียกใช้ก็แค่วนรับคอมมิตทีละรายการด้วย `for await..of`

โค้ดที่ขออ่านคอมมิตจึงเขียนได้สั้น ๆ แบบนี้

```js
for await (let commit of fetchCommits("username/repository")) {
  // จัดการ commit
}
```

ตัวอย่างนี้ใช้ async generator เขียน `fetchCommits` โดยสมมติว่ารายการคอมมิตมีหลายหน้าและ GitHub ส่งส่วนหัว `Link` มาด้วย

```js
async function* fetchCommits(repo) {
  let url = `https://api.github.com/repos/${repo}/commits`;

  while (url) {
    const response = await fetch(url, { // (1)
      headers: {'User-Agent': 'Our script'}, // github ต้องการ user-agent header
    });

    const body = await response.json(); // (2) response เป็น JSON (อาร์เรย์ของ commits)

    // (3) URL ของหน้าถัดไปอยู่ใน header ดึงออกมา
    let nextPage = response.headers.get('Link').match(/<(.*?)>; rel="next"/);
    nextPage = nextPage?.[1];

    url = nextPage;

    for(let commit of body) { // (4) yield commit ทีละตัวจนหมดหน้า
      yield commit;
    }
  }
}
```

ลองไล่ดูการทำงานตามหมายเลขในตัวอย่าง

1. เราใช้เมธอด [fetch](info:fetch) ของเบราว์เซอร์ (browser) ดึงข้อมูลคอมมิต

    - หน้าแรกใช้ URL `https://api.github.com/repos/<repo>/commits` ส่วนหน้าถัดไปใช้ URL ที่ได้จากส่วนหัว `Link` ของการตอบกลับ
    - เมื่อเรียก `fetch` เราระบุส่วนหัวเพิ่มเติมได้ เช่น `Authorization` สำหรับข้อมูลยืนยันสิทธิ์ ในตัวอย่างนี้ GitHub กำหนดให้คำขอมีส่วนหัว `User-Agent` ซึ่งโดยปกติเบราว์เซอร์จะส่งให้อยู่แล้ว
2. GitHub ส่งข้อมูลมาในรูป JSON เราใช้ `await response.json()` อ่านข้อมูลหน้านี้ออกมาเป็นอาร์เรย์ของคอมมิต
3. ส่วนหัว `Link` อาจมีหลายลิงก์ โค้ดนี้ใช้[นิพจน์ปกติ (regular expression)](info:regular-expressions) ดึง URL ของหน้าถัดไป โดยสมมติว่าถ้ามีลิงก์ที่ระบุ `rel="next"` ลิงก์นั้นจะอยู่เป็นอันดับแรก ถ้าไม่มีลิงก์ไปหน้าถัดไป `nextPage?.[1]` จะให้ค่า `undefined`
    - GitHub สร้าง URL ของหน้าถัดไปให้เรา เช่น `https://api.github.com/repositories/93253246/commits?page=2`
4. เราใช้ `yield` ส่งคอมมิตออกมาทีละรายการ เมื่อส่งครบทั้งหน้าแล้วและผู้เรียกขอข้อมูลต่อ ลูป `while (url)` จะเริ่มรอบใหม่เพื่อขอหน้าถัดไปถ้ายังมี URL อยู่

ตัวอย่างต่อไปนี้จะแสดงชื่อบัญชี GitHub ของผู้เขียนแต่ละคอมมิตในคอนโซล (console) โดยสมมติว่าแต่ละคอมมิตมีข้อมูล `author.login`

```js run
(async () => {

  let count = 0;

  for await (const commit of fetchCommits('javascript-tutorial/en.javascript.info')) {

    console.log(commit.author.login);

    if (++count == 100) { // หยุดที่ 100 commits พอ
      break;
    }
  }

})();

// หมายเหตุ: ถ้ารันใน sandbox ภายนอก ต้องวางฟังก์ชัน fetchCommits ที่นิยามไว้ด้านบนไว้ในที่นี้ด้วย
```

ทุกครั้งที่ได้รับคอมมิต ลูปจะพิมพ์ `commit.author.login` แล้วเพิ่ม `count` ขึ้นหนึ่ง เมื่อครบ 100 คอมมิต `break` จะหยุดลูป

โค้ดที่เรียกใช้จึงเห็นแค่คอมมิตที่ทยอยมาทีละรายการ ส่วน `fetchCommits` จัดการเองว่าต้องขอข้อมูลหน้าใหม่เมื่อไร

## สรุปการใช้ async iterator และ async generator

ถ้าได้ข้อมูลแต่ละค่าทันทีที่ขอ เราก็ใช้ iterator และ generator แบบปกติได้

ถ้าต้องรอข้อมูล เราใช้ async iterator หรือ async generator แล้ววนรับค่าด้วย `for await..of` แทน `for..of` ได้

ลองเทียบวิธีเขียน iterable ทั้งสองแบบ

|       | iterable แบบปกติ | async iterable |
|-------|-----------|-----------------|
| เมธอดที่เรียกเพื่อขอ iterator | `Symbol.iterator` | `Symbol.asyncIterator` |
| ค่าที่ `next()` คืน | `{value:…, done: true/false}` | promise ที่ให้ผลเป็น `{value:…, done: true/false}` |

ส่วน generator ทั้งสองแบบต่างกันดังนี้

|       | generator แบบปกติ | async generator |
|-------|-----------|-----------------|
| การประกาศ (declaration) | `function*` | `async function*` |
| ค่าที่ `next()` คืน | `{value:…, done: true/false}` | promise ที่ให้ผลเป็น `{value:…, done: true/false}` |

เวลาพัฒนาเว็บ เรามักเจอข้อมูลที่ทยอยมาทีละส่วน เรียกว่ากระแสข้อมูล (data stream) เช่น ตอนดาวน์โหลดหรืออัปโหลด (upload) ไฟล์ (file) ขนาดใหญ่

เราใช้ async generator ประมวลผลข้อมูลเหล่านี้ทีละส่วนได้ ในบางสภาพแวดล้อม เช่น เบราว์เซอร์ ยังมี Streams API ซึ่งมีอินเทอร์เฟซ (interface) สำหรับแปลงข้อมูลและส่งต่อจากสตรีม (stream) หนึ่งไปยังอีกสตรีมหนึ่ง เช่น เมื่อดาวน์โหลดข้อมูลส่วนหนึ่งจากที่หนึ่งมาแล้ว ก็ส่งส่วนนั้นต่อไปยังอีกที่หนึ่งได้ทันที
