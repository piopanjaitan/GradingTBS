# Dokumentasi Perencanaan dan Teknikal Proyek Grading TBS

Tanggal dokumen: 2 Juni 2026  
Proyek: Sistem grading Tandan Buah Segar (TBS) berbasis computer vision  
Fokus dokumen: dataset `palm-oil-1`, model YOLO, notebook `Grading_TPH.ipynb`, dan hasil training di `runs/detect/palm_oil_v1`.

![Hasil prediksi model](../runs/detect/palm_oil_v1/val_batch0_pred.jpg)

## 1. Ringkasan Eksekutif

Proyek grading TBS bertujuan membantu proses penilaian kematangan buah sawit secara lebih konsisten melalui deteksi objek pada gambar. Model mengenali 4 kelas utama:

| ID | Kelas | Arti operasional |
|---:|---|---|
| 0 | kurang masak | TBS belum mencapai tingkat matang optimal |
| 1 | masak | TBS berada pada kondisi matang yang diharapkan |
| 2 | mentah | TBS masih muda atau belum siap panen |
| 3 | terlalu masak | TBS melewati kondisi matang optimal |

Model utama dilatih menggunakan YOLOv8n selama 50 epoch dengan ukuran gambar 640 piksel. Hasil evaluasi akhir pada eksperimen `palm_oil_v1` menunjukkan precision 0,929, recall 0,953, mAP50 0,974, dan mAP50-95 0,788. Nilai mAP50 terbaik tercapai pada epoch 43 sebesar 0,975.

## 2. Tujuan Proyek

1. Menstandarkan proses grading TBS dari citra agar hasil penilaian lebih konsisten antar operator.
2. Mengurangi ketergantungan pada inspeksi manual yang subjektif.
3. Menyediakan model ringan yang dapat dikembangkan ke aplikasi desktop, server API, atau mobile.
4. Menyiapkan dasar integrasi dengan proses pencatatan hasil grading, audit visual, dan pelaporan kualitas panen.

## 3. Ruang Lingkup

Termasuk dalam proyek:

- Dataset gambar TBS dengan anotasi bounding box.
- Training object detection menggunakan YOLO.
- Evaluasi performa model dari precision, recall, mAP, confusion matrix, dan kurva training.
- Ekspor model ke format `PT` dan `ONNX`.
- Dokumentasi perencanaan dan teknikal.

Tidak termasuk dalam dokumen ini:

- Sistem ERP, billing, dan integrasi bisnis di luar alur grading.
- Validasi lapangan final dengan SOP perusahaan, karena membutuhkan data operasional aktual.

## 4. Gambaran Alur Sistem

```mermaid
flowchart LR
    A[Ambil gambar TBS] --> B[Preprocessing dan resize 640]
    B --> C[Model YOLOv8n]
    C --> D[Deteksi bounding box]
    D --> E[Klasifikasi kematangan]
    E --> F[Ringkasan hasil grading]
    F --> G[Review operator dan penyimpanan]
```

Alur pengguna dibuat sederhana: operator mengambil atau mengunggah foto TBS, sistem menjalankan deteksi, lalu hasil kelas kematangan ditampilkan dalam bentuk label dan kotak deteksi. Operator tetap dapat melakukan review untuk kebutuhan koreksi dan audit.

## 5. Perencanaan Implementasi

| Fase | Aktivitas | Output | Status yang disarankan |
|---|---|---|---|
| 1. Persiapan data | Kurasi gambar, validasi label, pembagian train/valid/test | Dataset siap training | Selesai untuk dataset awal |
| 2. Baseline model | Training YOLOv8n 50 epoch | Model baseline `best.pt` | Selesai |
| 3. Evaluasi | Analisis mAP, confusion matrix, prediksi sample | Laporan performa | Selesai awal |
| 4. Hardening data | Tambah foto lapangan, variasi kamera, cahaya, posisi buah | Dataset lebih representatif | Perlu dilanjutkan |
| 5. Deployment | Pilih target server, desktop, atau mobile | Paket model dan API/inferensi | Perlu dirancang |
| 6. UAT lapangan | Uji dengan operator dan kondisi nyata | Catatan gap dan revisi SOP | Belum dilakukan |

### Target Keberhasilan

| Area | Target awal |
|---|---|
| Akurasi deteksi | mAP50 minimal 0,90 pada data validasi |
| Kecepatan inferensi | Cukup responsif untuk review gambar per gambar |
| Kemudahan penggunaan | Operator melihat label kelas dan kotak deteksi tanpa membaca konfigurasi teknis |
| Audit | Hasil prediksi dapat ditelusuri ke gambar sumber |
| Perbaikan berulang | Data salah prediksi dapat dikumpulkan untuk training ulang |

## 6. Dataset

Dataset utama berada pada folder `palm-oil-1` dan berasal dari Roboflow:

- Project: `palm-oil-fg85a-vi4l8`
- Workspace: `unsupervise-mharvesting`
- Lisensi: CC BY 4.0
- URL: <https://universe.roboflow.com/unsupervise-mharvesting/palm-oil-fg85a-vi4l8/dataset/1>

### Struktur Dataset

| Split | Jumlah gambar | Kegunaan |
|---|---:|---|
| Train | 4.962 | Melatih bobot model |
| Valid | 1.403 | Mengukur performa selama training |
| Test | 700 | Pengujian terpisah setelah model dipilih |
| Total | 7.065 | Keseluruhan dataset gambar |

### Distribusi Anotasi Per Kelas

| Kelas | Train | Valid | Test | Total objek |
|---|---:|---:|---:|---:|
| kurang masak | 2.637 | 757 | 394 | 3.788 |
| masak | 1.959 | 556 | 271 | 2.786 |
| mentah | 2.448 | 706 | 362 | 3.516 |
| terlalu masak | 2.261 | 636 | 331 | 3.228 |

```mermaid
xychart-beta
    title "Distribusi Objek Per Kelas"
    x-axis ["kurang masak", "masak", "mentah", "terlalu masak"]
    y-axis "Jumlah objek" 0 --> 4000
    bar [3788, 2786, 3516, 3228]
```

![Distribusi label dataset](../runs/detect/palm_oil_v1/labels.jpg)

## 7. Konfigurasi Training

| Parameter | Nilai |
|---|---|
| Task | Object detection |
| Model dasar | `yolov8n.pt` |
| Eksperimen | `runs/detect/palm_oil_v1` |
| Epoch | 50 |
| Batch size | 16 |
| Image size | 640 |
| Device | GPU `0` |
| Optimizer | auto |
| Seed | 0 |
| Augmentasi utama | mosaic, HSV, scale, translate, horizontal flip |
| Output model | `best.pt`, `last.pt`, `best.onnx`, `best_saved_model` |

Model YOLOv8n dipilih karena ringan dan cocok sebagai baseline untuk iterasi cepat. Ukuran bobot `best.pt` sekitar 6 MB, sehingga masih realistis untuk deployment ringan.

## 8. Hasil Evaluasi Model

### Metrik Utama

| Metrik | Nilai akhir epoch 50 | Nilai terbaik tercatat |
|---|---:|---:|
| Precision | 0,929 | 0,934 pada epoch 46 |
| Recall | 0,953 | 0,953 pada epoch 50 |
| mAP50 | 0,974 | 0,975 pada epoch 43 |
| mAP50-95 | 0,788 | 0,788 pada epoch 50 |

Interpretasi:

- Precision tinggi berarti sebagian besar deteksi yang diberikan model benar.
- Recall tinggi berarti model mampu menemukan sebagian besar objek TBS yang diberi label.
- mAP50 0,974 menunjukkan performa baseline sangat baik pada data validasi.
- mAP50-95 lebih rendah dari mAP50 karena metrik ini lebih ketat terhadap presisi posisi bounding box.

![Kurva hasil training](../runs/detect/palm_oil_v1/results.png)

![Confusion matrix](../runs/detect/palm_oil_v1/confusion_matrix.png)

## 9. Arsitektur Teknis

```mermaid
flowchart TB
    subgraph Data
        D1[Gambar TBS]
        D2[Label YOLO TXT]
        D3[data.yaml]
    end

    subgraph Training
        T1[YOLOv8n pretrained]
        T2[Training 50 epoch]
        T3[Validasi dan plotting]
    end

    subgraph Artefak
        M1[best.pt]
        M2[best.onnx]
        M3[results.png]
        M4[confusion_matrix.png]
    end

    subgraph Deployment
        P1[Inferensi gambar]
        P2[Output bbox dan kelas]
        P3[Review operator]
    end

    D1 --> T2
    D2 --> T2
    D3 --> T2
    T1 --> T2
    T2 --> T3
    T3 --> M1
    T3 --> M2
    T3 --> M3
    T3 --> M4
    M1 --> P1
    M2 --> P1
    P1 --> P2
    P2 --> P3
```

### Struktur Folder Penting

| Path | Fungsi |
|---|---|
| `Grading_TPH.ipynb` | Notebook eksperimen grading TBS |
| `palm-oil-1/data.yaml` | Definisi dataset, kelas, dan split |
| `palm-oil-1/train/images` | Gambar training |
| `palm-oil-1/train/labels` | Label training format YOLO |
| `palm-oil-1/valid/images` | Gambar validasi |
| `palm-oil-1/test/images` | Gambar pengujian |
| `runs/detect/palm_oil_v1/weights/best.pt` | Bobot terbaik format PyTorch |
| `runs/detect/palm_oil_v1/weights/best.onnx` | Bobot ekspor ONNX |
| `runs/detect/palm_oil_v1/results.csv` | Riwayat metrik per epoch |

## 10. Rencana Deployment

### Opsi 1: Server API

Cocok jika hasil grading akan dipakai banyak client atau aplikasi lain.

Alur:

1. Client mengunggah gambar.
2. API menjalankan inferensi menggunakan `best.pt` atau `best.onnx`.
3. API mengembalikan bounding box, kelas, confidence, dan ringkasan jumlah per kelas.
4. Client menampilkan hasil dan menyimpan audit.

Kelebihan: terpusat, mudah diperbarui, cocok untuk dashboard.  
Keterbatasan: membutuhkan koneksi jaringan dan server.

### Opsi 2: Aplikasi Desktop

Cocok untuk workstation grading di lokasi tetap.

Kelebihan: mudah dipakai operator, dapat dipasang di PC lokal.  
Keterbatasan: update model perlu mekanisme distribusi.

### Opsi 3: Mobile atau Edge

Cocok untuk pengambilan gambar langsung di lapangan.

Kelebihan: dekat dengan sumber data, dapat mempercepat pencatatan.  
Keterbatasan: perlu optimasi performa, pencahayaan kamera lebih bervariasi, dan validasi device lebih ketat.

## 11. Risiko dan Mitigasi

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Data belum mewakili kondisi lapangan | Model bagus di validasi tetapi turun saat dipakai nyata | Tambah data dari berbagai kamera, lokasi, cahaya, dan kondisi buah |
| Label kurang konsisten | Model belajar pola yang ambigu | Audit label antar annotator dan buat pedoman kelas |
| Kelas berdekatan secara visual | Salah klasifikasi antara kurang masak, masak, dan terlalu masak | Tambah contoh borderline dan review confusion matrix |
| Perubahan SOP grading | Output model tidak sesuai definisi bisnis terbaru | Simpan versi dataset, model, dan definisi kelas |
| Deployment tanpa human review | Kesalahan model langsung menjadi keputusan final | Terapkan operator review untuk fase awal |

## 12. Rekomendasi Lanjutan

1. Buat pedoman visual resmi untuk 4 kelas agar anotasi dan review operator konsisten.
2. Tambahkan dataset lapangan dari kamera target, bukan hanya data training awal.
3. Lakukan evaluasi test set terpisah dan simpan hasilnya sebagai baseline UAT.
4. Tambahkan output ringkasan: jumlah buah per kelas, confidence rata-rata, dan gambar hasil anotasi.
5. Siapkan pipeline retraining dari data salah prediksi.
6. Bandingkan model ringan lain, misalnya YOLOv8s atau YOLOv10/YOLOv11 varian kecil, jika akurasi lapangan masih kurang.
7. Untuk deployment mobile, gunakan format ONNX atau TensorFlow Lite setelah validasi akurasi pasca-konversi.

## 13. Artefak Dokumentasi

Dokumen ini disiapkan dalam 3 format:

| Format | File |
|---|---|
| Markdown | `docs/dokumentasi_grading_tbs.md` |
| HTML | `docs/dokumentasi_grading_tbs.html` |
| PDF | `docs/dokumentasi_grading_tbs.pdf` |
