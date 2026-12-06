# 12 Plato Web Menu — v1.0.1

วันที่: 6 ธ.ค. 2026 · PATCH (แก้จากผลรีวิว v1.0.0 · D60–D65) · ข้อมูลจาก Google Sheet "12 Plato – Menu Master" (ดึงใหม่หลัง D65)

## เปลี่ยนอะไร
- **ตัวเลือกความเผ็ด (D60):** N002, N003, M014, M016, M029 ขึ้น "ระดับความเผ็ด / Spice level" + "เผ็ดปกติ / เผ็ดมาก" ("Regular / Extra spicy") เหมือนกัน · ไม่มีชิปไร้หัวข้อ
- **M011 (D63):** ตัวเลือกเหลือ "หมูสับ 200 / ทะเล 260" (ไม่มีตัวเลือกเส้น)
- **ภาพใหญ่ (D62–D64):** ภาพใหญ่หัวหมวด = เมนูลำดับ 1 ของหมวด (คอลัมน์ E) · Signatures = M017 BBQ Ribs · Salad = M010 Caesar · Sharing = M018 ไส้กรอก · M008 เป็นลำดับ 4 (ยังมีไอคอนเชฟ)
- **สีรูป (D65):** รูปทั้ง 39 ไฟล์แปลงเป็น sRGB ด้วย ICC profile (`tools/make_photos.py`) แล้วฝัง sRGB profile ในไฟล์ webp · สีตรงต้นฉบับ (ต่างเฉลี่ย ≤ 0.6/255 ทุกไฟล์) · รูปจาก column T: M017 `_landscape.png` · M018 `_16x11.jpg` · M006/M010/M022/M038 `_sRGB.jpg`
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
- ชื่อ M011 ยังมีคำว่า "มาม่า" (D63 รอ Nutt ยืนยันชื่อใหม่ — Build ไม่แก้เอง)
- M018 ความละเอียด 491×337 → ภาพใหญ่อาจดูนุ่มบนจอ 3x
- สารก่อภูมิแพ้จากเชฟ (8 เมนู) · รูป 6 เมนู (P004, P005, M005, M021, M035, N009) · คำอธิบาย DUO SET / Single Combo (MKT) · HOT เพิ่มจาก MKT (AB) · เรื่องราวร้าน · contrast ป้ายสี (รอ Nutt ตัดสิน)
