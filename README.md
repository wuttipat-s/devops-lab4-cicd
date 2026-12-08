# 227302 DevOps Lab — Student Frontend (GitHub Actions → GitHub Pages & Docker Hub)

## ขั้นตอนการทำแลป
1. สร้าง Repository ใหม่บน GitHub (ตั้งค่าเป็น **Public**) แล้วนำไฟล์ทั้งหมดในโฟลเดอร์นี้ขึ้นไป (ต้องมี `.github/workflows/deploy-pages.yml` และ `Dockerfile` อยู่ด้วย)
2. ไปที่ **Settings > Pages** ของ Repository > ตรง **Source** เลือกเป็น **`GitHub Actions`**
3. แก้ไขไฟล์ `config.js`:
   - ใส่ `studentId` (รหัสนิสิต 8 หลัก ขึ้นต้นด้วย **67** หรือ **68**)
   - ใส่ `studentName` (ชื่อ-นามสกุลของตนเอง ห้ามเป็นค่าว่าง)
   - ค่า `backendApiUrl` ตั้งไว้ที่ `https://devops-teacher-api.onrender.com` เรียบร้อยแล้ว
4. `git add . && git commit -m "Update student config" && git push`
5. เปิดแท็บ **Actions** ดู Pipeline ทำงาน (`build-and-test` → `deploy`) เมื่อขึ้นสีเขียวครบ ให้เปิดลิงก์ GitHub Pages ของตนเองแล้วกดปุ่ม **เช็กอินส่งงาน**

## ส่วนเสริม (Bonus): Push Docker Image ขึ้น Docker Hub อัตโนมัติ
1. สร้าง Personal Access Token บน [hub.docker.com](https://hub.docker.com) โดยเลือกสิทธิ์ **Read & Write**
2. ไปที่ Repository บน GitHub > **Settings > Secrets and variables > Actions** > เพิ่ม Secret 2 ตัว:
   - `DOCKERHUB_USERNAME` (ชื่อ Username ของ Docker Hub)
   - `DOCKERHUB_TOKEN` (Access Token ที่สร้างไว้)
3. สั่ง `git push` (หรือกด Re-run jobs ในแท็บ Actions) Job `docker-build-push` จะสร้าง Image จาก `Dockerfile` และ Push แท็ก `:stable` พร้อมรหัส Commit 7 หลักขึ้น Docker Hub อัตโนมัติ (หากยังไม่ใส่ Secrets งานจะไม่พังแต่จะแจ้งเตือนข้ามขั้นตอนนี้ให้)
