วิธีแก้โจทย์นี้มีสองส่วน

1. ทุกครั้งที่มีการเรียก `.observe(handler)` เราต้องเก็บฟังก์ชัน (function) `handler` ไว้เรียกภายหลัง เราเก็บฟังก์ชันเหล่านี้ไว้ในออบเจ็กต์ (object) ได้เลย โดยใช้ symbol ที่เราสร้างขึ้นเป็นคีย์ (key) ของพร็อพเพอร์ตี้ (property)
2. ใช้พร็อกซี (proxy) ที่มีเมธอด (method) `set` คอยดักการเขียนค่า เมื่อเขียนสำเร็จก็เรียกทุกฟังก์ชันที่เก็บไว้

```js run
let handlers = Symbol('handlers');

function makeObservable(target) {
  // 1. เตรียมอาร์เรย์ (array) ไว้เก็บฟังก์ชัน
  target[handlers] = [];

  // เก็บฟังก์ชัน handler ไว้ในอาร์เรย์เพื่อเรียกภายหลัง
  target.observe = function(handler) {
    this[handlers].push(handler);
  };

  // 2. สร้างพร็อกซีเพื่อจัดการเมื่อมีการเปลี่ยนแปลง
  return new Proxy(target, {
    set(target, property, value, receiver) {
      let success = Reflect.set(...arguments); // ส่งต่อการเขียนค่าไปให้ออบเจ็กต์
      if (success) { // ถ้าเขียนค่าให้พร็อพเพอร์ตี้สำเร็จ
        // เรียกทุกฟังก์ชันที่เก็บไว้
        target[handlers].forEach(handler => handler(property, value));
      }
      return success;
    }
  });
}

let user = {};

user = makeObservable(user);

user.observe((key, value) => {
  alert(`SET ${key}=${value}`);
});

user.name = "John";
```
