# Prediksi Pangan Jogja

![Python](https://img.shields.io/badge/python-3.14-blue) ![Streamlit](https://img.shields.io/badge/Streamlit-1.64.0-blue) ![LightGBM](https://img.shields.io/badge/LightGBM-4.7.0-blue) ![XGBoost](https://img.shields.io/badge/XGBoost-3.4.1-blue)

Aplikasi Streamlit untuk memantau dan memprediksi harga sembilan komoditas pangan di Daerah Istimewa Yogyakarta untuk 1 hari (H+1), 1 minggu (H+7), dan 30 hari (H+30) ke depan. Prediksinya memakai model LightGBM dan XGBoost yang hyperparameter-nya dioptimasi dengan Genetic Algorithm (GA).

**Komoditas:** Beras Kualitas Bawah I/II, Medium I/II, Super I/II, Bawang Merah Ukuran Sedang, Cabai Rawit Hijau, dan Cabai Rawit Merah.

📘 Panduan pemakaian lengkap ada di [`manual-book/`](manual-book/).

## Fitur

**Halaman publik**

| Halaman | Isi |
|---|---|
| Dashboard | Harga terkini per komoditas, grafik harian/mingguan/bulanan, garis prediksi, dan ambang peringatan dini |
| Data Historis | Tren harga 30/60/90 hari terakhir |
| Performa Model | Akurasi prediksi (MAE, RMSE, MAPE) LightGBM vs XGBoost |
| Dokumentasi | Tautan ke buku manual aplikasi |

**Panel admin** (perlu login)

| Halaman | Isi |
|---|---|
| Input Harga | Tambah harga terbaru secara manual |
| Unggah Dataset | Unggah data harga dari CSV/XLSX |
| Pengaturan Model | Pilih model default (LightGBM/XGBoost), bisa di-override per komoditas |
| Evaluasi Model | Versi lengkap dari halaman Performa Model |
| Pengaturan Ambang | Atur batas kenaikan harga untuk peringatan dini |
| Audit Log | Riwayat semua perubahan yang dilakukan admin |

## Tech Stack

- **App:** Python 3.14, Streamlit, Pandas, Plotly, SQLite
- **Model:** skforecast, scikit-learn, LightGBM, XGBoost, PyGAD (Genetic Algorithm)
- **Tooling:** Docker, Ruff, pre-commit, GitHub Actions

## Cara Menjalankan

### Lokal

```bash
git clone https://github.com/YosiaCoKR/pangan-forecasting.git
cd pangan-forecasting
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

cp webapp/streamlit_app/.env.example webapp/streamlit_app/.env   # isi ADMIN_USERNAME & ADMIN_PASSWORD

cd webapp/streamlit_app
streamlit run app.py
```

Buka http://localhost:8501.

> **Jangan naikkan versi library di `requirements.txt`.** Model disimpan sebagai pickle skforecast. Kalau versi scikit-learn, LightGBM, XGBoost, atau NumPy berubah, model bisa gagal dimuat, atau lebih parah, tetap termuat tapi hasil prediksinya diam-diam berbeda.

### Docker

```bash
docker build -t pangan-forecasting .
docker run -p 8501:8501 --env-file webapp/streamlit_app/.env pangan-forecasting
```

### Testing

Setiap test adalah script Python biasa (tanpa pytest). Jalankan semuanya dari `webapp/streamlit_app`:

```bash
cd webapp/streamlit_app
for t in test_*.py; do python "$t" || echo "GAGAL: $t"; done
```

Untuk lint dan format (sama seperti yang dicek CI):

```bash
ruff check . && ruff format --check .
```

## Riset & Training Model

Notebook ada di `webapp/research/`. Dependensinya berbeda dari aplikasi, jadi pasang dulu `pip install -r webapp/research/requirements.txt`.

| Notebook | Isi |
|---|---|
| `intepolate.ipynb` | Membersihkan data harga aktual dan mengisi tanggal yang kosong |
| `code.ipynb` | Training utama: feature engineering, tuning GA, lalu menyimpan model ke `final_lgbm/` dan `final_xgb/` |
| `predict.ipynb` | Memuat model final dan memprediksi dari lima titik prediksi mingguan (3–31 Agustus 2026) tanpa training ulang |
| `plot_prediksi.ipynb` | Grafik prediksi vs harga aktual, LightGBM vs XGBoost, untuk H+1, H+7, dan H+30 |

Setiap model disimpan per komoditas per horizon, misalnya `final_lgbm/final_lgbm_<komoditas>_h7.joblib`.

## Struktur Proyek

```text
pangan-forecasting/
├── Dockerfile
├── requirements.txt          # versi di-pin, dipakai aplikasi & deploy
├── manual-book/              # buku manual aplikasi (PDF)
└── webapp/
    ├── research/
    │   ├── *.ipynb           # notebook (lihat tabel di atas)
    │   ├── dataset*.csv      # data training
    │   ├── data_aktual*.csv  # harga aktual untuk evaluasi
    │   ├── params/           # hyperparameter hasil tuning
    │   └── final_lgbm/, final_xgb/   # model final yang dipakai aplikasi
    └── streamlit_app/
        ├── app.py            # entry point & navigasi halaman
        ├── forecast.py       # memuat model & membuat prediksi
        ├── ews.py            # logika peringatan dini
        ├── db.py             # SQLite (tracking.db)
        ├── auth.py           # login admin
        ├── views/            # satu file per halaman
        └── test_*.py         # test
```

made with ❤️ by [YosiaCoKR](https://github.com/YosiaCoKR)
