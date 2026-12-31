# พร็อพเพอร์ตี้ (property) ของโหนด (node) ที่บอกชนิด ชื่อแท็ก (tag) และเนื้อหา

ตอนนี้เรารู้วิธีเข้าถึงโหนดต่าง ๆ ใน DOM แล้ว ลองมาดูกันว่าเมื่อเข้าถึงโหนดหนึ่งได้ เราจะรู้อะไรเกี่ยวกับโหนดนั้นบ้าง

ในบทนี้เราจะทำความรู้จักโหนดให้มากขึ้น แล้วลองใช้พร็อพเพอร์ตี้ที่พบบ่อย

## คลาส (class) ของโหนดใน DOM

โหนดแต่ละชนิดมีพร็อพเพอร์ตี้ต่างกันไป เช่น โหนดองค์ประกอบ (element node) ที่แทนแท็ก `<a>` มีพร็อพเพอร์ตี้เกี่ยวกับลิงก์ (link) ส่วน `<input>` ก็มีพร็อพเพอร์ตี้เกี่ยวกับการรับข้อมูล โหนดข้อความ (text node) ก็ทำงานต่างจากโหนดองค์ประกอบ ถึงอย่างนั้น ทุกโหนดยังมีพร็อพเพอร์ตี้และเมธอด (method) บางอย่างเหมือนกัน เพราะคลาสของโหนดใน DOM อยู่ในลำดับชั้น (hierarchy) เดียวกัน

แต่ละโหนดใน DOM เป็นออบเจ็กต์ (object) ของคลาสที่เบราว์เซอร์ (browser) มีไว้ให้

ที่บนสุดของลำดับชั้นในภาพคือ [EventTarget](https://dom.spec.whatwg.org/#eventtarget) คลาส [Node](https://dom.spec.whatwg.org/#interface-node) สืบทอด (inherit) มาจาก `EventTarget` แล้วคลาสของโหนดชนิดต่าง ๆ ก็สืบทอดจาก `Node` อีกที

ลองดูภาพรวมก่อน แล้วค่อยไล่ดูทีละคลาส

![|alt="ลูกศรชี้จากคลาสลูกไปยังคลาสแม่ ทั้ง Document, Element และ CharacterData สืบทอดจาก Node ซึ่งสืบทอดจาก EventTarget อีกที ส่วน Text และ Comment อยู่ใต้ CharacterData และคลาสของแท็ก HTML ต่าง ๆ อยู่ใต้ HTMLElement"](dom-class-hierarchy.svg)

แต่ละคลาสมีหน้าที่ดังนี้

- [EventTarget](https://dom.spec.whatwg.org/#eventtarget) เป็นคลาสพื้นฐานที่อยู่บนสุดของลำดับชั้นในภาพ

    ในที่นี้เราไม่ได้สร้าง `EventTarget` โดยตรง แต่ใช้เป็นคลาสแม่เพื่อให้ทุกโหนดใน DOM รองรับอีเวนต์ (event) เราจะเรียนเรื่องอีเวนต์กันภายหลัง

- [Node](https://dom.spec.whatwg.org/#interface-node) เป็นคลาสนามธรรม (abstract class) ที่ทำหน้าที่เป็นคลาสพื้นฐานของโหนดใน DOM

    คลาสนี้ให้เราเข้าถึงโหนดต่าง ๆ ในต้นไม้ DOM (DOM tree) ได้ผ่าน `parentNode`, `nextSibling`, `childNodes` และพร็อพเพอร์ตี้อื่น ๆ ในกลุ่มนี้ซึ่งอ่านค่าผ่าน getter เราสร้างออบเจ็กต์ของ `Node` โดยตรงไม่ได้ แต่คลาสที่สืบทอดจาก `Node` จะได้ความสามารถเหล่านี้ไปด้วย

- [Document](https://dom.spec.whatwg.org/#interface-document) ใช้แทนเอกสาร (document) ทั้งฉบับ ด้วยเหตุผลทางประวัติศาสตร์ เราอาจเห็นคลาส `HTMLDocument` สืบทอดจาก `Document` ในเบราว์เซอร์ แม้ข้อกำหนด (specification) จะไม่ได้บังคับให้แยกเป็นสองคลาส

    ออบเจ็กต์ `document` ที่เราเข้าถึงได้จากทุกส่วนของหน้าเว็บ เป็นออบเจ็กต์ในกลุ่มนี้ และเป็นจุดเริ่มต้นที่เราใช้เข้าถึง DOM

- [CharacterData](https://dom.spec.whatwg.org/#interface-characterdata) เป็นคลาสนามธรรมที่มีคลาสต่อไปนี้สืบทอดมา
    - [Text](https://dom.spec.whatwg.org/#interface-text) ใช้แทนข้อความในองค์ประกอบ เช่น `Hello` ใน `<p>Hello</p>`
    - [Comment](https://dom.spec.whatwg.org/#interface-comment) ใช้แทนคอมเมนต์ (comment) แม้เราจะไม่เห็นคอมเมนต์บนหน้าเว็บ แต่ทุกคอมเมนต์ก็เป็นส่วนหนึ่งของ DOM

- [Element](https://dom.spec.whatwg.org/#interface-element) เป็นคลาสพื้นฐานขององค์ประกอบ (element) ใน DOM

    ในคลาสนี้มีทั้งพร็อพเพอร์ตี้สำหรับเข้าถึงองค์ประกอบอื่น เช่น `nextElementSibling` และ `children` กับเมธอดสำหรับค้นหา เช่น `getElementsByTagName` และ `querySelector`

    เบราว์เซอร์รองรับทั้ง HTML, XML และ SVG เราจึงใช้ `Element` แทนองค์ประกอบใน XML ได้ และยังมีคลาสเฉพาะที่สืบทอดจาก `Element` เช่น `SVGElement` กับ `HTMLElement` บทนี้เราจะเน้นที่ `HTMLElement`

- [HTMLElement](https://html.spec.whatwg.org/multipage/dom.html#htmlelement) เป็นคลาสพื้นฐานขององค์ประกอบ HTML ทุกตัว เราจะทำงานกับคลาสนี้บ่อยที่สุด

    คลาสขององค์ประกอบ HTML แต่ละชนิดที่สืบทอดจาก `HTMLElement` มีหลายคลาส เช่น
    - [HTMLInputElement](https://html.spec.whatwg.org/multipage/forms.html#htmlinputelement) สำหรับ `<input>`
    - [HTMLBodyElement](https://html.spec.whatwg.org/multipage/semantics.html#htmlbodyelement) สำหรับ `<body>`
    - [HTMLAnchorElement](https://html.spec.whatwg.org/multipage/semantics.html#htmlanchorelement) สำหรับ `<a>`
    - และคลาสอื่น ๆ อีกมาก

แท็กอีกหลายตัวมีคลาสของตัวเองที่อาจเพิ่มพร็อพเพอร์ตี้หรือเมธอดเฉพาะเข้ามา ส่วน `<span>`, `<section>` และ `<article>` ไม่มีพร็อพเพอร์ตี้เฉพาะเพิ่มเข้ามา เราจึงใช้พร็อพเพอร์ตี้ที่ได้จาก `HTMLElement` ได้เหมือนกันทั้งสามตัว

ถ้าอยากรู้ว่าโหนดหนึ่งมีพร็อพเพอร์ตี้และเมธอดอะไรให้ใช้บ้าง เราจึงต้องดูตลอดสายการสืบทอด

ลองดูออบเจ็กต์ใน DOM ที่แทน `<input>` ซึ่งเป็นอินสแตนซ์ (instance) ของคลาส [HTMLInputElement](https://html.spec.whatwg.org/multipage/forms.html#htmlinputelement)

ถ้าไล่จากคลาสของ `<input>` ขึ้นไปทีละระดับ จะเห็นที่มาของพร็อพเพอร์ตี้และเมธอดต่าง ๆ ดังนี้

- `HTMLInputElement` มีพร็อพเพอร์ตี้เฉพาะของช่องรับข้อมูล
- `HTMLElement` มีเมธอดที่องค์ประกอบ HTML ใช้ร่วมกัน รวมถึง getter และ setter สำหรับอ่านและกำหนดค่า
- `Element` มีเมธอดทั่วไปขององค์ประกอบ
- `Node` มีพร็อพเพอร์ตี้ที่โหนดทุกชนิดใน DOM ใช้ร่วมกัน
- `EventTarget` ช่วยให้เราทำงานกับอีเวนต์ได้ ซึ่งเราจะเรียนกันต่อไป
- สุดท้ายยังสืบทอดจาก `Object` ด้วย จึงใช้เมธอดของออบเจ็กต์ธรรมดาอย่าง `hasOwnProperty` ได้

ถ้าอยากรู้ชื่อคลาสของโหนดใน DOM ลองนึกถึงพร็อพเพอร์ตี้ `constructor` ที่มักมีอยู่ในออบเจ็กต์ พร็อพเพอร์ตี้นี้อ้างถึงคอนสตรักเตอร์ (constructor) ของคลาส เราจึงอ่านชื่อได้จาก `constructor.name`

```js run
alert( document.body.constructor.name ); // HTMLBodyElement
```

อีกวิธีคือแปลงออบเจ็กต์เป็นสตริง (string) ผ่าน `toString` อย่างที่ `alert` ทำในตัวอย่างนี้

```js run
alert( document.body ); // [object HTMLBodyElement]
```

เราใช้ `instanceof` ตรวจสอบการสืบทอดได้ด้วย

```js run
alert( document.body instanceof HTMLBodyElement ); // true
alert( document.body instanceof HTMLElement ); // true
alert( document.body instanceof Element ); // true
alert( document.body instanceof Node ); // true
alert( document.body instanceof EventTarget ); // true
```

จะเห็นว่าโหนดใน DOM เป็นออบเจ็กต์ JavaScript ทั่วไปที่คลาสสืบทอดกันผ่านโปรโตไทป์ (prototype)

ลองพิมพ์ `console.dir(elem)` ในคอนโซล (console) ของเบราว์เซอร์โดยให้ `elem` เป็นองค์ประกอบ HTML แล้วกางดูโปรโตไทป์ทีละชั้น เราจะพบทั้ง `HTMLElement.prototype`, `Element.prototype` และโปรโตไทป์อื่น ๆ ถัดขึ้นไป

```smart header="`console.dir(elem)` กับ `console.log(elem)` ต่างกันอย่างไร"
เครื่องมือสำหรับนักพัฒนา (developer tools) ในเบราว์เซอร์ส่วนใหญ่มีคำสั่ง (command) `console.log` และ `console.dir` ไว้แสดงอาร์กิวเมนต์ (argument) ที่เราส่งให้ในคอนโซล สำหรับออบเจ็กต์ JavaScript ทั่วไป ทั้งสองคำสั่งมักแสดงผลคล้ายกัน

แต่ถ้าอาร์กิวเมนต์เป็นองค์ประกอบใน DOM เราจะเห็นความต่างได้ชัด เช่น ใน Chrome

- `console.log(elem)` แสดงองค์ประกอบในรูปต้นไม้ DOM
- `console.dir(elem)` แสดงองค์ประกอบในรูปออบเจ็กต์ DOM จึงสะดวกเวลาต้องการดูพร็อพเพอร์ตี้

ลองใช้ทั้งสองคำสั่งกับ `document.body` ดู
```

````smart header="วิธีอ่าน IDL ในข้อกำหนด"
ในข้อกำหนดของ DOM เราจะพบภาษาเฉพาะสำหรับอธิบายคลาส เรียกว่า [Interface Description Language](https://en.wikipedia.org/wiki/Interface_description_language) หรือ IDL หน้าตาต่างจาก JavaScript เล็กน้อย แต่พอรู้วิธีอ่านก็เข้าใจได้ไม่ยาก

ใน IDL เราจะเห็นชนิดข้อมูล (data type) เขียนอยู่หน้าชื่อพร็อพเพอร์ตี้ เช่น `DOMString` หรือ `boolean`

ลองดูตัวอย่าง IDL แบบย่อพร้อมคอมเมนต์อธิบาย

```js
// กำหนด HTMLInputElement
*!*
// เครื่องหมาย ":" บอกว่า HTMLInputElement สืบทอดจาก HTMLElement
*/!*
interface HTMLInputElement: HTMLElement {
  // ส่วนนี้ระบุพร็อพเพอร์ตี้และเมธอดของ <input>

*!*
  // DOMString หมายถึงค่าของพร็อพเพอร์ตี้เป็นสตริง
*/!*
  attribute DOMString accept;
  attribute DOMString alt;
  attribute DOMString autocomplete;
  attribute DOMString value;

*!*
  // พร็อพเพอร์ตี้ที่มีค่าเป็นบูลีน (boolean) คือ true หรือ false
  attribute boolean autofocus;
*/!*
  ...
*!*
  // ถัดไปเป็นเมธอด โดย void หมายถึงเมธอดนี้ไม่ได้คืนค่า (return) ให้เรานำไปใช้ต่อ
*/!*
  void select();
  ...
}
```
````

## ดูชนิดของโหนดด้วย nodeType

พร็อพเพอร์ตี้ `nodeType` เป็นอีกวิธีที่ใช้กันมานานสำหรับตรวจชนิดของโหนดใน DOM

ค่าที่ได้เป็นตัวเลข (number) เช่น
- `elem.nodeType == 1` สำหรับโหนดองค์ประกอบ
- `elem.nodeType == 3` สำหรับโหนดข้อความ
- `elem.nodeType == 9` สำหรับออบเจ็กต์เอกสาร
- ดูค่าอื่น ๆ ได้ใน[ข้อกำหนด DOM เรื่อง Node](https://dom.spec.whatwg.org/#node)

ลองดูชนิดของ `<body>` โหนดลูก (child node) ตัวแรกของ `<body>` และ `document` ตามลำดับ

```html run
<body>
  <script>
  let elem = document.body;

  // elem เป็นโหนดชนิดไหน?
  alert(elem.nodeType); // 1 คือโหนดองค์ประกอบ

  // โหนดลูกตัวแรกเป็นอะไร?
  alert(elem.firstChild.nodeType); // 3 คือโหนดข้อความจากการขึ้นบรรทัดใหม่และช่องว่าง

  // ออบเจ็กต์เอกสารมี nodeType เป็น 9
  alert( document.nodeType ); // 9
  </script>
</body>
```

ในสคริปต์ (script) ทุกวันนี้ เราใช้ `instanceof` หรือวิธีอื่นที่อาศัยคลาสเพื่อตรวจชนิดของโหนดได้ แต่บางครั้งใช้ `nodeType` ก็สะดวกกว่า เราอ่านค่า `nodeType` ได้อย่างเดียว เปลี่ยนค่าไม่ได้

## อ่านชื่อแท็กด้วย nodeName และ tagName

เมื่อมีโหนดองค์ประกอบใน DOM เราอ่านชื่อแท็กได้จากพร็อพเพอร์ตี้ `nodeName` หรือ `tagName`

ลองใช้ทั้งสองตัวกับ `document.body`

```js run
alert( document.body.nodeName ); // BODY
alert( document.body.tagName ); // BODY
```

แล้ว `tagName` กับ `nodeName` ต่างกันตรงไหน?

คำตอบอยู่ในชื่อของพร็อพเพอร์ตี้ทั้งสองตัว

- `tagName` มีเฉพาะโหนดที่เป็น `Element`
- `nodeName` มีในทุกโหนดที่เป็น `Node`
    - สำหรับองค์ประกอบ ค่าที่ได้เหมือนกับ `tagName`
    - สำหรับโหนดชนิดอื่น เช่น ข้อความหรือคอมเมนต์ เราจะได้สตริงที่บอกชนิดของโหนดนั้น

ที่เป็นอย่างนี้เพราะ `tagName` มาจากคลาส `Element` ส่วน `nodeName` มาจาก `Node` จึงใช้ดูข้อมูลของโหนดชนิดอื่นได้ด้วย

ลองเปรียบเทียบค่า `tagName` กับ `nodeName` ของโหนดคอมเมนต์และ `document` ดู


```html run
<body><!-- comment -->

  <script>
    // ดูโหนดคอมเมนต์
    alert( document.body.firstChild.tagName ); // undefined เพราะคอมเมนต์ไม่ใช่องค์ประกอบ
    alert( document.body.firstChild.nodeName ); // #comment

    // ดูโหนดเอกสาร
    alert( document.tagName ); // undefined เพราะ document ไม่ใช่องค์ประกอบ
    alert( document.nodeName ); // #document
  </script>
</body>
```

ถ้าเราทำงานกับองค์ประกอบอย่างเดียว จะใช้ `tagName` หรือ `nodeName` ก็ได้ผลเหมือนกัน

```smart header="ตัวพิมพ์ใหญ่และเล็กในชื่อแท็ก HTML กับ XML"
เบราว์เซอร์อ่านเอกสารได้ทั้งในโหมด (mode) HTML และโหมด XML หน้าเว็บทั่วไปใช้โหมด HTML ส่วนเอกสารที่ส่งมาเป็น XML เช่น XHTML ที่มีส่วนหัว (header) `Content-Type: application/xhtml+xml` เบราว์เซอร์จะอ่านในโหมด XML

ในโหมด HTML ค่า `tagName` และ `nodeName` ขององค์ประกอบ HTML จะเป็นตัวพิมพ์ใหญ่เสมอ ไม่ว่าจะเขียน `<body>` หรือ `<BoDy>` เราก็ได้ `BODY`

ในโหมด XML ตัวพิมพ์เล็กและใหญ่จะคงตามที่เขียนไว้ ทุกวันนี้เราไม่ค่อยได้ใช้โหมดนี้กับหน้าเว็บ
```


## อ่านและแก้ไขเนื้อหาภายในด้วย innerHTML

พร็อพเพอร์ตี้ [innerHTML](https://w3c.github.io/DOM-Parsing/#the-innerhtml-mixin) ให้เราอ่าน HTML ที่อยู่ข้างในองค์ประกอบออกมาเป็นสตริง

เราเขียนค่าใหม่ลงไปได้ด้วย จึงใช้เปลี่ยนเนื้อหาบนหน้าเว็บได้ทั้งส่วนในคราวเดียว

ตัวอย่างนี้แสดงเนื้อหาปัจจุบันของ `document.body` แล้วแทนที่เนื้อหาทั้งหมดด้วยข้อความใหม่

```html run
<body>
  <p>A paragraph</p>
  <div>A div</div>

  <script>
    alert( document.body.innerHTML ); // อ่านเนื้อหาปัจจุบัน
    document.body.innerHTML = 'The new BODY!'; // แทนที่เนื้อหาเดิม
  </script>

</body>
```

ถ้าเราลองใส่ HTML ที่เขียนไว้ไม่ครบ เบราว์เซอร์ก็ช่วยเติมส่วนที่ขาดให้

```html run
<body>

  <script>
    document.body.innerHTML = '<b>test'; // ลืมปิดแท็ก
    alert( document.body.innerHTML ); // <b>test</b> เบราว์เซอร์ปิดแท็กให้แล้ว
  </script>

</body>
```

```smart header="สคริปต์ที่แทรกด้วย innerHTML จะไม่ทำงาน"
ถ้าเราใช้ `innerHTML` แทรกแท็ก `<script>` ลงในเอกสาร แท็กนั้นจะเป็นส่วนหนึ่งของ HTML แต่เบราว์เซอร์จะไม่รันสคริปต์ในแท็กนั้น
```

### ระวัง innerHTML += เขียนทับเนื้อหาทั้งหมด

เราใช้ `elem.innerHTML+="more html"` เพื่อต่อ HTML ท้ายเนื้อหาเดิมได้

เช่น ถ้าอยากเพิ่มข้อความใน `chatDiv` เราอาจเขียนแบบนี้

```js
chatDiv.innerHTML += "<div>Hello<img src='smile.gif'/> !</div>";
chatDiv.innerHTML += "How goes?";
```

ตรงนี้ต้องระวัง แม้ผลที่เห็นจะเหมือนมีข้อความเพิ่มต่อท้าย แต่ที่เกิดขึ้นจริงคือ *การเขียนทับเนื้อหาทั้งหมด*

สองบรรทัดต่อไปนี้ทำงานเหมือนกัน

```js
elem.innerHTML += "...";
// เป็นวิธีเขียนย่อของบรรทัดนี้
*!*
elem.innerHTML = elem.innerHTML + "..."
*/!*
```

เมื่อเราใช้ `innerHTML +=` เบราว์เซอร์จะนำ HTML เดิมมาต่อกับสตริงใหม่ แล้วจัดการกับเนื้อหาในองค์ประกอบดังนี้

1. ลบเนื้อหาเดิมออก
2. สร้างเนื้อหาขึ้นใหม่ทั้งหมดจากค่า `innerHTML` ที่ได้หลังต่อสตริง

**เมื่อสร้างเนื้อหาขึ้นใหม่ เบราว์เซอร์อาจต้องโหลดรูปภาพและทรัพยากรอื่น ๆ ในส่วนนั้นอีกครั้ง**

ในตัวอย่าง `chatDiv` พอถึงบรรทัด `chatDiv.innerHTML+="How goes?"` เบราว์เซอร์จะสร้างองค์ประกอบรูปภาพขึ้นใหม่และต้องใช้ไฟล์ (file) `smile.gif` อีกครั้ง ถ้ารูปอยู่ในแคช (cache) ก็อาจนำมาใช้ได้เลย แต่ถ้า `chatDiv` มีข้อความและรูปภาพจำนวนมาก เราอาจสังเกตเห็นช่วงที่เบราว์เซอร์สร้างเนื้อหาขึ้นใหม่ได้ชัด

ยังมีผลข้างเคียงอื่น ๆ อีก เช่น ถ้าผู้ใช้ลากเมาส์เลือกข้อความไว้ พอเราเขียน `innerHTML` ใหม่ เบราว์เซอร์ส่วนใหญ่จะยกเลิกการเลือกนั้น และถ้าผู้ใช้พิมพ์ข้อความลงใน `<input>` ข้อความที่เพิ่งพิมพ์ก็อาจหายไปด้วย

โชคดีที่ยังมีวิธีอื่นในการเพิ่ม HTML เราจะได้เรียนกันเร็ว ๆ นี้

## อ่าน HTML ขององค์ประกอบทั้งตัวด้วย outerHTML

พร็อพเพอร์ตี้ `outerHTML` ให้ HTML ขององค์ประกอบทั้งตัว ครอบคลุมทั้งเนื้อหาที่อ่านได้จาก `innerHTML` และแท็กขององค์ประกอบนั้นเอง

ลองอ่าน `outerHTML` ของ `<div>` ดู

```html run
<div id="elem">Hello <b>World</b></div>

<script>
  alert(elem.outerHTML); // <div id="elem">Hello <b>World</b></div>
</script>
```

**ระวังเวลาเขียนค่าให้ `outerHTML` เพราะเบราว์เซอร์จะนำองค์ประกอบเดิมออกจาก DOM แล้วใส่ HTML ใหม่ลงไปแทนที่**

จุดนี้ต่างจากการเขียน `innerHTML` และอาจทำให้เราแปลกใจได้

ลองทายว่า `alert` ในตัวอย่างนี้จะแสดงอะไร

```html run
<div>Hello, world!</div>

<script>
  let div = document.querySelector('div');

*!*
  // แทนที่ div ใน DOM ด้วย <p>...</p>
*/!*
  div.outerHTML = '<p>A new element</p>'; // (*)

*!*
  // ตัวแปร div ยังอ้างถึงออบเจ็กต์เดิมอยู่!
*/!*
  alert(div.outerHTML); // <div>Hello, world!</div> (**)
</script>
```

ทำไมเรายังเห็น `<div>Hello, world!</div>` อยู่ล่ะ?

ที่บรรทัด `(*)` เราแทนที่ `<div>` ด้วย `<p>A new element</p>` ถ้าไปดูใน DOM ก็จะเห็น `<p>` อยู่ตรงที่ `<div>` เคยอยู่ แต่พอถึงบรรทัด `(**)` ตัวแปร (variable) `div` ยังมีค่าเดิม

สาเหตุคือการกำหนดค่าให้ `outerHTML` ไม่ได้แก้ไขออบเจ็กต์ที่ `div` อ้างถึง เบราว์เซอร์เพียงถอดออบเจ็กต์นั้นออกจาก DOM แล้วนำ HTML ใหม่ไปใส่ในตำแหน่งเดิม

สรุปแล้ว บรรทัด `div.outerHTML=...` มีผลดังนี้
- องค์ประกอบ `<div>` เดิมถูกนำออกจากเอกสาร
- `<p>A new element</p>` เข้ามาอยู่แทนที่
- ตัวแปร `div` ยังอ้างถึงองค์ประกอบเดิม ส่วนองค์ประกอบใหม่ยังไม่ได้เก็บไว้ในตัวแปรใด

ข้อผิดพลาด (error) ที่เกิดขึ้นได้ง่ายคือ หลังเขียน `div.outerHTML` แล้ว เราใช้ `div` ต่อโดยคิดว่าข้างในมีเนื้อหาใหม่แล้ว ความคิดนี้ใช้ได้กับการเขียน `innerHTML` แต่ใช้ไม่ได้กับ `outerHTML`

ดังนั้นถ้าเราเขียน `elem.outerHTML` แล้วอยากทำงานกับองค์ประกอบใหม่ ให้ค้นหาใน DOM อีกครั้ง เพราะ `elem` ยังคงอ้างถึงองค์ประกอบเดิม

## อ่านเนื้อหาของโหนดข้อความด้วย nodeValue และ data

ในบรรดาโหนดที่เรากำลังดูอยู่ มีเฉพาะโหนดองค์ประกอบที่ใช้ `innerHTML` ได้

ส่วนโหนดข้อความและโหนดคอมเมนต์มีพร็อพเพอร์ตี้สำหรับจัดการเนื้อหาคือ `nodeValue` กับ `data` สองตัวนี้มีรายละเอียดในข้อกำหนดต่างกันเล็กน้อย แต่ใช้งานในตัวอย่างของเราได้เหมือนกัน เราจะใช้ `data` เพราะเขียนสั้นกว่า

ลองอ่านข้อความจากโหนดข้อความและโหนดคอมเมนต์ที่อยู่ถัดกัน

```html run height="50"
<body>
  Hello
  <!-- Comment -->
  <script>
    let text = document.body.firstChild;
*!*
    alert(text.data); // Hello พร้อมอักขระขึ้นบรรทัดใหม่และช่องว่างที่อยู่รอบ ๆ
*/!*

    let comment = text.nextSibling;
*!*
    alert(comment.data); // Comment พร้อมช่องว่างข้างหน้าและข้างหลัง
*/!*
  </script>
</body>
```

เราคงพอนึกออกว่าทำไมถึงอยากอ่านหรือแก้โหนดข้อความ แล้วคอมเมนต์ล่ะ เราจะอ่านไปทำไม?

บางครั้งนักพัฒนาฝังข้อมูลหรือคำสั่งสำหรับแม่แบบ (template) ไว้ในคอมเมนต์ HTML อย่างในตัวอย่างนี้

```html
<!-- if isAdmin -->
  <div>Welcome, Admin!</div>
<!-- /if -->
```

จากนั้น JavaScript ก็อ่านคำสั่งที่ฝังไว้ผ่านพร็อพเพอร์ตี้ `data` แล้วนำไปประมวลผลต่อได้

## อ่านและเขียนข้อความล้วนด้วย textContent

`textContent` ให้เราเข้าถึง *ข้อความ* ภายในองค์ประกอบ รวมถึงข้อความที่ซ้อนอยู่ข้างใน โดยไม่มีแท็ก HTML ติดมาด้วย

ลองดูตัวอย่างนี้

```html run
<div id="news">
  <h1>Headline!</h1>
  <p>Martians attack people!</p>
</div>

<script>
  // ได้ทั้ง Headline! และ Martians attack people! รวมถึงช่องว่างและอักขระขึ้นบรรทัดใหม่
  alert(news.textContent);
</script>
```

จะเห็นว่าเราได้เฉพาะข้อความ เหมือนกับตัดแท็กทั้งหมดออกแล้วเก็บข้อความข้างในไว้

ในงานทั่วไปเราไม่ค่อยต้องอ่านข้อความทั้งหมดในลักษณะนี้

**สิ่งที่มีประโยชน์มากกว่าคือการเขียนค่าให้ `textContent` เพราะช่วยให้เราแสดงข้อความที่ผู้ใช้ป้อนได้โดยไม่ต้องกังวลว่าเบราว์เซอร์จะตีความเป็น HTML**

สมมติว่าเรามีสตริงที่ผู้ใช้พิมพ์เข้ามา แล้วอยากแสดงสตริงนั้นบนหน้าเว็บ

- ถ้ากำหนดค่าให้ `innerHTML` เบราว์เซอร์จะอ่านสตริงเป็น HTML และประมวลผลแท็กต่าง ๆ ในนั้น
- ถ้ากำหนดค่าให้ `textContent` เบราว์เซอร์จะถือว่าอักขระ (character) ทุกตัวในสตริงเป็นข้อความตามที่เขียน

ลองรันตัวอย่างนี้แล้วกดยืนยันโดยใช้ชื่อที่มีมาให้ จากนั้นเปรียบเทียบผลทั้งสองแบบ

```html run
<div id="elem1"></div>
<div id="elem2"></div>

<script>
  let name = prompt("What's your name?", "<b>Winnie-the-Pooh!</b>");

  elem1.innerHTML = name;
  elem2.textContent = name;
</script>
```

1. `<div>` ตัวแรกรับชื่อในรูป HTML เบราว์เซอร์จึงตีความ `<b>` เป็นแท็ก และแสดงชื่อเป็นตัวหนา
2. `<div>` ตัวที่สองรับชื่อในรูปข้อความ เราจึงเห็น `<b>Winnie-the-Pooh!</b>` ครบทุกตัวอักษร

ส่วนใหญ่สิ่งที่เราต้องการจากผู้ใช้คือข้อความธรรมดา การกำหนดค่าให้ `textContent` ในองค์ประกอบที่ใช้แสดงข้อความจึงตรงกับงานนี้ และช่วยป้องกันไม่ให้ผู้ใช้แทรก HTML ที่เราไม่ได้ตั้งใจให้มีบนหน้าเว็บ

## ซ่อนองค์ประกอบด้วย hidden

เราใช้แอตทริบิวต์ (attribute) `hidden` ใน HTML หรือพร็อพเพอร์ตี้ `hidden` ใน DOM เพื่อกำหนดว่าจะซ่อนองค์ประกอบหรือไม่

ลองดูทั้งแบบที่เขียนไว้ใน HTML และแบบที่กำหนดค่าด้วย JavaScript

```html run height="80"
<div>Both divs below are hidden</div>

<div hidden>With the attribute "hidden"</div>

<div id="elem">JavaScript assigned the property "hidden"</div>

<script>
  elem.hidden = true;
</script>
```

ในตัวอย่างนี้ `hidden` ให้ผลเหมือน `style="display:none"` แต่เขียนสั้นกว่า

ถ้าสลับค่า `hidden` ทุกวินาที เราก็จะได้องค์ประกอบที่กะพริบได้


```html run height=50
<div id="elem">A blinking element</div>

<script>
  setInterval(() => elem.hidden = !elem.hidden, 1000);
</script>
```

## พร็อพเพอร์ตี้อื่น ๆ ขององค์ประกอบใน DOM

องค์ประกอบใน DOM ยังมีพร็อพเพอร์ตี้อีกมาก หลายตัวขึ้นอยู่กับคลาสขององค์ประกอบนั้น เช่น

- `value` คือค่าของ `<input>`, `<select>` หรือ `<textarea>` ซึ่งอยู่ในคลาส `HTMLInputElement`, `HTMLSelectElement` และ `HTMLTextAreaElement` ตามลำดับ
- `href` คือที่อยู่ปลายทางของลิงก์ `<a href="...">` ในคลาส `HTMLAnchorElement`
- `id` คือค่าของแอตทริบิวต์ `id` ซึ่งใช้ได้กับองค์ประกอบ HTML ทุกตัว
- และพร็อพเพอร์ตี้อื่น ๆ อีกมาก

เช่น เราอ่านทั้งชนิดของช่องรับข้อมูล ค่า `id` และค่าที่อยู่ในช่องนั้นได้โดยตรง

```html run height="80"
<input type="text" id="elem" value="value">

<script>
  alert(elem.type); // "text"
  alert(elem.id); // "elem"
  alert(elem.value); // value
</script>
```

แอตทริบิวต์มาตรฐานส่วนใหญ่ของ HTML มีพร็อพเพอร์ตี้ใน DOM ที่สอดคล้องกัน เราจึงเข้าถึงได้แบบในตัวอย่าง

ถ้าอยากรู้ว่าคลาสใดรองรับพร็อพเพอร์ตี้อะไรบ้าง เราเปิดดูรายการทั้งหมดในข้อกำหนดได้ เช่น ดูรายละเอียดของ `HTMLInputElement` ได้ที่ <https://html.spec.whatwg.org/#htmlinputelement>

ถ้าอยากดูอย่างรวดเร็วหรืออยากรู้ว่าเบราว์เซอร์ที่ใช้อยู่รองรับอะไรบ้าง ให้ลองพิมพ์ `console.dir(elem)` แล้วกางดูพร็อพเพอร์ตี้ หรือเปิดแท็บ (tab) Elements ในเครื่องมือสำหรับนักพัฒนาแล้วดูส่วน “DOM properties”

## สรุปพร็อพเพอร์ตี้ของโหนดใน DOM

แต่ละโหนดใน DOM เป็นออบเจ็กต์ของคลาสใดคลาสหนึ่ง คลาสเหล่านี้สืบทอดกันเป็นลำดับชั้น พร็อพเพอร์ตี้และเมธอดที่เราใช้ได้จึงมาจากทั้งคลาสของโหนดเองและคลาสที่สืบทอดมา

พร็อพเพอร์ตี้หลักที่เราได้ลองใช้มีดังนี้

`nodeType`
: ใช้ดูชนิดของโหนด โดย `1` หมายถึงโหนดองค์ประกอบ `3` หมายถึงโหนดข้อความ ส่วนโหนดชนิดอื่นก็มีหมายเลขของตัวเอง พร็อพเพอร์ตี้นี้อ่านได้อย่างเดียว

`nodeName/tagName`
: สำหรับองค์ประกอบ ทั้งสองตัวให้ชื่อแท็ก ในเอกสาร HTML เราจะได้ชื่อแท็ก HTML เป็นตัวพิมพ์ใหญ่ ส่วนใน XML จะคงตัวพิมพ์ตามเดิม สำหรับโหนดชนิดอื่น เราดูชื่อที่บอกชนิดโหนดได้จาก `nodeName` ทั้งสองพร็อพเพอร์ตี้อ่านได้อย่างเดียว

`innerHTML`
: HTML ที่อยู่ข้างในองค์ประกอบ อ่านและแก้ไขได้

`outerHTML`
: HTML ขององค์ประกอบทั้งตัว เมื่อเขียนค่าให้ `elem.outerHTML` เบราว์เซอร์จะใส่ HTML ใหม่แทนที่องค์ประกอบเดิมใน DOM ส่วน `elem` ยังอ้างถึงออบเจ็กต์เดิม

`nodeValue/data`
: เนื้อหาของโหนดอย่างโหนดข้อความและโหนดคอมเมนต์ ทั้งสองพร็อพเพอร์ตี้อ่านและแก้ไขได้ ให้ผลคล้ายกัน โดยทั่วไปเราใช้ `data`

`textContent`
: ข้อความในองค์ประกอบโดยไม่รวมแท็ก เมื่อเขียนค่าให้ `textContent` อักขระพิเศษและแท็กต่าง ๆ จะกลายเป็นข้อความธรรมดา เราจึงใช้แสดงข้อความจากผู้ใช้ได้โดยไม่เปิดให้แทรก HTML

`hidden`
: เมื่อกำหนดเป็น `true` ในตัวอย่างนี้ องค์ประกอบจะถูกซ่อนเหมือนใช้ CSS `display:none`

โหนดใน DOM ยังมีพร็อพเพอร์ตี้อื่นตามคลาสของตัวเอง เช่น `<input>` ในคลาส `HTMLInputElement` มี `value` กับ `type` ส่วน `<a>` ในคลาส `HTMLAnchorElement` มี `href` แอตทริบิวต์มาตรฐานส่วนใหญ่ของ HTML มีพร็อพเพอร์ตี้ที่สอดคล้องกันใน DOM

ถึงอย่างนั้น แอตทริบิวต์ใน HTML กับพร็อพเพอร์ตี้ใน DOM ก็ไม่ได้เหมือนกันเสมอไป บทหน้าเราจะมาดูกันว่าต่างกันอย่างไร
