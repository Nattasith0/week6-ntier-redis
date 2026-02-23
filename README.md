# Week 6: N-Tier Architecture + Redis + Load Balancing

โปรเจกต์นี้เป็นส่วนหนึ่งของวิชา **ENGSE207** (Term Project Week 6) ซึ่งแสดงการสร้างสถาปัตยกรรมแบบ **N-Tier (หลายชั้น)** โดยมีการใช้งาน **Redis** เป็น Cache Layer และใช้ **Nginx** เป็น Load Balancer เพื่อรองรับการทำงานแบบ Scalable 

---

## 👤 ผู้จัดทำ
**ชื่อ:** ณัฐสิทธิ์ มะโนชัย  
**รหัสนักศึกษา:** 67543210056-7  
**รายวิชา:** ENGSE207 Software Architecture  
**สัปดาห์:** Week 6-7  

---

## 🏗️ โครงสร้างสถาปัตยกรรม (Architecture)

โปรเจกต์นี้ทำงานร่วมกันผ่าน 4 เซอร์วิสหลัก (Services) โดยแบ่งขอบเขตหน้าที่อย่างชัดเจน:

1. **Nginx (Tier 1 - Load Balancer & Web Server):**
   - เป็นด่านหน้าสุดในการรับรีเควสต์จากไคลเอนต์ (พอร์ต `80`)
   - ทำหน้าที่เสิร์ฟไฟล์ Static ของ Frontend (HTML, CSS, JS) ที่อยู่ในโฟลเดอร์ `frontend/`
   - ทำหน้าที่เป็น Reverse Proxy และ **Load Balancer** กระจายทราฟฟิกไปยัง API Server (app) หลายๆ อินสแตนซ์

2. **Node.js App (Tier 2 - API Server):**
   - เป็นเซิร์ฟเวอร์ Backend ตัวกลางที่ถูกพัฒนาขึ้นด้วย **Node.js** และ **Express.js** 
   - สามารถขยายจำนวน (Scale) อินสแตนซ์การทำงานได้เพื่อรองรับโหลดที่เพิ่มขึ้น (เช่น `--scale app=3`)
   - โค้ดหลักจะอยู่ในโฟลเดอร์ `api/`

3. **Redis (Tier 3a - Cache Layer):** [🌟 **NEW in Week 6**]
   - ระบบ In-Memory Database ใช้สำหรับเก็บแคช (Cache) 
   - คอยช่วยลดภาระการคิวรี (Query) ไปยังฐานข้อมูลหลัก ทำให้ API ตอบสนองได้รวดเร็วขึ้นอย่างมาก

4. **PostgreSQL (Tier 3b - Persistent Database):**
   - ฐานข้อมูลหลักของระบบ (Relational Database) ใช้เก็บข้อมูลถาวร
   - มีไฟล์เริ่มต้นการสร้างตารางอยู่ใน `database/init.sql`

## 📂 โครงสร้างโฟลเดอร์

```text
week6-ntier-redis/
├── api/                   # โค้ดของ Node.js (Express) สำหรับ Backend API
├── database/              # โค้ด SQL สำหรับ Initialize ฐานข้อมูล (PostgreSQL)
├── frontend/              # โค้ด HTML/JS/CSS สำหรับ Frontend (Static Files)
├── nginx/                 # การตั้งค่า Nginx (nginx.conf และ Vhosts)
├── scripts/               # สคริปต์ต่างๆ สำหรับนักพัฒนา (ถ้ามี)
├── docs/                  # เอกสารประกอบโปรเจกต์ (ถ้ามี)
├── docker-compose.yml     # ไฟล์รัน Docker ควบคุมทุกเซอร์วิสในโปรเจกต์
├── .env                   # ไฟล์ระบุตัวแปรสภาพแวดล้อม (Environment Variables) 
└── README.md              # ไฟล์อธิบายโปรเจกต์ (ไฟล์นี้)
```

## 🚀 วิธีการติดตั้งและรันโปรเจกต์ 

โปรเจกต์นี้ใช้ Docker Compose ในการจัดการ Service ทุกตัว ดังนั้นให้มั่นใจว่าเครื่องได้ติดตั้ง Docker ไว้แล้ว

1. **Start System:** แบบเปิดหลายอินสแตนซ์สำหรับตัว API Server
   ```bash
   docker compose up -d --scale app=3
   ```
   *(คำสั่งนี้จะรัน PostgreSQL, Redis, Nginx, และสร้าง Node.js API ขึ้นมา 3 ตัว (คอนเทนเนอร์) เพื่อให้ Nginx สลับการทำงาน Load Balancing อัตโนมัติ)*

2. **ดู Logs เข้าดูการทำงานรายแอปพลิเคชัน:**
   ```bash
   docker compose logs -f app
   ```

3. **Stop & Remove Services (ล้างข้อมูลที่รันไว้):**
   ```bash
   docker compose down -v
   ```

## 🔌 การเข้าใช้งาน

- **Frontend & App:** เปิดบนเบราว์เซอร์ไปที่ `http://localhost` (หรือพอร์ตที่เชื่อมโยงใน Nginx)
- การคอล API จะถูกส่งผ่าน `http://localhost/api/...` โดย Nginx จะจัดการโยนงานไปให้แอปพลิเคชันด้านหลังเองโดยเราไม่ต้องรู้ว่าพอร์ตไหน

---
**Tech Stack:** Node.js, Express, PostgreSQL, Redis, Nginx, Docker & Docker Compose
