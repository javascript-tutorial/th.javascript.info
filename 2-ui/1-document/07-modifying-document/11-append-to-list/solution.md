
เมื่อเรามี HTML ที่ต้องการแทรกลงในตำแหน่งที่กำหนด เมธอด (method) `insertAdjacentHTML` เหมาะกับงานนี้
  
ในที่นี้เราใช้ `'afterend'` เพื่อแทรกทั้งสองรายการต่อจาก `one` ทันที

```js
one.insertAdjacentHTML('afterend', '<li>2</li><li>3</li>');
```
