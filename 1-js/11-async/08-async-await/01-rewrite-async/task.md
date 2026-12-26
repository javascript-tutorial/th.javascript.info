
# เขียน loadJson ใหม่ด้วย async/await

ลองนำโค้ด (code) จากบท <info:promise-chaining> มาเขียนใหม่ ให้ใช้ `async/await` ในฟังก์ชัน (function) `loadJson` แทนการต่อ `.then` โดยให้ผลเหมือนเดิมทั้งเมื่อได้ข้อมูลและเมื่อเกิดข้อผิดพลาด (error)

```js run
function loadJson(url) {
  return fetch(url)
    .then(response => {
      if (response.status == 200) {
        return response.json();
      } else {
        throw new Error(response.status);
      }
    });
}

loadJson('https://javascript.info/no-such-user.json')
  .catch(alert); // Error: 404
```
