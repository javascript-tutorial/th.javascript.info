importance: 5

---

# สร้าง FormatError จาก SyntaxError

ให้สร้างคลาส (class) `FormatError` ที่สืบทอด (inherit) จากคลาส `SyntaxError` ที่ JavaScript มีให้

ออบเจ็กต์ (object) ที่สร้างจาก `FormatError` ต้องมีพร็อพเพอร์ตี้ (property) `message`, `name` และ `stack`

ลองตรวจผลด้วยตัวอย่างนี้

```js
let err = new FormatError("formatting error");

alert( err.message ); // formatting error
alert( err.name ); // FormatError
alert( err.stack ); // stack

alert( err instanceof FormatError ); // true
alert( err instanceof SyntaxError ); // true (เพราะสืบทอดจาก SyntaxError)
```
