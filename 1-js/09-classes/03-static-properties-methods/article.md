
# พร็อพเพอร์ตี้ (property) และเมธอด (method) แบบสแตติก (static)

เมธอดบางตัวเราเรียกผ่านตัวคลาส (class) เอง เช่น `User.staticMethod()` เราเรียกเมธอดของคลาสแบบนี้ว่า *เมธอดสแตติก*

เมื่อประกาศคลาส ให้เขียน `static` หน้าชื่อเมธอด ดังตัวอย่างนี้

```js run
class User {
*!*
  static staticMethod() {
*/!*
    alert(this === User);
  }
}

User.staticMethod(); // true
```

ถ้าเขียนฟังก์ชัน (function) แล้วกำหนดให้เป็นพร็อพเพอร์ตี้ของคลาสโดยตรง เราก็เรียกเมธอดแบบเดียวกันได้

```js run
class User { }

User.staticMethod = function() {
  alert(this === User);
};

User.staticMethod(); // true
```

เมื่อเรียก `User.staticMethod()` ค่า `this` คือตัวคอนสตรักเตอร์ (constructor) `User` เพราะ `User` เป็นออบเจ็กต์ (object) ที่อยู่หน้าจุด

เรามักใช้เมธอดแบบสแตติกเมื่องานนั้นเกี่ยวข้องกับคลาสโดยรวม และไม่จำเป็นต้องเรียกผ่านอินสแตนซ์ (instance) ตัวใดตัวหนึ่ง

สมมติว่าเรามีบทความหลายบท แต่ละบทเป็นออบเจ็กต์ที่สร้างจาก `Article` เราต้องการฟังก์ชันสำหรับเปรียบเทียบบทความสองบทตามวันที่

เราเขียนเมธอดแบบสแตติกชื่อ `Article.compare` ให้ทำหน้าที่นี้ได้

```js run
class Article {
  constructor(title, date) {
    this.title = title;
    this.date = date;
  }

*!*
  static compare(articleA, articleB) {
    return articleA.date - articleB.date;
  }
*/!*
}

// ลองเรียงบทความตามวันที่
let articles = [
  new Article("HTML", new Date(2019, 1, 1)),
  new Article("CSS", new Date(2019, 0, 1)),
  new Article("JavaScript", new Date(2019, 11, 1))
];

*!*
articles.sort(Article.compare);
*/!*

alert( articles[0].title ); // CSS
```

`articles.sort(Article.compare)` ส่งฟังก์ชันเปรียบเทียบให้ `sort` ซึ่งจะเรียกฟังก์ชันนี้กับบทความทีละคู่ เมื่อเรียงจากวันที่เก่าไปใหม่แล้ว บทความแรกจึงมีชื่อว่า `CSS` เมธอดเปรียบเทียบนี้อยู่ที่ตัวคลาส `Article`

เมธอดแบบสแตติกยังใช้สร้างออบเจ็กต์ได้ด้วย เมธอดที่ทำหน้าที่สร้างออบเจ็กต์ให้เราแบบนี้เรียกว่า *factory method*

สมมติว่าเราอยากให้ผู้ใช้คลาสเลือกวิธีสร้างบทความได้หลายวิธี

1. สร้างบทความตามพารามิเตอร์ (parameter) ที่กำหนด เช่น `title` และ `date`
2. สร้างบทความเปล่าโดยใช้วันที่วันนี้
3. หรือสร้างด้วยวิธีอื่น

วิธีแรกใช้คอนสตรักเตอร์ได้ ส่วนวิธีที่สอง เราเขียนเมธอดแบบสแตติกให้เลือกชื่อเรื่องและวันที่ให้

ลองดูเมธอด `Article.createTodays()`

```js run
class Article {
  constructor(title, date) {
    this.title = title;
    this.date = date;
  }

*!*
  static createTodays() {
    // เมื่อเรียกผ่าน Article ค่า this คือ Article
    return new this("Today's digest", new Date());
  }
*/!*
}

let article = Article.createTodays();

alert( article.title ); // Today's digest
```

เมื่อเรียก `Article.createTodays()` ตัวเมธอดจะสร้างบทความชื่อ `Today's digest` พร้อมวันที่วันนี้ เราจึงเรียกเมธอดนี้ได้ตั้งแต่ก่อนมีออบเจ็กต์บทความ

คลาสที่ทำงานกับฐานข้อมูลก็ใช้เมธอดแบบสแตติกเพื่อค้นหา บันทึก หรือลบข้อมูลได้ เช่น การลบบทความตามรหัส

```js
// สมมติว่า Article เป็นคลาสที่ใช้จัดการบทความ
// เมธอดแบบสแตติกนี้ลบบทความตามรหัส id
Article.remove({id: 12345});
```

````warn header="เรียกเมธอดแบบสแตติกผ่านตัวคลาส"
เราเรียก `Article.createTodays()` ได้เพราะเมธอดอยู่ที่คลาส `Article` ส่วนออบเจ็กต์ `article` ที่สร้างจากคลาสนี้ไม่มีเมธอดดังกล่าว

ถ้าลองเรียกผ่าน `article` จึงเกิดข้อผิดพลาด

```js
// ...
article.createTodays(); /// Error: article.createTodays is not a function
```
````

## พร็อพเพอร์ตี้แบบสแตติก

ถ้าต้องการเก็บข้อมูลไว้ที่ตัวคลาส ให้เขียน `static` หน้าชื่อฟิลด์ (field) ไวยากรณ์นี้เป็นส่วนหนึ่งของมาตรฐาน ECMAScript 2022 ในตัวอย่างนี้บทความทุกชิ้นใช้ชื่อผู้พิมพ์เดียวกัน เราจึงเก็บชื่อนั้นไว้ที่ `Article.publisher`

```js run
class Article {
  static publisher = "Ilya Kantor";
}

alert( Article.publisher ); // Ilya Kantor
```

เราจึงอ่าน `Article.publisher` ได้เหมือนตอนกำหนดค่าให้พร็อพเพอร์ตี้ของ `Article` โดยตรง

```js
Article.publisher = "Ilya Kantor";
```

## การสืบทอด (inheritance) พร็อพเพอร์ตี้และเมธอดแบบสแตติก [#statics-and-inheritance]

คลาสลูก (child class) สืบทอดทั้งพร็อพเพอร์ตี้และเมธอดแบบสแตติกจากคลาสแม่ (parent class) ได้

ตัวอย่างนี้ประกาศ `compare` และ `planet` ไว้ที่ `Animal` เมื่อ `Rabbit` สืบทอดจาก `Animal` เราจึงเรียก `Rabbit.compare` และอ่าน `Rabbit.planet` ได้

```js run
class Animal {
  static planet = "Earth";

  constructor(name, speed) {
    this.speed = speed;
    this.name = name;
  }

  run(speed = 0) {
    this.speed += speed;
    alert(`${this.name} runs with speed ${this.speed}.`);
  }

*!*
  static compare(animalA, animalB) {
    return animalA.speed - animalB.speed;
  }
*/!*

}

// ให้ Rabbit สืบทอดจาก Animal
class Rabbit extends Animal {
  hide() {
    alert(`${this.name} hides!`);
  }
}

let rabbits = [
  new Rabbit("White Rabbit", 10),
  new Rabbit("Black Rabbit", 5)
];

*!*
rabbits.sort(Rabbit.compare);
*/!*

rabbits[0].run(); // Black Rabbit runs with speed 5.

alert(Rabbit.planet); // Earth
```

เมื่อ `sort` ใช้ `Rabbit.compare` เปรียบเทียบความเร็ว เมธอดที่ทำงานคือ `Animal.compare` ที่สืบทอดมา กระต่ายที่วิ่งช้ากว่าจึงอยู่ลำดับแรก ส่วน `Rabbit.planet` ก็ได้ค่า `Earth` จาก `Animal`

JavaScript หาเมธอดและพร็อพเพอร์ตี้เหล่านี้เจอได้อย่างไร? คำตอบอยู่ที่โปรโตไทป์ (prototype) เมื่อใช้ `extends` ตัวคลาส `Rabbit` จะมี `[[Prototype]]` ชี้ไปยัง `Animal`

![|alt="ตัวคลาส Rabbit สืบทอด compare จาก Animal ส่วนอินสแตนซ์ rabbit หา hide ผ่าน Rabbit.prototype และ run ผ่าน Animal.prototype"](animal-rabbit-static.svg)

เมื่อเขียน `Rabbit extends Animal` จะเกิดความเชื่อมโยงผ่าน `[[Prototype]]` สองแห่ง

1. ตัวฟังก์ชัน `Rabbit` สืบทอดจากฟังก์ชัน `Animal`
2. `Rabbit.prototype` สืบทอดจาก `Animal.prototype`

ความเชื่อมโยงแรกทำให้ตัวคลาสสืบทอดเมธอดแบบสแตติก ส่วนความเชื่อมโยงที่สองทำให้อินสแตนซ์เรียกใช้เมธอดปกติที่สืบทอดมาได้

เราตรวจดูปลายทางของทั้งสองเส้นทางได้ดังนี้

```js run
class Animal {}
class Rabbit extends Animal {}

// เส้นทางที่ใช้หาเมธอดแบบสแตติก
alert(Rabbit.__proto__ === Animal); // true

// เส้นทางที่ใช้หาเมธอดปกติ
alert(Rabbit.prototype.__proto__ === Animal.prototype); // true
```

## สรุป

เมธอดแบบสแตติกเหมาะกับงานที่เป็นหน้าที่ของคลาสโดยรวม แม้จะยังไม่มีอินสแตนซ์ เราก็เรียกเมธอดผ่านตัวคลาสได้

ตัวอย่างเช่น `Article.compare(article1, article2)` ใช้เปรียบเทียบบทความสองบท ส่วน `Article.createTodays()` ใช้สร้างบทความสำหรับวันนี้

เวลาเขียนเมธอดเหล่านี้ในคลาส ให้เติม `static` หน้าชื่อเมธอด

หากต้องการเก็บข้อมูลที่เป็นของตัวคลาส ให้ใช้พร็อพเพอร์ตี้แบบสแตติก อินสแตนซ์แต่ละตัวจึงไม่ต้องเก็บข้อมูลนั้นแยกกัน

เราประกาศทั้งพร็อพเพอร์ตี้และเมธอดแบบสแตติกได้ดังนี้

```js
class MyClass {
  static property = ...;

  static method() {
    ...
  }
}
```

ทั้งสองอย่างจะอยู่บนตัวคลาส เหมือนตอนที่เรากำหนดค่าโดยตรงดังนี้

```js
MyClass.property = ...
MyClass.method = ...
```

คลาสลูกสืบทอดทั้งพร็อพเพอร์ตี้และเมธอดแบบสแตติกได้

เมื่อเขียน `class B extends A` โปรโตไทป์ของตัวคลาส `B` จะชี้ไปยัง `A` หรือเขียนย่อได้ว่า `B.[[Prototype]] = A` ถ้า JavaScript หาพร็อพเพอร์ตี้บน `B` ไม่พบ ก็จะค้นต่อบน `A`
