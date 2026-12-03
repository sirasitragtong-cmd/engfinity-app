# EngFINITY — English Without Limits.

ลิงก์สำหรับแชร์: **https://sirasitragtong-cmd.github.io/engfinity-app/**

repo นี้มีแค่หน้าทางเข้า (GitHub Pages) ที่พาไปยังเว็บจริงของ EngFINITY ที่ <https://engfinity.onrender.com> โดยอัตโนมัติ
ตัวเว็บ (Laravel) รันบน Render แพ็กเกจฟรี ฐานข้อมูลอยู่บน TiDB Cloud Starter (ฟรี) และโค้ดอยู่ใน repo `ENGFINITY` (private)

- `index.html` — หน้าทางเข้า: ปลุกเว็บก่อน (แพ็กเกจฟรีจะหลับเมื่อไม่มีคนเข้า 15 นาที) แล้วพาไปต่อ + ภาพตัวอย่างลิงก์ (`og.png`) เวลาแชร์ใน LINE/Facebook
- `404.html` — ส่งลิงก์ย่อยต่อ เช่น `/engfinity-app/login` → `https://engfinity.onrender.com/login`
- `.github/workflows/keep-awake.yml` — เรียกเว็บทุก 10 นาทีให้ตื่นอยู่ และ commit เปล่าเดือนละครั้ง เพราะ GitHub จะหยุดงานตั้งเวลาของ repo ที่ไม่มีความเคลื่อนไหว 60 วัน

ถ้าเปลี่ยนลิงก์ของเว็บจริง ให้แก้ `https://engfinity.onrender.com` ในทั้งสามไฟล์ข้างบน
