# AUREUM — ปิดปรับปรุง (Maintenance page)

หน้า **ปิดปรับปรุง** ของเว็บ AUREUM — ตอนนี้ `index.html` คือหน้านี้หน้าเดียว
(css/maintenance.css) แสดงข้อความ "ถ้ามีข้อเสนอแนะสามารถ send feedback ได้"
พร้อมปุ่ม `Send feedback`

## เปิดเว็บ

เปิด `index.html` ได้เลย หรือรันผ่านเซิร์ฟเวอร์ก็ได้ เช่น

```bash
python -m http.server 8899
# แล้วเปิด http://localhost:8899
```

## ไฟล์ที่ใช้ในหน้านี้

```
index.html              หน้า "ปิดปรับปรุง"
css/style.css           โทนสี/ฟอนต์/backdrop พื้นฐาน (bone paper + brass)
css/maintenance.css     เลย์เอาต์และองค์ประกอบของหน้านี้
```

## ปรับแต่ง

- **ข้อความ / ลิงก์ feedback** — แก้ใน `index.html` ที่บล็อก `.maint__feedback`
  (ค่าเริ่มต้นชี้ไปที่ `mailto:feedback@aureum.example` — เปลี่ยนเป็นอีเมลจริงหรือฟอร์ม)
- **สี** — แก้ตัวแปร `--bg`, `--ink`, `--accent`, `--line` ใน `css/style.css`
- **ฟอนต์ไทย** — ใช้ Noto Serif Thai (หัวข้อ) และ Noto Sans Thai (เนื้อหา)
  โหลดจาก Google Fonts ถ้าออฟไลน์จะใช้ฟอนต์สำรองให้อัตโนมัติ
- **เมื่อปรับปรุงเสร็จ** — กู้หน้าเว็บเดิมกลับได้จาก git:
  `git show HEAD:index.html > index.html`

---

