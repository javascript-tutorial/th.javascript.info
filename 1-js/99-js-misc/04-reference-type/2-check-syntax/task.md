importance: 2

---

# ตรวจไวยากรณ์ (syntax)

เมื่อรันโค้ด (code) นี้ จะเกิดอะไรขึ้น?


```js no-beautify
let user = {
  name: "John",
  go: function() { alert(this.name) }
}

(user.go)()
```

มีจุดที่ชวนให้พลาดอยู่ด้วยนะ :)
