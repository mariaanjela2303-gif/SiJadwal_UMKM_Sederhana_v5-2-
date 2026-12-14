# SiJadwal UMKM

Aplikasi akademik manajemen proyek peluncuran keripik pisang. Seluruh durasi contoh adalah asumsi, bukan hasil observasi.

## Menjalankan

Gunakan Python 3.10 atau lebih baru. Ekstrak ZIP, buka terminal pada folder yang berisi app.py:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
# source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Buka alamat lokal yang ditampilkan terminal, biasanya http://localhost:8501. Menutup terminal menghentikan aplikasi. Aplikasi belum dideploy ke internet.

## Susunan menu

Sidebar dibagi menjadi tiga kelompok sesuai urutan menjelaskan. Setiap menu punya ikon berwarna sendiri:

1. **Persiapan:** Dashboard, Manajemen Proyek, Data Aktivitas.
2. **Perhitungan:** Jaringan Proyek, Analisis CPM, Analisis PERT.
3. **Hasil:** Gantt Chart, Simulasi, Laporan.

Isi tiap halaman sengaja dibuat ringkas dan seragam: banner → kotak **Intinya** (penjelasan satu-dua kalimat untuk presentasi) → kartu statistik → isi utama. Bagian detail dikelompokkan dalam tab atau bagian yang dapat dibuka.

| Menu | Isi utama | Disimpan di tab / bagian terbuka |
|---|---|---|
| Dashboard | alur 5 langkah, 4 kartu ringkasan, jalur kritis, peluang, Gantt | — |
| Manajemen Proyek | form informasi proyek | tab Simpan / Muat JSON |
| Data Aktivitas | 3 kartu ringkasan | tab Tabel / Tambah aktivitas / Impor-ekspor CSV |
| Jaringan Proyek | diagram AON (pilih durasi CPM atau PERT), detail aktivitas, jalur kritis | tabel perhitungan |
| Analisis CPM | 3 kartu, jalur kritis | tab Tabel perhitungan / Rumus |
| Analisis PERT | 4 kartu, jalur kritis PERT | tab Waktu harapan / Peluang target / CPM vs PERT / Rumus & asumsi |
| Gantt Chart | 3 kartu, grafik | tabel jadwal bertanggal |
| Simulasi | pilih metode, 3 skenario UAS, hasil | tab Analisis / Gantt sebelum-sesudah / Tabel; atur skenario sendiri |
| Laporan | 4 kartu, unduhan Excel dan Gantt | unduhan CSV |

## Struktur berkas

- `app.py` — halaman dan alur aplikasi Streamlit.
- `styles.py` — seluruh CSS tema (warna, kartu, sidebar, tab, tombol).
- `diagram_layout.py` — tata letak diagram AON (Python murni, tanpa Streamlit/Plotly).
- `engine.py` — perhitungan CPM/PERT.
- `.streamlit/config.toml` — tema terang dan warna utama. Jalankan Streamlit dari folder yang berisi `app.py` agar berkas ini terbaca.

## Tampilan

- Setiap halaman punya banner gradasi dengan ikon besar, judul, penjelasan singkat, serta ID proyek, tanggal mulai, dan target.
- Angka penting ditampilkan sebagai kartu statistik berikon warna (biru, teal, merah, ungu, hijau, kuning).
- Sidebar navy dengan logo 🍌, ikon menu berwarna berbeda per menu, dan penanda menu aktif.
- Tab berbentuk pil menggantikan halaman panjang yang menumpuk; tabel dan rumus tidak lagi tampil sekaligus.
- Diagram AON disusun kiri ke kanan dengan node lingkaran dibagi empat (ES | EF di atas, LS | LF di bawah, ID dan durasi di tengah). Hubungan yang melompati level digambar sebagai busur melengkung. Diagram CPM dan PERT kini dipilih lewat satu pilihan di menu Jaringan Proyek (sebelumnya diulang di tiga halaman).
- Responsif: kartu, banner, tab, dan alur langkah menyesuaikan layar kecil. Animasi dinonaktifkan bila pengguna memilih pengurangan gerak.
- Gantt Chart menampilkan legenda dan garis target; tabel jadwal memuat tanggal kalender. Perbandingan Gantt pada Simulasi memakai skala waktu yang sama.

## Urutan demonstrasi

1. Buka Dashboard. Dataset contoh langsung dimuat.
2. Manajemen Proyek: tentukan tanggal mulai, target, dan informasi kelompok/UMKM. Tanggal awal default mengikuti tanggal komputer saat sesi baru dibuat.
3. Data Aktivitas: edit tabel dan tekan Simpan. Predecessor memakai ID dipisahkan koma. CSV juga dapat diimpor.
4. Analisis CPM: periksa jalur kritis, tab Tabel perhitungan, dan tab Rumus.
5. Analisis PERT: telusuri tab Waktu harapan (TE), Peluang target, CPM vs PERT, lalu Rumus & asumsi.
6. Jaringan Proyek: lihat diagram AON, pilih durasi CPM atau PERT, lalu klik aktivitas untuk melihat detailnya.
7. Gantt Chart: lihat jadwal aktivitas. Grafik dapat diekspor dari toolbar menjadi PNG atau diunduh sebagai HTML mandiri.
8. Simulasi: pilih metode (CPM/PERT), lalu klik salah satu dari tiga kartu skenario UAS (atau buka "Atur skenario sendiri" untuk memilih aktivitas dan perubahan durasi; positif memperpanjang, negatif mempercepat). Tiga skenario otomatis: aktivitas nonkritis diperpanjang, aktivitas kritis diperpanjang, dan aktivitas kritis dipercepat. Setiap perubahan memicu perhitungan ulang ES, EF, LS, LF, slack, jalur kritis, durasi proyek, dan hasil PERT. Hasil simulasi tidak mengubah baseline.
9. Ekspor laporan Excel dari Laporan. Simulasi terakhir disertakan jika sudah dijalankan. Unduh Gantt baseline dan simulasi secara terpisah.
10. Unduh JSON dari Manajemen Proyek untuk menyimpan proyek. Sesi baru dapat memuatnya kembali. Data tidak otomatis disimpan di server.

## Hasil acuan

- CPM awal: 24 hari; jalur A-B-C-D-E-F-G-L-M-N-O.
- PERT: 25 hari; varians jalur 17/18 = 0,9444 hari²; SD 0,9718 hari.
- Target 26 hari: Z = 1,029; peluang 84,83%. Sebagai pembanding, target 25,5 hari → 69,7%; 26,5 hari → 93,9%; 27 hari → 98,0%.
- Perhitungan manual: TE = (a+4m+b)/6 dan varians = ((b−a)/6)² dijumlahkan sepanjang jalur kritis A-B-C-D-E-F-G-L-M-N-O.
- Catatan data: estimasi D (2-2-3), G (4-5-7), dan M (2-2-3) dipersempit dari versi awal (1-2-4, 3-5-8, 1-2-4) dengan jumlah a+b yang sama, sehingga TE dan durasi PERT tetap 25 hari tetapi varians dan SD lebih kecil. Target diturunkan dari 30,02 menjadi 26 hari agar peluangnya tidak mendekati 100%. Semua nilai adalah asumsi akademik dan dapat diubah di Data Aktivitas dan Manajemen Proyek.
- Skenario 1, H diperpanjang 2 hari (nonkritis, slack 3): CPM tetap 24 hari, PERT tetap 25 hari.
- Skenario 2, A diperpanjang 2 hari (kritis): CPM 26 hari, PERT 27 hari; jalur kritis tetap A-B-C-D-E-F-G-L-M-N-O.
- Skenario 3, G dipercepat 3 hari (kritis): CPM 22 hari, PERT 23,17 hari; jalur kritis berpindah menjadi A-B-C-D-E-I-J-K-L-M-N-O karena jalur lain menjadi kritis.

## Pengujian

```bash
python -m unittest -v test_engine.py test_ui.py
```

Meliputi baseline, PERT, tiga skenario, validasi input, siklus, banyak awal/akhir, banyak jalur kritis, terminal pendek, urutan input, dan varians nol. Lakukan pengujian UI tambahan: input, impor/ekspor, unduh laporan, perubahan Gantt, dan muat ulang JSON. Pengujian otomatis bukan pengganti perhitungan manual independen.

## Batasan

- Dependensi finish-to-start, tanpa lag; durasi boleh nol; toleransi kritis 1e-8.
- Mesin memakai urutan topologis, mendukung banyak awal/akhir serta semua jalur kritis hingga 10.000. Jaringan lebih besar ditolak dengan pesan, bukan dipotong diam-diam.
- Hari kalender, tanpa libur, resource leveling, biaya, perizinan, sertifikasi atau produksi ulang.
- Ganti satuan berarti menafsirkan ulang angka, bukan mengonversinya.
- PERT mengasumsikan independensi dan pendekatan normal pada jalur tetap. Beberapa jalur kritis ditampilkan terpisah; tidak ada klaim peluang gabungan proyek. Jalur nonkritis dapat menjadi terlama dalam kenyataan. Untuk analisis lebih kuat, tambahkan simulasi Monte Carlo.
- Ekspor utama Excel/CSV; belum ada ekspor PDF. Excel berisi tabel analisis, bukan Gantt tertanam. Gantt diunduh terpisah.
- Laporan menyertakan satu simulasi terakhir. Untuk tiga skenario, unduh laporan setiap selesai menjalankan skenario.
- Tidak ada login, multiuser, atau database server. Satu proyek aktif per sesi; penyimpanan permanen melalui JSON/CSV yang diunduh.
- Aplikasi ini belum merupakan paket lengkap pengumpulan UAS: laporan BAB I–V, slide, video, bukti pengujian UI, dan perhitungan manual kelompok harus disiapkan terpisah.

## Penyesuaian dengan ketentuan UAS (Teknik Pemodelan & Simulasi)

- **Simulasi perubahan durasi** (Tahap 7): durasi aktivitas diperpanjang atau dipercepat, lalu CPM dan PERT dihitung ulang. Tiga skenario otomatis: nonkritis diperpanjang, kritis diperpanjang, kritis dipercepat. Percepatan dibatasi oleh durasi CPM dan nilai a.
- **Perbandingan jadwal** (Tahap 8): durasi proyek, jalur kritis, jumlah dan status aktivitas kritis, perubahan ES/EF/LS/LF, perubahan slack, serta tabel aktivitas paling berpengaruh.
- **Jalur kritis** (Tahap 5): durasi tiap jalur ditampilkan dan selalu sama dengan durasi proyek.
- **PERT** (Tahap 4): TEp, varians proyek, σ, Z, peluang, perbandingan jalur kritis CPM vs PERT, asumsi dan keterbatasan. Bila ada beberapa jalur kritis PERT dipakai jalur dengan varians terbesar.
- **Laporan** (Tahap 9): Excel berisi informasi proyek, daftar aktivitas dan predecessor, CPM, jalur kritis, PERT, sensitivitas, simulasi, perbandingan jadwal, serta kesimpulan dan rekomendasi yang disusun otomatis dari hasil yang sedang tampil.

### Berkas baru
- `analisis.py` — logika analisis dan simulasi (Python murni, tanpa Streamlit).
- `laporan.py` — pembuat laporan Excel.
- `test_analisis.py` — pengujian: validasi input, CPM/PERT vs hitungan manual, enumerasi jalur independen, simulasi, laporan.
- `test_ui.py` — uji asap UI (AppTest).

### Menjalankan pengujian
```bash
python -m unittest test_engine test_analisis -v
python -m unittest test_ui -v
```
