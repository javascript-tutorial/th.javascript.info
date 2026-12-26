importance: 5

---

# ใช้ finally หรือเขียนต่อท้าย try...catch ดี?

สมมติว่าเราต้องเก็บกวาดพื้นที่ทำงาน (cleanup) ทุกครั้งหลังจบงาน ไม่ว่าจะเกิดข้อผิดพลาด (error) หรือไม่ ลองเปรียบเทียบสองวิธีนี้

1. เขียนโค้ด (code) สำหรับเก็บกวาดไว้ใน `finally`

    ```js
    try {
      work work
    } catch (err) {
      handle errors
    } finally {
    *!*
      cleanup the working space
    */!*
    }
    ```
2. เขียนโค้ดสำหรับเก็บกวาดไว้ถัดจาก `try...catch`

    ```js
    try {
      work work
    } catch (err) {
      handle errors
    }

    *!*
    cleanup the working space
    */!*
    ```

ทั้งสองวิธีให้ผลเหมือนกันเสมอไหม? ถ้าการใช้ `finally` มีข้อดี ลองยกตัวอย่างสถานการณ์ที่ทำให้เห็นข้อดีนั้น
