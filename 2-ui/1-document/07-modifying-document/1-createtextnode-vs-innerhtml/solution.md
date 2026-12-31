คำตอบคือ **ข้อ 1 และ 3**

ทั้งสองคำสั่ง (statement) ใส่ค่าของ `text` ลงใน `elem` เป็นข้อความ ถ้าในสตริง (string) มีแท็ก (tag) เราก็จะเห็นแท็กตามที่เขียนไว้ ส่วน `innerHTML` ในข้อ 2 จะตีความแท็กเป็น HTML

ลองดูผลของทั้งสามวิธีเมื่อ `text` มีค่าเป็น `'<b>text</b>'`

```html run height=80
<div id="elem1"></div>
<div id="elem2"></div>
<div id="elem3"></div>
<script>
  let text = '<b>text</b>';

  elem1.append(document.createTextNode(text));
  elem2.innerHTML = text;
  elem3.textContent = text;
</script>
```
