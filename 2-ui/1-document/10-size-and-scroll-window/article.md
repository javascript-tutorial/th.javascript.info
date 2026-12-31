# ขนาดหน้าต่าง (window) และการเลื่อนหน้าเว็บ (scrolling)

เราจะวัดความกว้างและความสูงของหน้าต่างเบราว์เซอร์ (browser) ได้อย่างไร? ถ้าต้องการขนาดของเอกสาร (document) ทั้งหมด รวมส่วนที่ต้องเลื่อนจึงจะเห็นด้วย จะวัดได้จากไหน? แล้วถ้าอยากให้หน้าเว็บเลื่อนไปยังตำแหน่งที่ต้องการ เราจะใช้ JavaScript ทำได้อย่างไร?

จุดเริ่มต้นคือองค์ประกอบราก (root element) ของเอกสาร `document.documentElement` ซึ่งตรงกับแท็ก (tag) `<html>` นอกจากนี้ยังมีเมธอด (method) ที่ช่วยให้เราเลื่อนหน้าเว็บได้สะดวกขึ้น และมีรายละเอียดบางอย่างที่ต้องระวัง

## วัดความกว้างและความสูงของหน้าต่างด้วย clientWidth และ clientHeight

เราหาความกว้างและความสูงของพื้นที่แสดงเนื้อหาในหน้าต่างได้จาก `clientWidth` และ `clientHeight` ของ `document.documentElement`

![|alt="documentElement.clientWidth วัดความกว้างของพื้นที่แสดงหน้าเว็บในแนวนอน ส่วน documentElement.clientHeight วัดความสูงในแนวตั้งใต้แถบเครื่องมือของหน้าต่าง"](document-client-width-height.svg)

```online
ลองกดปุ่มนี้เพื่อดูความสูงของพื้นที่แสดงเนื้อหาในหน้าต่างของเรา

<button onclick="alert(document.documentElement.clientHeight)">alert(document.documentElement.clientHeight)</button>
```

````warn header="ทำไมไม่ใช้ `window.innerWidth` กับ `window.innerHeight`?"
เบราว์เซอร์มีพร็อพเพอร์ตี้ (property) `window.innerWidth` และ `window.innerHeight` ที่ดูเหมือนจะบอกขนาดที่เราต้องการอยู่แล้ว ทำไมจึงไม่ใช้สองค่านี้เลย?

ถ้าหน้าต่างมีแถบเลื่อน (scrollbar) ที่กินพื้นที่ `clientWidth` และ `clientHeight` จะหักพื้นที่ของแถบเลื่อนออกให้แล้ว เราจึงได้ความกว้างและความสูงของส่วนที่มองเห็นและใช้แสดงเนื้อหาได้จริง

ส่วน `window.innerWidth` และ `window.innerHeight` รวมพื้นที่ของแถบเลื่อนด้วย

ถ้าแถบเลื่อนแนวตั้งกินพื้นที่ในหน้าต่าง สองบรรทัดต่อไปนี้จะแสดงค่าต่างกัน
```js run
alert( window.innerWidth ); // ความกว้างทั้งหมดภายในหน้าต่าง
alert( document.documentElement.clientWidth ); // ความกว้างหลังหักพื้นที่ของแถบเลื่อน
```

เวลาจะวาดหรือวางอะไรลงในหน้าต่าง ส่วนใหญ่เราต้องการขนาดของพื้นที่ที่*ใช้ได้จริง* โดยไม่ให้ทับแถบเลื่อน เราจึงควรใช้ `document.documentElement.clientWidth` และ `document.documentElement.clientHeight`
````

```warn header="อย่าลืม `DOCTYPE`"
ถ้าไม่มี `<!DOCTYPE HTML>` ในเอกสาร HTML เบราว์เซอร์อาจใช้โหมดเข้ากันได้กับหน้าเว็บเก่า (quirks mode) ทำให้พร็อพเพอร์ตี้ที่ใช้วัดขนาดในระดับเอกสารให้ผลต่างจากที่คาดไว้

เวลาเขียน HTML สมัยใหม่ เราจึงควรระบุ `DOCTYPE` เสมอ
```

## วัดความกว้างและความสูงของเอกสารด้วย scrollWidth และ scrollHeight

ในเมื่อ `document.documentElement` เป็นองค์ประกอบ (element) ที่ครอบเนื้อหาทั้งหมด เราก็น่าจะวัดขนาดของเอกสารทั้งฉบับได้จาก `document.documentElement.scrollWidth` และ `document.documentElement.scrollHeight`

แต่การวัดทั้งหน้าเคยให้ผลต่างกันในแต่ละเบราว์เซอร์ เช่น ใน Chrome, Safari และ Opera บางรุ่น เมื่อหน้าเว็บสั้นจนไม่ต้องเลื่อน ค่า `documentElement.scrollHeight` อาจน้อยกว่า `documentElement.clientHeight` เสียอีก

วิธีหนึ่งที่ช่วยรับมือกับความต่างนี้เวลาหาความสูงทั้งหมดของเอกสารคือเลือกค่ามากที่สุดจากพร็อพเพอร์ตี้หกตัวต่อไปนี้

```js run
let scrollHeight = Math.max(
  document.body.scrollHeight, document.documentElement.scrollHeight,
  document.body.offsetHeight, document.documentElement.offsetHeight,
  document.body.clientHeight, document.documentElement.clientHeight
);

alert('Full document height, with scrolled out part: ' + scrollHeight);
```

ที่ต้องเทียบหลายค่าก็เพราะเบราว์เซอร์ในอดีตคำนวณขนาดของเอกสารต่างกัน จึงไม่มีสูตรตายตัวที่อธิบายความต่างทั้งหมดนี้ได้

## อ่านตำแหน่งที่เลื่อนอยู่ในปัจจุบัน [#page-scroll]

ถ้าอยากรู้ว่าตอนนี้เราเลื่อนดูเนื้อหาในองค์ประกอบหนึ่งไปไกลเท่าไร เราอ่านค่า `scrollLeft` และ `scrollTop` ขององค์ประกอบนั้นใน DOM ได้

สำหรับเอกสารทั้งหน้า เบราว์เซอร์ส่วนใหญ่ให้อ่านจาก `document.documentElement.scrollLeft` และ `document.documentElement.scrollTop` ได้ ยกเว้นเบราว์เซอร์รุ่นเก่าบางตัวที่ใช้ WebKit เช่น Safari รุ่นเก่า (ดู[ปัญหา WebKit หมายเลข 5991](https://bugs.webkit.org/show_bug.cgi?id=5991)) ซึ่งต้องอ่านจาก `document.body` แทน

แต่เราไม่ต้องจำข้อยกเว้นเหล่านี้ก็ได้ เพราะมีพร็อพเพอร์ตี้ของ `window` ที่บอกระยะที่เลื่อนไปโดยตรง คือ `window.pageXOffset` ในแนวนอนและ `window.pageYOffset` ในแนวตั้ง

```js run
alert('Current scroll from the top: ' + window.pageYOffset);
alert('Current scroll from the left: ' + window.pageXOffset);
```

ทั้งสองพร็อพเพอร์ตี้อ่านค่าได้อย่างเดียว (read-only)

```smart header="อีกสองชื่อที่ใช้ได้คือ `window.scrollX` และ `window.scrollY`"
ด้วยเหตุผลทางประวัติศาสตร์ เราจึงมีชื่อให้ใช้สองชื่อสำหรับค่าเดียวกันในแต่ละแกน
- `window.pageXOffset` เป็นอีกชื่อหนึ่งของ `window.scrollX`
- `window.pageYOffset` เป็นอีกชื่อหนึ่งของ `window.scrollY`
```

## เลื่อนหน้าเว็บด้วย scrollTo, scrollBy และ scrollIntoView [#window-scroll]

```warn
ก่อนสั่งเลื่อนหน้าเว็บด้วย JavaScript ควรรอให้เบราว์เซอร์สร้าง DOM เสร็จก่อน เพื่อให้มีเนื้อหาให้เลื่อนไปถึง

เช่น ถ้าเราพยายามเลื่อนหน้าเว็บจากสคริปต์ (script) ใน `<head>` ขณะที่ยังไม่มีเนื้อหาให้เลื่อน หน้าเว็บก็จะไม่เลื่อน
```

สำหรับองค์ประกอบทั่วไป เราเลื่อนดูเนื้อหาได้ด้วยการเปลี่ยนค่า `scrollTop` และ `scrollLeft`

เราใช้วิธีเดียวกันกับหน้าเว็บได้โดยเปลี่ยนค่า `scrollTop` และ `scrollLeft` ของ `document.documentElement` ส่วนใน Safari รุ่นเก่าที่กล่าวถึงข้างต้นจะใช้พร็อพเพอร์ตี้ของ `document.body`

มีวิธีที่สะดวกกว่าและใช้ได้เหมือนกันในเบราว์เซอร์ต่าง ๆ คือเรียกเมธอด [window.scrollBy(x,y)](mdn:api/Window/scrollBy) หรือ [window.scrollTo(pageX,pageY)](mdn:api/Window/scrollTo)

- `scrollBy(x,y)` เลื่อนหน้าเว็บ*จากตำแหน่งปัจจุบัน* ตามระยะที่ระบุ เช่น `scrollBy(0,10)` จะเลื่อนลงไปอีก 10 พิกเซล (pixel) โดยไม่เลื่อนในแนวนอน

    ```online
    ลองกดปุ่มนี้ดู

    <button onclick="window.scrollBy(0,10)">window.scrollBy(0,10)</button>
    ```
- `scrollTo(pageX,pageY)` เลื่อนหน้าเว็บ*ไปยังพิกัด (coordinates) ที่ระบุ* เพื่อให้มุมซ้ายบนของส่วนที่มองเห็นอยู่ที่ `(pageX, pageY)` เมื่อวัดจากมุมซ้ายบนของเอกสาร คล้ายกับการกำหนดค่า `scrollLeft` และ `scrollTop`

    ถ้าอยากกลับไปที่จุดเริ่มต้นของหน้าเว็บ ให้เรียก `scrollTo(0,0)`

    ```online
    <button onclick="window.scrollTo(0,0)">window.scrollTo(0,0)</button>
    ```

ทั้งสองเมธอดนี้ใช้หลักเดียวกันในเบราว์เซอร์ต่าง ๆ

## เลื่อนให้เห็นองค์ประกอบด้วย scrollIntoView

ยังมีอีกเมธอดหนึ่งที่ช่วยให้เราเลื่อนไปยังองค์ประกอบได้โดยตรงคือ [elem.scrollIntoView(top)](mdn:api/Element/scrollIntoView)

เมื่อเรียก `elem.scrollIntoView(top)` หน้าเว็บจะเลื่อนให้เห็น `elem`

ในตัวอย่างนี้ เราเลือกได้ว่าจะให้ขอบไหนขององค์ประกอบตรงกับขอบหน้าต่าง โดยส่งอาร์กิวเมนต์ (argument) หนึ่งตัว ถ้ามีระยะให้เลื่อนพอ ผลจะเป็นดังนี้

- ถ้า `top=true` ซึ่งเป็นค่าเริ่มต้น หน้าเว็บจะเลื่อนให้ขอบบนของ `elem` ตรงกับขอบบนของหน้าต่าง
- ถ้า `top=false` หน้าเว็บจะเลื่อนให้ขอบล่างของ `elem` ตรงกับขอบล่างของหน้าต่าง

```online
ลองกดปุ่มนี้เพื่อเลื่อนให้ตัวปุ่มไปอยู่ชิดขอบบนของหน้าต่าง

<button onclick="this.scrollIntoView()">this.scrollIntoView()</button>

ส่วนปุ่มนี้จะเลื่อนให้ตัวปุ่มไปอยู่ชิดขอบล่างของหน้าต่าง

<button onclick="this.scrollIntoView(false)">this.scrollIntoView(false)</button>
```

## ระงับการเลื่อนหน้าเว็บด้วย overflow

บางครั้งเราอยากหยุดไม่ให้ผู้ใช้เลื่อนหน้าเว็บชั่วคราว เช่น เมื่อแสดงกล่องข้อความขนาดใหญ่ทับหน้าเว็บและต้องการให้ผู้ใช้ตอบข้อความนั้นก่อนกลับไปใช้งานหน้าที่อยู่ข้างใต้

ในหน้าเว็บทั่วไป เรากำหนด `document.body.style.overflow = "hidden"` ได้ หน้าเว็บจะค้างอยู่ที่ตำแหน่งเดิมและผู้ใช้จะเลื่อนต่อไม่ได้

```online
ลองกดสองปุ่มนี้ดู

<button onclick="document.body.style.overflow = 'hidden'">document.body.style.overflow = 'hidden'</button>

<button onclick="document.body.style.overflow = ''">document.body.style.overflow = ''</button>

ปุ่มแรกระงับการเลื่อนหน้าเว็บ ส่วนปุ่มที่สองทำให้เลื่อนได้อีกครั้ง
```

เราใช้วิธีเดียวกันนี้ระงับการเลื่อนเนื้อหาขององค์ประกอบอื่นนอกเหนือจาก `document.body` ได้ด้วย

ข้อเสียคือแถบเลื่อนจะหายไป ถ้าเดิมเบราว์เซอร์กันพื้นที่ไว้ให้แถบเลื่อน พอพื้นที่นั้นว่าง เนื้อหาก็จะขยับไปเติมพื้นที่ที่เพิ่มขึ้นทันที

เราแก้อาการเนื้อหาขยับได้โดยเปรียบเทียบ `clientWidth` ก่อนและหลังระงับการเลื่อน ถ้าความกว้างเพิ่มขึ้นเพราะแถบเลื่อนหายไป ให้เพิ่มระยะขอบด้านใน (`padding`) ของ `document.body` ตรงด้านที่เคยมีแถบเลื่อนเท่ากับผลต่างนั้น เพื่อให้เนื้อหายังกว้างเท่าเดิม

## สรุปการวัดขนาดและเลื่อนหน้าเว็บด้วย JavaScript

การวัดขนาด

- ความกว้างและความสูงของพื้นที่แสดงเนื้อหาที่มองเห็นได้ในหน้าต่าง ใช้ `document.documentElement.clientWidth` และ `document.documentElement.clientHeight`
- ขนาดของเอกสารทั้งฉบับรวมส่วนที่ต้องเลื่อนจึงจะเห็นด้วย ใช้ค่ามากที่สุดดังตัวอย่างสำหรับความสูง ถ้าต้องการความกว้างให้ใช้พร็อพเพอร์ตี้ชุดเดียวกันโดยเปลี่ยน `Height` เป็น `Width`

    ```js
    let scrollHeight = Math.max(
      document.body.scrollHeight, document.documentElement.scrollHeight,
      document.body.offsetHeight, document.documentElement.offsetHeight,
      document.body.clientHeight, document.documentElement.clientHeight
    );
    ```

การเลื่อนหน้าเว็บ

- อ่านตำแหน่งปัจจุบันในแนวตั้งด้วย `window.pageYOffset` และในแนวนอนด้วย `window.pageXOffset`
- เปลี่ยนตำแหน่งที่เลื่อนไปได้ด้วยวิธีต่อไปนี้

    - `window.scrollTo(pageX,pageY)` เลื่อนไปยังพิกัดที่วัดจากจุดเริ่มต้นของเอกสาร
    - `window.scrollBy(x,y)` เลื่อนตามระยะที่ระบุจากตำแหน่งปัจจุบัน
    - `elem.scrollIntoView(top)` เลื่อนให้เห็น `elem` โดยจัดให้ชิดขอบบนหรือขอบล่างของหน้าต่าง
