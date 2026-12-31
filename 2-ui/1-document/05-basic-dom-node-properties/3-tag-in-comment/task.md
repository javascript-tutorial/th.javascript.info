importance: 3

---

# ชื่อแท็ก (tag) ในคอมเมนต์ (comment)

ถ้ารันโค้ด (code) นี้ใน `<body>` จะแสดงอะไร?

```html
<script>
  let body = document.body;

  body.innerHTML = "<!--" + body.tagName + "-->";

  alert( body.firstChild.data ); // จะแสดงอะไร?
</script>
```
