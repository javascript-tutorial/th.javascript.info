importance: 5

---

# วางกล่องข้อความกำกับ (note) ด้านในด้วย position:absolute

ต่อยอดจากโจทย์ <info:task/position-at-absolute> โดยปรับฟังก์ชัน (function) `positionAt(anchor, position, elem)` ให้วาง `elem` ในพื้นที่ด้านในขององค์ประกอบ (element) `anchor` ได้ด้วย

ให้ `position` รับค่าใหม่ดังนี้

- `top-out`, `right-out` และ `bottom-out` ทำงานเหมือนข้อที่แล้ว โดยวาง `elem` ด้านนอกของ `anchor` ชิดขอบบน ขอบขวา หรือขอบล่างตามลำดับ
- `top-in`, `right-in` และ `bottom-in` วาง `elem` ด้านในของ `anchor` ชิดขอบบน ขอบขวา หรือขอบล่างตามลำดับ

ตัวอย่างการเรียกใช้

```js
// แสดงกล่องข้อความกำกับเหนือ blockquote
positionAt(blockquote, "top-out", note);

// แสดงกล่องข้อความกำกับด้านใน blockquote ชิดขอบบน
positionAt(blockquote, "top-in", note);
```

ตัวอย่างผลลัพธ์

[iframe src="solution" height="310" border="1" link]

ให้เริ่มเขียนโค้ด (code) จากเฉลยของโจทย์ <info:task/position-at-absolute>
