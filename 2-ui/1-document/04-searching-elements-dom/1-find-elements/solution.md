เราค้นหาองค์ประกอบ (element) ที่โจทย์ถามได้หลายวิธี

ลองดูตัวอย่างต่อไปนี้

```js
// 1. ตารางที่มี `id="age-table"`
let table = document.getElementById('age-table')

// 2. label ทุกตัวในตารางนั้น
table.getElementsByTagName('label')
// หรือ
document.querySelectorAll('#age-table label')

// 3. td ตัวแรกในตารางนั้น (มีคำว่า "Age")
table.rows[0].cells[0]
// หรือ
table.getElementsByTagName('td')[0]
// หรือ
table.querySelector('td')

// 4. ฟอร์ม (form) ที่มีชื่อว่า "search"
// ในหน้านี้ทั้ง form และ input มี name="search" แต่ form อยู่ก่อน จึงเลือกตัวแรกได้
let form = document.getElementsByName('search')[0]
// หรือระบุให้หาจาก form โดยเฉพาะ
document.querySelector('form[name="search"]')

// 5. input ตัวแรกในฟอร์มนั้น
form.getElementsByTagName('input')[0]
// หรือ
form.querySelector('input')

// 6. input ตัวสุดท้ายในฟอร์มนั้น
let inputs = form.querySelectorAll('input') // หา input ทั้งหมดในฟอร์ม
inputs[inputs.length-1] // เลือกตัวสุดท้าย
```
