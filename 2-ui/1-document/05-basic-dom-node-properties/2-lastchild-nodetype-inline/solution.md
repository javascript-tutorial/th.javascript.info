จุดที่ต้องสังเกตคือจังหวะที่สคริปต์ (script) ทำงาน

ตอนที่เบราว์เซอร์ (browser) รันสคริปต์นี้ โหนดลูก (child node) ตัวสุดท้ายของ `<body>` ก็คือ `<script>` เอง เพราะเบราว์เซอร์ยังไม่ได้สร้างโหนดจากส่วนที่อยู่หลัง `</script>`

ดังนั้น `alert` จึงแสดง `1` ซึ่งเป็นค่า `nodeType` ของโหนดองค์ประกอบ (element node)

```html run height=60
<html>

<body>
  <script>
    alert(document.body.lastChild.nodeType);
  </script>
</body>

</html>
```
