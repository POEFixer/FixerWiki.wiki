[← Home](Home)

---

# Trade Cookies

POE2Fixer ต้องการ cookies สองรายการจากเซสชันเบราว์เซอร์ `pathofexile.com` ของคุณเพื่อส่งคำขอเทรดในนามของคุณ:

- `POESESSID` — โทเค็นเซสชันที่ล็อกอินของคุณ
- `cf_clearance` — cookie อนุญาตป้องกันบอทของ Cloudflare

ใส่ข้อมูลเหล่านี้ด้วยตนเองใน **Configuration → Settings → Trade Cookies** ค่าจะถูกเข้ารหัสในที่จัดเก็บ (Windows DPAPI ผูกกับเครื่อง) และเก็บในหน่วยความจำภายใน `SecureString` ซึ่งจะล้างตัวเองเมื่อออกจากแอป

## วิธีรับ cookies

1. เปิด `https://www.pathofexile.com` ในเบราว์เซอร์ปกติของคุณ (Chrome, Edge หรือ Firefox) แล้วเข้าสู่ระบบ ทำการตรวจสอบ Cloudflare ให้เสร็จสมบูรณ์หากปรากฏ
2. กด **F12** เพื่อเปิด DevTools
3. ไปที่แท็บ **Application** (Chrome / Edge) หรือ **Storage** (Firefox) → **Cookies** → เลือก `pathofexile.com`
4. หาบรรทัด `POESESSID` ดับเบิลคลิก **Value** แล้วกด **Ctrl+C**

   *(Screenshot: DevTools แสดง POESESSID ที่ถูกเน้น)*
5. ใน POE2Fixer คลิกปุ่ม 📋 **Paste** ข้างๆ *POESESSID* ใน Settings
6. ทำซ้ำสำหรับ `cf_clearance`

## เมื่อใดควรรีเฟรช

- `POESESSID` หมดอายุเมื่อคุณออกจากระบบ pathofexile.com ในเบราว์เซอร์ หรือหลังจากไม่ใช้งานสองสามสัปดาห์ หากการเทรดหยุดทำงานพร้อม HTTP 401 ให้รีเฟรช cookies ทั้งสองรายการ
- `cf_clearance` หมดอายุหลังจากไม่ได้ใช้ประมาณ 1 ชั่วโมง หรือเมื่อ Cloudflare ตัดสินใจท้าทายคุณอีกครั้ง หากการเทรดส่ง HTTP 403 ให้รีเฟรช `cf_clearance`

## ความปลอดภัย

- จัดเก็บเป็น DPAPI blob เดียว: `Configs/general/cookies.dat` ไฟล์นี้ไม่สามารถอ่านได้บนเครื่องอื่น
- ไฟล์ `config.json` **ไม่** มี cookies (แยกเก็บเพื่อหลีกเลี่ยงการรั่วไหลผ่าน config แบบ plaintext)
- UI ของ Settings ไม่อนุญาตให้คัดลอกค่ากลับ — การแสดงผลแบบมาสก์ใช้ label ที่ไม่สามารถคัดลอกได้ ไม่ใช่ฟิลด์ข้อความ ปุ่มเปิดเผยจะแสดงค่าในตำแหน่งเดิมเพื่อการยืนยันเท่านั้น


---

[← Home](Home)
