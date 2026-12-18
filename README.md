# SauceDemo Manual QA Testing & Bug Reporting (Web Application)

โปรเจกต์การทดสอบซอฟต์แวร์แบบ Manual Testing บนเว็บไซต์จำลอง Swag Labs (SauceDemo) เพื่อตรวจสอบความถูกต้องของฟังก์ชันการทำงาน ความสอดคล้องกับ Requirement (AC) การตรวจสอบข้อมูลนำเข้า และความปลอดภัยของเซสชันผู้ใช้ พร้อมรายงานและจัดระดับข้อผิดพลาดผ่าน GitHub Issues

## เครื่องมือที่ใช้
- **Microsoft Excel:** ออกแบบ Test Cases, เก็บบันทึกผลการทดสอบ และสรุปภาพรวม
- **GitHub Issues:** บันทึก Bug Report จัดหมวดหมู่ `Severity` และ `Priority` พร้อมแนบหลักฐาน
- **Google Chrome:** ตรวจสอบการทำงานของหน้าเว็บ และสังเกตข้อผิดพลาดของระบบ

## ขั้นตอนการทำงาน
1. **Test Planning & Test Design (`SauceDemo Manual QA Testing.xlsx`):**
   - กำหนดขอบเขตการทดสอบ ครอบคลุมฟีเจอร์หลัก ได้แก่ Login, Products, Sorting, Product Detail, Cart และ Checkout
   - ทดสอบข้ามบัญชีผู้ใช้ตามเงื่อนไขที่แตกต่างกัน (`standard_user`, `problem_user`, `visual_user`, `error_user`) เพื่อดักจับบั๊กให้ครอบคลุมทุกกรณี
2. **Test Execution & Evidence Collection (`Evidence`):**
   - ดำเนินการทดสอบตาม Test Cases บน Windows / Google Chrome และโหมด Mobile View
   - เก็บหลักฐานภาพหน้าจอของข้อผิดพลาดที่พบเพื่อใช้ยืนยันปัญหาและช่วยให้นักพัฒนาจำลองปัญหาซ้ำได้ง่ายขึ้น
3. **Defect Reporting & Prioritization (GitHub Issues):**
   - รายงานบั๊กผ่าน GitHub Issues
   - จำแนกระดับความรุนแรง (**Severity**) และความสำคัญ (**Priority**) เพื่อจัดลำดับการแก้ไขอย่างเป็นระบบ

## แหล่งข้อมูลและเว็บไซต์ที่ทดสอบ
- เว็บไซต์ทดสอบ: [Swag Labs (SauceDemo)](https://www.saucedemo.com/)
- รายการบั๊กทั้งหมด: สามารถดูรายละเอียดเพิ่มเติมได้ที่แท็บ **Issues** ของ Repository นี้
