## Latar Belakang

Manajemen waktu dan tugas merupakan tantangan klasik bagi mahasiswa maupun profesional. Banyak orang harus menangani beragam pekerjaan secara paralel tugas kuliah, pekerjaan kantor, urusan pribadi dan kerap kehilangan jejak karena tidak memiliki sistem pencatatan yang sederhana, tetap, dan dapat diakses tanpa internet. Aplikasi pencatatan berbasis web seperti Notion atau Trello sangat kuat namun cenderung berlebihan untuk kebutuhan harian, membutuhkan koneksi internet, dan kerap mengalihkan fokus pengguna dengan beragam fitur tambahan.

**TaskFlow** dirancang sebagai jawaban atas kebutuhan tersebut: aplikasi desktop ringan yang berjalan secara lokal, tanpa server, tanpa akun, dan tanpa gangguan visual. Pengguna dapat dengan cepat menambahkan tugas, mengelompokkan berdasarkan kategori, menetapkan prioritas, serta memantau progres harian  semuanya dalam antarmuka yang bersih dan konsisten. Filosofi desainnya terinspirasi oleh **Notion** dan **Linear**: minimalis, fungsional, dan menghargai ruang kosong.

Aplikasi ini juga berperan sebagai studi kasus akademik untuk mempraktikkan pola arsitektur **Model–View–Controller (MVC)** dalam ekosistem **Java desktop**, dengan menggunakan JavaFX sebagai kerangka antarmuka modern dan Gson untuk persistensi berbasis JSON.

---

## Tujuan Proyek

1. Menyediakan aplikasi manajemen tugas desktop yang **ringan, lokal, dan tanpa ketergantungan internet**.
2. Mengimplementasikan pola arsitektur **MVC** secara murni di lingkungan **Java + JavaFX** sebagai latihan rekayasa perangkat lunak.
3. Menerapkan **design system** yang konsisten (warna, tipografi, spacing) dari spesifikasi desain ke kode UI nyata.
4. Memastikan **persistensi data** otomatis tanpa konfigurasi tambahan menggunakan format JSON yang dapat dibaca manusia.
5. Memberikan pengalaman pengguna yang **fokus dan tidak mengalihkan perhatian**, sesuai prinsip "calm software".
6. Menjadi referensi pembelajaran tentang pengintegrasian pustaka eksternal (Gson, JavaFX) melalui **Maven**.

---

## Ruang Lingkup

### Termasuk dalam Lingkup (In-Scope)

- Operasi **CRUD dasar** untuk tugas: tambah, hapus, toggle status selesai.
- **Filter berdasarkan kategori** (All, Kuliah, Kerja, Pribadi, Lainnya).
- **Indikator progres** (jumlah selesai / total dan persentase).
- **Persistensi otomatis** ke berkas JSON lokal (`taskflow_data.json`).
- **Validasi judul** tugas (tidak boleh kosong) di sisi model dan UI.
- **Modal Tambah Tugas** dengan pemilih kategori, prioritas, dan deadline opsional.
- **Empty state** ketika daftar kosong atau filter tidak menghasilkan hasil.
- **Konfirmasi hapus** untuk mencegah penghapusan tidak sengaja.

### Tidak Termasuk dalam Lingkup (Out-of-Scope)

- **Sinkronisasi cloud** atau multi-perangkat.
- **Akun pengguna**, login, atau otentikasi.
- **Reminder/notifikasi** sistem (push/email).
- **Pengeditan tugas** setelah dibuat (saat ini hanya tambah/hapus/toggle).
- **Pengulangan tugas** (recurring tasks).
- **Pengurutan kustom** (drag-and-drop) — tugas selalu diurutkan berdasarkan urutan masuk.
- **Tag bebas** atau sub-tugas.
- **Ekspor/impor** ke format lain (CSV, iCal).
- **Tema gelap** (saat ini hanya tema terang sesuai design system).

---

## Target Pengguna

| Persona | Kebutuhan Utama | Mengapa TaskFlow Cocok |
|---|---|---|
| **Mahasiswa** | Mencatat tugas kuliah, deadline, dan kegiatan pribadi tanpa biaya berlangganan. | Aplikasi 100% lokal, gratis, kategori "Kuliah" tersedia bawaan, antarmuka tidak menyita perhatian saat belajar. |
| **Profesional Muda** | Memisahkan pekerjaan kantor dari urusan pribadi, melihat progres harian. | Kategori "Kerja" dan "Pribadi" memudahkan pemisahan konteks; progress bar memberi umpan balik motivasional. |
| **Pengguna yang Sadar Privasi** | Tidak ingin data tugas tersimpan di cloud. | Semua data hanya berada di berkas JSON lokal — tidak ada panggilan jaringan. |
| **Pelajar Pemula Pemrograman** | Mempelajari struktur aplikasi desktop Java yang nyata. | Kode terorganisasi rapi mengikuti MVC dengan komentar Javadoc lengkap. |

---

## Metodologi Pengembangan

Pengembangan TaskFlow dilakukan secara **iteratif dan inkremental** dengan langkah-langkah berikut:

1. **Analisis kebutuhan & desain** — menyusun design system (warna, tipografi, komponen) sebelum menulis kode UI, agar konsistensi visual terjaga.
2. **Perancangan arsitektur MVC** — memisahkan domain (`model`), logika bisnis (`manager`), jembatan UI (`controller`), persistensi (`persistence`), dan presentasi (`view`) ke dalam paket terpisah.
3. **Implementasi lapis-per-lapis (bottom-up)** — model → persistence → manager → controller → view, sehingga setiap lapis dapat diuji terlebih dahulu sebelum lapis di atasnya.
4. **Penerapan design system ke JavaFX CSS** — translasi token CSS web ke dialek JavaFX CSS (mis. `-fx-background-color`, `-fx-background-radius`).
5. **Pengujian manual** menyeluruh untuk seluruh skenario pengguna (lihat [07-testing.md](07-testing.md)).
6. **Dokumentasi** — penyusunan wiki ini sebagai langkah terakhir setelah seluruh fitur stabil.

Pendekatan **MVC** dipilih karena:
- Memudahkan pembagian kerja antar anggota tim (UI vs. logika).
- Memungkinkan pengujian unit logika bisnis tanpa antarmuka.
- Memberikan jalur upgrade yang jelas (mis. mengganti JSON dengan SQLite hanya memerlukan perubahan pada paket `persistence`).
