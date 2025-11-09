# Catatan: Penjelasan Notebook EMG_Onset_Visualization.ipynb

Catatan ini menjelaskan maksud, konsep onset detection, alur pemrosesan, serta kegunaan praktis dari notebook `EMG_Onset_Visualization.ipynb` dalam satu dokumen ringkas dan profesional.

## Ringkas Tujuan
- Notebook memvisualisasikan proses pendeteksian awal kontraksi otot (onset) dari sinyal EMG.
- Mengikuti tahapan umum yang dirangkum dari Carvalho et al. (2023) untuk kontrol real-time (exoskeleton, prostetik, HMI).
- Memberi plot komprehensif: sinyal terfilter (biru), envelope (merah), ambang (hijau putus-putus), dan titik onset (oranye).

## Apa Itu Onset Detection?
- Onset detection adalah penentuan waktu pertama kali aktivitas otot “mulai” tampak signifikan pada sinyal EMG.
- Dalam notebook, onset ditentukan saat amplitudo envelope melewati ambang `μ + 2σ` (rata-rata plus dua kali standar deviasi).
- Fungsi: memicu aksi (misal, menggerakkan aktuator), menyegmentasi sinyal (start/stop kontraksi), sinkronisasi dengan gerak, dan ekstraksi fitur fokus di sekitar transisi aktif.

## Alur Pemrosesan di Notebook
1. Baca sinyal via WFDB
   - Data `.dat/.hea` (`emg_healthy`, `emg_myopathy`, `emg_neuropathy`) dibaca untuk memperoleh amplitudo dan frekuensi sampling (`fs`).
2. Bandpass filter (20–450 Hz)
   - Menghilangkan noise low-frequency (gerakan) dan high-frequency (interferensi), mempertahankan komponen EMG.
3. Penghapusan DC offset
   - Mengurangi nilai rata-rata agar sinyal berpusat di nol sebelum analisis lanjutan.
4. Rectification
   - Mengambil nilai absolut untuk memetakan kekuatan kontraksi tanpa memperhatikan polaritas.
5. Envelope (Low-pass < 10 Hz)
   - Pelapisan amplitudo halus melalui filter low-pass; mewakili intensitas aktivitas otot sepanjang waktu.
6. Onset detection (threshold-based)
   - Hitung `μ` dan `σ` dari envelope; ambang `thr = μ + k·σ` (default `k=2.0`).
   - Onset = indeks pertama envelope > ambang.
7. Visualisasi
   - Plot sinyal terfilter, envelope, garis ambang, dan garis vertikal onset untuk interpretasi cepat.

## Mengapa Pendekatan Ini Dipakai?
- Sederhana, cepat, dan cocok untuk aplikasi real-time.
- Envelope mengurangi efek fluktuasi cepat dan membuat pola kontraksi lebih terlihat.
- Threshold berbasis statistik (`μ + k·σ`) otomatis menyesuaikan ambang terhadap tingkat energi sinyal.

## Kelebihan dan Batasan
- Kelebihan:
  - Implementasi ringan dan dapat di-tuning.
  - Mudah dijelaskan, mudah divisualisasikan.
- Batasan:
  - Sensitif terhadap perubahan noise/level baseline; perlu penyesuaian `k`, filter, dan preprocessing.
  - Berpotensi false positive ketika envelope naik sesaat.

## Tuning Parameter Utama
- Bandpass `low/high` (default 20–450 Hz):
  - Naikkan `low` jika banyak artefak gerakan; turunkan `high` jika ada interferensi tinggi.
- Envelope `cutoff` (default <10 Hz):
  - Turunkan untuk envelope lebih halus; naikkan untuk respon lebih cepat.
- Threshold `k` (default 2.0):
  - Naikkan untuk ambang lebih ketat (kurangi false positive); turunkan untuk lebih sensitif.
- Durasi minimal di atas ambang (opsional, rekomendasi praktik):
  - Tetapkan syarat “harus > ambang selama N ms” sebelum onset dikonfirmasi untuk robustness.

## Struktur Kode Kunci di Notebook
- `read_wfdb_record(name)`: memuat sinyal dan `fs` dari `.dat/.hea`.
- `butter_bandpass_filter(x, fs, low, high, order)`: filter pita.
- `dc_offset_remove(x)`: hapus offset.
- `rectify(x)`: nilai absolut.
- `envelope_lowpass(x, fs, cutoff, order)`: envelope.
- `detect_onset(env, k)`: ambang `μ + k·σ`, onset = crossing pertama.
- Visualisasi Healthy:
  - Garis ambang: `ax.axhline(thr, color='C2', ls='--', label='Threshold μ + 2σ')`.
  - Onset: `ax.axvline(t[idx], color='orange', lw=2, label='Onset')`.
- Perbandingan tiga kondisi:
  - Menampilkan `Filtered`, `Envelope`, `Threshold`, dan `Onset` untuk `healthy`, `myopathy`, `neuropathy`.

## Kapan dan Untuk Apa Digunakan?
- Kontrol real-time perangkat (exoskeleton, prostetik): mendeteksi kapan otot mulai aktif untuk memicu gerakan.
- Analisis biomekanik: menandai transisi diam→aktif untuk studi kontrol neuromuskular.
- Preprocessing ML: menyegmentasi sinyal untuk ekstraksi fitur di sekitar onset.
- Rehabilitasi/HMI: deteksi kejadian (event) yang konsisten dari EMG untuk antarmuka.

## Mengapa Memakai Tiga Dataset (Healthy, Myopathy, Neuropathy)?
- Representasi tiga kondisi fisiologis: normal (healthy) dan dua patologi (myopathy, neuropathy). Ini memberi konteks variasi nyata pada amplitude, stabilitas gelombang, dan pola aktivasi.
- Kalibrasi parameter: membantu menilai apakah `low/high` filter, `cutoff` envelope, dan `k` threshold bekerja konsisten di kondisi berbeda atau perlu disesuaikan per kondisi.
- Robustness dan generalisasi: memastikan pipeline tidak hanya cocok untuk sinyal bersih (healthy), tetapi juga tetap informatif pada sinyal yang lebih bising/lemah (myopathy/neuropathy).

## Mengapa Visualisasi Perbandingan Tiga Dataset?
- Memahami perbedaan karakteristik sinyal: pada myopathy/neuropathy amplitude cenderung lebih kecil dan pola kurang stabil, yang memengaruhi waktu dan reliabilitas crossing ambang.
- Membantu tuning: visual membandingkan efek perubahan `k` dan `cutoff` terhadap ketiga kondisi untuk mencari kompromi sensitivitas–spesifisitas.
- Validasi pipeline: memastikan langkah filtering–envelope–thresholding menghasilkan pola yang dapat diinterpretasikan lintas kondisi sebelum diterapkan ke kontrol real-time atau pelatihan model.
- Insight fitur: perbandingan memberi ide fitur tambahan (misal rasio energi, band power) untuk klasifikasi kondisi.

## Mengapa Visualisasi Onset?
- Verifikasi dan debugging: memungkinkan Anda melihat secara langsung apakah titik onset yang terdeteksi selaras dengan peningkatan intensitas aktivasi pada envelope; jika tidak, parameter perlu diubah.
- Komunikasi dan interpretasi: memberi gambaran jelas bagi tim/mitra tentang transisi diam→aktif, berguna untuk laporan, presentasi, atau dokumentasi eksperimen.
- Penetapan event untuk downstream: onset yang tervalidasi visual dipakai sebagai penanda waktu (timestamp) untuk segmentasi, evaluasi latensi, atau sinkronisasi dengan sensor/aktuator lain.
- Keandalan operasional: grafik membantu mendeteksi false positive/false negative secara cepat, sehingga sistem dapat di-tuning sebelum dipakai real-time.

## Saran Praktik Baik
- Normalisasi baseline sebelum thresholding untuk konsistensi lintas sesi.
- Tambahkan durasi minimal (misal 30–100 ms) di atas ambang sebagai syarat onset.
- Pertimbangkan metode alternatif bila lingkungan sangat bising:
  - Adaptive threshold, Teager-Kaiser Energy Operator (TKEO), RMS sliding window, atau pendekatan berbasis ML.
- Validasi visual dan kuantitatif (precision/recall) terhadap anotasi manual.

## Cara Menjalankan
- Buka Jupyter, jalankan `EMG_Onset_Visualization.ipynb`.
- Pastikan folder dataset tersedia: `examples-of-electromyograms-1.0.0/examples-of-electromyograms-1.0.0/`.
- Eksekusi sel secara berurutan; grafik akan muncul dengan garis ambang dan onset.

## Referensi Singkat
- Carvalho, T., et al. (2023). Review of Electromyography Onset Detection Methods for Real-Time Control of Robotic Exoskeletons.

---
Jika Anda ingin, saya bisa menambahkan opsi “durasi minimal di atas ambang” ke fungsi `detect_onset` agar lebih robust terhadap noise singkat.