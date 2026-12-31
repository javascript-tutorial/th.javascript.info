# แอตทริบิวต์ (attribute) กับพร็อพเพอร์ตี้ (property)

เมื่อเบราว์เซอร์ (browser) โหลดหน้าเว็บ ก็จะอ่านและแยกวิเคราะห์ (parse) HTML เพื่อสร้างออบเจ็กต์ (object) ใน DOM สำหรับโหนดองค์ประกอบ (element node) แอตทริบิวต์มาตรฐานของ HTML ส่วนใหญ่จะมีพร็อพเพอร์ตี้ที่สอดคล้องกันอยู่ในออบเจ็กต์นั้นโดยอัตโนมัติ

เช่น ถ้าเราเขียนแท็ก (tag) ว่า `<body id="page">` เมื่ออ่าน `document.body.id` ก็จะได้ค่า `"page"`

แอตทริบิวต์กับพร็อพเพอร์ตี้ไม่ได้จับคู่กันแบบหนึ่งต่อหนึ่งเสมอไป ในบทนี้เราจะลองใช้ทั้งสองอย่างแล้วดูกันว่าเมื่อไรจะได้ค่าเหมือนกัน และเมื่อไรจะได้ค่าต่างกัน

## พร็อพเพอร์ตี้ใน DOM

เราเห็นกันมาแล้วว่า DOM มีพร็อพเพอร์ตี้ให้ใช้มากมาย ถ้าที่มีอยู่ยังไม่พอ เราก็เพิ่มเองได้

ที่ทำได้อย่างนี้ก็เพราะโหนด (node) ใน DOM เป็นออบเจ็กต์ JavaScript ที่เราแก้ไขได้เหมือนออบเจ็กต์ทั่วไป

ลองเพิ่มพร็อพเพอร์ตี้ใหม่ให้ `document.body` ดู

```js run
document.body.myData = {
  name: 'Caesar',
  title: 'Imperator'
};

alert(document.body.myData.title); // Imperator
```

เราเพิ่มเมธอด (method) ได้ด้วย

```js run
document.body.sayTagName = function() {
  alert(this.tagName);
};

document.body.sayTagName(); // BODY (ในเมธอดนี้ "this" คือ document.body)
```

เรายังแก้ไขโปรโตไทป์ (prototype) ที่มีอยู่แล้ว เช่น `Element.prototype` เพื่อเพิ่มเมธอดให้ทุกองค์ประกอบ (element) ได้อีกด้วย

```js run
Element.prototype.sayHi = function() {
  alert(`Hello, I'm ${this.tagName}`);
};

document.documentElement.sayHi(); // Hello, I'm HTML
document.body.sayHi(); // Hello, I'm BODY
```

พร็อพเพอร์ตี้และเมธอดใน DOM จึงทำงานเหมือนกับในออบเจ็กต์ JavaScript ทั่วไป

- เรากำหนดค่าให้พร็อพเพอร์ตี้ที่เพิ่มเองได้ทุกชนิด
- ชื่อแยกตัวพิมพ์ใหญ่กับตัวพิมพ์เล็ก (case-sensitive) เช่น ต้องเขียน `elem.nodeType` ถ้าเขียน `elem.NoDeTyPe` จะถือว่าเป็นคนละชื่อ

## แอตทริบิวต์ใน HTML

ใน HTML เราเขียนแอตทริบิวต์ไว้ในแท็กได้ เมื่อเบราว์เซอร์อ่าน HTML เพื่อสร้างออบเจ็กต์ใน DOM เบราว์เซอร์จะรู้จักแอตทริบิวต์ที่เป็น*มาตรฐาน*ของแท็กนั้น และเรามักจะอ่านค่าได้ผ่านพร็อพเพอร์ตี้ใน DOM

เช่น ถ้าองค์ประกอบมี `id` หรือแอตทริบิวต์*มาตรฐาน*อื่นที่มีพร็อพเพอร์ตี้คู่กัน เราก็อ่านค่าผ่านพร็อพเพอร์ตี้นั้นได้เลย ส่วนแอตทริบิวต์ที่เราตั้งชื่อขึ้นเองจะไม่มีพร็อพเพอร์ตี้คู่กันโดยอัตโนมัติ

ลองเทียบ `id` กับ `something` ดู
```html run
<body id="test" something="non-standard">
  <script>
    alert(document.body.id); // test
*!*
    // something อยู่นอกมาตรฐาน จึงไม่มีพร็อพเพอร์ตี้คู่กัน
    alert(document.body.something); // undefined
*/!*
  </script>
</body>
```

แอตทริบิวต์ที่เป็นมาตรฐานขององค์ประกอบหนึ่งอาจไม่ใช่แอตทริบิวต์มาตรฐานของอีกองค์ประกอบหนึ่ง เช่น `"type"` เป็นแอตทริบิวต์มาตรฐานของ `<input>` ([HTMLInputElement](https://html.spec.whatwg.org/#htmlinputelement)) แต่ไม่ได้เป็นแอตทริบิวต์มาตรฐานของ `<body>` ([HTMLBodyElement](https://html.spec.whatwg.org/#htmlbodyelement)) เราดูได้ว่าแต่ละองค์ประกอบรองรับแอตทริบิวต์ใดบ้างจากข้อกำหนด (specification) ของคลาส (class) นั้น

ลองใส่ `type` ไว้ในทั้งสองแท็กแล้วอ่านค่าผ่านพร็อพเพอร์ตี้ดู
```html run
<body id="body" type="...">
  <input id="input" type="text">
  <script>
    alert(input.type); // text
*!*
    alert(body.type); // undefined เพราะ type ไม่ใช่แอตทริบิวต์มาตรฐานของ body จึงไม่มีพร็อพเพอร์ตี้นี้
*/!*
  </script>
</body>
```

แล้วถ้าแอตทริบิวต์อยู่นอกมาตรฐานและไม่มีพร็อพเพอร์ตี้คู่กันใน DOM เราจะเข้าถึงแอตทริบิวต์นั้นได้อย่างไร?

เราใช้เมธอดต่อไปนี้กับแอตทริบิวต์ได้ทุกตัว

- `elem.hasAttribute(name)` ตรวจว่ามีแอตทริบิวต์ชื่อนี้หรือไม่
- `elem.getAttribute(name)` อ่านค่าแอตทริบิวต์
- `elem.setAttribute(name, value)` กำหนดค่าแอตทริบิวต์
- `elem.removeAttribute(name)` ลบแอตทริบิวต์

เมธอดเหล่านี้ทำงานกับแอตทริบิวต์ใน HTML โดยตรง

ถ้าอยากอ่านแอตทริบิวต์ทั้งหมด ใช้ `elem.attributes` ได้ พร็อพเพอร์ตี้นี้ให้คอลเลกชัน (collection) ของออบเจ็กต์จากคลาส [Attr](https://dom.spec.whatwg.org/#attr) ที่มีอยู่แล้วใน DOM แต่ละออบเจ็กต์มีพร็อพเพอร์ตี้ `name` และ `value`

คราวนี้ลองอ่านแอตทริบิวต์ `something` ที่อยู่นอกมาตรฐานด้วย `getAttribute`

```html run
<body something="non-standard">
  <script>
*!*
    alert(document.body.getAttribute('something')); // non-standard
*/!*
  </script>
</body>
```

แอตทริบิวต์ใน HTML มีลักษณะสำคัญสองอย่าง

- ชื่อไม่แยกตัวพิมพ์ใหญ่กับตัวพิมพ์เล็ก (case-insensitive) เช่น `id` กับ `ID` เป็นชื่อเดียวกัน
- ค่าของแอตทริบิวต์เป็นสตริง (string) เสมอ

ลองดูตัวอย่างที่ทั้งอ่าน กำหนดค่า และไล่ดูแอตทริบิวต์ทีละตัว

```html run
<body>
  <div id="elem" about="Elephant"></div>

  <script>
    alert( elem.getAttribute('About') ); // (1) อ่านค่าได้ 'Elephant'

    elem.setAttribute('Test', 123); // (2) กำหนดค่า

    alert( elem.outerHTML ); // (3) ลองดูใน HTML จะเห็นแอตทริบิวต์ที่เพิ่งเพิ่ม

    for (let attr of elem.attributes) { // (4) แสดงแอตทริบิวต์ทั้งหมด
      alert( `${attr.name} = ${attr.value}` );
    }
  </script>
</body>
```

ลองไล่ดูทีละขั้น

1. `getAttribute('About')` ใช้ `A` ตัวใหญ่ แต่ใน HTML เขียน `about` ด้วยตัวพิมพ์เล็กทั้งหมด เราก็ยังอ่านค่าได้ เพราะชื่อแอตทริบิวต์ไม่แยกตัวพิมพ์ใหญ่กับตัวพิมพ์เล็ก
2. ค่าที่เราส่งให้ `setAttribute` จะแปลงเป็นสตริงก่อนเก็บ ในที่นี้เราส่งตัวเลข (number) `123` จึงได้ค่า `"123"`
3. ใน `outerHTML` เราเห็นแอตทริบิวต์ทั้งหมด รวมถึงตัวที่เพิ่งเพิ่มเข้าไป
4. เราวนดูสมาชิกในคอลเลกชัน `attributes` ได้ทีละตัว (iterable) ในนั้นมีทุกแอตทริบิวต์ขององค์ประกอบ ทั้งที่เป็นมาตรฐานและอยู่นอกมาตรฐาน แต่ละตัวเป็นออบเจ็กต์ที่มีพร็อพเพอร์ตี้ `name` กับ `value`

## เมื่อค่าใน HTML กับ DOM เปลี่ยนตามกัน

เมื่อเราเปลี่ยนค่าแอตทริบิวต์มาตรฐาน พร็อพเพอร์ตี้ที่สะท้อนค่าแอตทริบิวต์นั้นจะเปลี่ยนตามโดยอัตโนมัติ โดยทั่วไปเมื่อเราเปลี่ยนค่าพร็อพเพอร์ตี้ แอตทริบิวต์ก็เปลี่ยนตามด้วย แต่มีข้อยกเว้นอยู่บ้าง

ลองเปลี่ยนค่า `id` ผ่านแอตทริบิวต์แล้วอ่านจากพร็อพเพอร์ตี้ จากนั้นลองสลับกันดู

```html run
<input>

<script>
  let input = document.querySelector('input');

  // เปลี่ยนแอตทริบิวต์ => พร็อพเพอร์ตี้เปลี่ยนตาม
  input.setAttribute('id', 'id');
  alert(input.id); // id (เปลี่ยนตามแล้ว)

  // เปลี่ยนพร็อพเพอร์ตี้ => แอตทริบิวต์เปลี่ยนตาม
  input.id = 'newId';
  alert(input.getAttribute('id')); // newId (เปลี่ยนตามแล้ว)
</script>
```

ข้อยกเว้นหนึ่งคือ `input.value` ในช่องกรอกข้อความ เมื่อเริ่มต้น พอเราเปลี่ยนแอตทริบิวต์ `value` ค่าของพร็อพเพอร์ตี้ก็เปลี่ยนตาม แต่ถ้าเราเปลี่ยนพร็อพเพอร์ตี้ แอตทริบิวต์จะยังคงค่าเดิม

```html run
<input>

<script>
  let input = document.querySelector('input');

  // เปลี่ยนแอตทริบิวต์ => พร็อพเพอร์ตี้เปลี่ยนตาม
  input.setAttribute('value', 'text');
  alert(input.value); // text

*!*
  // คราวนี้เปลี่ยนพร็อพเพอร์ตี้ แต่แอตทริบิวต์ไม่เปลี่ยนตาม
  input.value = 'newValue';
  alert(input.getAttribute('value')); // text (ยังเป็นค่าเดิม)
*/!*
</script>
```

ในตัวอย่างนี้
- ตอนแรกเรากำหนดค่าแอตทริบิวต์ `value` เป็น `"text"` พร็อพเพอร์ตี้ `input.value` จึงมีค่าเป็น `"text"` ด้วย
- พอเรากำหนด `input.value` เป็น `"newValue"` แอตทริบิวต์ก็ยังมีค่าเป็น `"text"`

ความต่างนี้มีประโยชน์เวลาผู้ใช้พิมพ์ข้อความลงไป ค่าปัจจุบันใน `input.value` จะเปลี่ยนไปตามที่พิมพ์ แต่เรายังอ่านค่าเริ่มต้นจากแอตทริบิวต์ใน HTML ได้ ถ้าต้องการกลับไปใช้ค่าเดิม

## ชนิดข้อมูล (data type) ของพร็อพเพอร์ตี้ใน DOM

ค่าของพร็อพเพอร์ตี้ใน DOM มีได้หลายชนิด เช่น `input.checked` ของช่องทำเครื่องหมาย (checkbox) เป็นบูลีน (boolean)

```html run
<input id="input" type="checkbox" checked> checkbox

<script>
  alert(input.getAttribute('checked')); // ค่าแอตทริบิวต์เป็นสตริงว่าง
  alert(input.checked); // ค่าพร็อพเพอร์ตี้เป็น true
</script>
```

อีกตัวอย่างหนึ่งคือ `style` ถ้าอ่านค่าแอตทริบิวต์ เราจะได้สตริง แต่ถ้าอ่านค่าพร็อพเพอร์ตี้ เราจะได้ออบเจ็กต์ ชื่อที่ `alert(div.style)` แสดงอาจต่างกันตามเบราว์เซอร์ เช่น `[object CSSStyleDeclaration]` หรือ `[object CSSStyleProperties]` แต่ในตัวอย่างนี้เราอ่าน `div.style.color` ได้ค่า `red` เหมือนกัน

```html run
<div id="div" style="color:red;font-size:120%">Hello</div>

<script>
  // สตริง
  alert(div.getAttribute('style')); // color:red;font-size:120%

  // ออบเจ็กต์
  alert(div.style); // [object CSSStyleDeclaration]
  alert(div.style.color); // red
</script>
```

อย่างไรก็ตาม พร็อพเพอร์ตี้ส่วนใหญ่ที่ตรงกับแอตทริบิวต์มีค่าเป็นสตริง

แม้ทั้งสองค่าจะเป็นสตริง แต่ในบางกรณีที่พบไม่บ่อย ข้อความที่ได้อาจต่างกัน เช่น ถ้าเราใส่ URL แบบสัมพัทธ์ (relative URL) หรือใส่แค่ `#hash` ในแอตทริบิวต์ `href` ของลิงก์ (link) พร็อพเพอร์ตี้ `href` ใน DOM จะให้ URL *แบบเต็ม* (absolute URL) ที่คำนวณจาก URL ฐาน (base URL) ของเอกสาร (document)

ลองดูค่าที่ได้จาก `href="#hello"`

```html height=30 run
<a id="a" href="#hello">link</a>
<script>
  // แอตทริบิวต์
  alert(a.getAttribute('href')); // #hello

  // พร็อพเพอร์ตี้
  alert(a.href ); // URL แบบเต็ม เช่น http://site.com/page#hello
</script>
```

ถ้าต้องการอ่านค่า `href` หรือแอตทริบิวต์อื่นตามที่ระบุไว้ใน HTML โดยตรง ให้ใช้ `getAttribute`


## แอตทริบิวต์ที่ตั้งชื่อเองกับ dataset

เวลาเขียน HTML เราใช้แอตทริบิวต์มาตรฐานกันอยู่แล้ว แล้วแอตทริบิวต์ที่เราตั้งชื่อขึ้นเองล่ะ มีประโยชน์อย่างไร?

บางครั้งเราต้องการส่งข้อมูลของเราเองจาก HTML ไปให้ JavaScript หรือทำเครื่องหมายที่องค์ประกอบใน HTML เพื่อให้ JavaScript รู้ว่าจะทำอะไรกับองค์ประกอบนั้น

เช่น ในโค้ด (code) นี้เราใช้ `show-info` บอกว่าตรงไหนให้แสดงชื่อ ตรงไหนให้แสดงอายุ

```html run
<!-- ทำเครื่องหมายที่ div นี้เพื่อให้แสดง "name" -->
<div *!*show-info="name"*/!*></div>
<!-- ส่วนตรงนี้ให้แสดงอายุ -->
<div *!*show-info="age"*/!*></div>

<script>
  // โค้ดจะหาองค์ประกอบที่ทำเครื่องหมายไว้แล้วแสดงข้อมูลตามที่ระบุ
  let user = {
    name: "Pete",
    age: 25
  };

  for(let div of document.querySelectorAll('[show-info]')) {
    // อ่านชื่อข้อมูลที่ต้องการ แล้วใส่ค่าลงใน div
    let field = div.getAttribute('show-info');
    div.innerHTML = user[field]; // ตัวแรกให้แสดง Pete ตาม "name" ตัวถัดไปให้แสดง 25 ตาม "age"
  }
</script>
```

เรายังใช้แอตทริบิวต์ที่ตั้งชื่อเองกำหนดรูปแบบการแสดงผลขององค์ประกอบได้ด้วย

สมมติว่าเราเก็บสถานะของคำสั่งซื้อไว้ในแอตทริบิวต์ `order-state` แล้วใช้ CSS กำหนดสีตามสถานะ

```html run
<style>
  /* เลือกรูปแบบการแสดงผลตามค่าแอตทริบิวต์ "order-state" ที่เราตั้งชื่อเอง */
  .order[order-state="new"] {
    color: green;
  }

  .order[order-state="pending"] {
    color: blue;
  }

  .order[order-state="canceled"] {
    color: red;
  }
</style>

<div class="order" order-state="new">
  A new order.
</div>

<div class="order" order-state="pending">
  A pending order.
</div>

<div class="order" order-state="canceled">
  A canceled order.
</div>
```

ทำไมในกรณีนี้เราถึงเลือกใช้แอตทริบิวต์ ทั้งที่เราสร้างคลาส CSS อย่าง `.order-state-new`, `.order-state-pending` และ `.order-state-canceled` ได้เหมือนกัน?

ข้อดีคือเวลาเปลี่ยนสถานะ เรากำหนดค่าใหม่ให้แอตทริบิวต์เดิมได้เลย

```js
// สะดวกกว่าการลบคลาสเดิมแล้วเพิ่มคลาสใหม่
div.setAttribute('order-state', 'canceled');
```

แต่อาจเกิดปัญหาได้ถ้าในอนาคต HTML กำหนดให้ชื่อที่เราคิดขึ้นเองเป็นแอตทริบิวต์มาตรฐาน และเบราว์เซอร์เริ่มทำอะไรบางอย่างกับแอตทริบิวต์นี้ เพราะ HTML ยังพัฒนาต่อไปและมีแอตทริบิวต์ใหม่ ๆ เพิ่มเข้ามาอยู่เรื่อย ๆ ถ้าชื่อไปตรงกัน หน้าเว็บของเราอาจทำงานผิดไปจากที่ตั้งใจ

เพื่อเลี่ยงปัญหาชื่อซ้ำ HTML จึงมีแอตทริบิวต์ [data-*](https://html.spec.whatwg.org/#embedding-custom-non-visible-data-with-the-data-*-attributes) ให้เราใช้

**HTML สงวนชื่อแอตทริบิวต์ที่ขึ้นต้นด้วย `data-` ไว้ให้เราใช้เก็บข้อมูลของเราเอง เราเข้าถึงข้อมูลเหล่านี้ได้ผ่านพร็อพเพอร์ตี้ `dataset`**

เช่น ถ้า `elem` มีแอตทริบิวต์ชื่อ `"data-about"` เราก็อ่านค่าได้จาก `elem.dataset.about`

ลองใช้กับ `<body>` ดู

```html run
<body data-about="Elephants">
<script>
  alert(document.body.dataset.about); // Elephants
</script>
```

ถ้าชื่อมีหลายคำ เช่น `data-order-state` เมื่อตัด `data-` ออกแล้ว ให้เขียนชื่อที่เหลือแบบ camelCase โดยตัดขีดกลางออกแล้วเปลี่ยนตัวอักษรตัวแรกของคำถัดไปเป็นตัวพิมพ์ใหญ่ เราจึงใช้ `dataset.orderState`

ลองเขียนตัวอย่างสถานะคำสั่งซื้ออีกครั้งโดยใช้ `data-order-state`

```html run
<style>
  .order[data-order-state="new"] {
    color: green;
  }

  .order[data-order-state="pending"] {
    color: blue;
  }

  .order[data-order-state="canceled"] {
    color: red;
  }
</style>

<div id="order" class="order" data-order-state="new">
  A new order.
</div>

<script>
  // อ่านค่า
  alert(order.dataset.orderState); // new

  // เปลี่ยนค่า
  order.dataset.orderState = "pending"; // (*)
</script>
```

การส่งข้อมูลของเราเองผ่านแอตทริบิวต์ `data-*` จึงตรงตามมาตรฐาน HTML และไม่ต้องกังวลว่าชื่อจะไปซ้ำกับแอตทริบิวต์มาตรฐานในอนาคต

เราใช้ `dataset` ได้ทั้งอ่านและแก้ไขค่าแอตทริบิวต์ เมื่อค่าเปลี่ยนไป CSS ก็จะแสดงผลตามค่าใหม่ ในตัวอย่างข้างบน บรรทัด `(*)` เปลี่ยนสถานะจาก `"new"` เป็น `"pending"` สีข้อความจึงเปลี่ยนจากสีเขียวเป็นสีน้ำเงิน

## สรุปเรื่องแอตทริบิวต์ใน HTML และพร็อพเพอร์ตี้ใน DOM

- แอตทริบิวต์คือสิ่งที่เราเขียนไว้ในแท็ก HTML
- พร็อพเพอร์ตี้เป็นส่วนหนึ่งของออบเจ็กต์ใน DOM

ลองเปรียบเทียบทั้งสองอย่าง

|            | พร็อพเพอร์ตี้ | แอตทริบิวต์ |
|------------|------------|------------|
|ชนิดข้อมูล|มีค่าได้ทุกชนิด สำหรับพร็อพเพอร์ตี้มาตรฐาน ให้ดูชนิดข้อมูลในข้อกำหนด|สตริง|
|ชื่อ|แยกตัวพิมพ์ใหญ่กับตัวพิมพ์เล็ก|ไม่แยกตัวพิมพ์ใหญ่กับตัวพิมพ์เล็ก|

เมื่อต้องการทำงานกับแอตทริบิวต์ เราใช้เมธอดและพร็อพเพอร์ตี้ต่อไปนี้

- `elem.hasAttribute(name)` ตรวจว่ามีแอตทริบิวต์ชื่อนี้หรือไม่
- `elem.getAttribute(name)` อ่านค่าแอตทริบิวต์
- `elem.setAttribute(name, value)` กำหนดค่าแอตทริบิวต์
- `elem.removeAttribute(name)` ลบแอตทริบิวต์
- `elem.attributes` เป็นคอลเลกชันของแอตทริบิวต์ทั้งหมด

โดยทั่วไปเราควรใช้พร็อพเพอร์ตี้ใน DOM ก่อน แต่บางครั้งเราจำเป็นต้องเข้าถึงแอตทริบิวต์โดยตรง เช่น

- เราต้องการอ่านหรือแก้ไขแอตทริบิวต์ที่ตั้งชื่อเอง ถ้าชื่อขึ้นต้นด้วย `data-` ก็ควรใช้ `dataset`
- เราต้องการอ่านค่าตามที่ระบุไว้ใน HTML เพราะค่าของพร็อพเพอร์ตี้อาจต่างออกไป เช่น เมื่อเราต้องการที่อยู่แบบสัมพัทธ์ตามที่เขียนไว้ใน `href` แต่พร็อพเพอร์ตี้ `href` ให้ URL แบบเต็ม
