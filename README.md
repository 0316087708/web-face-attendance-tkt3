# 📸 Web-Based Face Detection Attendance System (TKT Level 3)

> Penelitian Dasar (PDP) - Validasi *Proof of Concept* Sistem Presensi Digital Mahasiswa Berbasis Pemrosesan Client-Side

## 📖 Deskripsi Proyek
Penelitian ini mengkaji akurasi dan performa algoritma deteksi wajah berbasis web (`OpenCV.js` dan `face-api.js`) untuk sistem presensi digital mahasiswa. Fokus utama adalah pemrosesan **client-side** dengan akselerasi WebGL, dibandingkan dengan baseline server-side konvensional. Penelitian ini dirancang untuk mencapai **TKT Level 3 (Proof of Concept)** melalui eksperimen laboratorium terkendali pada kondisi pencahayaan rendah, variasi pose, dan perangkat heterogen.

## 🎯 Tujuan Penelitian
1. Menganalisis akurasi (`precision`, `recall`, `F1-Score`) dan latensi (`<500ms`) pendekatan client-side vs server-side.
2. Menguji ketahanan sistem pada kondisi pencahayaan (100–500 lux) dan variasi pose wajah (0°–45°).
3. Memvalidasi kelayakan teknis sebagai sistem presensi digital berbasis web hingga memenuhi standar TKT Level 3.

## 🛠️ Teknologi & Stack
| Kategori | Teknologi |
|---|---|
| **Core AI/CV** | `OpenCV.js`, `face-api.js` (MTCNN-based), WebGL Acceleration |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript |
| **Baseline Server** | Python/Node.js (untuk komparasi latency & akurasi) |
| **Testing & Metrics** | Custom Benchmarking Script, Chrome DevTools Performance |
| **Version Control** | Git, GitHub, GitHub Actions (CI/CD opsional) |

## 📊 Desain Eksperimen (36 Skenario Faktorial)
| Variabel | Level/Kategori |
|---|---|
| 💡 Pencahayaan | 100 lux, 300 lux, 500 lux |
| 🔄 Pose Wajah | 0°, 15°, 30°, 45° |
| 📱 Kelas Perangkat | Low-end, Mid-end, High-end |

**Metrik Utama:** `Latency (ms)`, `Precision (%)`, `Recall (%)`, `F1-Score`, `Memory Usage (MB)`, `Frame Rate (FPS)`

## 🗺️ Peta Jalan & Tracking Progress
Penelitian berlangsung selama **12 bulan**. Progress diperbarui secara berkala melalui tabel di bawah ini dan [GitHub Milestones](https://github.com/features/issues).

| Fase | Kegiatan Utama | Periode | Status | Luaran / Deliverable |
|---|---|---|---|---|
| 🔹 **Fase 1** | Studi Literatur & Pemodelan Arsitektur | Bln 1-2 | ⬜ Belum | Dokumen desain arsitektur, protokol pengujian, matriks teknologi |
| 🔹 **Fase 2** | Pengembangan Prototipe & Pengumpulan Data | Bln 3-5 | ⬜ Belum | Prototipe fungsional (`v0.1`), dataset teranotasi (1.500-2.000 sampel) |
| 🔹 **Fase 3** | Pengujian Laboratorium & Eksperimen | Bln 6-8 | ⬜ Belum | Logbook eksperimen, dataset hasil uji (36 skenario), dashboard visualisasi awal |
| 🔹 **Fase 4** | Analisis Data, Validasi TKT 3 & Publikasi | Bln 9-12 | ⬜ Belum | Laporan akhir, naskah artikel (SINTA 4), dokumentasi PoC TKT 3, draft HKI |

> 💡 **Tips Pelaporan:** Gunakan fitur `Issues` untuk mencatat bug/temuan eksperimen, `Projects` untuk kanban harian, dan `Releases` untuk menyimpan versi prototipe & dataset yang sudah diverifikasi.

## 📦 Luaran yang Diharapkan
- [ ] Artikel Ilmiah pada Jurnal Nasional Terakreditasi SINTA (min. Peringkat 4)
- [ ] Dokumentasi Teknis *Proof of Concept* (TKT 3)
- [ ] Prototipe Fungsional Sistem Presensi Client-Side
- [ ] Sertifikat Hak Cipta Perangkat Lunak (HKI)

## 🚀 Cara Menjalankan Prototipe *(Placeholder)*
*(Akan diperbarui setelah Fase 2 selesai)*
1. Clone repository: `git clone https://github.com/[username]/web-face-attendance-tkt3.git`
2. Masuk ke direktori: `cd web-face-attendance-tkt3`
3. Jalankan server lokal: `python -m http.server 8000` atau gunakan ekstensi *Live Server* di VS Code
4. Akses di browser modern: `http://localhost:8000` *(Wajib HTTPS untuk akses kamera)*

## 📚 Referensi Utama
1. OpenCV.js Documentation (2024)
2. `face-api.js` by V. M. Justad (GitHub)
3. Goh, Ho & Abas (2022) - *Front-End Deep Learning Web Apps Development*
4. Zhang et al. (2016) - *MTCNN for Face Detection & Alignment*
5. Kemenristek/BRIN (2022) - *Pedoman Penyusunan TKT*
*(Daftar pustaka lengkap tersedia di folder `/references/`)*

## 👥 Tim Peneliti
- **Ketua Peneliti:** [Nama Lengkap]
- **Anggota 1 (Pengembangan SW):** [Nama Lengkap]
- **Anggota 2 (Evaluasi & Validasi):** [Nama Lengkap]
- **Institusi:** [Nama Universitas/Fakultas]

## 📝 Lisensi & Etika Penelitian
Penelitian ini menerapkan prinsip **Privacy-by-Design**. Seluruh pemrosesan biometrik dilakukan secara eksklusif di perangkat klien (client-side) tanpa transmisi data wajah ke server eksternal. Penggunaan dataset primer telah memperoleh persetujuan etis dan informed consent dari partisipan mahasiswa.

---
📬 **Kontak:** [email@universitas.ac.id] | 🌐 **Repo:** [github.com/username/web-face-attendance-tkt3]
