# สร้างข้อผิดพลาด (error) ชนิดใหม่ด้วย extends Error

เวลาเกิดข้อผิดพลาด เรามักอยากรู้ด้วยว่างานส่วนไหนมีปัญหา วิธีหนึ่งคือสร้างคลาส (class) สำหรับข้อผิดพลาดแต่ละชนิดให้ตรงกับงานที่ทำ

เช่น ใช้ `HttpError` เมื่อเกิดปัญหาในการสื่อสารผ่านเครือข่าย (network) ใช้ `DbError` เมื่อทำงานกับฐานข้อมูล (database) ไม่สำเร็จ หรือใช้ `NotFoundError` เมื่อค้นหาแล้วไม่พบข้อมูล

ข้อผิดพลาดที่เราสร้างเองควรมีพร็อพเพอร์ตี้ (property) พื้นฐานอย่าง `message` และ `name` และถ้าเป็นไปได้ก็ควรมี `stack` ด้วย เรายังเก็บรายละเอียดเฉพาะของข้อผิดพลาดแต่ละชนิดได้ เช่น ออบเจ็กต์ (object) `HttpError` อาจมี `statusCode` ไว้เก็บรหัสสถานะ (status code) อย่าง `404`, `403` หรือ `500`

JavaScript ยอมให้เราใช้ `throw` กับค่าใดก็ได้ การสืบทอด (inheritance) จาก `Error` จึงไม่ใช่ข้อบังคับ แต่เราแนะนำให้สืบทอดจาก `Error` เพราะเราจะใช้ `obj instanceof Error` ตรวจได้ว่า `obj` เป็นออบเจ็กต์ข้อผิดพลาดหรือเปล่า

เมื่องานซับซ้อนขึ้น เราอาจจัดคลาสเหล่านี้เป็นลำดับชั้น (hierarchy) เช่น ให้ `HttpTimeoutError` สืบทอดจาก `HttpError` เพื่อระบุว่าปัญหาเกิดจากการรอนานเกินเวลาที่กำหนด

## สืบทอดจาก Error

ลองเขียนฟังก์ชัน (function) `readUser(json)` สำหรับอ่านข้อมูลผู้ใช้จาก JSON

สมมติว่าข้อมูลผู้ใช้ต้องมีทั้งชื่อและอายุ ดังตัวอย่างนี้

```js
let json = `{ "name": "John", "age": 30 }`;
```

เราจะใช้ `JSON.parse` แปลงข้อมูลใน `json` เป็นออบเจ็กต์ ถ้าข้อความผิดไวยากรณ์ (syntax) ของ JSON เมธอด (method) นี้จะโยน `SyntaxError` ออกมา

ถ้าข้อความถูกไวยากรณ์แล้ว ข้อมูลผู้ใช้จะถูกต้องด้วยเสมอไปไหม? แม้ข้อมูลจะขาด `name` หรือ `age` ไป `JSON.parse` ก็ยังอ่านได้ตามปกติ

ดังนั้นเมื่ออ่าน JSON แล้ว `readUser` ต้องตรวจสอบความถูกต้องของข้อมูล (validation) ด้วย ถ้าข้อมูลที่จำเป็นขาดไปหรือมีรูปแบบผิด เราควรแยกกรณีนี้ออกจาก `SyntaxError` เพราะไวยากรณ์ของ JSON ถูกต้องอยู่แล้ว

เราจะเรียกข้อผิดพลาดในการตรวจข้อมูลว่า `ValidationError` และให้ข้อผิดพลาดนี้บอกได้ด้วยว่าข้อมูลส่วนไหนมีปัญหา

เราจะให้ `ValidationError` สืบทอดจากคลาส `Error` ที่มีอยู่แล้วใน JavaScript ลองดูรหัสเทียม (pseudocode) ที่แสดงการทำงานคร่าว ๆ ของ `Error` กันก่อน

```js
// "pseudocode" ของคลาส Error ที่ JavaScript สร้างไว้ให้
class Error {
  constructor(message) {
    this.message = message;
    this.name = "Error"; // (คลาส error ที่ built-in มาจะมีชื่อต่างกันไป)
    this.stack = <call stack>; // ไม่ใช่มาตรฐาน แต่เกือบทุกเอนจินรองรับ
  }
}
```

ทีนี้ลองสร้าง `ValidationError` แล้วให้ `test()` โยนข้อผิดพลาดชนิดนี้ออกมา

```js run
*!*
class ValidationError extends Error {
*/!*
  constructor(message) {
    super(message); // (1)
    this.name = "ValidationError"; // (2)
  }
}

function test() {
  throw new ValidationError("Whoops!");
}

try {
  test();
} catch(err) {
  alert(err.message); // อุ๊ปส์!
  alert(err.name); // ValidationError
  alert(err.stack); // รายการเรียกฟังก์ชันซ้อนกัน พร้อมเลขบรรทัด
}
```

ที่บรรทัด `(1)` เราเรียก `super(message)` เพื่อให้คอนสตรักเตอร์ (constructor) ของคลาสแม่ (parent class) กำหนดค่า `message` ตามข้อความที่เราส่งไป ในคอนสตรักเตอร์ของคลาสลูก (child class) เราต้องเรียก `super` ก่อนใช้ `this`

ตามปกติ `name` ที่สืบทอดมาจะมีค่าเป็น `"Error"` เราจึงกำหนด `this.name` เป็น `"ValidationError"` ที่บรรทัด `(2)` เมื่อ `catch` แสดง `err.message` และ `err.name` เราจะเห็น `Whoops!` ตามด้วย `ValidationError`

ลองใช้ `ValidationError` ใน `readUser(json)` กัน

```js run
class ValidationError extends Error {
  constructor(message) {
    super(message);
    this.name = "ValidationError";
  }
}

// ใช้งานจริง
function readUser(json) {
  let user = JSON.parse(json);

  if (!user.age) {
    throw new ValidationError("No field: age");
  }
  if (!user.name) {
    throw new ValidationError("No field: name");
  }

  return user;
}

// ตัวอย่างการใช้ try..catch

try {
  let user = readUser('{ "age": 25 }');
} catch (err) {
  if (err instanceof ValidationError) {
*!*
    alert("Invalid data: " + err.message); // Invalid data: No field: name
*/!*
  } else if (err instanceof SyntaxError) { // (*)
    alert("JSON Syntax Error: " + err.message);
  } else {
    throw err; // error ที่ไม่รู้จัก โยนต่อออกไป (**)
  }
}
```

ในตัวอย่างนี้ `JSON.parse` อ่าน `{ "age": 25 }` ได้ แต่เมื่อ `readUser` ตรวจแล้วพบว่าขาด `name` ก็โยน `ValidationError` ออกมา เราจึงเห็นข้อความ `Invalid data: No field: name`

สังเกตว่า `!user.age` และ `!user.name` ตรวจค่าของพร็อพเพอร์ตี้ ถ้า `age` เป็น `0` หรือ `name` เป็นสตริง (string) ว่าง เงื่อนไขนั้นก็เป็นจริงเช่นกัน แม้จะมีพร็อพเพอร์ตี้อยู่ก็ตาม

ถ้า `JSON.parse` อ่าน JSON ไม่ได้ ก็จะโยน `SyntaxError` ซึ่งเป็นข้อผิดพลาดมาตรฐานของ JavaScript ออกมา `catch` เดียวกันนี้จัดการได้ทั้งสองกรณี สังเกตว่าเราใช้ตัวดำเนินการ (operator) `instanceof` ตรวจชนิดของข้อผิดพลาดที่บรรทัด `(*)`

อีกวิธีคือดูชื่อจาก `err.name`

```js
// ...
// แทนที่จะใช้ (err instanceof SyntaxError)
} else if (err.name == "SyntaxError") { // (*)
// ...
```

ข้อดีของ `instanceof` คือใช้ตรวจได้ถึงคลาสลูกด้วย สมมติว่าต่อไปเราสร้าง `PropertyRequiredError` ให้สืบทอดจาก `ValidationError` แม้ชื่อจะต่างกัน แต่เมื่อ `err` เป็น `PropertyRequiredError` เงื่อนไข `err instanceof ValidationError` ก็ยังให้ค่า `true`

ส่วนบรรทัด `(**)` ใช้ `throw err` โยนข้อผิดพลาดชนิดอื่นต่อไป เพราะ `catch` นี้รู้วิธีจัดการเฉพาะปัญหาที่พบตอนอ่าน JSON และตรวจข้อมูล ข้อผิดพลาดอื่นอาจเกิดจากการพิมพ์ชื่อผิดในโค้ด (code) หรือจากสาเหตุที่เรายังไม่รู้

## สืบทอดจาก ValidationError อีกชั้น

`ValidationError` ครอบคลุมปัญหาได้หลายแบบ ข้อมูลอาจขาดพร็อพเพอร์ตี้ที่จำเป็น หรือมีพร็อพเพอร์ตี้นั้นแต่ค่าที่ให้มาผิดรูปแบบ เช่น `age` เป็นสตริงทั้งที่เราต้องการตัวเลข (number) ตัวอย่างข้างต้นยังไม่ได้ตรวจชนิดของค่า

ลองสร้างคลาส `PropertyRequiredError` สำหรับกรณีที่ข้อมูลขาดพร็อพเพอร์ตี้ที่จำเป็นโดยเฉพาะ เราจะเก็บชื่อพร็อพเพอร์ตี้ที่ขาดไว้ในออบเจ็กต์ข้อผิดพลาดด้วย

```js run
class ValidationError extends Error {
  constructor(message) {
    super(message);
    this.name = "ValidationError";
  }
}

*!*
class PropertyRequiredError extends ValidationError {
  constructor(property) {
    super("No property: " + property);
    this.name = "PropertyRequiredError";
    this.property = property;
  }
}
*/!*

// ใช้งานจริง
function readUser(json) {
  let user = JSON.parse(json);

  if (!user.age) {
    throw new PropertyRequiredError("age");
  }
  if (!user.name) {
    throw new PropertyRequiredError("name");
  }

  return user;
}

// ตัวอย่างการใช้ try..catch

try {
  let user = readUser('{ "age": 25 }');
} catch (err) {
  if (err instanceof ValidationError) {
*!*
    alert("Invalid data: " + err.message); // Invalid data: No property: name
    alert(err.name); // PropertyRequiredError
    alert(err.property); // name
*/!*
  } else if (err instanceof SyntaxError) {
    alert("JSON Syntax Error: " + err.message);
  } else {
    throw err; // error ที่ไม่รู้จัก โยนต่อออกไป
  }
}
```

เมื่อเรียก `new PropertyRequiredError("name")` เราส่งแค่ชื่อพร็อพเพอร์ตี้ที่ขาดไป คอนสตรักเตอร์จะสร้างข้อความ `No property: name` ให้เอง ใน `catch` เราจึงอ่านได้ทั้งข้อความจาก `err.message` ชื่อคลาสจาก `err.name` และชื่อพร็อพเพอร์ตี้ที่ขาดจาก `err.property`

สังเกตว่าเราต้องเขียน `this.name` ให้ตรงกับชื่อคลาสทั้งใน `ValidationError` และ `PropertyRequiredError` ยิ่งมีคลาสมากขึ้น เราก็ยิ่งต้องเขียนแบบนี้ซ้ำหลายครั้ง

เราลดงานซ้ำได้ด้วยการสร้างคลาสแม่ที่กำหนด `this.name = this.constructor.name` แล้วให้คลาสข้อผิดพลาดของเราทั้งหมดสืบทอดจากคลาสนี้

ลองตั้งชื่อคลาสแม่ว่า `MyError` แล้วดูว่าโค้ดสั้นลงแค่ไหน

```js run
class MyError extends Error {
  constructor(message) {
    super(message);
*!*
    this.name = this.constructor.name;
*/!*
  }
}

class ValidationError extends MyError { }

class PropertyRequiredError extends ValidationError {
  constructor(property) {
    super("No property: " + property);
    this.property = property;
  }
}

// name ถูกต้องเลย
alert( new PropertyRequiredError("field").name ); // PropertyRequiredError
```

เมื่อเราสร้าง `new PropertyRequiredError("field")` ค่า `this.constructor.name` ใน `MyError` คือ `"PropertyRequiredError"` เราจึงได้ชื่อที่ถูกต้องโดยไม่ต้องกำหนด `this.name` ซ้ำในแต่ละคลาส ส่วน `ValidationError` ก็เหลือเพียงบรรทัดเดียว

## การห่อข้อยกเว้น (wrapping exceptions)

หน้าที่ของ `readUser` คืออ่านข้อมูลผู้ใช้ ตอนนี้เราอาจเจอ `SyntaxError` ตอนแปลง JSON หรือ `ValidationError` ตอนตรวจข้อมูล ถ้า `readUser` ทำงานซับซ้อนขึ้น ก็อาจเกิดข้อผิดพลาดชนิดอื่นเพิ่มอีก

ในตัวอย่างที่ผ่านมา โค้ดที่เรียก `readUser` ใช้ `if` หลายครั้งใน `catch` เพื่อตรวจชนิดของข้อผิดพลาด จัดการชนิดที่รู้จัก แล้วโยนชนิดที่เหลือต่อไป

ลองดูโครงสร้างของโค้ดส่วนนี้อีกครั้ง

```js
try {
  ...
  readUser()  // แหล่งที่อาจเกิด error
  ...
} catch (err) {
  if (err instanceof ValidationError) {
    // จัดการ validation error
  } else if (err instanceof SyntaxError) {
    // จัดการ syntax error
  } else {
    throw err; // error ที่ไม่รู้จัก โยนต่อ
  }
}
```

ถ้า `readUser` โยนข้อผิดพลาดได้หลายชนิด เราต้องไล่ตรวจทีละชนิดทุกครั้งที่เรียกเลยหรือเปล่า?

หลายครั้งผู้เรียก (caller) ต้องการรู้เพียงว่า “อ่านข้อมูลผู้ใช้ไม่สำเร็จ” ข้อความแจ้งข้อผิดพลาดอาจอธิบายสาเหตุได้เพียงพอแล้ว แต่ถ้าต้องการรายละเอียดเพิ่ม ผู้เรียกก็ควรดูข้อผิดพลาดเดิมได้

เราเรียกการนำข้อผิดพลาดเดิมมาห่อไว้ในข้อผิดพลาดอีกตัวว่า *การห่อข้อยกเว้น* ลองทำตามขั้นตอนต่อไปนี้

1. สร้างคลาส `ReadError` เพื่อใช้แทนข้อผิดพลาดในการอ่านข้อมูลโดยรวม
2. ให้ `readUser` จับข้อผิดพลาดที่เกี่ยวกับการอ่านข้อมูล เช่น `SyntaxError` และ `ValidationError` แล้วโยน `ReadError` ออกไปแทน
3. ให้พร็อพเพอร์ตี้ `cause` ของ `ReadError` อ้างถึงออบเจ็กต์ข้อผิดพลาดเดิม

ผู้เรียกจึงตรวจแค่ `ReadError` แล้วค่อยดู `cause` เมื่อต้องการทราบสาเหตุ

ลองดูว่า `readUser` และ `try...catch` ใช้ `ReadError` อย่างไร ในตัวอย่างนี้เราเขียนคลาสเดิมแบบย่อ ส่วน `readUser` ไม่มีบรรทัด `return user` จึงคืนค่า (return) `undefined` เมื่อข้อมูลผ่านการตรวจ

```js run
class ReadError extends Error {
  constructor(message, cause) {
    super(message);
    this.cause = cause;
    this.name = 'ReadError';
  }
}

class ValidationError extends Error { /*...*/ }
class PropertyRequiredError extends ValidationError { /* ... */ }

function validateUser(user) {
  if (!user.age) {
    throw new PropertyRequiredError("age");
  }

  if (!user.name) {
    throw new PropertyRequiredError("name");
  }
}

function readUser(json) {
  let user;

  try {
    user = JSON.parse(json);
  } catch (err) {
*!*
    if (err instanceof SyntaxError) {
      throw new ReadError("Syntax Error", err);
    } else {
      throw err;
    }
*/!*
  }

  try {
    validateUser(user);
  } catch (err) {
*!*
    if (err instanceof ValidationError) {
      throw new ReadError("Validation Error", err);
    } else {
      throw err;
    }
*/!*
  }

}

try {
  readUser('{bad json}');
} catch (e) {
  if (e instanceof ReadError) {
*!*
    alert(e);
    // Original error: SyntaxError: Unexpected token b in JSON at position 1
    alert("Original error: " + e.cause);
*/!*
  } else {
    throw e;
  }
}
```

ในตัวอย่างนี้ `JSON.parse` อ่าน `'{bad json}'` ไม่ได้ จึงโยน `SyntaxError` ออกมา `readUser` จับข้อผิดพลาดนี้แล้วโยน `ReadError` ที่เก็บ `SyntaxError` เดิมไว้ใน `cause`

ถ้าอ่าน JSON ได้ แต่ `validateUser` โยน `ValidationError` ออกมา `readUser` ก็จะห่อข้อผิดพลาดนั้นไว้ใน `ReadError` เช่นกัน ส่วนข้อผิดพลาดที่ไม่รู้จักจะถูกโยนต่อไปตามเดิม

`catch` ด้านนอกจึงตรวจแค่ `e instanceof ReadError` เมื่อแสดง `e` เราจะเห็น `ReadError: Syntax Error` ส่วนข้อความถัดไปขึ้นต้นด้วย `Original error: ` ตามด้วยรายละเอียดของ `SyntaxError` ที่เก็บไว้ใน `e.cause`

ที่เรียกวิธีนี้ว่า “การห่อข้อยกเว้น” ก็เพราะเรานำข้อยกเว้นที่บอกว่าเกิดปัญหาตรงขั้นตอนไหนมาห่อไว้ในข้อผิดพลาดที่บอกว่างานใดไม่สำเร็จ วิธีนี้ใช้กันมากในการเขียนโปรแกรมเชิงวัตถุ (object-oriented programming)

## สรุปการสร้างคลาสที่สืบทอดจาก Error

- เราสร้างคลาสข้อผิดพลาดโดยสืบทอดจาก `Error` หรือคลาสข้อผิดพลาดอื่นที่ JavaScript มีให้ได้ เมื่อเขียนคอนสตรักเตอร์ของคลาสลูก อย่าลืมเรียก `super` ก่อนใช้ `this` และกำหนด `name` ให้ตรงกับชื่อคลาส
- ใช้ `instanceof` ตรวจชนิดของข้อผิดพลาดได้แม้จะมีการสืบทอดกันหลายชั้น ถ้าได้ออบเจ็กต์ข้อผิดพลาดจากไลบรารี (library) ภายนอกและเข้าถึงคลาสได้ยาก เราอาจตรวจจาก `name` แทน
- การห่อข้อยกเว้นช่วยให้ผู้เรียกจัดการข้อผิดพลาดหลายสาเหตุได้ในครั้งเดียว ฟังก์ชันจะจับข้อผิดพลาดจากแต่ละขั้นตอนแล้วโยนข้อผิดพลาดที่สื่อถึงงานโดยรวมออกไปแทน จะเก็บข้อผิดพลาดเดิมไว้ด้วยอย่างใน `err.cause` หรือไม่ก็ได้
