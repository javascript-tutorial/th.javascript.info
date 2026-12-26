
เราเปลี่ยนทั้ง `loadJson` และ `demoGithubUser` เป็นฟังก์ชัน (function) แบบ `async` แล้วใช้ `await` รอผล ใน `demoGithubUser` เราใช้ `try...catch` แทน `.catch` และใช้ลูป (loop) `while` เพื่อให้ถามชื่อซ้ำได้

ถ้าเกิดข้อผิดพลาด (error) ชนิด `HttpError` ที่มีรหัสสถานะ (status code) `404` เราจะแสดงข้อความแล้วกลับไปถามชื่อใหม่ ส่วนข้อผิดพลาดอื่นจะถูกโยนต่อ เมื่อได้ข้อมูลผู้ใช้แล้ว `break` จะพาเราออกจากลูปไปแสดงชื่อเต็มและคืนค่า (return) `user`

```js run
class HttpError extends Error {
  constructor(response) {
    super(`${response.status} for ${response.url}`);
    this.name = 'HttpError';
    this.response = response;
  }
}

async function loadJson(url) {
  let response = await fetch(url);
  if (response.status == 200) {
    return response.json();
  } else {
    throw new HttpError(response);
  }
}

// ถามชื่อผู้ใช้ซ้ำจนกว่า github จะคืน user ที่ถูกต้อง
async function demoGithubUser() {

  let user;
  while(true) {
    let name = prompt("Enter a name?", "iliakan");

    try {
      user = await loadJson(`https://api.github.com/users/${name}`);
      break; // ไม่มี error ออกจาก loop
    } catch(err) {
      if (err instanceof HttpError && err.response.status == 404) {
        // loop ทำงานต่อหลัง alert
        alert("No such user, please reenter.");
      } else {
        // error ที่ไม่รู้จัก โยนต่อออกไป
        throw err;
      }
    }
  }


  alert(`Full name: ${user.name}.`);
  return user;
}

demoGithubUser();
```
