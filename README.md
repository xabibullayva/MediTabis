# MEDITABS

MEDITABS — dorilar va shifokor retseptlarini sodda o‘zbek tilida tushunish uchun AI yordamchisi.

## Ishga tushirish

```bash
npm install
npm run dev
```

Frontend: `http://localhost:5173`

## Backend

```bash
cp .env.example .env
npm run server
```

Backend: `http://localhost:5000`

## Konfiguratsiya

- `MONGODB_URI`: PostgreSQL o‘rniga MongoDB uchun demo model konfiguratsiyasi. Haqiqiy PostgreSQLga ko‘chirishda Prisma yoki SQLAlchemy/Drizzle integratsiyasi qo‘shiladi.
- `RECOGNITION_API_URL`: Paket rasmini aniqlash/vision modelining server tomonidagi manzili.
- `RECOGNITION_API_KEY`: API kaliti; frontendga hech qachon qo‘yilmaydi.
- `OCR_API_URL`: Retsept OCR xizmati.
- `MEDICAL_DATABASE_API_URL`: OpenFDA, DailyMed, MedlinePlus yoki boshqa tasdiqlangan baza.
- `PHARMACY_DATA_API_URL`: Rasmiy dorixona yoki inventar provayderining server tomonidagi API manzili.
- `PHARMACY_DATA_API_KEY`: Dorixona provayderi kaliti; frontendga hech qachon qo‘yilmaydi.
- `FRONTEND_URL`: CORS uchun frontend manzili.

## Xavfsizlik

Bu loyiha demonstratsion ma’lumotlar bilan ishlaydi. Noaniq rasm yoki OCR natijasi dori deb tasdiqlanmaydi, dozalar ko‘rsatilmaydi va real tibbiy ma’lumot mavjudligicha integratsiya placeholderi sifatida aniq belgilanadi.
