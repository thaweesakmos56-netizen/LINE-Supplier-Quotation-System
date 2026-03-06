# LINE Supplier Quotation Automation System

ระบบ Automation สำหรับจัดการการเสนอราคาจาก Supplier ผ่าน LINE โดยใช้ระบบ Workflow Automation เพื่อช่วยลดขั้นตอนการทำงานและเพิ่มความรวดเร็วในการรวบรวมข้อมูลราคา

โปรเจคนี้ถูกพัฒนาเพื่อแสดงตัวอย่างการใช้งาน Automation Workflow ร่วมกับ LINE Messaging API

---

## 📌 Features

- รับข้อความจาก LINE ผ่าน Webhook
- ตรวจสอบและประมวลผลข้อมูลการเสนอราคา
- จัดการ Workflow อัตโนมัติ
- ส่ง Flex Message กลับไปยังผู้ใช้
- ลดขั้นตอนการทำงาน Manual

---

## 🧠 Workflow Overview

Workflow ที่ใช้ในระบบ (ตัวอย่าง)

1. Receive LINE Webhook
2. Parse Incoming Message
3. Validate Supplier Data
4. Extract Quotation Information
5. Process Supplier Selection
6. Calculate Total Price
7. Generate Response Data
8. Format Flex Message
9. Send Response to LINE
10. Logging Process

---

🛠 Tech Stack

Automation

n8n

Backend

Node.js

JavaScript

API & Integration

LINE Messaging API

REST API

Webhook

Database

PostgreSQL

Tools & Development

Git

Google sheet

Visual Studio Code
---

## 📂 Project Structure


project-folder
│
├── workflow/
│ └── automation-workflow.json
│
└── README.md


---

## 🔒 Security Note

เพื่อป้องกันข้อมูลสำคัญของระบบจริง

จึงได้มีการลบข้อมูลต่อไปนี้ออกจาก Workflow

- Database Credentials
- Google Sheet Connections
- API Tokens
- Internal Company Configuration

ไฟล์ Workflow ที่อยู่ใน Repository นี้เป็น **โครงสร้างที่ใช้จริง และผ่านการใช้งานมาแล้ว**

---

## 🚀 How to Use

1. Clone Repository


git clone https://github.com/thaweesakmos56-netizen/LINE-Supplier-Quotation-System.git


2. Import Workflow เข้า n8n

3. เชื่อมต่อ API และ Credentials ของคุณเอง

4. Deploy Webhook

---

## 📸 Example Use Case

ตัวอย่างการใช้งานระบบ

1. ฝ่ายซื้อเรา ทำการขอราคาตามจังหวัด มีหลายจังหวัด
2. มีระบบเรียกใช้ หมายเลขเอกสาร/และไม่ใช้หมายเลข สามารถเพิ่มสินค้าเองได้
3. ส่งราคาไปกลุ่มร้านค้าที่อยู่ในจังหวัดที่เลือก อาจจะอ้างเลขเอกสารหรือไม่อ้างก็ได้
4. กลุ่มร้านค้าให้ราคา
5. Supplier ส่งราคาผ่าน LINE
6. ระบบรับข้อมูลผ่าน Webhook
7. และส่งกลับมาหาฝ่ายซื้อเรา สามารถต่อรองราคา confirm หรือบันทึกเอกสารทำรายการที่เสร็จสิ้นได้
8. Workflow ประมวลผลข้อมูล
9. ส่ง Flex Message ตอบกลับอัตโนมัติ ตามข้อความที่ตั้งค่าไว้
10. เมื่อเสร็จสิ้นจะเป็นการตกลง

---

## 👨‍💻 Developer

Project developed as part of an **Automation Workflow & Backend Integration Practice**

Skills demonstrated

- Automation Workflow Design
- API Integration
- Backend Logic Processing
- LINE Messaging API
- System Integration

---
# 👨‍💻 Author
Thaweesak Seeangrat Computer Science Student 
สนใจด้าน Software Development, Web Development และ Automation

GitHub https://github.com/thaweesakmos56-netizen

---
📄 License
MIT License — โปรเจคนี้สร้างขึ้นเพื่อการใช้งานจริง และผ่านการใช้งานมาแล้ว ข้อมูลสำคัญจะถูกนำออกครับ
