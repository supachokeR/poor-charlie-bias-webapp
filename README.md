# Poor Charlie Thinking Lab

Interactive static webapp ภาษาไทย สรุปแนวคิดจาก **Poor Charlie's Almanack** ได้แก่

- Multiple Mental Models
- Inversion
- Cognitive Bias / Psychological Tendencies 25 ข้อ
- แรงจูงใจ = คุมพฤติกรรม
- Simulation Game ฝึกจับ Bias
- Debias Checklist
- ตัวอย่างใช้งานกับระบบโรงพยาบาล/องค์กร

## โครงสร้างไฟล์

```text
poor-charlie-bias-webapp/
├── index.html
├── assets/
│   ├── cognitive-bias-tendencies.png
│   ├── cognitive-bias-original.png
│   └── incentive-behavior.png
└── README.md
```

## วิธีเปิดใช้งานบนเครื่อง

เปิดไฟล์ `index.html` ด้วย Browser ได้ทันที

## วิธี Deploy ด้วย GitHub Pages

1. สร้าง Repository ใหม่ใน GitHub
2. Upload ไฟล์ `index.html`, `README.md` และโฟลเดอร์ `assets`
3. ไปที่ **Settings → Pages**
4. Source เลือก **Deploy from a branch**
5. Branch เลือก **main** และ Folder เลือก **/root**
6. กด Save
7. รอ GitHub Pages สร้าง URL

## Tech Stack

- HTML
- Tailwind CSS CDN
- Vanilla JavaScript
- GitHub Pages Ready

## หมายเหตุ

เว็บนี้เป็น Static Webapp ไม่ต้องใช้ Backend และไม่ต้อง build
