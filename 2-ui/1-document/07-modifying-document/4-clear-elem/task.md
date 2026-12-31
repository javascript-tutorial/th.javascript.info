importance: 5

---

# ล้างเนื้อหาขององค์ประกอบ (element)

สร้างฟังก์ชัน (function) `clear(elem)` ที่ลบทุกอย่างภายใน `elem` ออก โดยยังเก็บตัว `elem` ไว้

```html run height=60
<ol id="elem">
  <li>Hello</li>
  <li>World</li>
</ol>

<script>
  function clear(elem) { /* เขียนโค้ด (code) ตรงนี้ */ }

  clear(elem); // ล้างรายการทั้งหมด
</script>
```
