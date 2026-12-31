importance: 5

---

# เปรียบเทียบ createTextNode, innerHTML และ textContent

เรามีองค์ประกอบ (element) ว่างชื่อ `elem` ใน DOM และมีสตริง (string) ชื่อ `text`

จากสามคำสั่ง (statement) ต่อไปนี้ คำสั่งใดบ้างที่แสดงค่าของ `text` ใน `elem` ได้เหมือนกันทุกประการ?

1. `elem.append(document.createTextNode(text))`
2. `elem.innerHTML = text`
3. `elem.textContent = text`
