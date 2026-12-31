# การแก้ไขเอกสาร (document)

เราทำให้เนื้อหาบนหน้าเว็บเปลี่ยนแปลงได้ด้วยการแก้ไข DOM

ในบทนี้เราจะลองสร้างองค์ประกอบ (element) ใหม่ขณะที่หน้าเว็บทำงานอยู่ และแก้ไขเนื้อหาที่มีอยู่แล้วในหน้าเว็บ

## ตัวอย่างการแสดงข้อความด้วย div

ลองเพิ่มข้อความลงในหน้าเว็บโดยจัดรูปแบบให้ดูน่าอ่านกว่าใช้ `alert`

เราอยากให้ข้อความมีหน้าตาแบบนี้

```html autorun height="80"
<style>
.alert {
  padding: 15px;
  border: 1px solid #d6e9c6;
  border-radius: 4px;
  color: #3c763d;
  background-color: #dff0d8;
}
</style>

*!*
<div class="alert">
  <strong>Hi there!</strong> You've read an important message.
</div>
*/!*
```

ตัวอย่างข้างบนใช้ HTML คราวนี้เราลองสร้าง `div` แบบเดียวกันด้วย JavaScript โดยสมมติว่าเรากำหนดรูปแบบใน HTML/CSS ไว้แล้ว

## สร้างองค์ประกอบด้วย createElement

ในบทนี้เราจะใช้เมธอด (method) สองตัวสำหรับสร้างโหนด (node) ใน DOM

`document.createElement(tag)`
: สร้าง*โหนดองค์ประกอบ (element node)* ตามชื่อแท็ก (tag) ที่ระบุ เช่น

    ```js
    let div = document.createElement('div');
    ```

`document.createTextNode(text)`
: สร้าง*โหนดข้อความ (text node)* ที่มีข้อความตามที่ระบุ เช่น

    ```js
    let textNode = document.createTextNode('Here I am');
    ```

ส่วนใหญ่เราจะสร้างโหนดองค์ประกอบ เช่น `div` ที่ใช้แสดงข้อความของเรา

### สร้างกล่องข้อความด้วย div

เราสร้าง `div` สำหรับแสดงข้อความได้ใน 3 ขั้นตอน

```js
// 1. สร้างองค์ประกอบ <div>
let div = document.createElement('div');

// 2. กำหนดคลาส (class) เป็น "alert"
div.className = "alert";

// 3. ใส่เนื้อหา
div.innerHTML = "<strong>Hi there!</strong> You've read an important message.";
```

ตอนนี้เราสร้างองค์ประกอบขึ้นมาแล้ว และมีตัวแปร (variable) `div` อ้างถึงองค์ประกอบนั้น แต่เรายังไม่เห็นกล่องข้อความ เพราะยังไม่ได้ใส่องค์ประกอบนี้ลงในหน้าเว็บ

## เมธอดสำหรับแทรกโหนดใน DOM

ถ้าอยากให้กล่องข้อความปรากฏบนหน้าเว็บ เราต้องแทรก `div` เข้าไปที่ใดที่หนึ่งใน `document` เช่น ในองค์ประกอบ `<body>` ที่เราเข้าถึงได้ผ่าน `document.body`

เราใช้เมธอด `append` ได้เลย โดยเรียก `document.body.append(div)`

ลองดูโค้ด (code) ทั้งหมดเมื่อรันใน `<body>`

```html run height="80"
<style>
.alert {
  padding: 15px;
  border: 1px solid #d6e9c6;
  border-radius: 4px;
  color: #3c763d;
  background-color: #dff0d8;
}
</style>

<script>
  let div = document.createElement('div');
  div.className = "alert";
  div.innerHTML = "<strong>Hi there!</strong> You've read an important message.";

*!*
  document.body.append(div);
*/!*
</script>
```

ในตัวอย่างนี้เราเรียก `append` กับ `document.body` เราจะเรียกเมธอดนี้กับองค์ประกอบอื่นเพื่อเพิ่มเนื้อหาต่อท้ายข้างในองค์ประกอบนั้นก็ได้ เช่น ถ้าอยากเพิ่มอีกองค์ประกอบเข้าไปใน `<div>` ก็เรียก `div.append(anotherElement)`

เรายังเลือกใช้เมธอดอื่นได้ตามตำแหน่งที่ต้องการแทรกโหนดหรือสตริง (string)

- `node.append(...nodes or strings)` แทรกที่*ท้าย*เนื้อหาภายใน `node`
- `node.prepend(...nodes or strings)` แทรกที่*ต้น*เนื้อหาภายใน `node`
- `node.before(...nodes or strings)` แทรกไว้*ก่อน* `node`
- `node.after(...nodes or strings)` แทรกไว้*หลัง* `node`
- `node.replaceWith(...nodes or strings)` แทนที่ `node` ด้วยโหนดหรือสตริงที่ส่งเข้าไป

แต่ละเมธอดรับอาร์กิวเมนต์ (argument) ได้หลายตัว เราส่งทั้งโหนดใน DOM และสตริงรวมกันได้ สตริงจะกลายเป็นโหนดข้อความโดยอัตโนมัติ

ลองดูว่าเมื่อเรียกแล้วจะเกิดอะไรขึ้น

ตัวอย่างนี้เพิ่มรายการย่อยเข้าไปใน `<ol>` และใส่ข้อความไว้ทั้งก่อนและหลัง `<ol>`

```html autorun
<ol id="ol">
  <li>0</li>
  <li>1</li>
  <li>2</li>
</ol>

<script>
  ol.before('before'); // แทรกสตริง "before" ไว้ก่อน <ol>
  ol.after('after'); // แทรกสตริง "after" ไว้หลัง <ol>

  let liFirst = document.createElement('li');
  liFirst.innerHTML = 'prepend';
  ol.prepend(liFirst); // แทรก liFirst ไว้เป็นรายการแรกใน <ol>

  let liLast = document.createElement('li');
  liLast.innerHTML = 'append';
  ol.append(liLast); // แทรก liLast ไว้เป็นรายการสุดท้ายใน <ol>
</script>
```

ภาพนี้แสดงตำแหน่งที่แต่ละเมธอดใช้แทรกเนื้อหา

![|alt="ol.before และ ol.after แทรกด้านนอกก่อนและหลัง ol ส่วน ol.prepend และ ol.append แทรกด้านในก่อน li ตัวแรกและหลัง li ตัวสุดท้ายตามลำดับ"](before-prepend-append-after.svg)

หลังจากแทรกครบแล้ว เราจะได้รายการแบบนี้

```html
before
<ol id="ol">
  <li>prepend</li>
  <li>0</li>
  <li>1</li>
  <li>2</li>
  <li>append</li>
</ol>
after
```

เราเรียกเมธอดเหล่านี้เพียงครั้งเดียวเพื่อแทรกทั้งโหนดและข้อความหลายชิ้นพร้อมกันได้

ตัวอย่างนี้แทรกสตริงกับองค์ประกอบไว้ก่อน `div` ในคราวเดียวกัน

```html run
<div id="div"></div>
<script>
  div.before('<p>Hello</p>', document.createElement('hr'));
</script>
```

สังเกตว่าเราจะเห็น `<p>Hello</p>` เป็นข้อความบนหน้าเว็บ เบราว์เซอร์ (browser) ไม่ได้สร้างย่อหน้าใหม่ขึ้นมา เมื่อเขียนผลลัพธ์ในรูป HTML จึงต้องแทนอักขระพิเศษ (escape) อย่าง `<` และ `>` ด้วย `&lt;` และ `&gt;` ตามลำดับ

เราจึงได้ HTML ที่เทียบเท่ากับตัวอย่างนี้

```html run
*!*
&lt;p&gt;Hello&lt;/p&gt;
*/!*
<hr>
<div id="div"></div>
```

สตริงที่เราแทรกจะแสดงเป็นข้อความเช่นเดียวกับเมื่อใช้ `elem.textContent` เราจึงไม่ต้องกังวลว่าเบราว์เซอร์จะตีความแท็กในสตริงเป็น HTML

เมธอดที่เราเพิ่งใช้จึงเหมาะกับการแทรกโหนดใน DOM หรือข้อความเท่านั้น

แล้วถ้าเรามีสตริง HTML และต้องการให้แท็กในสตริงทำงานเหมือนตอนกำหนดค่าให้ `elem.innerHTML` ล่ะ?

## แทรกเนื้อหาด้วย insertAdjacentHTML/Text/Element

เราใช้เมธอด `elem.insertAdjacentHTML(where, html)` ได้ เมธอดนี้เลือกตำแหน่งที่แทรกได้หลายแบบ

พารามิเตอร์ (parameter) ตัวแรกระบุตำแหน่งที่จะวางเนื้อหาเทียบกับ `elem` โดยต้องใช้ค่าใดค่าหนึ่งต่อไปนี้

- `"beforebegin"` แทรก `html` ไว้ก่อน `elem` ทันที
- `"afterbegin"` แทรก `html` ที่ต้นเนื้อหาภายใน `elem`
- `"beforeend"` แทรก `html` ที่ท้ายเนื้อหาภายใน `elem`
- `"afterend"` แทรก `html` ไว้หลัง `elem` ทันที

พารามิเตอร์ตัวที่สองคือสตริง HTML ที่เบราว์เซอร์จะแปลความหมายเป็น HTML ก่อนแทรก

ลองแทรกย่อหน้าไว้ก่อนและหลัง `div`

```html run
<div id="div"></div>
<script>
  div.insertAdjacentHTML('beforebegin', '<p>Hello</p>');
  div.insertAdjacentHTML('afterend', '<p>Bye</p>');
</script>
```

ผลที่ได้เหมือนกับเขียน HTML แบบนี้

```html run
<p>Hello</p>
<div id="div"></div>
<p>Bye</p>
```

เราจึงใช้วิธีนี้เพิ่ม HTML ที่ต้องการลงในหน้าเว็บได้

ดูตำแหน่งที่เลือกได้ทั้งสี่ตำแหน่งจากภาพนี้

![|alt="เมื่อเรียก ol.insertAdjacentHTML ค่า beforebegin และ afterend จะแทรกนอก ol ส่วน afterbegin จะแทรกก่อน li ตัวแรก และ beforeend จะแทรกหลัง li ตัวสุดท้ายภายใน ol"](insert-adjacent.svg)

ลองเทียบกับภาพก่อนหน้า จะเห็นว่าตำแหน่งที่แทรกตรงกันทั้งสี่จุด ต่างกันตรงที่คราวนี้เราแทรก HTML ได้

ยังมีอีกสองเมธอดที่ใช้รูปแบบการเรียกเดียวกัน

- `elem.insertAdjacentText(where, text)` แทรกสตริง `text` เป็นข้อความ จึงแสดงแท็กที่อยู่ในสตริงตามตัวอักษร
- `elem.insertAdjacentElement(where, elem)` แทรกองค์ประกอบที่ส่งเป็นอาร์กิวเมนต์ตัวที่สอง

สองเมธอดนี้ทำให้เราใช้รูปแบบเดียวกันได้กับเนื้อหาทั้งสามแบบ แต่ในทางปฏิบัติ เมธอดที่ใช้บ่อยในกลุ่มนี้คือ `insertAdjacentHTML` เพราะถ้าจะแทรกองค์ประกอบหรือข้อความ เรามี `append`, `prepend`, `before` และ `after` ที่เขียนสั้นกว่า และแทรกได้ทั้งโหนดกับข้อความ

ลองใช้ `insertAdjacentHTML` แสดงกล่องข้อความเดิมอีกวิธีหนึ่ง

```html run
<style>
.alert {
  padding: 15px;
  border: 1px solid #d6e9c6;
  border-radius: 4px;
  color: #3c763d;
  background-color: #dff0d8;
}
</style>

<script>
  document.body.insertAdjacentHTML("afterbegin", `<div class="alert">
    <strong>Hi there!</strong> You've read an important message.
  </div>`);
</script>
```

## ลบโหนดด้วย remove

เมื่อต้องการลบโหนด ให้เรียก `node.remove()`

ลองทำให้กล่องข้อความหายไปหลังจากผ่านไปหนึ่งวินาที

```html run untrusted
<style>
.alert {
  padding: 15px;
  border: 1px solid #d6e9c6;
  border-radius: 4px;
  color: #3c763d;
  background-color: #dff0d8;
}
</style>

<script>
  let div = document.createElement('div');
  div.className = "alert";
  div.innerHTML = "<strong>Hi there!</strong> You've read an important message.";

  document.body.append(div);
*!*
  setTimeout(() => div.remove(), 1000);
*/!*
</script>
```

แต่ถ้าเราแค่ต้องการ*ย้าย*องค์ประกอบไปไว้ที่อื่น เราไม่ต้องลบออกจากตำแหน่งเดิมก่อน

**เมธอดแทรกโหนดทุกเมธอดจะนำโหนดที่เราแทรกออกจากตำแหน่งเดิมให้โดยอัตโนมัติ**

ตัวอย่างเช่น ลองสลับตำแหน่งของสององค์ประกอบนี้

```html run height=50
<div id="first">First</div>
<div id="second">Second</div>
<script>
  // ไม่ต้องเรียก remove ก่อน
  second.after(first); // ย้าย #first ไปไว้หลัง #second
</script>
```

## ทำสำเนา (clone) โหนดด้วย cloneNode

ถ้าอยากเพิ่มกล่องข้อความอีกกล่องที่มีหน้าตาเหมือนเดิม จะทำอย่างไรดี?

เราอาจนำโค้ดสร้างกล่องข้อความไปเขียนเป็นฟังก์ชัน (function) แล้วเรียกใช้ซ้ำ หรือจะ*ทำสำเนา* `div` ที่มีอยู่แล้วค่อยแก้ข้อความข้างในตามต้องการก็ได้

ถ้าองค์ประกอบนั้นมีเนื้อหาข้างในมาก การทำสำเนาอาจง่ายและเร็วกว่าการสร้างใหม่ทีละส่วน

- `elem.cloneNode(true)` ทำสำเนาองค์ประกอบแบบลึก (deep clone) โดยคัดลอกทั้งแอตทริบิวต์ (attribute) และโหนดลูกหลาน (descendant) ทุกระดับ ส่วน `elem.cloneNode(false)` คัดลอกองค์ประกอบพร้อมแอตทริบิวต์ แต่ไม่คัดลอกโหนดลูก (child node)

ลองทำสำเนากล่องข้อความแล้วเปลี่ยนเฉพาะคำทักทายในสำเนา สังเกตว่า `id` ก็ถูกคัดลอกไปด้วย เวลาใช้งานจริงในหน้าเดียวกันจึงควรระวังไม่ให้ `id` ซ้ำกัน

```html run height="120"
<style>
.alert {
  padding: 15px;
  border: 1px solid #d6e9c6;
  border-radius: 4px;
  color: #3c763d;
  background-color: #dff0d8;
}
</style>

<div class="alert" id="div">
  <strong>Hi there!</strong> You've read an important message.
</div>

<script>
*!*
  let div2 = div.cloneNode(true); // ทำสำเนากล่องข้อความ
  div2.querySelector('strong').innerHTML = 'Bye there!'; // แก้ข้อความในสำเนา

  div.after(div2); // แสดงสำเนาต่อจาก div เดิม
*/!*
</script>
```

## รวมโหนดไว้ใน DocumentFragment [#document-fragment]

`DocumentFragment` เป็นโหนดพิเศษใน DOM ที่ใช้รวบรวมโหนดหลาย ๆ ตัวไว้ด้วยกัน เพื่อให้เราส่งต่อทั้งกลุ่มได้ในคราวเดียว

เราเพิ่มโหนดอื่นเข้าไปใน `DocumentFragment` ได้ พอเราแทรก `DocumentFragment` ลงไปที่ไหน โหนดที่อยู่ข้างในก็จะย้ายไปอยู่ตรงนั้น โดยไม่มี `DocumentFragment` ครอบอยู่อีกชั้น

เช่น ฟังก์ชัน `getListContent` ข้างล่างนี้สร้าง `DocumentFragment` ที่มี `<li>` หลายตัว จากนั้นเราก็นำรายการเหล่านี้ไปใส่ใน `<ul>`

```html run
<ul id="ul"></ul>

<script>
function getListContent() {
  let fragment = new DocumentFragment();

  for(let i=1; i<=3; i++) {
    let li = document.createElement('li');
    li.append(i);
    fragment.append(li);
  }

  return fragment;
}

*!*
ul.append(getListContent()); // (*)
*/!*
</script>
```

สังเกตบรรทัดสุดท้าย `(*)` เราส่ง `DocumentFragment` ให้ `append` แต่สิ่งที่กลายเป็นโหนดลูกของ `<ul>` คือ `<li>` ทั้งสามตัว ถ้าดูเฉพาะโครงสร้างของรายการ จะเห็นแบบนี้

```html
<ul>
  <li>1</li>
  <li>2</li>
  <li>3</li>
</ul>
```

เราไม่ค่อยต้องสร้าง `DocumentFragment` เอง เพราะเราจะให้ฟังก์ชันคืนค่า (return) เป็นอาร์เรย์ (array) ของโหนดแล้วส่งแต่ละโหนดให้ `append` โดยตรงก็ได้ ลองเขียนตัวอย่างเดิมอีกครั้ง

```html run
<ul id="ul"></ul>

<script>
function getListContent() {
  let result = [];

  for(let i=1; i<=3; i++) {
    let li = document.createElement('li');
    li.append(i);
    result.push(li);
  }

  return result;
}

*!*
ul.append(...getListContent()); // ใช้ ... กระจายโหนดในอาร์เรย์เป็นอาร์กิวเมนต์ของ append
*/!*
</script>
```

เหตุผลหลักที่เราแนะนำ `DocumentFragment` ไว้ตรงนี้คือยังมีเรื่องอื่นที่อาศัยโหนดชนิดนี้ เช่น องค์ประกอบ [template](info:template-element) ซึ่งเราจะได้เรียนกันในบทหลัง ๆ

## เมธอดรุ่นเก่าสำหรับแทรกและลบโหนดใน DOM

[old]

DOM ยังมีเมธอดสำหรับแก้ไขเอกสารที่ใช้กันมาตั้งแต่ยุคแรก ๆ อยู่ด้วย

ทุกวันนี้เรามี `append`, `prepend`, `before`, `after`, `remove` และ `replaceWith` ที่ยืดหยุ่นกว่า งานอย่างที่เราทำกันในบทนี้จึงมักไม่จำเป็นต้องใช้เมธอดรุ่นเก่า

แต่เวลาอ่านสคริปต์ (script) เก่า ๆ เราอาจพบเมธอดเหล่านี้ได้บ่อย ลองทำความรู้จักไว้สักหน่อย

`parentElem.appendChild(node)`
: เพิ่ม `node` เป็นโหนดลูกตัวสุดท้ายของ `parentElem`

    ตัวอย่างนี้เพิ่ม `<li>` ตัวใหม่ไว้ท้ายรายการ `<ol>`

    ```html run height=100
    <ol id="list">
      <li>0</li>
      <li>1</li>
      <li>2</li>
    </ol>

    <script>
      let newLi = document.createElement('li');
      newLi.innerHTML = 'Hello, world!';

      list.appendChild(newLi);
    </script>
    ```

`parentElem.insertBefore(node, nextSibling)`
: แทรก `node` ไว้ใน `parentElem` ก่อนโหนดลูกที่ระบุด้วย `nextSibling`

    โค้ดนี้แทรกรายการใหม่ไว้ก่อน `<li>` ตัวที่สอง

    ```html run height=100
    <ol id="list">
      <li>0</li>
      <li>1</li>
      <li>2</li>
    </ol>
    <script>
      let newLi = document.createElement('li');
      newLi.innerHTML = 'Hello, world!';

    *!*
      list.insertBefore(newLi, list.children[1]);
    */!*
    </script>
    ```
    ถ้าต้องการแทรก `newLi` ไว้เป็นตัวแรกของรายการ ก็เขียนได้อย่างนี้

    ```js
    list.insertBefore(newLi, list.firstChild);
    ```

`parentElem.replaceChild(node, oldChild)`
: นำ `node` มาแทนที่ `oldChild` ซึ่งเป็นโหนดลูกของ `parentElem`

`parentElem.removeChild(node)`
: ลบ `node` ออกจาก `parentElem` โดย `node` ต้องเป็นโหนดลูกของ `parentElem`

    ตัวอย่างนี้ลบ `<li>` ตัวแรกออกจาก `<ol>`

    ```html run height=100
    <ol id="list">
      <li>0</li>
      <li>1</li>
      <li>2</li>
    </ol>

    <script>
      let li = list.firstElementChild;
      list.removeChild(li);
    </script>
    ```

เมธอดเหล่านี้คืนค่าเป็นโหนดที่แทรกหรือนำออก เช่น `parentElem.appendChild(node)` คืนค่า `node` ที่เพิ่งแทรก ส่วน `parentElem.replaceChild(node, oldChild)` คืนค่า `oldChild` ที่ถูกแทนที่ แต่ส่วนใหญ่เราเรียกใช้เมธอดเหล่านี้โดยไม่ได้นำค่าที่ได้ไปใช้ต่อ

## ข้อควรรู้เกี่ยวกับ document.write

ยังมีอีกวิธีหนึ่งที่ใช้เพิ่มเนื้อหาในหน้าเว็บมาตั้งแต่ยุคแรก ๆ คือ `document.write`

ลองดูวิธีเรียกใช้

```html run
<p>Somewhere in the page...</p>
*!*
<script>
  document.write('<b>Hello from JS</b>');
</script>
*/!*
<p>The end</p>
```

เมื่อเบราว์เซอร์อ่านมาถึง `document.write(html)` ในตัวอย่างนี้ ก็จะเขียน `html` ลงไปตรงตำแหน่งนั้นทันที เราสร้างสตริง `html` ขึ้นมาระหว่างที่สคริปต์ทำงานได้ จึงใช้ JavaScript สร้างเนื้อหาแล้วเขียนออกมาได้ทั้งหน้า

เมธอดนี้มีมาตั้งแต่ก่อนที่จะมี DOM และมาตรฐานอย่างทุกวันนี้ ที่ยังมีอยู่ก็เพราะมีสคริปต์เก่าที่ใช้งานอยู่

เราแทบไม่เห็น `document.write` ในสคริปต์ใหม่ ๆ เพราะมีข้อจำกัดสำคัญ

**ถ้าต้องการให้ `document.write` แทรกเนื้อหาแบบตัวอย่างข้างบน ต้องเรียกระหว่างที่เบราว์เซอร์กำลังอ่าน HTML ของหน้าเว็บ**

ถ้าเรียกหลังจากหน้าเว็บโหลดเสร็จแล้ว เนื้อหาเดิมของเอกสารอาจถูกลบทิ้งทั้งหมด

ลองดูว่าเกิดอะไรขึ้นเมื่อเราเลื่อนเวลาเรียกออกไปหนึ่งวินาที

```html run
<p>After one second the contents of this page will be replaced...</p>
*!*
<script>
  // เรียก document.write หลังจากผ่านไป 1 วินาที
  // ตอนนั้นหน้านี้โหลดเสร็จแล้ว เนื้อหาเดิมจึงถูกลบทิ้ง
  setTimeout(() => document.write('<b>...By this.</b>'), 1000);
</script>
*/!*
```

จากตัวอย่างนี้จะเห็นว่าเราใช้ `document.write` เพิ่มเนื้อหาต่อจากของเดิมหลังหน้าเว็บโหลดเสร็จแล้วแบบเดียวกับเมธอดอื่นของ DOM ที่เรียนมาไม่ได้

นี่คือข้อเสียของ `document.write`

ส่วนที่เคยเป็นข้อดีอยู่ที่วิธีทำงานของเมธอดนี้ ถ้าเราเรียก `document.write` ระหว่างที่เบราว์เซอร์กำลังแยกวิเคราะห์ (parse) HTML ที่ได้รับ เบราว์เซอร์จะอ่านข้อความที่เขียนเพิ่มเข้ามาเสมือนเป็นส่วนหนึ่งของ HTML ตั้งแต่แรก

วิธีนี้จึงอาจทำงานได้เร็ว เพราะเบราว์เซอร์อ่านข้อความที่เพิ่มเข้าไปขณะกำลังสร้าง DOM ได้เลย *ไม่ต้องย้อนกลับไปแก้ไข DOM* ที่สร้างเสร็จแล้ว

ในอดีตวิธีนี้อาจมีประโยชน์เมื่อเราต้องสร้างข้อความจำนวนมากเพื่อเติมลงใน HTML ขณะโหลดหน้าเว็บและต้องการความเร็ว แต่ในทางปฏิบัติเราแทบไม่เจอเงื่อนไขเหล่านี้พร้อมกัน ปัจจุบันจึงมักพบ `document.write` ในสคริปต์เก่า และควรหลีกเลี่ยงการใช้ในโค้ดใหม่

## สรุปวิธีแก้ไข DOM

- วิธีสร้างโหนดใหม่
    - `document.createElement(tag)` สร้างองค์ประกอบตามชื่อแท็กที่ระบุ
    - `document.createTextNode(value)` สร้างโหนดข้อความ เราไม่ค่อยต้องเรียกเมธอดนี้เอง
    - `elem.cloneNode(deep)` ทำสำเนาองค์ประกอบ ถ้า `deep==true` ก็จะคัดลอกโหนดลูกหลานทุกระดับด้วย

- วิธีแทรกและลบโหนด
    - `node.append(...nodes or strings)` แทรกที่ท้ายเนื้อหาภายใน `node`
    - `node.prepend(...nodes or strings)` แทรกที่ต้นเนื้อหาภายใน `node`
    - `node.before(...nodes or strings)` แทรกไว้ก่อน `node` ทันที
    - `node.after(...nodes or strings)` แทรกไว้หลัง `node` ทันที
    - `node.replaceWith(...nodes or strings)` แทนที่ `node`
    - `node.remove()` ลบ `node`

    ถ้าส่งสตริงให้เมธอดใดในห้าเมธอดแรก สตริงนั้นจะแทรกลงไปเป็นข้อความ

- เมธอดรุ่นเก่าที่อาจเจอในสคริปต์
    - `parent.appendChild(node)`
    - `parent.insertBefore(node, nextSibling)`
    - `parent.removeChild(node)`
    - `parent.replaceChild(newElem, node)`

    เมธอดทั้งหมดนี้คืนค่า `node` ตามที่เขียนไว้ข้างบน ในสองเมธอดแรกคือโหนดที่แทรก ส่วนสองเมธอดหลังคือโหนดที่นำออก

- ถ้า `html` เป็นสตริง HTML เราใช้ `elem.insertAdjacentHTML(where, html)` แทรก HTML ตามตำแหน่งที่ระบุใน `where` ได้
    - `"beforebegin"` แทรก `html` ไว้ก่อน `elem` ทันที
    - `"afterbegin"` แทรก `html` ที่ต้นเนื้อหาภายใน `elem`
    - `"beforeend"` แทรก `html` ที่ท้ายเนื้อหาภายใน `elem`
    - `"afterend"` แทรก `html` ไว้หลัง `elem` ทันที

    ยังมี `elem.insertAdjacentText` กับ `elem.insertAdjacentElement` ที่ใช้แทรกสตริงเป็นข้อความและแทรกองค์ประกอบตามลำดับ แต่เราไม่ค่อยได้ใช้สองเมธอดนี้

- วิธีเขียน HTML เพิ่มระหว่างที่เบราว์เซอร์กำลังอ่าน HTML
    - `document.write(html)`

    ถ้าเรียกหลังจากหน้าเว็บโหลดเสร็จแล้ว เนื้อหาของเอกสารอาจถูกลบทิ้งทั้งหมด เรามักพบเมธอดนี้ในสคริปต์เก่า
