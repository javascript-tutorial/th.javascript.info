importance: 5

---

# แสดงกล่องข้อความกำกับ (note) ข้างองค์ประกอบ (element)

สร้างฟังก์ชัน (function) `positionAt(anchor, position, elem)` เพื่อวาง `elem` ไว้ใกล้กับองค์ประกอบอ้างอิง `anchor` ตามตำแหน่งที่ระบุใน `position`

`position` ต้องเป็นสตริง (string) ที่มีค่าใดค่าหนึ่งในสามค่านี้
- `"top"` วาง `elem` ชิดด้านบนของ `anchor`
- `"right"` วาง `elem` ชิดด้านขวาของ `anchor`
- `"bottom"` วาง `elem` ชิดด้านล่างของ `anchor`

ในโค้ด (code) เริ่มต้นของโจทย์มีฟังก์ชัน `showNote(anchor, position, html)` ให้แล้ว ฟังก์ชันนี้สร้างกล่องข้อความกำกับที่มีเนื้อหาตาม `html` แล้วเรียก `positionAt` เพื่อวางกล่องไว้ด้านนอกของ `anchor` ตามตำแหน่งที่กำหนด

ตัวอย่างการวางกล่องข้อความกำกับทั้งสามตำแหน่ง

[iframe src="solution" height="350" border="1" link]
