วิธีสร้างไฟล์ .jar (ฟรี ไม่ต้องติดตั้งโปรแกรม)
1. สมัคร/ล็อกอิน github.com แล้วสร้าง repository ใหม่
2. แตก zip แล้วอัปโหลดทุกอย่างในโฟลเดอร์ (src, build.gradle, settings.gradle, gradle.properties)
3. ตรวจว่ามีไฟล์ .github/workflows/build.yml ใน repo
   ถ้าไม่มี (โฟลเดอร์ซ่อน) กด Add file > Create new file ตั้งชื่อ .github/workflows/build.yml แล้ววางเนื้อหา
4. แท็บ Actions > build > Run workflow รอจนเสร็จ
5. ดาวน์โหลด chronorewind-jar (ด้านล่างหน้าผลรัน) แตกออกจะได้ .jar ใส่โฟลเดอร์ mods (Forge 1.20.1)
ถ้า build ขึ้นสีแดง ส่งข้อความ error มาได้เลย
