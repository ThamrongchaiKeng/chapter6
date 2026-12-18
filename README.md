ชื่อ - นามสกุล นายธำรงชัย ฉาไธสง รหัสนักศึกษา 6714951013


# Emotion Mood Room

เว็บแอปตรวจจับอารมณ์จากใบหน้าผ่านกล้องเว็บแคม แล้วเปลี่ยนสีพื้นหลังและเพลงตามอารมณ์ที่ตรวจพบ
ต่อยอดจากแบบฝึกหัดที่ 2 (TensorFlow.js ทำงานในเบราว์เซอร์ ไม่ต้องใช้ API ภายนอก)

## โมเดล AI ที่ใช้
- **face-api.js** (`@vladmandic/face-api`) ทำงานบน TensorFlow.js
  - `TinyFaceDetector` ตรวจหาใบหน้า
  - `FaceExpressionNet` จำแนกอารมณ์ 7 แบบ: happy, sad, angry, surprised, fearful, disgusted, neutral
- โหลดโมเดลจาก jsDelivr CDN อัตโนมัติ

## วิธีทำงาน
1. โหลดโมเดลและเปิดกล้องเมื่อกดปุ่ม "เริ่มใช้งาน"
2. ตรวจจับใบหน้าทุก ๆ ประมาณ 120 ms แล้วเฉลี่ยผลย้อนหลัง 6 เฟรมเพื่อลดการกระพริบ
3. เลือกอารมณ์ที่มีค่าสูงสุด แล้วเปลี่ยนสีพื้นหลัง อีโมจิ และดนตรี
4. ดนตรีสังเคราะห์ด้วย Web Audio API (เปลี่ยนคอร์ด จังหวะ และชนิดคลื่นเสียงตามอารมณ์) จึงไม่ต้องใช้ไฟล์เพลง

| อารมณ์ | สี | ดนตรี |
|---|---|---|
| มีความสุข | เหลืองทอง | เพนทาโทนิกเมเจอร์ จังหวะเร็ว |
| เศร้า | น้ำเงินเข้ม | ไมเนอร์ จังหวะช้า |
| โกรธ | แดงเข้ม | โน้ตต่ำเสียงหยาบ จังหวะกระชั้น |
| ประหลาดใจ | ม่วง | สเกลโฮลโทน สูง เร็ว |
| กลัว | เขียวหม่น | ดิมินิชด์ สุ่มโน้ต |
| รังเกียจ | เขียวมะกอก | ไทรโทน เสียงหยาบ |
| ปกติ | เทาน้ำเงิน | เมเจอร์ช้า ๆ |

## วิธีรัน
กล้องเว็บแคมใช้ได้เฉพาะ `localhost` หรือ `https` จึงต้องรันผ่านเซิร์ฟเวอร์ท้องถิ่น

```bash
cd Chapter6
python -m http.server 8000
```

เปิด http://localhost:8000/index.html แล้วกด "เริ่มใช้งาน" และอนุญาตการใช้กล้อง

(โปรเจกต์นี้เป็น JavaScript ล้วน ไม่ต้องติดตั้งแพ็กเกจ Python)

## โครงสร้าง
```
Chapter6/
├── index.html   (โค้ดหลักทั้งหมด)
└── README.md
```



## ข้อจำกัด
- ความแม่นยำขึ้นกับแสงและมุมหน้า อารมณ์ที่ใกล้กัน เช่น กลัวกับประหลาดใจ อาจสลับกันได้
- ภาพจากกล้องประมวลผลในเครื่องเท่านั้น ไม่ถูกส่งออกไปที่ใด

รูปภาพทดสอบ
<img width="1080" height="2340" alt="Screenshot_20261218_133314_Chrome" src="https://github.com/user-attachments/assets/e95b8ad8-67eb-4aef-89b0-408c4fae2008" />
<img width="1080" height="2340" alt="Screenshot_20261218_133322_Chrome" src="https://github.com/user-attachments/assets/4139f131-37c3-4512-b651-f6d184d861ed" />
<img width="1080" height="2340" alt="Screenshot_20261218_133338_Chrome" src="https://github.com/user-attachments/assets/43b60c16-d20c-401f-9cb5-16afa2ac0a75" />
<img width="1080" height="2340" alt="Screenshot_20261218_133350_Chrome" src="https://github.com/user-attachments/assets/5b6dc823-7c71-4156-afff-c58281566a6c" />
<img width="1080" height="2340" alt="Screenshot_20261218_133303_Chrome" src="https://github.com/user-attachments/assets/690db157-063c-4d75-ac8f-60a2f0cf9bf4" />



