importance: 3

---

# เปลี่ยนลิงก์ (link) ภายนอกเป็นสีส้ม

เปลี่ยนสีข้อความของลิงก์ภายนอกทุกลิงก์เป็นสีส้มโดยแก้ไขพร็อพเพอร์ตี้ (property) `style`

ในโจทย์นี้ ให้ถือว่าลิงก์เป็นลิงก์ภายนอกเมื่อค่าแอตทริบิวต์ (attribute) `href` ตรงตามเงื่อนไขทั้งสองข้อ
- มี `://` อยู่ในค่า `href`
- ไม่ได้ขึ้นต้นด้วย `http://internal.com`

ตัวอย่างนี้แสดงวิธีเปลี่ยนสีของ `<a>` เพียงตัวเดียว

```html run
<a name="list">the list</a>
<ul>
  <li><a href="http://google.com">http://google.com</a></li>
  <li><a href="/tutorial">/tutorial.html</a></li>
  <li><a href="local/path">local/path</a></li>
  <li><a href="ftp://ftp.com/my.zip">ftp://ftp.com/my.zip</a></li>
  <li><a href="http://nodejs.org">http://nodejs.org</a></li>
  <li><a href="http://internal.com/test">http://internal.com/test</a></li>
</ul>

<script>
  // เปลี่ยนสีของ <a> ตัวแรก
  let link = document.querySelector('a');
  link.style.color = 'orange';
</script>
```

เมื่อทำเสร็จแล้ว ควรได้ผลดังนี้

[iframe border=1 height=180 src="solution"]
