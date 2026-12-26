
ลองดูว่าเราใช้ `await` รอผลในฟังก์ชัน (function) `loadJson` ตรงไหนบ้าง

```js run
async function loadJson(url) { // (1)
  let response = await fetch(url); // (2)

  if (response.status == 200) {
    let json = await response.json(); // (3)
    return json;
  }

  throw new Error(response.status);
}

loadJson('https://javascript.info/no-such-user.json')
  .catch(alert); // Error: 404 (4)
```

ตัวเลขในตัวอย่างตรงกับขั้นตอนต่อไปนี้

1. ใส่ `async` หน้า `function` เพื่อให้ใช้ `await` ใน `loadJson` ได้
2. ใช้ `await fetch(url)` รอผลจาก `fetch` แล้วเก็บไว้ใน `response` เราจึงตรวจ `response.status` ต่อได้เลยโดยไม่ต้องใช้ `.then`
3. ถ้ารหัสสถานะ (status code) เป็น `200` เรารอให้ `response.json()` อ่านข้อมูลเสร็จแล้วคืนค่า (return) `json` หรือจะเขียนให้สั้นลงแบบนี้ก็ได้

    ```js
    if (response.status == 200) {
      return response.json(); // (3)
    }
    ```

    ถ้าเขียนแบบนี้ `loadJson` จะส่งต่อผลของ promise ที่ได้จาก `response.json()` ให้โค้ด (code) ที่เรียก `loadJson` รอรับ เช่น ด้วย `await` ในตัวอย่างนี้ทั้งสองวิธีให้ผลเหมือนกัน
4. ถ้ารหัสสถานะเป็นค่าอื่น `loadJson` จะโยนข้อผิดพลาด (error) ออกมา เราใช้ `.catch(alert)` จัดการที่จุดเรียก จึงเห็น `Error: 404` เมื่อได้รับสถานะ `404` จุดนี้อยู่ที่ระดับบนสุดของสคริปต์ (script) ธรรมดา นอกฟังก์ชัน `async` จึงใช้ `await loadJson(…)` ตรงนี้ไม่ได้
