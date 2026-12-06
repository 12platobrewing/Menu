# 12 Plato Web Menu — v1.0.1

วันที่: 6 ธ.ค. 2026 · PATCH (แก้จากผลรีวิว v1.0.0 · D60, D61) · ข้อมูลจาก Google Sheet "12 Plato – Menu Master" (ดึงใหม่)

## เปลี่ยนอะไร
- **ตัวเลือกความเผ็ด (D60):** N002, N003, M014, M016, M029 ขึ้นหัวข้อ "ระดับความเผ็ด / Spice level" + "เผ็ดปกติ / เผ็ดมาก" ("Regular / Extra spicy") เหมือนกันทุกเมนู · ไม่มีชิปไร้หัวข้อเหลือ
- **og:image (D61):** `og.jpg` (858×858) + og:title / og:description / og:url / og:type + twitter:card / twitter:image เป็น URL เต็ม
- **แถว HOT / Promotion:** การ์ดใบแรกเริ่มที่ระยะขอบ 14px เท่า section อื่น (เดิมชิดขอบจอ)
- **ตัวเลือก (เส้น / ระดับความสุก / ระดับความเผ็ด / ซอส):** หัวข้ออยู่บรรทัดของตัวเอง ชิปอยู่บรรทัดล่าง
- **กล่อง "เรื่องราวของร้าน":** ซ่อนจนกว่าจะมีเนื้อหา (D61 แทน D8) — เปิดกลับโดยแก้ `SHOW_STORY=true` ใน template
- **alt:** รูปเชฟในคำอธิบายป้ายท้ายหน้า มี alt แล้ว
- เลขเวอร์ชัน v1.0.1 ใน footer, menu.json และไฟล์นี้

## URL
`og:url` / `og:image` ชี้ไปที่ https://12platobrewing.github.io/Menu/ (repo `12platobrewing/Menu`) — ถ้าเปลี่ยนชื่อ repo ให้ build ใหม่ด้วย argv[3]

## ไฟล์ (อัปโหลดทั้งหมดไปที่ root ของ repo)
`index.html` · `menu.json` · `og.jpg` · `photos/*.webp` · `chef.png` · `logo.svg` · `logo-white.svg` · `.nojekyll`

## ค้างสำหรับ v1.1.0
สารก่อภูมิแพ้จากเชฟ (8 เมนู) · รูป 6 เมนู (P004, P005, M005, M021, M035, N009) · คำอธิบาย DUO SET / Single Combo (MKT) · HOT เพิ่มจาก MKT (คอลัมน์ AB) · เนื้อหาเรื่องราวร้าน · แก้ contrast ป้ายสี (รอ Nutt ตัดสิน)
