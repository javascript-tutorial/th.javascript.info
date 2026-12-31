
ก่อนอื่นเราต้องหาลิงก์ (link) ภายนอกทั้งหมด

ลองดูสองวิธีต่อไปนี้

วิธีแรก ใช้ `document.querySelectorAll('a')` หา `<a>` ทั้งหมด แล้วคัดเฉพาะลิงก์ที่ตรงตามเงื่อนไข

```js
let links = document.querySelectorAll('a');

for (let link of links) {
*!*
  let href = link.getAttribute('href');
*/!*
  if (!href) continue; // ข้ามไปถ้าไม่มี href หรือค่าว่าง

  if (!href.includes('://')) continue; // ข้ามไปถ้าไม่มี ://

  if (href.startsWith('http://internal.com')) continue; // ข้ามลิงก์ภายใน

  link.style.color = 'orange';
}
```

สังเกตว่าเราใช้ `link.getAttribute('href')` เพราะต้องการตรวจค่าแอตทริบิวต์ (attribute) ตามที่เขียนไว้ใน HTML ถ้าใช้พร็อพเพอร์ตี้ (property) `link.href` ที่อยู่แบบสัมพัทธ์ (relative URL) จะกลายเป็น URL แบบเต็ม (absolute URL) ทำให้เราคัดลิงก์ผิดได้

อีกวิธีที่เขียนได้สั้นกว่าคือใส่เงื่อนไขลงในตัวเลือก CSS (CSS selector) เลย

```js
// หาทุกลิงก์ที่มี :// อยู่ใน href
// โดยที่ href ไม่ได้ขึ้นต้นด้วย http://internal.com
let selector = 'a[href*="://"]:not([href^="http://internal.com"])';
let links = document.querySelectorAll(selector);

links.forEach(link => link.style.color = 'orange');
```
