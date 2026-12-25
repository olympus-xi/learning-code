# learning-code

รวมเว็บเรียนโค้ด แบบฝึกหัด และคู่มือภาษาไทย ไว้ในที่เดียว แบ่งเป็น 4 โฟลเดอร์

## สารบัญ

| โฟลเดอร์ | เนื้อหา | เริ่มจาก |
|---|---|---|
| [python-web/](python-web/) | เว็บเรียน Python สำหรับผู้เริ่มต้น 7 เฟส ตั้งแต่ตัวแปรจนถึง OOP มีสารบัญข้าง ค้นหา ติดตามความคืบหน้า และสลับธีม | [README](python-web/README.md) · [index.html](python-web/index.html) |
| [python-lessons/](python-lessons/) | แบบฝึกหัด Python 5 บท (ตัวแปร, เงื่อนไขและลูป, list กับ dict, ฟังก์ชัน, อ่านไฟล์ CSV) พร้อมโค้ดตัวอย่างและคู่มือ | [README](python-lessons/README.md) · [manual.md](python-lessons/manual.md) · [บทเรียน](python-lessons/lessons/) |
| [learnhtml5/](learnhtml5/) | เว็บสอน HTML5 ภาษาไทย 16 บท ตั้งแต่พื้นฐานจนถึงแนวปฏิบัติที่ดี | [README](learnhtml5/README.md) · [index.html](learnhtml5/index.html) |
| [termux-basics/](termux-basics/) | คู่มือ Termux, nano, vim, Python, Git, gh, chmod และแพ็กเกจที่ใช้บ่อย | [README](termux-basics/README.md) · [docs/](termux-basics/docs/README.md) |

## วิธีเปิดเว็บ

`python-web/` และ `learnhtml5/` เป็นเว็บ static เปิด `index.html` ในเบราว์เซอร์ได้เลย หรือรัน local server:

```bash
cd python-web      # หรือ cd learnhtml5
python -m http.server 8000
# เปิด http://localhost:8000
```

## ที่มา

แต่ละโฟลเดอร์คัดลอกมาจาก repo เดิม โดยไม่ได้แก้เนื้อหา

- `python-web/` จาก [olympus-xi/python](https://github.com/olympus-xi/python)
- `python-lessons/` จาก [olympus-xi/python-lessons](https://github.com/olympus-xi/python-lessons)
- `learnhtml5/` จาก [olympus-xi/learnhtml5](https://github.com/olympus-xi/learnhtml5)
- `termux-basics/` จาก [olympus-xi/termux-besics](https://github.com/olympus-xi/termux-besics)
