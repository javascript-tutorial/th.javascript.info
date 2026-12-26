```js run
function delay(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

delay(3000).then(() => alert('runs after 3 seconds'));
```

`delay` คืนค่า (return) เป็น promise ทันที เมื่อผ่านไป `ms` มิลลิวินาที (millisecond) `setTimeout` จึงเรียก `resolve` โดยไม่ส่งอาร์กิวเมนต์ (argument) ให้ เพราะเราต้องการแค่บอกว่าครบเวลาแล้ว
