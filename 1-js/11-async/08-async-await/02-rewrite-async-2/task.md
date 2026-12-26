
# เขียนตัวอย่างการโยนข้อผิดพลาดต่อ (rethrowing) ใหม่ด้วย async/await

ให้เขียนตัวอย่างต่อไปนี้ใหม่โดยใช้ `async/await` แทนการต่อ `.then` และ `.catch`

ในฟังก์ชัน (function) `demoGithubUser` ให้เปลี่ยนจากการเรียกตัวเองซ้ำ (recursion) มาใช้ลูป (loop) แทน เมื่อ GitHub ตอบกลับด้วยรหัสสถานะ (status code) `404` ให้ถามชื่อผู้ใช้อีกครั้ง ถ้าเกิดข้อผิดพลาด (error) ชนิดอื่นให้โยนต่อเหมือนเดิม

```js run
class HttpError extends Error {
  constructor(response) {
    super(`${response.status} for ${response.url}`);
    this.name = 'HttpError';
    this.response = response;
  }
}

function loadJson(url) {
  return fetch(url)
    .then(response => {
      if (response.status == 200) {
        return response.json();
      } else {
        throw new HttpError(response);
      }
    });
}

// ถามชื่อผู้ใช้ซ้ำจนกว่า github จะคืน user ที่ถูกต้อง
function demoGithubUser() {
  let name = prompt("Enter a name?", "iliakan");

  return loadJson(`https://api.github.com/users/${name}`)
    .then(user => {
      alert(`Full name: ${user.name}.`);
      return user;
    })
    .catch(err => {
      if (err instanceof HttpError && err.response.status == 404) {
        alert("No such user, please reenter.");
        return demoGithubUser();
      } else {
        throw err;
      }
    });
}

demoGithubUser();
```
