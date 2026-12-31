คำตอบคือ **`BODY`**

```html run
<script>
  let body = document.body;

  body.innerHTML = "<!--" + body.tagName + "-->";

  alert( body.firstChild.data ); // BODY
</script>
```

ลองไล่ดูทีละขั้นว่าเกิดอะไรขึ้น

1. เราแทนที่เนื้อหาใน `<body>` ด้วยคอมเมนต์ (comment) ในเอกสาร (document) HTML นี้ `body.tagName` ให้ชื่อแท็ก (tag) เป็นตัวพิมพ์ใหญ่ `"BODY"` จึงได้คอมเมนต์ `<!--BODY-->`
2. ตอนนี้คอมเมนต์เป็นโหนดลูก (child node) เพียงตัวเดียวของ `<body>` เราจึงเข้าถึงได้ทาง `body.firstChild`
3. พร็อพเพอร์ตี้ (property) `data` ของคอมเมนต์เก็บข้อความที่อยู่ระหว่าง `<!--` กับ `-->` ซึ่งในที่นี้คือ `"BODY"`
