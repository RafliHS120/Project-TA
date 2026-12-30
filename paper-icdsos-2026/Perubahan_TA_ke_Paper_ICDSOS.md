# Perubahan dari Tugas Akhir ke Paper ICDSOS 1004

Catatan pribadi Rafli, bukan isi PPT. Dasar perbandingan: `Draft TA Pasca SE.md` (main) dan paper rev4 yang diunggah ke OJS.

## Ringkasnya

**Angka hasil utama sama persis.** Data, 5,001 RT, tiga variabel pembentuk, K = 2, *silhouette* 0.3640, pangsa 60.11/39.89, dan profil (AC, lemari es, luas lantai) tidak berubah. Yang berubah adalah **cara membaca dan mengklaim hasil**, sebagian besar karena komentar Reviewer A.

## 1. Perubahan isi ilmiah (penting untuk tanya jawab)

| # | Di TA | Di paper | Penyebab |
|---|---|---|---|
| 1 | Hipotesis didukung oleh **tiga** penciri: AC, lemari es, luas lantai | Keputusan hipotesis hanya pada **luas lantai dan lemari es**. AC menjadi *post-selection descriptive benchmark* | Reviewer komentar 2 (sirkular: AC dipakai memilih spesifikasi) |
| 2 | Tidak ada analisis sensitivitas | **Table 6 baru**: kWh dipotong di kapasitas meteran (82 RT pindah), 290 RT dikeluarkan (57 pindah), K-Means tertimbang (444 pindah, pangsa 69.05/30.95) | Reviewer komentar 1 dan 3 |
| 3 | Pangsa 60.11/39.89 ditulis sebagai temuan | Pangsa disebut **besaran paling tidak stabil**; batas klaster dibaca sebagai *working cut-point for targeting* | Hasil Table 6 + perbandingan K-Medoids |
| 4 | Saran Klaster 1: **perluasan akses AC hemat energi** | **Ditarik.** Klaster 1 hanya dilaporkan sebagai indikasi *unmet need*, bukan dasar rekomendasi pemberian pendingin | Reviewer komentar 4 (*trade-off* emisi dan subsidi) + arahan Bu Fitri |
| 5 | Golongan daya diuji sebagai penciri biasa | Ditegaskan **sebagian mekanis** karena golongan daya menentukan tarif konversi | Reviewer komentar 1 |
| 6 | "Struktur nyata tetapi lemah" | "Struktur **lemah**" (kata *real* dihapus) | Penyuntingan integritas sebelum review |
| 7 | Konsumsi "tinggi sekaligus sangat timpang" | "*Right-skewed*" | Sama; "timpang" tidak diukur dengan indeks ketimpangan |
| 8 | Keterbatasan konversi ditulis "lebih tinggi dari sebenarnya, terutama 450 VA" | Dibedakan: 900 VA dan ≥1,300 VA terlalu tinggi karena penyederhanaan tarif; 40.87% RT 450 VA melampaui kapasitas meteran karena sebab yang tidak dapat diketahui | Penyuntingan integritas |
| 9 | Celah penelitian: belum ada tipologi RT | Dipertegas alasan kenapa tipologi, bukan regresi (regresi = bagaimana konsumsi berubah; tipologi = kelompok diskret untuk program) | Komentar reviewer di dalam dokumen |

## 2. Perubahan bentuk (cukup tahu)

| Hal | TA | Paper |
|---|---|---|
| Judul | Klasifikasi Rumah Tangga Berdasarkan Pola Konsumsi Listrik dan Karakteristik Sosial Ekonomi di DKI Jakarta | *Household Electricity Consumption Clustering for Targeted Energy Efficiency Policies in Jakarta* |
| Bahasa, sitasi | Indonesia, APA | Inggris (ejaan Amerika, akhiran -ize), IEEE bernomor [1]–[42] |
| Panjang | Lima bab, >100 halaman | 15 halaman: Introduction, Method, Result and Discussion, Conclusion |
| Tabel | Tabel bernomor lintas bab | Table 1–8 (Table 6 = sensitivitas; profil dan uji bergeser jadi Table 7 dan 8) |
| Kajian teori | Bab II lengkap (*energy ladder*, UHI, *cooling deficit*, kerangka pikir) | Dipadatkan jadi beberapa kalimat di Introduction |
| Penulis | Rafli (pembimbing Bu Fitri) | Rafli penulis 1; Bu Fitri penulis 2 dan *corresponding author* |
| Saran untuk BPS | Mengisi isian kWh Susenas | Tetap, jadi implikasi ketiga |

## 3. Yang **tidak** berubah

Data Susenas Maret 2025 DKI; 78 RT dikeluarkan; tarif 415 / 605 / 1,444.70; *winsorizing* + ln(1+x) + standardisasi; K-Means 100 inisialisasi; K-Medoids sebagai pembanding; *bootstrap* Jaccard 0.9911/0.9823; R² dan ARI per variabel; uji Rao–Scott dan Kruskal–Wallis berbasis desain; seluruh angka Table 2–5, 7, 8.

## 4. Kalau ditanya "Is this from your thesis?"

> "Yes, this paper is based on my diploma thesis at Politeknik Statistika STIS, supervised by Dr. Fitri Kartiasih. The data and main results are the same. After the review, we added sensitivity checks, treated AC ownership as a descriptive benchmark rather than evidence, and withdrew the cooling recommendation for the low-consumption cluster."

## Sitasi

Tidak ada sitasi baru.
