เราวัดความกว้างของแถบเลื่อน (scrollbar) ได้โดยสร้างองค์ประกอบ (element) ที่มีแถบเลื่อน แต่ไม่มีเส้นขอบ (border) และไม่มีระยะขอบด้านใน (padding)

เมื่อนำความกว้างทั้งหมด `offsetWidth` มาลบด้วยความกว้างด้านใน `clientWidth` ผลต่างที่ได้ก็คือความกว้างที่เบราว์เซอร์ (browser) กันไว้ให้แถบเลื่อนพอดี ตัวอย่างนี้เก็บผลต่างไว้ในตัวแปร (variable) `scrollWidth` แล้วใช้ `alert` แสดงค่า

```js run
// สร้าง div ที่มีแถบเลื่อนแนวตั้ง
let div = document.createElement('div');

div.style.overflowY = 'scroll';
div.style.width = '50px';
div.style.height = '50px';

// ต้องแทรกลงในเอกสาร (document) ก่อน มิฉะนั้นจะวัดขนาดได้ 0
document.body.append(div);
let scrollWidth = div.offsetWidth - div.clientWidth;

div.remove();

alert(scrollWidth);
```
