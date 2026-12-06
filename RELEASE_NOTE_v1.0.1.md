# 12 Plato Web Menu — v1.0.1

วันที่: 6 ธ.ค. 2026 · PATCH (แก้จากผลรีวิว v1.0.0 · D60–D67) · ข้อมูลจาก Google Sheet "12 Plato – Menu Master" (ดึงใหม่หลัง D67)

## เปลี่ยนอะไร
- **ตัวเลือกความเผ็ด (D60):** N002, N003, M014, M016, M029 ขึ้น "ระดับความเผ็ด / Spice level" + "เผ็ดปกติ / เผ็ดมาก" ("Regular / Extra spicy") เหมือนกัน · ไม่มีชิปไร้หัวข้อ
- **M011 (D63, D67):** ตัวเลือกเหลือ "หมูสับ 200 / ทะเล 260" · ชื่อ "ยำวุ้นเส้นโบราณ" / "Spicy Glass-Noodle Salad"
- **ภาพใหญ่ (D62–D64):** ภาพใหญ่หัวหมวด = เมนูลำดับ 1 ของหมวด (คอลัมน์ E) · Signatures = M017 BBQ Ribs · Salad = M010 Caesar · Sharing = M018 ไส้กรอก · M008 เป็นลำดับ 4 (ยังมีไอคอนเชฟ)
- **รูปใหม่ (D66):** 9 เมนูใช้รูปจาก `Phase4_Retouch/` (M006, M010, M011, M017, M018, M022, M030, M032, M033 · 4096×4096) · ภาพใหญ่ใช้ cover กลางภาพ ไม่ crop เอง
- **สีรูป (D65):** รูปทั้ง 39 ไฟล์แปลงเป็น sRGB ด้วย ICC profile (`tools/make_photos.py`) และฝัง sRGB profile ใน webp · ย่อด้านยาวไม่เกิน 1600px, quality 80 (ลดอัตโนมัติถ้าไฟล์เกิน ~200KB) → รวม photos ~5.3MB · สีตรงต้นฉบับ (ต่างเฉลี่ย ≤ 0.4/255)
- **og:image:** `og.jpg` (858×858) + og:title/description/url/type + twitter:card/image เป็น URL เต็ม https://12platobrewing.github.io/Menu/
- **แถว HOT / Promotion:** การ์ดใบแรกเริ่มที่ระยะขอบ 14px เท่า section อื่น
- **หัวข้อตัวเลือก** (เส้น / ความสุก / ความเผ็ด / ซอส) อยู่บรรทัดของตัวเอง ชิปอยู่บรรทัดล่าง
- **กล่อง "เรื่องราวของร้าน":** ซ่อน (D61) · เปิดกลับ: `SHOW_STORY=true` ใน template
- **alt:** รูปเชฟในคำอธิบายป้ายท้ายหน้า
- เลขเวอร์ชัน v1.0.1 ใน footer, menu.json และไฟล์นี้

## ไฟล์ (อัปโหลดทั้งหมดไปที่ root ของ repo)
`index.html` · `menu.json` · `og.jpg` · `photos/*.webp` (39) · `chef.png` · `logo.svg` · `logo-white.svg` · `.nojekyll`

## ทำรูปใหม่ / เปลี่ยนรูป
`python3 tools/make_photos.py tools/menu_master.csv "<โฟลเดอร์ Recolor Menu>/" v1.0.1/photos` → แล้ว `python3 tools/build_menu.py <csv> <โฟลเดอร์ release> ` (กฎ D65: รูปทุกไฟล์ต้องเป็น sRGB)

## ค้าง
- รูปชุด Phase4 ไม่มี ICC profile ฝังในไฟล์ — ถือว่าเป็น sRGB (ตามกฎ D65 ให้ Export เป็น sRGB)
- สารก่อภูมิแพ้จากเชฟ (8 เมนู) · รูป 6 เมนู (P004, P005, M005, M021, M035, N009) · คำอธิบาย DUO SET / Single Combo (MKT) · HOT เพิ่มจาก MKT (AB) · เรื่องราวร้าน · contrast ป้ายสี (รอ Nutt ตัดสิน)
