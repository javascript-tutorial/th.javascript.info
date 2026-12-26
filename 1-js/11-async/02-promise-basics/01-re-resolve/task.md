
# เรียก resolve ซ้ำกับ promise เดิมได้ไหม?


เมื่อรันโค้ด (code) นี้ `alert` จะแสดงอะไรบ้าง?

```js
let promise = new Promise(function(resolve, reject) {
  resolve(1);

  setTimeout(() => resolve(2), 1000);
});

promise.then(alert);
```
