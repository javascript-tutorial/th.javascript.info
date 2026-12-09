importance: 5

---

# ทำไม a instanceof B ถึงคืนค่า true?

โค้ดนี้สร้าง `a` ด้วย `new A()` ทั้งที่ไม่ได้ใช้ `B` สร้าง `a` เลย ทำไมตัวดำเนินการ (operator) `instanceof` จึงให้ผลดังที่เห็น?

```js run
function A() {}
function B() {}

A.prototype = B.prototype = {};

let a = new A();

*!*
alert( a instanceof B ); // true
*/!*
```
