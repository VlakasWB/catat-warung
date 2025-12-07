# Catat Warung

Aplikasi web untuk digitalisasi pencatatan warung: unggah foto nota, backend FastAPI + PaddleOCR mengenali teks, dibersihkan aturan lokal atau fallback Groq LLM, lalu frontend SvelteKit memudahkan drag & drop ke kolom dan simpan ke dashboard transaksi lengkap dengan ekspor CSV/XLSX/PDF/TXT.

## Masalah & Sumber
- 77–80% pelaku UMKM masih mencatat keuangan manual di kertas sehingga rawan hilang/salah hitung.  
  - https://www.suara.com/bisnis/2025/11/26/074526/riset-77-persen-umkm-masih-lakukan-pencatatan-keuangan-secara-manual  
  - https://disway.id/read/912347/riset-mekari-ocbc-77-umkm-masih-catat-keuangan-manual-dorong-transformasi-digital  
  - https://tribunonline.com/transformasi-digital-umkm-dari-manual-ke-solusi-keuangan-terintegrasi/  
  - https://emitennews.com/news/80-pelaku-umkm-indonesia-masih-melakukan-pencatatan-keuangan-secara-manual  
  - https://www.suara.com/lifestyle/2025/03/13/150500/era-digital-umkm-indonesia-masih-alami-kesulitan-dalam-pencatatan-keuangan

## Fitur Singkat
- Scan nota sekali foto, anotasi kotak OCR, parsing otomatis qty/harga/item, fallback Groq untuk hasil lebih rapi.
- Review drag & drop hasil OCR ke kolom yang tepat sebelum simpan; dashboard transaksi dengan edit/hapus dan ringkasan omzet.
- Ekspor laporan CSV/XLSX/PDF/TXT dan halaman output untuk unduh anotasi JPG + teks/JSON OCR.

## Prasyarat
- Python 3.11+
- Node.js 18+ dan npm/pnpm
- Jika memakai Groq, set `GROQ_API_KEY`.

## Setup Backend (FastAPI + PaddleOCR)
```bash
cd backend
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env  # isi GROQ_API_KEY jika perlu
uvicorn app.main:app --host 0.0.0.0 --port 8000
```
- Akses health check: `http://localhost:8000/health`.
- Hasil anotasi/teks tersimpan di direktori `output/`.

## Setup Frontend (SvelteKit)
```bash
cd frontend
cp .env.example .env  # pastikan OCR_SERVICE_URL mengarah ke backend
npm install            # atau pnpm install
npx prisma generate    # atau pnpm prisma:generate
npm run dev -- --host --port 5173
```
- Buka `http://localhost:5173/scan` untuk memproses nota.
- Dashboard transaksi: `http://localhost:5173/dashboard`; ekspor tersedia via link di tabel.

## Catatan Deploy Singkat
- Backend: dapat dibangun dari `backend/Containerfile`.
- Pastikan dependency OS PaddleOCR terpasang (libglib2.0, libsm6, libxext6, libxrender1, libfontconfig1) jika di distro minimal.
- Konfigurasi env penting: `OCR_LANG=latin`, `OCR_VERSION=PP-OCRv4`, `OUTPUT_DIR=output`, `GROQ_API_KEY` untuk normalisasi LLM.
