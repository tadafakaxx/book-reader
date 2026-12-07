# ชั้นหนังสือ (book-reader)

เว็บแอปอ่านหนังสือ EPUB/ภาพแคป แปลอังกฤษ→ไทย + ฝึกศัพท์ + เสียงอ่าน + Export PDF
ไฟล์ static ล้วน ไม่ต้อง build

## ขึ้นเว็บ (สั่ง Claude Code ในโฟลเดอร์นี้ได้เลย)
```
git init -b main && git add -A && git commit -m "Initial commit"
gh repo create book-reader --public --source=. --push
gh api -X POST repos/{owner}/book-reader/pages -f "source[branch]=main" -f "source[path]=/"
```
ลิงก์จะเป็น https://<username>.github.io/book-reader/ (รอ 1–2 นาที)
