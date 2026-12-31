libs:
  - d3
  - domtree

---


# ไล่ดูโหนด (node) ใน DOM

เราใช้ DOM จัดการองค์ประกอบ (element) และเนื้อหาข้างในได้ตามต้องการ แต่ก่อนอื่นต้องเข้าถึงออบเจ็กต์ (object) ใน DOM ที่แทนองค์ประกอบนั้นให้ได้ก่อน

จุดเริ่มต้นในการทำงานกับ DOM คือออบเจ็กต์ `document` จากจุดนี้เราไปถึงโหนดใดก็ได้ในเอกสาร (document)

แผนภาพนี้แสดงวิธีไปจากโหนดหนึ่งไปยังโหนดอื่นใน DOM

![|alt="จาก DIV ใช้ parentNode ขึ้นไปหนึ่งระดับ ใช้ previousSibling และ nextSibling ไปยังโหนดข้าง ๆ ใช้ childNodes ดูโหนดทั้งหมดที่อยู่ถัดลงไปหนึ่งระดับ หรือใช้ firstChild และ lastChild ดูตัวแรกและตัวสุดท้าย"](dom-links.svg)

ลองดูทีละส่วนกัน

## โหนดบนสุดของเอกสารอย่าง documentElement และ body

เราเข้าถึงโหนดที่อยู่ใกล้ยอดต้นไม้ได้โดยตรงผ่านพร็อพเพอร์ตี้ (property) ของ `document`

`<html>` = `document.documentElement`
: `document.documentElement` คือองค์ประกอบบนสุดของเอกสาร HTML หรือก็คือโหนดที่แทนแท็ก (tag) `<html>`

`<body>` = `document.body`
: อีกโหนดหนึ่งที่เราใช้บ่อยคือ `<body>` เข้าถึงได้ทาง `document.body`

`<head>` = `document.head`
: เราเข้าถึง `<head>` ได้ทาง `document.head`

````warn header="ระวัง `document.body` อาจเป็น `null`"
สคริปต์ (script) เข้าถึงได้เฉพาะองค์ประกอบที่มีอยู่แล้วตอนที่สคริปต์ทำงาน

ตัวอย่างเช่น ถ้าเบราว์เซอร์ (browser) รันสคริปต์ใน `<head>` ทันทีที่อ่านมาถึง ตอนนั้นเบราว์เซอร์ยังอ่านไปไม่ถึง `<body>` เราจึงยังเข้าถึง `<body>` ผ่าน `document.body` ไม่ได้

ในตัวอย่างด้านล่าง `alert` ครั้งแรกจึงแสดง `From HEAD: null`

```html run
<html>

<head>
  <script>
*!*
    alert( "From HEAD: " + document.body ); // From HEAD: null เพราะยังไม่มี <body>
*/!*
  </script>
</head>

<body>

  <script>
    alert( "From BODY: " + document.body ); // From BODY: [object HTMLBodyElement] ตอนนี้มี <body> แล้ว
  </script>

</body>
</html>
```
````

```smart header="ค่า `null` ใน DOM บอกอะไรเรา"
เวลาเราหาโหนดใน DOM แล้วได้ค่า `null` หมายความว่า “ไม่มีโหนดนั้น”
```

## เข้าถึงลูกด้วย childNodes, firstChild และ lastChild

ต่อจากนี้เราจะใช้สองคำนี้บ่อย ๆ

- **โหนดลูก (child node)** หรือเรียกสั้น ๆ ว่าลูก หมายถึงโหนดที่อยู่ถัดลงไปหนึ่งระดับพอดี เช่น `<head>` และ `<body>` เป็นลูกของ `<html>`
- **โหนดลูกหลาน (descendant)** หมายถึงทุกโหนดที่ซ้อนอยู่ข้างใน ตั้งแต่ลูกโดยตรง ไปจนถึงลูกของลูก และลึกลงไปอีกทุกระดับ

ในตัวอย่างนี้ `<body>` มี `<div>` และ `<ul>` เป็นลูก รวมทั้งโหนดข้อความ (text node) อีกไม่กี่โหนดที่มีแต่ช่องว่างและการขึ้นบรรทัดใหม่

```html run
<html>
<body>
  <div>Begin</div>

  <ul>
    <li>
      <b>Information</b>
    </li>
  </ul>
</body>
</html>
```

ถ้านับลูกหลานของ `<body>` เราจะรวมทุกโหนดที่อยู่ใต้ `<body>` ทั้ง `<div>` และ `<ul>` ที่เป็นลูกโดยตรง ตลอดจน `<li>` ที่เป็นลูกของ `<ul>` และ `<b>` ที่เป็นลูกของ `<li>` ด้วย

**คอลเลกชัน (collection) `childNodes` มีโหนดลูกทุกตัว รวมถึงโหนดข้อความด้วย**

ลองไล่ดูโหนดลูกของ `document.body` ทีละตัว

```html run
<html>
<body>
  <div>Begin</div>

  <ul>
    <li>Information</li>
  </ul>

  <div>End</div>

  <script>
*!*
    for (let i = 0; i < document.body.childNodes.length; i++) {
      alert( document.body.childNodes[i] ); // ลำดับโหนดคือ Text, DIV, Text, UL, ..., SCRIPT
    }
*/!*
  </script>
  ...more stuff...
</body>
</html>
```

สังเกตว่าองค์ประกอบสุดท้ายที่แสดงคือ `<script>` ทั้งที่ยังมีข้อความอยู่ข้างล่างอีก นั่นเพราะตอนที่สคริปต์ทำงาน เบราว์เซอร์ยังอ่านไปไม่ถึงข้อความส่วนนั้น สคริปต์จึงยังมองไม่เห็น

**ถ้าอยากได้ลูกตัวแรกหรือตัวสุดท้าย เราใช้ `firstChild` และ `lastChild` ได้เลย**

ทั้งสองเป็นทางลัด เมื่อ `elem` มีโหนดลูก การเปรียบเทียบทั้งสองบรรทัดนี้จะได้ `true` เสมอ
```js
elem.childNodes[0] === elem.firstChild
elem.childNodes[elem.childNodes.length - 1] === elem.lastChild
```

ถ้าอยากตรวจว่า `elem` มีโหนดลูกหรือไม่ ก็เรียกเมธอด (method) `elem.hasChildNodes()` ได้

### คอลเลกชันใน DOM

แม้ `childNodes` จะดูเหมือนอาร์เรย์ (array) แต่จริง ๆ แล้วเป็น *คอลเลกชัน* ซึ่งเป็นออบเจ็กต์ที่เข้าถึงสมาชิกตามตำแหน่งได้คล้ายอาร์เรย์ (array-like) และวนดูสมาชิกได้ทีละตัว (iterable)

ความแตกต่างนี้มีผลกับวิธีใช้อยู่สองข้อ

1. เราใช้ `for..of` วนดูสมาชิกในคอลเลกชันได้
  ```js
  for (let node of document.body.childNodes) {
    alert(node); // แสดงโหนดทุกตัวในคอลเลกชันทีละตัว
  }
  ```
  ที่ทำได้เพราะคอลเลกชันนี้เป็น iterable จึงมีพร็อพเพอร์ตี้ `Symbol.iterator` ให้ใช้ตามที่ภาษากำหนด

2. เราเรียกเมธอดของอาร์เรย์อย่าง `filter` จาก `childNodes` โดยตรงไม่ได้ เพราะ `childNodes` ไม่ใช่อาร์เรย์
  ```js run
  alert(document.body.childNodes.filter); // undefined เพราะไม่มีเมธอด filter
  ```

เราจึงวนดูโหนดด้วย `for..of` ได้เลย ส่วนเวลาอยากใช้เมธอดของอาร์เรย์ ก็ใช้ `Array.from` สร้างอาร์เรย์จากคอลเลกชันก่อน

  ```js run
  alert( Array.from(document.body.childNodes).filter ); // function
  ```

```warn header="คอลเลกชันที่ใช้ไล่ดูโหนดใน DOM อ่านได้อย่างเดียว"
คอลเลกชัน `childNodes` และพร็อพเพอร์ตี้ที่ใช้ไล่จากโหนดหนึ่งไปยังโหนดข้างเคียง เช่น `firstChild` และ `lastChild` เป็นแบบอ่านอย่างเดียว (read-only)

เราจึงแทนที่โหนดลูกด้วยการเขียน `childNodes[i] = ...` ไม่ได้

ถ้าอยากแก้ไข DOM ให้ใช้เมธอดสำหรับงานนั้นโดยเฉพาะ เราจะได้เรียนกันในบทต่อ ๆ ไป
```

```warn header="คอลเลกชันใน DOM อัปเดตตามการเปลี่ยนแปลง"
คอลเลกชันใน DOM ส่วนใหญ่จะสะท้อนสถานะปัจจุบันของ DOM เสมอ เราเรียกคอลเลกชันแบบนี้ว่า *live collection* มีเพียงบางชนิดที่เป็นข้อยกเว้น

เช่น ถ้าเราเก็บการอ้างอิง (reference) ถึง `elem.childNodes` ไว้ แล้วเพิ่มหรือลบโหนดลูกของ `elem` คอลเลกชันที่เก็บไว้ก็จะเปลี่ยนตามโดยอัตโนมัติ
```

````warn header="อย่าใช้ `for..in` วนดูสมาชิกในคอลเลกชัน"
เราใช้ `for..of` วนดูสมาชิกในคอลเลกชันได้ บางคนอาจนึกถึง `for..in` ขึ้นมาด้วย

ปัญหาคือ ลูป (loop) `for..in` จะไล่ดูชื่อพร็อพเพอร์ตี้ที่แจกแจงได้ (enumerable) ทั้งหมด นอกจากตำแหน่งของสมาชิกแล้ว เราจึงอาจได้ชื่อพร็อพเพอร์ตี้อื่นที่ไม่ต้องการมาด้วย

```html run
<body>
<script>
  // แสดง 0, 1, length, item, values และชื่ออื่น ๆ
  for (let prop in document.body.childNodes) alert(prop);
</script>
</body>
````

## โหนดพี่น้อง (sibling) และโหนดแม่ (parent)

เราเรียกโหนดที่มีแม่เดียวกันว่า *โหนดพี่น้อง*

เช่น ในตัวอย่างนี้ `<head>` กับ `<body>` เป็นพี่น้องกัน

```html
<html>
  <head>...</head><body>...</body>
</html>
```

- `<body>` เป็นโหนดพี่น้องที่อยู่ถัดจาก `<head>` หรืออยู่ทางขวาในแผนภาพ
- `<head>` เป็นโหนดพี่น้องที่อยู่ก่อน `<body>` หรืออยู่ทางซ้ายในแผนภาพ

ถ้าต้องการโหนดพี่น้องตัวถัดไป ให้ใช้ `nextSibling` ส่วนตัวก่อนหน้าให้ใช้ `previousSibling`

ถ้าต้องการโหนดแม่ ให้ใช้ `parentNode`

ลองดูตัวอย่างในกรณีที่ไม่มีโหนดข้อความคั่นระหว่าง `<head>` กับ `<body>`

```js run
// แม่ของ <body> คือ <html>
alert( document.body.parentNode === document.documentElement ); // true

// ถัดจาก <head> คือ <body>
alert( document.head.nextSibling ); // HTMLBodyElement

// ก่อนหน้า <body> คือ <head>
alert( document.body.previousSibling ); // HTMLHeadElement
```

## ไล่ดูเฉพาะองค์ประกอบใน DOM

พร็อพเพอร์ตี้ที่เราใช้มาถึงตอนนี้นับโหนด *ทุกชนิด* เช่น ใน `childNodes` เราจะเจอทั้งโหนดข้อความ โหนดองค์ประกอบ (element node) และโหนดคอมเมนต์ (comment node) ถ้ามี

แต่ในหลาย ๆ งาน เราสนใจเฉพาะโหนดองค์ประกอบที่แทนแท็กและกำหนดโครงสร้างของหน้าเว็บ จึงอยากข้ามโหนดข้อความกับโหนดคอมเมนต์ไปเลย

มาดูพร็อพเพอร์ตี้อีกชุดที่นับเฉพาะ *โหนดองค์ประกอบ* กัน

![|alt="จาก DIV ใช้ parentElement ขึ้นไปหาองค์ประกอบแม่ ใช้ previousElementSibling และ nextElementSibling ไปยังองค์ประกอบข้าง ๆ ส่วน children, firstElementChild และ lastElementChild ใช้ดูเฉพาะลูกที่เป็นองค์ประกอบ"](dom-links-elements.svg)

ชื่อคล้ายกับชุดที่แล้ว ส่วนใหญ่จะมีคำว่า `Element` อยู่ด้วย

- `children` รวมเฉพาะโหนดลูกที่เป็นองค์ประกอบ
- `firstElementChild` และ `lastElementChild` คือลูกตัวแรกและตัวสุดท้ายเมื่อนับเฉพาะองค์ประกอบ
- `previousElementSibling` และ `nextElementSibling` คือองค์ประกอบพี่น้องตัวก่อนหน้าและตัวถัดไป
- `parentElement` คือองค์ประกอบแม่

````smart header="ทำไมต้องมี `parentElement` ด้วย โหนดแม่เป็นอย่างอื่นได้ไหม"
`parentElement` คืนค่า (return) เป็นโหนดแม่เฉพาะเมื่อแม่เป็นองค์ประกอบ ส่วน `parentNode` ให้โหนดแม่ได้ทุกชนิด ปกติเราจึงมักได้โหนดเดียวกันจากทั้งสองพร็อพเพอร์ตี้

ลองดูกรณีของ `document.documentElement` ซึ่งให้ผลต่างกัน

```js run
alert( document.documentElement.parentNode ); // document
alert( document.documentElement.parentElement ); // null
```

องค์ประกอบราก (root element) `document.documentElement` หรือ `<html>` มี `document` เป็นแม่ แต่ `document` เป็นโหนดเอกสาร (document node) เราจึงได้ `document` จาก `parentNode` ส่วน `parentElement` ให้ค่า `null` เพราะแม่ไม่ใช่องค์ประกอบ

เราใช้ความแตกต่างนี้ไล่ขึ้นไปจากองค์ประกอบใด ๆ ที่เก็บไว้ใน `elem` ให้ถึง `<html>` แล้วหยุดตรงนั้นได้ โดยไม่ขึ้นไปถึง `document`
```js
while(elem = elem.parentElement) { // ไล่ขึ้นไปจนถึง <html>
  alert( elem );
}
```
````

ลองเปลี่ยน `childNodes` ในตัวอย่างก่อนหน้านี้เป็น `children` คราวนี้เราจะเห็นเฉพาะองค์ประกอบ

```html run
<html>
<body>
  <div>Begin</div>

  <ul>
    <li>Information</li>
  </ul>

  <div>End</div>

  <script>
*!*
    for (let elem of document.body.children) {
      alert(elem); // ลำดับองค์ประกอบคือ DIV, UL, DIV, SCRIPT
    }
*/!*
  </script>
  ...
</body>
</html>
```

## เข้าถึงส่วนต่าง ๆ ของตาราง HTML [#dom-navigation-tables]

ที่ผ่านมาเราใช้พร็อพเพอร์ตี้พื้นฐานในการเข้าถึงโหนด

องค์ประกอบบางชนิดยังมีพร็อพเพอร์ตี้เฉพาะที่ช่วยให้เราเข้าถึงส่วนต่าง ๆ ได้สะดวกขึ้น

ตัวอย่างสำคัญที่เราจะได้ใช้บ่อยคือตาราง

นอกจากพร็อพเพอร์ตี้ที่เรียนมาแล้ว **`<table>`** ยังมีพร็อพเพอร์ตี้ต่อไปนี้
- `table.rows` คือคอลเลกชันของ `<tr>` ทุกแถวในตาราง
- `table.caption`, `table.tHead` และ `table.tFoot` ใช้อ้างถึง `<caption>`, `<thead>` และ `<tfoot>` ตามลำดับ
- `table.tBodies` คือคอลเลกชันของ `<tbody>` ซึ่งตามมาตรฐานมีได้หลายชุดในตารางเดียว ถ้าเขียน `<tr>` ไว้ใน `<table>` โดยตรง แม้เราจะไม่ได้ใส่ `<tbody>` เอง เบราว์เซอร์ก็จะเติมให้ใน DOM

**`<thead>`, `<tfoot>` และ `<tbody>`** ต่างก็มีพร็อพเพอร์ตี้ `rows` ของตัวเอง
- เช่น `tbody.rows` คือคอลเลกชันของ `<tr>` ใน `<tbody>` นั้น

**พร็อพเพอร์ตี้ของ `<tr>`**
- `tr.cells` คือคอลเลกชันของเซลล์ (cell) ทั้ง `<td>` และ `<th>` ในแถวนี้
- `tr.sectionRowIndex` คือดัชนี (index) ของแถวนี้ใน `<thead>`, `<tbody>` หรือ `<tfoot>` ที่ครอบอยู่
- `tr.rowIndex` คือดัชนีของแถวนี้เมื่อนับรวมทุกแถวในตาราง

**พร็อพเพอร์ตี้ของ `<td>` และ `<th>`**
- `td.cellIndex` คือดัชนีของเซลล์ในแถว `<tr>` ที่เซลล์นั้นอยู่

ดัชนีเริ่มนับจากศูนย์ ดังนั้นถ้าอยากได้เซลล์ที่สองของแถวแรก ก็ใช้ `rows[0].cells[1]`

```html run height=100
<table id="table">
  <tr>
    <td>one</td><td>two</td>
  </tr>
  <tr>
    <td>three</td><td>four</td>
  </tr>
</table>

<script>
  // หา td ที่มีข้อความว่า two (แถวแรก คอลัมน์ที่สอง)
  let td = table.*!*rows[0].cells[1]*/!*;
  td.style.backgroundColor = "red"; // เน้นเซลล์นั้นด้วยพื้นหลังสีแดง
</script>
```

ดูรายละเอียดได้ใน[ข้อกำหนด (specification) ของ HTML เรื่องข้อมูลตาราง](https://html.spec.whatwg.org/multipage/tables.html)

ฟอร์ม (form) HTML ก็มีพร็อพเพอร์ตี้เฉพาะสำหรับเข้าถึงองค์ประกอบข้างในเหมือนกัน เราจะได้ใช้กันตอนเรียนเรื่องฟอร์ม

## สรุปวิธีเข้าถึงโหนดใน DOM

เมื่อเรามีโหนดหนึ่งใน DOM แล้ว เราใช้พร็อพเพอร์ตี้ของโหนดนั้นเข้าถึงโหนดที่อยู่ติดกันได้

พร็อพเพอร์ตี้เหล่านี้แบ่งเป็นสองชุดหลัก

- ถ้านับโหนดทุกชนิด ให้ใช้ `parentNode`, `childNodes`, `firstChild`, `lastChild`, `previousSibling` และ `nextSibling`
- ถ้านับเฉพาะองค์ประกอบ ให้ใช้ `parentElement`, `children`, `firstElementChild`, `lastElementChild`, `previousElementSibling` และ `nextElementSibling`

องค์ประกอบบางชนิด เช่น ตาราง ยังมีพร็อพเพอร์ตี้และคอลเลกชันเพิ่มเติมให้เราเข้าถึงเนื้อหาข้างในได้สะดวกขึ้น
