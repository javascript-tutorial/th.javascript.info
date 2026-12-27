importance: 3

---

# อธิบายค่าของ this

โค้ด (code) ต่อไปนี้ตั้งใจจะเรียกเมธอด (method) `obj.go()` สี่ครั้งติดกัน

ทำไมการเรียกแบบ `(1)` และ `(2)` จึงแสดงค่า `this` ต่างจากแบบ `(3)` และ `(4)`?

```js run no-beautify
let obj, method;

obj = {
  go: function() { alert(this); }
};

obj.go();               // (1) [object Object]

(obj.go)();             // (2) [object Object]

(method = obj.go)();    // (3) undefined

(obj.go || obj.stop)(); // (4) undefined
```

