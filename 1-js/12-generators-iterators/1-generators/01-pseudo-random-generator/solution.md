```js run demo
function* pseudoRandom(seed) {
  let value = seed;

  while(true) {
    value = value * 16807 % 2147483647;
    yield value;
  }

};

let generator = pseudoRandom(1);

alert(generator.next().value); // 16807
alert(generator.next().value); // 282475249
alert(generator.next().value); // 1622650073
```

ในฟังก์ชัน generator (generator function) นี้ เราเริ่มจากเก็บ `seed` ไว้ในตัวแปร (variable) `value` ทุกครั้งที่เรียก `generator.next()` ฟังก์ชันจะคำนวณค่าถัดไป เก็บไว้ใน `value` แล้วใช้ `yield` ส่งค่านั้นออกมา เมื่อเรียกอีกครั้งก็ใช้ค่าที่เก็บไว้คำนวณต่อได้เลย

เราสร้างลำดับเดียวกันด้วยฟังก์ชันธรรมดาได้เช่นกัน

```js run
function pseudoRandom(seed) {
  let value = seed;

  return function() {
    value = value * 16807 % 2147483647;
    return value;
  }
}

let generator = pseudoRandom(1);

alert(generator()); // 16807
alert(generator()); // 282475249
alert(generator()); // 1622650073
```

คราวนี้ `pseudoRandom` คืนค่า (return) เป็นฟังก์ชันที่ยังจำค่า `value` ได้ เราจึงขอตัวเลข (number) ถัดไปได้ด้วยการเรียก `generator()` แต่เราใช้ลูป (loop) `for..of` วนอ่านค่าจากฟังก์ชันนี้โดยตรงไม่ได้ และยังใช้ `yield*` เพื่อนำฟังก์ชันนี้ไปประกอบกับ generator อื่น (generator composition) ไม่ได้ด้วย
