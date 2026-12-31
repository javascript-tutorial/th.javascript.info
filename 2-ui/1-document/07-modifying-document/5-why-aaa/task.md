importance: 1

---

# ทำไมลบตารางแล้ว "aaa" ยังอยู่?

ในตัวอย่างนี้ `table.remove()` ลบตารางออกจากเอกสาร (document)

แต่ถ้าลองรันดู จะเห็นว่าข้อความ `"aaa"` ยังปรากฏบนหน้าเว็บ

ทำไมจึงเป็นเช่นนั้น?

```html height=100 run
<table id="table">
  aaa
  <tr>
    <td>Test</td>
  </tr>
</table>

<script>
  alert(table); // ได้ตารางตามที่คาดไว้

  table.remove();
  // ทำไมยังเห็น "aaa" ในเอกสาร?
</script>
```
