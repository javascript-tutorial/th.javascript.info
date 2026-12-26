
# การต่อ promise เป็นสาย (promise chaining)

ลองย้อนกลับไปที่ปัญหาในบท <info:callbacks> ถ้าเราต้องทำงานแบบ asynchronous หลายอย่างตามลำดับ เช่น โหลดสคริปต์ (script) ทีละไฟล์ (file) โดยรอให้ไฟล์แรกโหลดเสร็จก่อนค่อยเริ่มโหลดไฟล์ถัดไป เราจะเขียนโค้ด (code) อย่างไรให้อ่านตามได้ง่าย?

เราใช้ promise แก้ปัญหานี้ได้หลายวิธี

ในบทนี้เราจะลองต่อ promise เป็นสาย โดยให้แต่ละขั้นรับผลลัพธ์จากขั้นก่อนหน้าไปใช้ต่อ

ลองดูตัวอย่างแรกกัน

```js run
new Promise(function(resolve, reject) {

  setTimeout(() => resolve(1), 1000); // (*)

}).then(function(result) { // (**)

  alert(result); // 1
  return result * 2;

}).then(function(result) { // (***)

  alert(result); // 2
  return result * 2;

}).then(function(result) {

  alert(result); // 4
  return result * 2;

});
```

ฟังก์ชัน (function) ที่เราส่งให้ `.then` เรียกว่า handler ในตัวอย่างนี้ handler แต่ละตัวจะรับผลลัพธ์จากขั้นก่อนหน้ามาใช้ แล้วส่งผลลัพธ์ใหม่ไปให้ขั้นถัดไป

ลองไล่ดูทีละขั้น
1. เมื่อผ่านไป 1 วินาที `resolve(1)` ที่บรรทัด `(*)` ทำให้ promise ตัวแรกสำเร็จด้วยค่า `1`
2. handler ที่บรรทัด `(**)` แสดง `1` แล้วคูณสองและคืนค่า (return) `2` ค่านี้จะเป็นผลลัพธ์ของ promise ตัวใหม่ที่ได้จากการเรียก `.then` ครั้งแรก
3. handler ที่บรรทัด `(***)` รับค่า `2` มาแสดง แล้วคูณสองอีกครั้งและคืนค่า `4` ให้ขั้นถัดไป
4. handler ตัวสุดท้ายรับค่า `4` มาแสดง แล้วคูณสองและคืนค่าเช่นเดียวกัน

เราจึงเห็น `alert` แสดง `1` → `2` → `4` ตามลำดับ

![|alt="promise ตัวแรกให้ค่า 1 จากนั้น handler ของ .then แต่ละขั้นรับค่ามาคูณสองแล้วส่งผลลัพธ์ต่อไป ขั้นที่สองจึงได้รับ 2 และขั้นที่สามได้รับ 4"](promise-then-chain.svg)

ที่เราต่อ `.then` กันเป็นสายได้เพราะทุกครั้งที่เรียก `.then` เราจะได้ promise ตัวใหม่กลับมาทันที เราจึงเรียก `.then` ครั้งถัดไปกับ promise ตัวใหม่นั้นได้

ต่อมาเมื่อ handler คืนค่าธรรมดาอย่าง `2` หรือ `4` ค่านั้นจะกลายเป็นผลลัพธ์ของ promise ตัวใหม่ และ handler ของ `.then` ขั้นถัดไปก็จะได้รับค่านั้น

**จุดที่มือใหม่มักสับสนคือ เราเรียก `.then` หลายครั้งกับ promise ตัวเดียวกันได้เหมือนกัน แต่วิธีนี้ไม่ได้ต่อ promise เป็นสาย**

ลองสังเกตว่าเราเรียก `.then` กับ promise ตัวไหนในแต่ละครั้ง
```js run
let promise = new Promise(function(resolve, reject) {
  setTimeout(() => resolve(1), 1000);
});

promise.then(function(result) {
  alert(result); // 1
  return result * 2;
});

promise.then(function(result) {
  alert(result); // 1
  return result * 2;
});

promise.then(function(result) {
  alert(result); // 1
  return result * 2;
});
```

คราวนี้เราเพิ่ม handler หลายตัวให้ `promise` ตัวเดียวกัน แต่ละตัวทำงานแยกกันและไม่ได้ส่งผลลัพธ์ต่อให้กัน

ลองเทียบภาพนี้กับภาพที่ต่อ promise เป็นสายข้างต้น

![|alt="จาก promise ตัวเดียวที่ให้ค่า 1 มีลูกศรแยกไปยัง .then ทั้งสามตัวโดยตรง ทุกตัวจึงได้รับ 1 เหมือนกัน"](promise-then-many.svg)

handler ของ `.then` ทั้งสามตัวได้รับผลลัพธ์จาก `promise` ตัวเดียวกัน ถึงแต่ละตัวจะคืนค่า `result * 2` แต่ `alert` ก็แสดง `1` ทั้งสามครั้ง

เวลานำไปใช้จริง เรามักต่อ promise เป็นสายมากกว่าที่จะเพิ่ม handler หลายตัวให้ promise ตัวเดียว

## เมื่อ handler คืนค่าเป็น promise

นอกจากจะคืนค่าธรรมดาแล้ว handler ใน `.then(handler)` ยังสร้างและคืนค่าเป็น promise ได้ด้วย

เมื่อทำแบบนี้ ขั้นถัดไปจะรอจนกว่า promise ที่ handler คืนมาจะรู้ผล (settled) แล้วจึงรับผลนั้นไปใช้ต่อ

ลองดูว่าจะเกิดอะไรขึ้นถ้าเรารอ 1 วินาทีก่อนคูณสองแต่ละครั้ง

```js run
new Promise(function(resolve, reject) {

  setTimeout(() => resolve(1), 1000);

}).then(function(result) {

  alert(result); // 1

*!*
  return new Promise((resolve, reject) => { // (*)
    setTimeout(() => resolve(result * 2), 1000);
  });
*/!*

}).then(function(result) { // (**)

  alert(result); // 2

  return new Promise((resolve, reject) => {
    setTimeout(() => resolve(result * 2), 1000);
  });

}).then(function(result) {

  alert(result); // 4

});
```

handler ของ `.then` ตัวแรกแสดง `1` แล้วคืนค่าเป็น promise ที่สร้างขึ้นตรง `(*)` เมื่อผ่านไปอีก 1 วินาที คอลแบ็ก (callback) ที่ส่งให้ `setTimeout` จะเรียก `resolve(result * 2)` ผลลัพธ์ของ promise นี้จึงเป็น `2`

handler ของ `.then` ตัวที่สองตรง `(**)` ได้รับค่า `2` มาแสดง แล้วทำแบบเดียวกัน พอผ่านไปอีก 1 วินาที handler ตัวสุดท้ายจึงได้รับค่า `4`

เราจึงยังเห็น `alert` แสดง `1` → `2` → `4` เหมือนตัวอย่างแรก แต่คราวนี้มีช่วงรอ 1 วินาทีระหว่างแต่ละครั้ง

การให้ handler คืนค่าเป็น promise ทำให้เราต่องานแบบ asynchronous หลายงานเข้าด้วยกันได้ตามลำดับ

## โหลดสคริปต์ทีละไฟล์ด้วย loadScript

ลองใช้ [`loadScript` แบบที่คืนค่าเป็น promise](info:promise-basics#loadscript) จากบทที่แล้วมาโหลดสคริปต์ทีละไฟล์กัน

```js run
loadScript("/article/promise-chaining/one.js")
  .then(function(script) {
    return loadScript("/article/promise-chaining/two.js");
  })
  .then(function(script) {
    return loadScript("/article/promise-chaining/three.js");
  })
  .then(function(script) {
    // ใช้ฟังก์ชันที่ประกาศไว้ใน script
    // เพื่อพิสูจน์ว่าโหลดสำเร็จจริงๆ
    one();
    two();
    three();
  });
```

เราใช้ arrow function เขียนให้สั้นลงได้อีก

```js run
loadScript("/article/promise-chaining/one.js")
  .then(script => loadScript("/article/promise-chaining/two.js"))
  .then(script => loadScript("/article/promise-chaining/three.js"))
  .then(script => {
    // script ทุกไฟล์โหลดแล้ว เรียกใช้ฟังก์ชันได้เลย
    one();
    two();
    three();
  });
```

ทุกครั้งที่เรียก `loadScript` เราจะได้ promise กลับมา เมื่อโหลดสคริปต์สำเร็จ handler ของ `.then` ขั้นถัดไปจึงเริ่มทำงาน เราเลยโหลด `one.js`, `two.js` และ `three.js` ได้ตามลำดับ แล้วค่อยเรียก `one()`, `two()` และ `three()` เมื่อโหลดครบทุกไฟล์

เรายังเพิ่มงานแบบ asynchronous ต่อท้ายได้อีกเรื่อย ๆ สังเกตว่าแต่ละขั้นที่เพิ่มเข้ามาทำให้โค้ดยาวลงด้านล่าง โดยไม่ต้องเยื้องเข้าไปทางขวาทีละชั้นจนเกิดปัญหา “pyramid of doom” เหมือนตอนที่ซ้อนคอลแบ็ก

อีกวิธีหนึ่งคือเขียน `.then` ต่อท้าย `loadScript` แต่ละครั้งโดยตรง แล้วเริ่มโหลดไฟล์ถัดไปข้างใน handler อย่างนี้

```js run
loadScript("/article/promise-chaining/one.js").then(script1 => {
  loadScript("/article/promise-chaining/two.js").then(script2 => {
    loadScript("/article/promise-chaining/three.js").then(script3 => {
      // ฟังก์ชันนี้เข้าถึงตัวแปร script1, script2, script3 ได้ทั้งหมด
      one();
      two();
      three();
    });
  });
});
```

โค้ดนี้ยังโหลดสคริปต์ทั้งสามไฟล์ตามลำดับเดิม แต่เราต้องเยื้องโค้ดไปทางขวามากขึ้นเรื่อย ๆ จึงเจอปัญหาเดิมเหมือนตอนใช้คอลแบ็ก

คนที่เพิ่งเริ่มใช้ promise และยังไม่รู้วิธีต่อ promise เป็นสายอาจเขียนแบบนี้ แต่โดยทั่วไปเรานิยมต่อเป็นสายมากกว่า

บางครั้งการเขียน `.then` ซ้อนกันก็มีประโยชน์ เพราะฟังก์ชันชั้นในเข้าถึงตัวแปร (variable) ในสโคป (scope) ชั้นนอกได้

เช่น ในตัวอย่างข้างต้น คอลแบ็กชั้นในสุดเข้าถึงได้ทั้ง `script1`, `script2` และ `script3` แต่กรณีที่เราต้องใช้ตัวแปรจากทุกชั้นแบบนี้พบไม่บ่อยนัก

````smart header="ออบเจ็กต์ (object) ที่เรียกว่า thenable"
ถ้า handler คืนค่าเป็นออบเจ็กต์ที่มีเมธอด (method) `.then` ให้เรียกใช้ JavaScript ก็จะจัดการกับออบเจ็กต์นั้นเหมือนกับ promise เราเรียกออบเจ็กต์แบบนี้ว่า *thenable*

วิธีนี้เปิดโอกาสให้ผู้เขียนไลบรารี (library) สร้างออบเจ็กต์ของตัวเองที่มีเมธอดเพิ่มเติมได้ ขอแค่มีเมธอด `.then` ตามรูปแบบที่กำหนด ก็ใช้ร่วมกับ promise ของ JavaScript ได้

ลองดูตัวอย่างของ thenable

```js run
class Thenable {
  constructor(num) {
    this.num = num;
  }
  then(resolve, reject) {
    alert(resolve); // function() { native code }
    // resolve ด้วย this.num*2 หลังจาก 1 วินาที
    setTimeout(() => resolve(this.num * 2), 1000); // (**)
  }
}

new Promise(resolve => resolve(1))
  .then(result => {
*!*
    return new Thenable(result); // (*)
*/!*
  })
  .then(alert); // แสดง 2 หลังจาก 1000ms
```

JavaScript ตรวจออบเจ็กต์ที่ handler คืนมาที่บรรทัด `(*)` ถ้ามีเมธอดชื่อ `then` ที่เรียกได้ ก็จะเรียกเมธอดนั้นโดยส่งฟังก์ชัน `resolve` กับ `reject` ที่ JavaScript เตรียมไว้ให้เป็นอาร์กิวเมนต์ (argument) เหมือนตอนเรียก executor แล้วรอให้มีการเรียกฟังก์ชันตัวใดตัวหนึ่ง

ในตัวอย่างนี้ `this.num` มีค่าเป็น `1` เมื่อผ่านไป 1 วินาที โค้ดตรง `(**)` จึงเรียก `resolve(2)` ทำให้ `.then(alert)` รับค่า `2` ไปแสดง

เราจึงนำออบเจ็กต์ที่สร้างเองมาต่อเข้ากับสายของ promise ได้โดยไม่ต้องสืบทอด (inherit) จาก `Promise`
````


## ใช้ fetch โหลดข้อมูลผู้ใช้

เวลาเขียนโค้ดฝั่งหน้าเว็บ (frontend) เรามักใช้ promise กับการส่งคำขอผ่านเครือข่าย (network request) ลองดูตัวอย่างที่มีหลายขั้นตอนขึ้นอีกหน่อย

เราจะใช้ [`fetch` สำหรับขอข้อมูล](info:fetch) เพื่อโหลดข้อมูลผู้ใช้จากเซิร์ฟเวอร์ (server) เรา[กำหนดตัวเลือก (option) ต่าง ๆ ให้ `fetch` ได้](info:fetch) แต่ถ้าต้องการระบุแค่ URL ก็เขียนได้แบบนี้

```js
let promise = fetch(url);
```

`fetch(url)` ส่งคำขอไปยัง `url` ที่ระบุ แล้วคืนค่าเป็น promise

เมื่อเบราว์เซอร์ (browser) ได้รับส่วนหัวของการตอบกลับ (response headers) จากเซิร์ฟเวอร์ promise นี้ก็จะสำเร็จโดยมีออบเจ็กต์ `Response` เป็นผลลัพธ์ *โดยไม่ต้องรอให้ดาวน์โหลดเนื้อหาทั้งหมดก่อน*

ถ้าต้องการอ่านเนื้อหาทั้งหมดเป็นข้อความ ให้เรียก `response.text()` เมธอดนี้จะคืนค่าเป็น promise อีกตัว เมื่อโหลดเนื้อหาครบแล้วเราจึงจะได้ข้อความทั้งหมดเป็นผลลัพธ์

ตัวอย่างนี้ขอไฟล์ `user.json` จากเซิร์ฟเวอร์ แล้วแสดงเนื้อหาทั้งไฟล์เป็นข้อความ

```js run
fetch('/article/promise-chaining/user.json')
  // .then ด้านล่างทำงานเมื่อ server ตอบกลับ
  .then(function(response) {
    // response.text() คืนค่าเป็น promise ใหม่ที่ resolve ด้วย text ทั้งหมด
    // เมื่อโหลดเสร็จ
    return response.text();
  })
  .then(function(text) {
    // ...นี่คือเนื้อหาของไฟล์บน server
    alert(text); // {"name": "iliakan", "isAdmin": true}
  });
```

ออบเจ็กต์ `response` ที่ได้จาก `fetch` ยังมีเมธอด `response.json()` ที่อ่านเนื้อหาในรูป JSON แล้วแปลงเป็นค่าที่ใช้ใน JavaScript ได้ ในกรณีนี้เราจะได้ออบเจ็กต์ที่มีข้อมูลผู้ใช้ จึงอ่านชื่อจาก `user.name` ได้เลย

ลองเปลี่ยนมาใช้ `response.json()` แล้วเขียนด้วย arrow function ให้กระชับขึ้น

```js run
// เหมือนด้านบน แต่ response.json() parse เป็น JSON ให้เลย
fetch('/article/promise-chaining/user.json')
  .then(response => response.json())
  .then(user => alert(user.name)); // iliakan, ได้ชื่อ user แล้ว
```

พอได้ชื่อผู้ใช้แล้ว เราจะนำไปทำอะไรต่อได้บ้าง?

ลองส่งคำขออีกครั้ง คราวนี้ใช้ชื่อที่ได้มาขอข้อมูลผู้ใช้จาก GitHub แล้วแสดงรูปประจำตัว (avatar) ของผู้ใช้คนนั้น

```js run
// Request user.json
fetch('/article/promise-chaining/user.json')
  // โหลดเป็น json
  .then(response => response.json())
  // Request ไปที่ GitHub
  .then(user => fetch(`https://api.github.com/users/${user.name}`))
  // โหลด response เป็น json
  .then(response => response.json())
  // แสดงรูป avatar (githubUser.avatar_url) นาน 3 วินาที (อาจเพิ่ม animation ด้วย)
  .then(githubUser => {
    let img = document.createElement('img');
    img.src = githubUser.avatar_url;
    img.className = "promise-avatar-example";
    document.body.append(img);

    setTimeout(() => img.remove(), 3000); // (*)
  });
```

โค้ดนี้แสดงรูปประจำตัวได้ตามต้องการ ลองอ่านคำอธิบายแต่ละขั้นในโค้ดดู แล้วสังเกตจุดหนึ่งที่คนเพิ่งเริ่มใช้ promise มักมองข้าม

ที่บรรทัด `(*)` เราตั้งเวลาให้เอารูปออกเมื่อครบ 3 วินาที สมมติว่าอยากแสดงแบบฟอร์ม (form) แก้ไขข้อมูลผู้ใช้ *หลังจาก* เอารูปออกแล้ว จะทำอย่างไร? ตอนนี้ถ้าเราต่อ `.then` เข้าไป ขั้นถัดไปจะไม่รู้ว่าต้องรอให้เอารูปออกก่อน

ถ้าอยากให้ขั้นถัดไปรอ เราต้องให้ handler ที่แสดงรูปคืนค่าเป็น promise ที่จะสำเร็จเมื่อเอารูปออกแล้ว

ลองแก้แบบนี้

```js run
fetch('/article/promise-chaining/user.json')
  .then(response => response.json())
  .then(user => fetch(`https://api.github.com/users/${user.name}`))
  .then(response => response.json())
*!*
  .then(githubUser => new Promise(function(resolve, reject) { // (*)
*/!*
    let img = document.createElement('img');
    img.src = githubUser.avatar_url;
    img.className = "promise-avatar-example";
    document.body.append(img);

    setTimeout(() => {
      img.remove();
*!*
      resolve(githubUser); // (**)
*/!*
    }, 3000);
  }))
  // ทำงานหลังจาก 3 วินาที
  .then(githubUser => alert(`Finished showing ${githubUser.name}`));
```

ตอนนี้ handler ของ `.then` ที่บรรทัด `(*)` คืนค่าเป็น promise ตัวใหม่ เมื่อครบ 3 วินาที คอลแบ็กที่ส่งให้ `setTimeout` จะเอารูปออกด้วย `img.remove()` แล้วเรียก `resolve(githubUser)` ตรง `(**)` ตอนนั้นเองที่ promise นี้สำเร็จ

handler ของ `.then` ขั้นถัดไปจึงได้รับ `githubUser` และแสดงข้อความหลังจากเอารูปออกแล้ว

เมื่อเขียนฟังก์ชันที่ทำงานแบบ asynchronous ควรให้ฟังก์ชันนั้นคืนค่าเป็น promise เสมอ เราจะได้กำหนดว่าจะทำอะไรต่อเมื่องานเสร็จ ถึงตอนนี้จะยังไม่มีขั้นถัดไป เราก็อาจอยากเพิ่มในภายหลัง

สุดท้าย เราแยกโค้ดแต่ละส่วนเป็นฟังก์ชันเพื่อนำกลับมาใช้ซ้ำได้

```js run
function loadJson(url) {
  return fetch(url)
    .then(response => response.json());
}

function loadGithubUser(name) {
  return loadJson(`https://api.github.com/users/${name}`);
}

function showAvatar(githubUser) {
  return new Promise(function(resolve, reject) {
    let img = document.createElement('img');
    img.src = githubUser.avatar_url;
    img.className = "promise-avatar-example";
    document.body.append(img);

    setTimeout(() => {
      img.remove();
      resolve(githubUser);
    }, 3000);
  });
}

// ใช้งาน:
loadJson('/article/promise-chaining/user.json')
  .then(user => loadGithubUser(user.name))
  .then(showAvatar)
  .then(githubUser => alert(`Finished showing ${githubUser.name}`));
  // ...
```

## สรุปการต่อ promise

ถ้า handler ของ `.then`, `.catch` หรือ `.finally` คืนค่าเป็น promise ขั้นถัดไปจะรอจนกว่า promise นั้นจะรู้ผล สำหรับ `.then` และ `.catch` ผลลัพธ์หรือข้อผิดพลาด (error) ของ promise นั้นจะส่งต่อไปตามสาย

ส่วน `.finally` ถ้า promise ที่ handler คืนมาสำเร็จ ขั้นถัดไปจะได้รับผลเดิมจากขั้นก่อน `.finally` แต่ถ้า promise ที่ handler คืนมาล้มเหลว ขั้นถัดไปจะได้รับข้อผิดพลาดใหม่นั้นแทน

ภาพนี้สรุปว่า promise ตัวใหม่ที่ได้จาก `.then(handler)` จะมีผลเป็นอย่างไร ขึ้นอยู่กับว่า handler จบการทำงานแบบไหน

![|alt="เมื่อเรียก .then จะได้ promise ใหม่ที่เริ่มจาก pending ถ้า handler คืนค่าธรรมดา promise ใหม่จะเป็น fulfilled ด้วยค่านั้น ถ้าโยนข้อผิดพลาดจะเป็น rejected ด้วยข้อผิดพลาดนั้น ถ้าคืน promise อีกตัวจะรอและรับผลตาม promise ตัวนั้น"](promise-handler-variants.svg)
