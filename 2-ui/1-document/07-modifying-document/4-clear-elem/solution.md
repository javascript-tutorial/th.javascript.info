
ก่อนอื่นลองดูวิธีที่*ใช้ไม่ได้* กันก่อน

```js
function clear(elem) {
  for (let i=0; i < elem.childNodes.length; i++) {
      elem.childNodes[i].remove();
  }
}
```

ลูป (loop) นี้ลบโหนด (node) ได้ไม่ครบ เพราะคอลเลกชัน (collection) `elem.childNodes` เปลี่ยนตามโหนดที่มีอยู่จริง พอเรียก `remove()` ลบโหนดที่ดัชนี (index) `0` โหนดถัดไปก็เลื่อนมาอยู่ที่ดัชนี `0` แทน แต่รอบต่อไป `i` เพิ่มเป็น `1` แล้ว เราจึงข้ามโหนดที่เพิ่งเลื่อนมา

ถ้าใช้ลูป `for..of` วนลบโหนดใน `elem.childNodes` โดยตรง ก็จะข้ามบางโหนดเหมือนกัน

วิธีหนึ่งที่ใช้ได้คือลบโหนดลูก (child node) ตัวแรกซ้ำไปเรื่อย ๆ จนไม่เหลือโหนดลูกอีก

```js
function clear(elem) {
  while (elem.firstChild) {
    elem.firstChild.remove();
  }
}
```

หรือจะเขียนให้สั้นลงโดยกำหนด `innerHTML` เป็นสตริงว่าง (empty string) ก็ได้ผลเหมือนกัน

```js
function clear(elem) {
  elem.innerHTML = '';
}
```
