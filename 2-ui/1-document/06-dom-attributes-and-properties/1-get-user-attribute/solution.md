
```html run height=100
<!DOCTYPE html>
<html>
<body>

  <div data-widget-name="menu">Choose the genre</div>

  <script>
    // หาองค์ประกอบ (element) ที่มีแอตทริบิวต์ (attribute) นี้
    let elem = document.querySelector('[data-widget-name]');

    // อ่านค่าผ่าน dataset
    alert(elem.dataset.widgetName);
    // หรืออ่านด้วย getAttribute
    alert(elem.getAttribute('data-widget-name'));
  </script>
</body>
</html>
```
