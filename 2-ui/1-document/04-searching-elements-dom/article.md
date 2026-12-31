# ค้นหาองค์ประกอบ (element) ด้วย getElement* และ querySelector*

ถ้าองค์ประกอบอยู่ใกล้กัน เราใช้พร็อพเพอร์ตี้ (property) ที่เรียนในบทก่อนหน้าไล่ไปตาม DOM ได้สะดวก แต่ถ้าองค์ประกอบอยู่ไกลกัน หรือเราไม่รู้ด้วยซ้ำว่าองค์ประกอบที่ต้องการอยู่ตรงไหนของหน้าเว็บ จะหาได้อย่างไร?

DOM มีเมธอด (method) สำหรับค้นหาโดยเฉพาะ

## ค้นหาด้วย document.getElementById หรือใช้ id โดยตรง

ถ้าองค์ประกอบมีแอตทริบิวต์ (attribute) `id` เราใช้ `document.getElementById(id)` ค้นหาได้ ไม่ว่าจะอยู่ตรงไหนในเอกสาร (document)

ลองหาองค์ประกอบที่มี `id="elem"` แล้วเปลี่ยนสีพื้นหลังดู

```html run
<div id="elem">
  <div id="elem-content">Element</div>
</div>

<script>
  // หาองค์ประกอบที่ต้องการ
*!*
  let elem = document.getElementById('elem');
*/!*

  // เปลี่ยนพื้นหลังเป็นสีแดง
  elem.style.background = 'red';
</script>
```

ในเบราว์เซอร์ (browser) เรายังอาจเข้าถึงองค์ประกอบได้เหมือนมีตัวแปรส่วนกลาง (global variable) ชื่อเดียวกับ `id` ที่อ้างถึงองค์ประกอบนั้น

```html run
<div id="*!*elem*/!*">
  <div id="*!*elem-content*/!*">Element</div>
</div>

<script>
  // elem อ้างถึงองค์ประกอบใน DOM ที่มี id="elem"
  elem.style.background = 'red';

  // id="elem-content" มีขีดกลาง จึงใช้เป็นชื่อตัวแปรไม่ได้
  // แต่เข้าถึงผ่านวงเล็บเหลี่ยมได้ด้วย window['elem-content']
</script>
```

แต่ถ้าเราประกาศตัวแปร (variable) ใน JavaScript ด้วยชื่อเดียวกัน ชื่อนั้นก็จะหมายถึงตัวแปรที่เราประกาศเอง

```html run untrusted height=0
<div id="elem"></div>

<script>
  let elem = 5; // ตอนนี้ elem มีค่าเป็น 5 จึงไม่ได้อ้างถึง <div id="elem"> แล้ว

  alert(elem); // 5
</script>
```

```warn header="ควรเลี่ยงการใช้ชื่อตัวแปรส่วนกลางตาม `id` เพื่อเข้าถึงองค์ประกอบ"
[ข้อกำหนด (specification) ของ HTML เรื่องการเข้าถึงองค์ประกอบผ่านชื่อบน window](https://html.spec.whatwg.org/multipage/window-object.html#named-access-on-the-window-object) อธิบายพฤติกรรมนี้ไว้ เบราว์เซอร์ยังรองรับวิธีนี้เพื่อให้โค้ด (code) เก่าทำงานต่อได้เป็นหลัก

เบราว์เซอร์เปิดให้ใช้ชื่อใน DOM ร่วมกับชื่อใน JavaScript ได้ วิธีนี้อาจสะดวกเวลาเขียนสคริปต์ (script) สั้น ๆ แทรกไว้ใน HTML แต่ชื่ออาจซ้ำกันได้ อีกอย่าง ถ้าใครเปิดอ่านเฉพาะโค้ด JavaScript โดยไม่เห็น HTML ก็จะดูไม่ออกว่าตัวแปรมาจากไหน

ในบทเรียนนี้ บางครั้งเราจะใช้ `id` อ้างถึงองค์ประกอบโดยตรงเพื่อให้ตัวอย่างสั้นลง เฉพาะเมื่อเห็นชัดว่าองค์ประกอบนั้นมาจากไหน

เวลาเขียนโปรแกรมจริง แนะนำให้ใช้ `document.getElementById`
```

```smart header="แต่ละ `id` ต้องไม่ซ้ำกัน"
ภายในเอกสารเดียวกัน ใช้ `id` แต่ละค่าได้กับองค์ประกอบเพียงตัวเดียว

ถ้ามีหลายองค์ประกอบที่ใช้ `id` เดียวกัน เราอาจได้องค์ประกอบคนละตัวกับที่ตั้งใจไว้ เช่น `document.getElementById` จะคืนค่า (return) เป็นองค์ประกอบตัวแรกที่ตรงตามลำดับในต้นไม้ DOM จึงควรตรวจให้แน่ใจว่า `id` ไม่ซ้ำกัน
```

```warn header="ใช้ `document.getElementById` ค้นหาทั้งเอกสาร"
ถ้าจะค้นหา `id` ในเอกสาร ให้เรียก `getElementById` บนออบเจ็กต์ (object) `document` เมธอดนี้จะค้นหาทั้งเอกสาร เราเรียก `anyElem.getElementById` บนองค์ประกอบทั่วไปไม่ได้
```

## querySelectorAll [#querySelectorAll]

เมธอดที่ใช้ค้นหาได้หลากหลายมากคือ `elem.querySelectorAll(css)` ซึ่งคืนองค์ประกอบทั้งหมดภายใน `elem` ที่ตรงกับตัวเลือก CSS (CSS selector) ที่เราระบุ

ในตัวอย่างนี้เราจะหา `<li>` ทุกตัวที่เป็นองค์ประกอบลูกตัวสุดท้ายของ `<ul>`

```html run
<ul>
  <li>The</li>
  <li>test</li>
</ul>
<ul>
  <li>has</li>
  <li>passed</li>
</ul>
<script>
*!*
  let elements = document.querySelectorAll('ul > li:last-child');
*/!*

  for (let elem of elements) {
    alert(elem.innerHTML); // "test", "passed"
  }
</script>
```

จุดเด่นของเมธอดนี้คือเรานำตัวเลือก CSS รูปแบบต่าง ๆ มาใช้ค้นหาได้เลย

```smart header="ใช้คลาสเทียม (pseudo-class) ของ CSS ได้ด้วย"
เราใช้คลาสเทียมอย่าง `:hover` และ `:active` ในตัวเลือกได้ เช่น `document.querySelectorAll(':hover')` จะให้คอลเลกชัน (collection) ขององค์ประกอบที่ตัวชี้เมาส์อยู่เหนือในขณะนั้น เรียงจาก `<html>` ที่อยู่ชั้นนอกสุดไปจนถึงองค์ประกอบที่ซ้อนอยู่ลึกที่สุด
```

## querySelector [#querySelector]

ถ้าต้องการเพียงองค์ประกอบตัวแรกที่ตรงกับตัวเลือก CSS ให้ใช้ `elem.querySelector(css)`

เมื่อพบองค์ประกอบ เราจะได้ตัวเดียวกับที่อ่านจาก `elem.querySelectorAll(css)[0]` แต่ `querySelectorAll` ต้องรวบรวมผล *ทั้งหมด* ก่อนที่เราจะเลือกตัวแรก ส่วน `querySelector` หยุดได้ทันทีที่เจอตัวแรก จึงเขียนสั้นกว่าและอาจทำงานเร็วกว่า

## matches

เมธอดก่อนหน้านี้ใช้ค้นหาองค์ประกอบใน DOM

ถ้าเรามีองค์ประกอบอยู่แล้วและอยากรู้ว่าตรงกับตัวเลือก CSS หรือไม่ ให้ใช้ [elem.matches(css)](https://dom.spec.whatwg.org/#dom-element-matches) เมธอดนี้ตรวจเฉพาะ `elem` แล้วคืนค่า `true` หรือ `false`

วิธีนี้สะดวกเวลาเราวนดูองค์ประกอบทีละตัว เช่น ในอาร์เรย์ (array) แล้วต้องการคัดเฉพาะตัวที่สนใจ

ลองดูตัวอย่างที่คัดเฉพาะลิงก์ (link) ซึ่งค่า `href` ลงท้ายด้วย `zip`

```html run
<a href="http://example.com/file.zip">...</a>
<a href="http://ya.ru">...</a>

<script>
  // ใช้คอลเลกชันอื่นแทน document.body.children ก็ได้
  for (let elem of document.body.children) {
*!*
    if (elem.matches('a[href$="zip"]')) {
*/!*
      alert("The archive reference: " + elem.href );
    }
  }
</script>
```

## closest

*โหนดบรรพบุรุษ (ancestor)* ขององค์ประกอบหนึ่งคือโหนดแม่ (parent) ขององค์ประกอบนั้น แม่ของแม่ และโหนดถัดขึ้นไปตามลำดับจนถึงยอดต้นไม้

เมธอด `elem.closest(css)` ช่วยหาองค์ประกอบที่อยู่ใกล้ที่สุดทางด้านบนของต้นไม้และตรงกับตัวเลือก CSS โดยนับตัว `elem` เองด้วย

`closest` เริ่มตรวจที่ `elem` ก่อน ถ้ายังไม่ตรง ก็ขึ้นไปตรวจองค์ประกอบแม่ทีละระดับ เมื่อเจอตัวแรกที่ตรงก็หยุดและคืนองค์ประกอบนั้นทันที

เช่น ถ้าเริ่มจาก `<li>` ตัวแรก เราจะไล่ขึ้นไปเจอ `<ul>` และ `<div>` ที่ครอบอยู่ แต่จะไม่เจอ `<h1>` เพราะอยู่คนละกิ่ง

```html run
<h1>Contents</h1>

<div class="contents">
  <ul class="book">
    <li class="chapter">Chapter 1</li>
    <li class="chapter">Chapter 2</li>
  </ul>
</div>

<script>
  let chapter = document.querySelector('.chapter'); // ได้องค์ประกอบ LI

  alert(chapter.closest('.book')); // ได้ UL
  alert(chapter.closest('.contents')); // ได้ DIV

  alert(chapter.closest('h1')); // null เพราะ h1 ไม่ได้ครอบองค์ประกอบนี้อยู่
</script>
```

## เมธอดกลุ่ม getElementsBy*

เรายังมีเมธอดอื่นสำหรับค้นหาโหนด (node) จากชื่อแท็ก (tag) คลาส (class) และข้อมูลอื่น ๆ

ทุกวันนี้เรามักใช้ `querySelector` และ `querySelectorAll` เพราะเขียนได้สั้นและกำหนดเงื่อนไขได้หลากหลายกว่า

แต่เรายังอาจเจอเมธอดกลุ่มนี้ในสคริปต์เก่า ๆ จึงควรรู้จักไว้ด้วย

- `elem.getElementsByTagName(tag)` ค้นหาองค์ประกอบตามชื่อแท็กแล้วคืนคอลเลกชันขององค์ประกอบที่พบ ถ้าต้องการทุกแท็ก ให้ระบุพารามิเตอร์ (parameter) `tag` เป็น `"*"`
- `elem.getElementsByClassName(className)` คืนองค์ประกอบที่มีคลาส CSS ตามที่ระบุ
- `document.getElementsByName(name)` ค้นหาทั้งเอกสารแล้วคืนองค์ประกอบที่มีแอตทริบิวต์ `name` ตรงกับค่าที่ระบุ เราไม่ค่อยได้ใช้เมธอดนี้

ตัวอย่างเช่น เราหา `<div>` ทุกตัวในเอกสารได้แบบนี้
```js
// หา div ทุกตัวในเอกสาร
let divs = document.getElementsByTagName('div');
```

ทีนี้ลองหา `input` ทุกตัวในตาราง แล้วดูค่าและสถานะการเลือกของแต่ละตัว

```html run height=50
<table id="table">
  <tr>
    <td>Your age:</td>

    <td>
      <label>
        <input type="radio" name="age" value="young" checked> less than 18
      </label>
      <label>
        <input type="radio" name="age" value="mature"> from 18 to 50
      </label>
      <label>
        <input type="radio" name="age" value="senior"> more than 60
      </label>
    </td>
  </tr>
</table>

<script>
*!*
  let inputs = table.getElementsByTagName('input');
*/!*

  for (let input of inputs) {
    alert( input.value + ': ' + input.checked );
  }
</script>
```

```warn header="อย่าลืมตัว s ในชื่อเมธอด"
ตอนเริ่มใช้เมธอดกลุ่มนี้ หลายคนมักลืมตัว `s` โดยเขียนว่า `getElementByTagName` ที่ถูกต้องคือ <code>getElement<b>s</b>ByTagName</code>

ชื่อ `getElementById` ไม่มี `s` เพราะเมธอดนี้หาองค์ประกอบตัวเดียว ส่วน `getElementsByTagName` คืนคอลเลกชันขององค์ประกอบ จึงมี `s` หลังคำว่า `Element`
```

````warn header="ผลที่ได้เป็นคอลเลกชัน"
อีกจุดที่พลาดกันบ่อยคือการเขียนแบบนี้

```js
// เขียนแบบนี้แล้วค่าในช่องกรอกข้อมูลจะไม่เปลี่ยน
document.getElementsByTagName('input').value = 5;
```

ค่านี้ถูกกำหนดให้พร็อพเพอร์ตี้ `value` ของ *คอลเลกชัน* ที่รวม `input` ทั้งหมดไว้ จึงไม่มี `input` ตัวไหนได้รับค่า `5`

ให้เราวนดูสมาชิกในคอลเลกชัน หรือใช้ดัชนี (index) เลือกองค์ประกอบที่ต้องการก่อน แล้วค่อยกำหนดค่าให้ตัวนั้น

```js
// ใช้ได้ถ้ามี input อย่างน้อยหนึ่งตัว
document.getElementsByTagName('input')[0].value = 5;
```
````

ลองค้นหาองค์ประกอบที่ตรงกับ `.article` ภายในฟอร์ม (form)

```html run height=50
<form name="my-form">
  <div class="article">Article</div>
  <div class="long article">Long article</div>
</form>

<script>
  // หาฟอร์มจากแอตทริบิวต์ name
  let form = document.getElementsByName('my-form')[0];

  // หาตามชื่อคลาสภายในฟอร์ม
  let articles = form.getElementsByClassName('article');
  alert(articles.length); // 2 เพราะพบสององค์ประกอบที่มีคลาส "article"
</script>
```

## คอลเลกชันที่เปลี่ยนตามเอกสาร (live collection)

เมธอดในกลุ่ม `getElementsBy*` ทุกตัวที่กล่าวมาคืนคอลเลกชันแบบ *live* เมื่อเอกสารเปลี่ยนไป สมาชิกในคอลเลกชันก็จะเปลี่ยนตามโดยอัตโนมัติ

ในตัวอย่างนี้มีสคริปต์สองชุด

1. สคริปต์แรกเก็บการอ้างอิง (reference) ถึงคอลเลกชันของ `<div>` ไว้ใน `divs` ขณะนั้นมี `<div>` เพียงตัวเดียว `divs.length` จึงเป็น `1`
2. เมื่อเบราว์เซอร์อ่านเจอ `<div>` เพิ่มอีกตัวแล้ว สคริปต์ที่สองจึงทำงาน คราวนี้ `divs.length` เป็น `2` ทั้งที่เราไม่ได้เรียกเมธอดค้นหาอีกเลย

```html run
<div>First div</div>

<script>
  let divs = document.getElementsByTagName('div');
  alert(divs.length); // 1
</script>

<div>Second div</div>

<script>
*!*
  alert(divs.length); // 2
*/!*
</script>
```

ส่วน `querySelectorAll` คืนคอลเลกชันแบบ *คงที่ (static)* รายชื่อองค์ประกอบจะเป็นชุดเดิมตามที่พบตอนค้นหา คล้ายกับที่เราเก็บองค์ประกอบเหล่านั้นไว้ในอาร์เรย์

ถ้าเปลี่ยนมาใช้ `querySelectorAll` สคริปต์ทั้งสองชุดจะแสดง `1`


```html run
<div>First div</div>

<script>
  let divs = document.querySelectorAll('div');
  alert(divs.length); // 1
</script>

<div>Second div</div>

<script>
*!*
  alert(divs.length); // 1
*/!*
</script>
```

เราจึงเห็นความต่างได้ชัดเจน แม้จะมี `<div>` เพิ่มเข้ามาในเอกสาร จำนวนสมาชิกในคอลเลกชันแบบคงที่ก็ยังเท่าเดิม

## สรุปวิธีค้นหาใน DOM

เรามีเมธอดหลักสำหรับค้นหาโหนดใน DOM หกเมธอด

<table>
<thead>
<tr>
<td>เมธอด</td>
<td>ค้นหาจาก</td>
<td>เรียกบนองค์ประกอบได้ไหม</td>
<td>ผลอัปเดตตาม DOM ไหม</td>
</tr>
</thead>
<tbody>
<tr>
<td><code>querySelector</code></td>
<td>ตัวเลือก CSS</td>
<td>✔</td>
<td>-</td>
</tr>
<tr>
<td><code>querySelectorAll</code></td>
<td>ตัวเลือก CSS</td>
<td>✔</td>
<td>-</td>
</tr>
<tr>
<td><code>getElementById</code></td>
<td><code>id</code></td>
<td>-</td>
<td>-</td>
</tr>
<tr>
<td><code>getElementsByName</code></td>
<td><code>name</code></td>
<td>-</td>
<td>✔</td>
</tr>
<tr>
<td><code>getElementsByTagName</code></td>
<td>ชื่อแท็กหรือ <code>'*'</code></td>
<td>✔</td>
<td>✔</td>
</tr>
<tr>
<td><code>getElementsByClassName</code></td>
<td>ชื่อคลาส</td>
<td>✔</td>
<td>✔</td>
</tr>
</tbody>
</table>

เมธอดที่เราใช้บ่อยที่สุดคือ `querySelector` กับ `querySelectorAll` ส่วน `getElement(s)By*` ก็มีประโยชน์ในบางกรณี และยังพบได้ในสคริปต์เก่า ๆ

นอกจากนี้ยังมีอีกสองเมธอดที่ช่วยตรวจองค์ประกอบตามตัวเลือก CSS

- `elem.matches(css)` ตรวจว่า `elem` ตรงกับตัวเลือก CSS ที่ให้มาหรือไม่
- `elem.closest(css)` ค้นหาองค์ประกอบที่ใกล้ที่สุดซึ่งตรงกับตัวเลือก CSS โดยเริ่มตรวจที่ `elem` เอง แล้วไล่ขึ้นไปทางโหนดแม่

ถ้าอยากตรวจว่าโหนดหนึ่งอยู่ภายในอีกโหนดหนึ่งหรือไม่ ยังมีเมธอดที่มีประโยชน์อีกตัว
- `elemA.contains(elemB)` คืนค่า `true` ถ้า `elemB` เป็นโหนดลูกหลาน (descendant) ของ `elemA` หรือถ้าทั้งคู่เป็นโหนดเดียวกัน (`elemA==elemB`)
