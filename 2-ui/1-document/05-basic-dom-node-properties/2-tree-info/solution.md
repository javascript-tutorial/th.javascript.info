เริ่มจากเขียนลูป (loop) เพื่อไล่ดู `<li>` ทีละตัว

```js
for (let li of document.querySelectorAll('li')) {
  ...
}
```

ในแต่ละรอบ เราต้องอ่านข้อความของ `li` ตัวที่กำลังพิจารณา

ในเอกสาร (document) นี้ โหนดลูก (child node) ตัวแรกของ `li` เป็นโหนดข้อความ (text node) เราจึงอ่านชื่อรายการได้จาก `li.firstChild.data` โดยไม่ติดข้อความจากรายการย่อย

```js
for (let li of document.querySelectorAll('li')) {
  let title = li.firstChild.data;

  // title คือข้อความใน <li> ที่อยู่ก่อนโหนดอื่น ๆ
}
```

จากนั้นใช้ `li.getElementsByTagName('li').length` นับจำนวน `li` ที่อยู่ข้างใน วิธีนี้นับลูกหลาน (descendant) ที่เป็น `li` ครบทุกระดับ
