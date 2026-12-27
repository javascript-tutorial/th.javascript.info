
```js run
let array = [1, 2, 3];

array = new Proxy(array, {
  get(target, prop, receiver) {
    if (prop < 0) {
      // แม้จะระบุดัชนี (index) เป็นตัวเลข (number) อย่าง arr[1]
      // ค่าของ prop ก็ยังเป็นสตริง (string) จึงต้องแปลงเป็นตัวเลขก่อนบวก
      prop = +prop + target.length;
    }
    return Reflect.get(target, prop, receiver);
  }
});


alert(array[-1]); // 3
alert(array[-2]); // 2
```
