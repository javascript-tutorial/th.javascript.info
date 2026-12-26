# Promise API

บทนี้เราจะดูเมธอดแบบสแตติก (static method) ของคลาส (class) `Promise` กัน 6 เมธอด แต่ละเมธอดเรียกใช้ผ่าน `Promise` ได้โดยตรง ลองดูว่าเมธอดไหนเหมาะกับงานแบบไหน

## Promise.all

สมมติว่าเราต้องการเริ่มงานหลายอย่างพร้อมกัน แล้วรอให้ทุกงานสำเร็จก่อนจึงจะทำขั้นตอนต่อไป

เช่น เราอยากดึงข้อมูลจากหลาย URL พร้อมกัน แล้วค่อยประมวลผลเมื่อได้ข้อมูลครบทุก URL กรณีนี้เราใช้ `Promise.all` ได้

วิธีเรียกใช้ `Promise.all` มีดังนี้

```js
let promise = Promise.all(iterable);
```

`Promise.all` รับข้อมูลที่วนซ้ำได้ (iterable) ซึ่งมักเป็นอาร์เรย์ (array) ของ promise แล้วคืนค่า (return) เป็น promise ตัวใหม่

เมื่องานทั้งหมดสำเร็จ นั่นคือ promise ทุกตัวที่ส่งเข้าไปอยู่ในสถานะ (state) fulfilled แล้ว promise ตัวใหม่ก็จะเข้าสู่สถานะ fulfilled ด้วย ผลลัพธ์ที่ได้คืออาร์เรย์ที่รวมค่าจาก promise ทุกตัวไว้ด้วยกัน

ในตัวอย่างนี้ เราจะได้ผลลัพธ์เป็นอาร์เรย์ `[1, 2, 3]` หลังจากผ่านไปประมาณ 3 วินาที

```js run
Promise.all([
  new Promise(resolve => setTimeout(() => resolve(1), 3000)), // 1
  new Promise(resolve => setTimeout(() => resolve(2), 2000)), // 2
  new Promise(resolve => setTimeout(() => resolve(3), 1000))  // 3
]).then(alert); // 1,2,3 เมื่อ promise พร้อมแล้ว: แต่ละ promise จะกลายเป็นสมาชิกในอาร์เรย์
```

สังเกตว่าผลลัพธ์ในอาร์เรย์เรียงตามลำดับที่เราส่ง promise เข้าไปเสมอ แม้ promise ตัวแรกจะใช้เวลานานที่สุด ค่า `1` ที่ได้จากตัวนี้ก็ยังอยู่ตำแหน่งแรกในอาร์เรย์

วิธีที่ใช้กันบ่อยคือใช้ `map` แปลงอาร์เรย์ข้อมูลให้เป็นอาร์เรย์ของ promise แล้วส่งให้ `Promise.all`

เช่น ถ้ามีอาร์เรย์ของ URL เราก็ใช้ `map` เรียก `fetch` กับแต่ละ URL แล้วให้ `Promise.all` รอผลจากทุกคำขอ (request)

```js run
let urls = [
  'https://api.github.com/users/iliakan',
  'https://api.github.com/users/remy',
  'https://api.github.com/users/jeresig'
];

// map แต่ละ url ให้เป็น promise ของ fetch
let requests = urls.map(url => fetch(url));

// Promise.all รอจนกว่าทุก job จะ resolve แล้ว
Promise.all(requests)
  .then(responses => responses.forEach(
    response => alert(`${response.url}: ${response.status}`)
  ));
```

คราวนี้ลองดึงข้อมูลผู้ใช้ GitHub จากอาร์เรย์ของชื่อผู้ใช้ เราจะใช้ `Promise.all` ครั้งแรกรอให้ได้คำตอบ (response) จากทุก URL แล้วใช้อีกครั้งเพื่อรอให้อ่านข้อมูล JSON ครบทุกคน ถ้าต้องการดึงข้อมูลสินค้าจากรหัสสินค้าหลายรหัสก็ใช้หลักเดียวกันได้

```js run
let names = ['iliakan', 'remy', 'jeresig'];

let requests = names.map(name => fetch(`https://api.github.com/users/${name}`));

Promise.all(requests)
  .then(responses => {
    // ทุก response resolve เรียบร้อยแล้ว
    for(let response of responses) {
      alert(`${response.url}: ${response.status}`); // แสดง 200 ทุก url
    }

    return responses;
  })
  // map อาร์เรย์ของ response เป็น response.json() เพื่ออ่านเนื้อหา
  .then(responses => Promise.all(responses.map(r => r.json())))
  // parse JSON ครบแล้ว: "users" คืออาร์เรย์ของข้อมูล user ทั้งหมด
  .then(users => users.forEach(user => alert(user.name)));
```

**ถ้า promise ตัวใดตัวหนึ่งทำงานไม่สำเร็จและเข้าสู่สถานะ rejected ตัวที่ `Promise.all` คืนมาก็จะเข้าสู่สถานะ rejected ทันทีด้วยข้อผิดพลาด (error) เดียวกัน**

ลองดูว่าเกิดอะไรขึ้นเมื่อเราเรียก `reject` ใน promise ตัวที่สอง

```js run
Promise.all([
  new Promise((resolve, reject) => setTimeout(() => resolve(1), 1000)),
*!*
  new Promise((resolve, reject) => setTimeout(() => reject(new Error("Whoops!")), 2000)),
*/!*
  new Promise((resolve, reject) => setTimeout(() => resolve(3), 3000))
]).catch(alert); // Error: Whoops!
```

เมื่อผ่านไปประมาณ 2 วินาที promise ตัวที่สองเข้าสู่สถานะ rejected ทำให้ promise ที่ได้จาก `Promise.all` เข้าสู่สถานะ rejected ด้วย `.catch` จึงรับข้อผิดพลาดไปแสดงเป็น `Error: Whoops!` โดยไม่ต้องรอ promise ตัวที่สาม

```warn header="เมื่อเกิดข้อผิดพลาด `Promise.all` จะไม่ใช้ผลลัพธ์จาก promise ตัวอื่น"
ทันทีที่ promise ตัวใดตัวหนึ่งเข้าสู่สถานะ rejected ตัวที่ `Promise.all` คืนมาก็เข้าสู่สถานะ rejected ด้วย ผลลัพธ์ของตัวอื่น ๆ จึงไม่มีผลอีกต่อไป

เช่น ถ้าเราเรียก `fetch` หลายครั้งแล้วมีคำขอหนึ่งล้มเหลวจน promise เข้าสู่สถานะ rejected คำขออื่น ๆ ก็ยังทำงานต่อไปตามปกติ เพียงแต่ `Promise.all` จะไม่นำผลที่ได้มาใช้

`Promise.all` ไม่ได้ยกเลิกงานเหล่านั้น เพราะตัว promise เองไม่มีกลไกสำหรับยกเลิกงาน ถ้าต้องการยกเลิกคำขอของ `fetch` เราใช้ `AbortController` ได้ตามที่อธิบายไว้ใน[บทการยกเลิกคำขอของ `fetch`](info:fetch-abort) โดย `AbortController` เป็นคนละส่วนกับ Promise API
```

````smart header="`Promise.all(iterable)` รับค่าธรรมดาที่ไม่ใช่ promise ได้ด้วย"
ปกติเราส่ง iterable ที่มีแต่ promise ให้ `Promise.all(...)` แต่เราจะใส่ค่าธรรมดาลงไปด้วยก็ได้ ค่าเหล่านี้จะไปอยู่ในอาร์เรย์ผลลัพธ์ตามเดิม

ตัวอย่างนี้ได้ผลลัพธ์เป็น `[1, 2, 3]`

```js run
Promise.all([
  new Promise((resolve, reject) => {
    setTimeout(() => resolve(1), 1000)
  }),
  2,
  3
]).then(alert); // 1, 2, 3
```

ค่า `2` กับ `3` พร้อมใช้อยู่แล้ว เราจึงส่งให้ `Promise.all` ได้โดยตรง
````

## Promise.allSettled

[recent browser="new"]

`Promise.all` เหมาะกับกรณีที่เราต้องได้ผลสำเร็จจาก *ทุกงาน* จึงจะทำต่อได้ เพราะถ้ามี promise แม้แต่ตัวเดียวที่เข้าสู่สถานะ rejected เราก็จะไม่ได้อาร์เรย์ผลลัพธ์ เช่น `render` ในตัวอย่างนี้ต้องใช้ผลจากการเรียก `fetch` ทั้งสามครั้ง

```js
Promise.all([
  fetch('/template.html'),
  fetch('/style.css'),
  fetch('/data.json')
]).then(render); // เมธอด render ต้องการผลลัพธ์จากทุก fetch
```

ถ้าอยากรู้ผลของทุกงาน แม้บางงานจะล้มเหลว ให้ใช้ `Promise.allSettled` เมธอดนี้จะรอจน promise ทุกตัวรู้ผลแน่นอนแล้ว (settled) คืออยู่ในสถานะ fulfilled หรือ rejected

ผลลัพธ์ที่ได้เป็นอาร์เรย์ที่เก็บออบเจ็กต์ (object) หนึ่งตัวต่อหนึ่ง promise แต่ละตัวมีรูปแบบตามผลของงานดังนี้

- `{status:"fulfilled", value:result}` ถ้างานสำเร็จ โดย `value` เก็บผลลัพธ์
- `{status:"rejected", reason:error}` ถ้างานล้มเหลว โดย `reason` เก็บสาเหตุ

สมมติว่าเราต้องการดึงข้อมูลผู้ใช้หลายคน ถึงคำขอหนึ่งจะล้มเหลว เราก็ยังอยากได้ข้อมูลของคนอื่น ๆ ลองใช้ `Promise.allSettled` กัน

```js run
let urls = [
  'https://api.github.com/users/iliakan',
  'https://api.github.com/users/remy',
  'https://no-such-url'
];

Promise.allSettled(urls.map(url => fetch(url)))
  .then(results => { // (*)
    results.forEach((result, num) => {
      if (result.status == "fulfilled") {
        alert(`${urls[num]}: ${result.value.status}`);
      }
      if (result.status == "rejected") {
        alert(`${urls[num]}: ${result.reason}`);
      }
    });
  });
```

ที่บรรทัด `(*)` ค่าของ `results` จะมีหน้าตาแบบนี้
```js
[
  {status: 'fulfilled', value: ...response...},
  {status: 'fulfilled', value: ...response...},
  {status: 'rejected', reason: ...error object...}
]
```

เราจึงดูสถานะของแต่ละ promise ได้จาก `result.status` ถ้างานสำเร็จ `result.value` จะเก็บคำตอบจาก `fetch` ตัวอย่างนี้อ่านรหัสสถานะ HTTP (HTTP status code) จาก `result.value.status` ส่วนถ้างานล้มเหลว เราก็ดูสาเหตุได้จาก `result.reason`

### ใช้ polyfill เมื่อเบราว์เซอร์ (browser) ยังไม่รองรับ `Promise.allSettled`

เราเขียนโค้ด (code) เสริมที่เรียกว่า *polyfill* เพื่อให้ใช้ `Promise.allSettled` ได้ในเบราว์เซอร์ที่ยังไม่มีเมธอดนี้ ตัวอย่างต่อไปนี้ใช้กับอาร์เรย์ได้

```js
if (!Promise.allSettled) {
  const rejectHandler = reason => ({ status: 'rejected', reason });

  const resolveHandler = value => ({ status: 'fulfilled', value });

  Promise.allSettled = function (promises) {
    const convertedPromises = promises.map(p => Promise.resolve(p).then(resolveHandler, rejectHandler));
    return Promise.all(convertedPromises);
  };
}
```

โค้ดนี้ใช้ `promises.map` ไล่ดูแต่ละค่า `p` แล้วเรียก `Promise.resolve(p)` เพื่อให้ได้ promise แม้จะส่งค่าธรรมดาเข้ามา จากนั้นจึงใช้ `.then` กำหนดฟังก์ชัน (function) ที่จะรับผลจาก promise หรือที่เรียกว่า handler ไว้สองตัว

ถ้างานสำเร็จ `resolveHandler` จะรับ `value` แล้วคืนค่า `{status:'fulfilled', value}` ถ้างานล้มเหลว `rejectHandler` จะรับ `reason` แล้วคืนค่า `{status:'rejected', reason}` ทั้งสองกรณีจึงได้ออบเจ็กต์ในรูปแบบที่ `Promise.allSettled` ต้องการ

`convertedPromises` จึงเป็นอาร์เรย์ของ promise ที่ `.then` คืนมา เมื่อส่งอาร์เรย์นี้ให้ `Promise.all` เราจะได้อาร์เรย์ของออบเจ็กต์ที่บอกผลของ promise *ทุกตัว* ที่ส่งให้ `Promise.allSettled` แม้บางตัวจะอยู่ในสถานะ rejected ก็ตาม

## Promise.race

`Promise.race` รับข้อมูลเหมือน `Promise.all` แต่รอแค่ promise *ตัวแรก* ที่รู้ผล จะสำเร็จหรือล้มเหลวก็ได้ ผลลัพธ์หรือข้อผิดพลาดของตัวนั้นจะเป็นผลของ `Promise.race`

วิธีเรียกใช้ `Promise.race` มีดังนี้

```js
let promise = Promise.race(iterable);
```

ในตัวอย่างนี้ ผลลัพธ์ที่ได้คือ `1`

```js run
Promise.race([
  new Promise((resolve, reject) => setTimeout(() => resolve(1), 1000)),
  new Promise((resolve, reject) => setTimeout(() => reject(new Error("Whoops!")), 2000)),
  new Promise((resolve, reject) => setTimeout(() => resolve(3), 3000))
]).then(alert); // 1
```

promise ตัวแรกในอาร์เรย์ทำงานเสร็จก่อนเพื่อน หลังจากผ่านไปประมาณ 1 วินาทีเราจึงได้ค่า `1` ส่วนข้อผิดพลาดจากตัวที่สองและค่าจากตัวที่สามที่ตามมาทีหลังจะไม่มีผลต่อ `Promise.race` อีก


## Promise.any

`Promise.race` ใช้ผลของงานที่เสร็จก่อนเพื่อนแม้งานนั้นจะล้มเหลว ส่วน `Promise.any` รอรับค่าจาก promise *ตัวแรกที่ทำงานสำเร็จ* ถ้ามีตัวไหนล้มเหลวก่อนก็จะรอตัวอื่นต่อไป

ถ้า promise ทุกตัวล้มเหลว ตัวที่ `Promise.any` คืนมาจะเข้าสู่สถานะ rejected ด้วยข้อผิดพลาดชนิด [`AggregateError`](mdn:js/AggregateError) ออบเจ็กต์นี้เก็บข้อผิดพลาดจาก promise ทุกตัวไว้ในพร็อพเพอร์ตี้ (property) `errors`

วิธีเรียกใช้ `Promise.any` มีดังนี้

```js
let promise = Promise.any(iterable);
```

ตัวอย่างนี้ได้ผลลัพธ์เป็น `1`

```js run
Promise.any([
  new Promise((resolve, reject) => setTimeout(() => reject(new Error("Whoops!")), 1000)),
  new Promise((resolve, reject) => setTimeout(() => resolve(1), 2000)),
  new Promise((resolve, reject) => setTimeout(() => resolve(3), 3000))
]).then(alert); // 1
```

promise ตัวแรกในอาร์เรย์เสร็จก่อนก็จริง แต่ล้มเหลว `Promise.any` จึงรอต่อจนตัวที่สองทำงานสำเร็จและได้ค่า `1` ส่วนค่า `3` ที่ได้ทีหลังจากตัวที่สามก็ไม่ได้ใช้

ทีนี้ลองดูกรณีที่ promise ทุกตัวล้มเหลว

```js run
Promise.any([
  new Promise((resolve, reject) => setTimeout(() => reject(new Error("Ouch!")), 1000)),
  new Promise((resolve, reject) => setTimeout(() => reject(new Error("Error!")), 2000))
]).catch(error => {
  console.log(error.constructor.name); // AggregateError
  console.log(error.errors[0]); // Error: Ouch!
  console.log(error.errors[1]); // Error: Error!
});
```

ในตัวอย่างนี้ `error` เป็น `AggregateError` เราอ่านข้อผิดพลาดของ promise ทั้งสองตัวได้จาก `error.errors[0]` และ `error.errors[1]` ตามลำดับ

## Promise.resolve/reject

ในโค้ดสมัยใหม่เราไม่ค่อยต้องใช้ `Promise.resolve` กับ `Promise.reject` เพราะหลายกรณีใช้ `async/await` แทนได้ เราจะเรียนเรื่องนี้กันใน[บท `async/await`](info:async-await)

เรามาดูสองเมธอดนี้ให้ครบทั้ง 6 เมธอดที่เกริ่นไว้ เผื่อว่าเราต้องทำงานกับโค้ดที่ยังใช้ `async/await` ไม่ได้

### Promise.resolve

ถ้า `value` เป็นค่าธรรมดา `Promise.resolve(value)` จะคืนค่าเป็น promise ที่อยู่ในสถานะ fulfilled และมีผลลัพธ์เป็น `value`

ในกรณีนี้จะได้ผลเหมือนกับการเขียนแบบนี้

```js
let promise = new Promise(resolve => resolve(value));
```

เมธอดนี้มีประโยชน์เมื่อโค้ดที่เรียกใช้ฟังก์ชันคาดว่าจะได้ promise กลับมาเสมอ

เช่น ฟังก์ชัน `loadCached` ด้านล่างดึงข้อมูลจาก URL แล้วเก็บไว้ในแคช (cache) พอเราเรียกซ้ำด้วย URL เดิม ฟังก์ชันก็อ่านข้อมูลจากแคชได้ทันที แล้วใช้ `Promise.resolve` ทำให้ค่าที่คืนให้ผู้เรียกยังเป็น promise เหมือนครั้งแรก

```js
let cache = new Map();

function loadCached(url) {
  if (cache.has(url)) {
*!*
    return Promise.resolve(cache.get(url)); // (*)
*/!*
  }

  return fetch(url)
    .then(response => response.text())
    .then(text => {
      cache.set(url,text);
      return text;
    });
}
```

ที่เราใช้ `Promise.resolve` ตรง `(*)` ก็เพื่อให้เขียน `loadCached(url).then(…)` ได้เสมอ ไม่ว่าข้อมูลจะมาจาก `fetch` หรือจากแคช `loadCached` ก็คืนค่าเป็น promise ทั้งสองกรณี

### Promise.reject

`Promise.reject(error)` สร้าง promise ที่อยู่ในสถานะ rejected โดยมี `error` เป็นสาเหตุ

เขียนอีกแบบที่ให้ผลเหมือนกันได้ดังนี้

```js
let promise = new Promise((resolve, reject) => reject(error));
```

ในทางปฏิบัติเราแทบไม่ต้องใช้เมธอดนี้เลย

## สรุปการเลือกใช้เมธอดของ Promise

เมธอดแบบสแตติกของ `Promise` ทั้ง 6 เมธอดที่เราได้เรียนกันมีดังนี้

1. `Promise.all(promises)` รอให้ทุกงานสำเร็จแล้วรวมผลลัพธ์เป็นอาร์เรย์ ถ้ามีงานใดล้มเหลวจะใช้ข้อผิดพลาดแรกที่ได้รับและไม่ใช้ผลลัพธ์อื่น
2. `Promise.allSettled(promises)` รอให้ทุกงานเสร็จไม่ว่าจะสำเร็จหรือล้มเหลว ผลลัพธ์เป็นอาร์เรย์ของออบเจ็กต์ แต่ละตัวมีข้อมูลดังนี้
    - `status` มีค่าเป็น `"fulfilled"` หรือ `"rejected"`
    - `value` เก็บผลลัพธ์ถ้างานสำเร็จ หรือ `reason` เก็บสาเหตุถ้างานล้มเหลว
3. `Promise.race(promises)` ใช้ผลลัพธ์หรือข้อผิดพลาดของงานที่เสร็จเป็นงานแรก
4. `Promise.any(promises)` ใช้ผลลัพธ์ของงานที่สำเร็จเป็นงานแรก ถ้าทุกงานล้มเหลวจะได้ข้อผิดพลาดชนิด [`AggregateError`](mdn:js/AggregateError)
5. `Promise.resolve(value)` เมื่อส่งค่าธรรมดาเข้าไป จะได้ promise ที่อยู่ในสถานะ fulfilled และมีผลลัพธ์เป็นค่านั้น
6. `Promise.reject(error)` สร้าง promise ที่อยู่ในสถานะ rejected โดยมี `error` เป็นสาเหตุ

ในบรรดา 6 เมธอดนี้ `Promise.all` น่าจะเป็นเมธอดที่เราใช้บ่อยที่สุด
