
ลองดูว่า `document` เป็นออบเจ็กต์ (object) ของคลาส (class) ไหน โดยให้ `alert` แสดงตัว `document` เอง

```js run
alert(document); // [object HTMLDocument]
```

หรือดูจากชื่อคอนสตรักเตอร์ (constructor) โดยตรง

```js run
alert(document.constructor.name); // HTMLDocument
```

จากผลที่แสดงในตัวอย่างนี้ `document` เป็นอินสแตนซ์ (instance) ของคลาส `HTMLDocument`

แล้วคลาสนี้อยู่ตรงไหนในลำดับชั้น (hierarchy) ของ DOM?

จะเปิดดูข้อกำหนด (specification) ของ DOM ก็ได้ แต่ในกรณีนี้ลองสำรวจเองจะเห็นคำตอบเร็วกว่า

ลองใช้ `__proto__` ไล่ขึ้นไปตามสายโซ่โปรโตไทป์ (prototype chain)

อย่างที่เราเรียนกันมา เมธอด (method) ของคลาสอยู่ใน `prototype` ของคอนสตรักเตอร์ เช่น `HTMLDocument.prototype` เป็นจุดที่เราเข้าถึงเมธอดสำหรับจัดการเอกสาร (document) ได้

ใน `prototype` ยังมี `constructor` ที่อ้างกลับไปยังฟังก์ชัน (function) คอนสตรักเตอร์ด้วย

```js run
alert(HTMLDocument.prototype.constructor === HTMLDocument); // true
```

เราใช้ `constructor.name` อ่านชื่อคลาสเป็นสตริง (string) ได้ ลองทำแบบนี้กับโปรโตไทป์แต่ละระดับของ `document` จนถึง `Node`

```js run
alert(HTMLDocument.prototype.constructor.name); // HTMLDocument
alert(HTMLDocument.prototype.__proto__.constructor.name); // Document
alert(HTMLDocument.prototype.__proto__.__proto__.constructor.name); // Node
```

ตามผลในตัวอย่าง เราไล่จาก `HTMLDocument` ขึ้นไปพบ `Document` แล้วจึงถึง `Node` ดังนั้น `document` จึงสืบทอด (inherit) จาก `Node` โดยไม่ผ่าน `Element` หรือ `HTMLElement`

อีกวิธีหนึ่งคือใช้ `console.dir(document)` แล้วกางดูโปรโตไทป์แต่ละชั้นในคอนโซล (console) เช่นเดียวกับที่เราไล่ดูผ่าน `__proto__` เราจะเห็นชื่อคลาสที่ได้จาก `constructor` ของแต่ละชั้น
