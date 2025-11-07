# EMG Dataset V2 — Visualisasi Onset dan Pelatihan Klasifikasi

Repositori ini berisi notebook Jupyter untuk:
- Visualisasi dan deteksi onset sinyal elektromyografi (EMG) sesuai tahapan yang dirangkum dari Carvalho et al. (2023).
- Pelatihan model klasifikasi sederhana untuk membedakan kondisi EMG: healthy, myopathy, dan neuropathy.

## Ringkasan
- `EMG_Onset_Visualization.ipynb`: Pipeline visualisasi onset dengan WFDB dari file `.dat/.hea`, bandpass 20–450 Hz, penghapusan DC offset, rectification, envelope (LP < 10 Hz), dan threshold-based onset detection (μ + 2σ).
- `EMG_Training.ipynb`: Pipeline pelatihan menggunakan sinyal `.txt` (fitur RMS, MAV, varians, waveform length, zero crossing), segmentasi window/step, standardisasi, dan RandomForest.
- Folder `examples-of-electromyograms-1.0.0/...`: Dataset contoh yang berisi pasangan file `.dat/.hea` dan `.txt` untuk tiga kondisi EMG.

## Struktur
```
.
├── EMG_Onset_Visualization.ipynb
├── EMG_Training.ipynb
├── examples-of-electromyograms-1.0.0/
│   └── examples-of-electromyograms-1.0.0/
│       ├── emg_healthy.dat / .hea / .txt
│       ├── emg_myopathy.dat / .hea / .txt
│       └── emg_neuropathy.dat / .hea / .txt
└── .gitignore
```

## Prasyarat
- `Python >= 3.10` (dikembangkan pada 3.13)
- Paket Python:
  - `jupyter`, `numpy`, `pandas`, `matplotlib`, `scikit-learn`, `scipy`, `wfdb`

Instalasi cepat:
```
python -m pip install --upgrade pip
python -m pip install jupyter numpy pandas matplotlib scikit-learn scipy wfdb
```

Disarankan menggunakan virtual environment:
```
python -m venv .venv
.\.venv\Scripts\activate
python -m pip install --upgrade pip
python -m pip install jupyter numpy pandas matplotlib scikit-learn scipy wfdb
```

## Menjalankan Jupyter
Dari root repo:
```
python -m notebook
```
Kemudian buka notebook:
- `EMG_Onset_Visualization.ipynb`
- `EMG_Training.ipynb`

## Visualisasi Onset EMG
Tahapan utama (Carvalho et al., 2023):
1. Pembacaan sinyal mentah via WFDB dari pasangan `.dat/.hea` untuk memperoleh amplitudo dan `fs`.
2. Bandpass filter `20–450 Hz` untuk menghilangkan noise frekuensi rendah/tinggi dan mempertahankan komponen EMG relevan.
3. Penghapusan DC offset agar sinyal terpusat di nol.
4. Rectification (nilai absolut) agar amplitudo positif merepresentasikan kekuatan kontraksi.
5. Envelope extraction dengan low-pass filter (`cutoff` < 10 Hz) untuk mendapatkan pelapisan amplitudo halus.
6. Threshold-based onset detection dengan ambang `μ + 2σ`. Onset ditetapkan pada waktu pertama sinyal envelope melewati ambang.

Visualisasi menampilkan:
- Garis biru: sinyal EMG terfilter.
- Garis merah: envelope.
- Garis hijau putus-putus: ambang `μ + 2σ`.
- Garis oranye: titik onset.

Parameter yang dapat disesuaikan di notebook:
- `low`, `high`, `order` untuk bandpass (fungsi `butter_bandpass_filter`).
- `cutoff` untuk envelope (fungsi `envelope_lowpass`).
- `k` untuk ambang threshold pada `detect_onset` (default `2.0`).

Catatan peningkatan:
- Untuk mengurangi false positive, dapat ditambahkan syarat durasi minimal di atas ambang selama N ms sebelum onset dikonfirmasi.

## Pelatihan Klasifikasi
Pipeline di `EMG_Training.ipynb`:
- Pembacaan sinyal `.txt` untuk tiga label: `healthy`, `myopathy`, `neuropathy`.
- Segmentasi sinyal (contoh: `WINDOW=1000`, `STEP=500`).
- Ekstraksi fitur sederhana per segmen: RMS, MAV, varians, waveform length, zero crossing.
- Split data dengan `train_test_split` menggunakan `stratify`.
- Model: `StandardScaler` + `RandomForestClassifier`.
- Evaluasi: `classification_report`, `confusion_matrix`.
- Penyimpanan model: `joblib.dump(..., 'emg_rf_model.joblib')`.

Penyesuaian yang disarankan:
- Ubah `WINDOW`/`STEP` sesuai panjang sinyal dan kebutuhan granularitas.
- Tambah fitur frekuensi (misal: median frequency, mean frequency, band power) untuk meningkatkan separabilitas.
- Eksplorasi model lain (SVM, XGBoost, atau jaringan sederhana) bila diperlukan.

## Referensi
- Carvalho, T., et al. (2023). Review of Electromyography Onset Detection Methods for Real-Time Control of Robotic Exoskeletons. (Ringkasan metodologi diadopsi dalam pipeline envelope dan thresholding.)

## Catatan Data & Ukuran Repo
- Pasangan `.dat/.hea` disediakan untuk contoh; periksa lisensi sumber dataset sebelum distribusi ulang.
- Untuk file berukuran besar (>100 MB), pertimbangkan penggunaan Git LFS agar pengelolaan repo tetap efisien.

## Lisensi
Jika belum ada lisensi yang ditetapkan, tambahkan berkas lisensi sesuai kebijakan Anda sebelum publikasi produksi.