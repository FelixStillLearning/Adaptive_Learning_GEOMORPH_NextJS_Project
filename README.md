# Adaptive Learning System with Emotion Recognition — GEOMORPH

Sistem pembelajaran adaptif berbasis web yang menyesuaikan tingkat kesulitan materi matematika 3D berdasarkan performa dan emosi siswa secara real-time menggunakan **Logika Fuzzy Mamdani** dan deteksi ekspresi wajah **ONNX (Emotion FER+)**.

---

## Fitur Utama

- **Logika Fuzzy Mamdani** (`backend/app/services/fuzzy_logic.py`): Menyesuaikan tingkat kesulitan berdasarkan akurasi jawaban, waktu respon, screen time, penggunaan hint, dan emosi siswa.
- **Deteksi Emosi Real-Time** (`backend/app/services/emotion_service.py`, `frontend/src/components/EmotionCapture.tsx`): Analisis ekspresi wajah menggunakan model ONNX (`emotion-ferplus-8.onnx`, `emotion-ferplus-12.onnx`).
- **Pembelajaran 3D Interaktif** (`frontend/src/components/ThreeScene.tsx`, `Math3D.tsx`, `MeasurementOverlay.tsx`): Visualisasi geometri 3D menggunakan React Three Fiber / Three.js.
- **Manajemen Pengguna & Dashboard**: Autentikasi, tracking progres (`/dashboard/progress`), pengaturan (`/dashboard/settings`), dan analitik pembelajaran.
- **Konten Adaptif**: Soal dan materi pembelajaran dari `backend/app/data/questions.json`.

---

## Teknologi

### Backend (`backend/`)
- **FastAPI**, **SQLAlchemy** / **SQLModel**, **SQLite**, **Alembic**
- **ONNX Runtime**, **OpenCV**, **scikit-learn**, **Google Generative AI**

### Frontend (`frontend/`)
- **Next.js** + **TypeScript** + **Tailwind CSS**
- **React Three Fiber / Three.js**, **Recharts**, **React Webcam**, **Zustand**

---

## Cara Menjalankan

### Prasyarat
- Python 3.11+
- Node.js 18+ & npm

### Backend
```bash
cd backend
pip install -r requirements.txt
python seed_db.py
python main.py
```
Server berjalan di `http://localhost:8000` (dokumentasi API di `/docs`).

### Frontend
```bash
cd frontend
npm install
npm run dev
```
Aplikasi berjalan di `http://localhost:3000`.

> *Catatan*: Tersedia juga skrip `./start_project.sh` di root repo untuk menjalankan layanan bersama.

---

## Endpoint Utama

- **Auth**: `POST /api/v1/auth/login`, `POST /api/v1/auth/register`, `POST /api/v1/auth/logout`
- **Learning**: `GET /api/v1/learning/questions`, `POST /api/v1/learning/submit`, `GET /api/v1/learning/progress`
- **Content**: `GET /api/v1/content/materials`, `GET /api/v1/content/levels`
- **Analytics**: `GET /api/v1/analytics/performance`, `GET /api/v1/analytics/emotions`, `GET /api/v1/analytics/recommendations`
- **Session**: `POST /api/v1/session/start`, `POST /api/v1/session/end`

---

## Environment Variables

Buat `backend/.env` (jangan gunakan secret default di produksi):
```env
DATABASE_URL=sqlite:///./test.db
SECRET_KEY=<isi-secret-key-anda>
GOOGLE_API_KEY=<opsional-untuk-generative-ai>
```
