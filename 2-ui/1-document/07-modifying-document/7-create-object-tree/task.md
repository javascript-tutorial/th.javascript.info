importance: 5

---

# สร้างโครงสร้างต้นไม้ (tree) จากออบเจ็กต์ (object)

เขียนฟังก์ชัน (function) `createTree` ที่รับออบเจ็กต์ซึ่งมีออบเจ็กต์ย่อยซ้อนกันอยู่ แล้วสร้างรายการ `ul/li` ซ้อนกันตามโครงสร้างนั้น

ตัวอย่างข้อมูลที่ใช้

```js
let data = {
  "Fish": {
    "trout": {},
    "salmon": {}
  },

  "Tree": {
    "Huge": {
      "sequoia": {},
      "oak": {}
    },
    "Flowering": {
      "apple tree": {},
      "magnolia": {}
    }
  }
};
```

เรียกฟังก์ชันในรูปแบบนี้

```js
let container = document.getElementById('container');
*!*
createTree(container, data); // สร้างต้นไม้ไว้ใน container
*/!*
```

เมื่อสร้างเสร็จแล้ว โครงสร้างต้นไม้ควรมีหน้าตาดังนี้

[iframe border=1 src="build-tree-dom"]

เลือกทำได้สองวิธี

1. สร้าง HTML สำหรับโครงสร้างต้นไม้ แล้วนำไปกำหนดให้ `container.innerHTML`
2. สร้างโหนด (node) ของต้นไม้แล้วใช้เมธอด (method) ของ DOM เพิ่มโหนดเข้าไป

ถ้าทำได้ ลองเขียนทั้งสองวิธีดู

อย่าสร้างองค์ประกอบ (element) เกินความจำเป็น เช่น โหนดใบ (leaf) ที่ไม่มีรายการย่อยไม่ควรมี `<ul></ul>` ว่างอยู่ข้างใน
