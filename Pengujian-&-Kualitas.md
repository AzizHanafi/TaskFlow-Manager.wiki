## Pendekatan Pengujian

Saat ini TaskFlow **belum memiliki suite pengujian otomatis** (mis. JUnit). Verifikasi dilakukan melalui **pengujian manual berbasis skenario** dengan menjalankan aplikasi (`mvn javafx:run`) dan mengikuti checklist di bawah ini. Pemilihan strategi ini disesuaikan dengan ruang lingkup akademik dan ukuran tim.

> **Saran ke depan:** Unit test untuk `TaskManager` dan `JsonStorage` mudah ditambahkan karena kedua kelas tersebut tidak bergantung pada JavaFX. Lihat bagian _Future Improvements_ di bawah.

### Checklist Cepat (Smoke Test) Sebelum Demo

1. Hapus `taskflow_data.json` dari direktori kerja.
2. Jalankan `mvn javafx:run`.
3. Pastikan aplikasi terbuka dengan **EmptyState** ("No tasks here").
4. Tambahkan minimal 3 tugas (kategori berbeda).
5. Toggle salah satu sebagai selesai → progress bar bergerak.
6. Tutup dan buka kembali aplikasi → seluruh tugas dan status persis seperti saat ditutup.

---

## Skenario Pengujian Lengkap

| # | Skenario | Langkah | Hasil yang Diharapkan | Status |
|---|---|---|---|---|
| 1 | **Add task — alur normal** | Klik `+ Add task` → isi judul `"Belajar JavaFX"` → pilih kategori Kuliah, prioritas High → klik **Add task**. | Modal tertutup. Kartu baru muncul di daftar dengan badge biru "Kuliah", dot merah, dan tanpa deadline. Sidebar count "All tasks" + 1, "Kuliah" + 1. | ✓ Pass |
| 2 | **Add task — judul kosong** | Klik `+ Add task` → biarkan judul kosong → coba klik **Add task**. | Tombol **Add task** tetap **disabled** (warna abu-abu, tidak dapat di-klik). Tidak ada tugas baru ditambahkan. | ✓ Pass |
| 3 | **Add task — judul whitespace saja** | Klik `+ Add task` → isi judul `"   "` → coba submit. | Tombol tetap disabled karena binding mengevaluasi `trim().isEmpty()`. | ✓ Pass |
| 4 | **Add task — dengan deadline** | Tambah tugas dengan deadline `"Due May 10"`. | Kartu menampilkan teks deadline `⏱ Due May 10` di baris meta. | ✓ Pass |
| 5 | **Tutup modal via ESC** | Buka modal, isi judul, tekan tombol `ESC`. | Modal tertutup tanpa menambah tugas. | ✓ Pass |
| 6 | **Tutup modal via klik backdrop** | Buka modal, klik area gelap di luar card. | Modal tertutup tanpa menambah tugas. | ✓ Pass |
| 7 | **Delete task — konfirmasi OK** | Hover sebuah kartu → klik ikon trash → klik **OK** pada dialog. | Kartu hilang dari daftar; sidebar count menurun; berkas JSON terupdate. | ✓ Pass |
| 8 | **Delete task — konfirmasi Cancel** | Hover kartu → klik trash → klik **Cancel**. | Kartu tetap; tidak ada perubahan data. | ✓ Pass |
| 9 | **Toggle complete — menyelesaikan** | Klik checkbox di kartu yang belum selesai. | Checkbox berubah hijau dengan ✓; judul mendapat strikethrough; opacity kartu menurun; badge `Done` muncul; progress bar bergerak ke kanan. | ✓ Pass |
| 10 | **Toggle complete — membuka kembali** | Klik checkbox di kartu yang sudah selesai. | Kembali ke tampilan default (opacity 1, tanpa strikethrough, tanpa badge Done); progress bar mundur. | ✓ Pass |
| 11 | **Filter by category — pilih kategori** | Klik item "Kuliah" di sidebar. | Header berubah menjadi "Kuliah"; daftar hanya menampilkan tugas kategori KULIAH; item "Kuliah" mendapat status active (latar `#F4F4F5`, label tebal). | ✓ Pass |
| 12 | **Filter by category — kembali ke semua** | Klik "All tasks". | Daftar menampilkan semua tugas; header kembali "All tasks". | ✓ Pass |
| 13 | **Filter ke kategori kosong** | Pilih kategori yang tidak memiliki tugas. | Area konten menampilkan **EmptyStateView** ("No tasks here") dengan tombol `+ Add task`. | ✓ Pass |
| 14 | **Persistensi — tutup-buka aplikasi** | Tambah 3 tugas, toggle 1, tutup window → jalankan kembali `mvn javafx:run`. | Daftar berisi 3 tugas dengan status persis seperti sebelumnya; progress bar mencerminkan jumlah selesai. | ✓ Pass |
| 15 | **Persistensi — berkas hilang** | Tutup aplikasi → hapus `taskflow_data.json` → jalankan ulang. | Aplikasi terbuka dengan EmptyState (tanpa error). | ✓ Pass |
| 16 | **Persistensi — berkas blank** | Tutup aplikasi → kosongkan isi `taskflow_data.json` → jalankan ulang. | Aplikasi terbuka dengan EmptyState. | ✓ Pass |
| 17 | **Performa — 10+ tugas** | Tambah 10–20 tugas dengan kategori bervariasi; lakukan toggle bergantian. | Render & filter responsif (< 100 ms terasa instan); JSON tetap valid dan dapat dibaca ulang. | ✓ Pass |
| 18 | **Hover state kartu** | Arahkan mouse ke sebuah kartu (tanpa klik). | Drop shadow muncul; ikon trash & archive memudar masuk dari opacity 0 → 1. | ✓ Pass |
| 19 | **Sidebar count update** | Saat menambah/menghapus/toggle, perhatikan angka kecil di samping label kategori. | Angka menampilkan **jumlah tugas terbuka (belum selesai)** untuk setiap kategori; angka 0 disembunyikan. | ✓ Pass |
| 20 | **Resize window** | Drag tepi window untuk memperbesar/mengecilkan. | Sidebar tetap 220 px; konten center menyesuaikan; minimum window 820×540. | ✓ Pass |

---

## Keterbatasan & Bug yang Diketahui

| Item | Tipe | Detail |
|---|---|---|
| **Tombol Archive belum berfungsi** | Limitation (by design) | Ikon archive di kartu memiliki handler kosong; fitur archive berada di luar scope MVP. |
| **Edit tugas belum tersedia** | Limitation | Setelah dibuat, tugas hanya dapat di-toggle atau dihapus — tidak diedit. |
| **Filter aktif tidak dipersistensi** | Limitation | Setelah aplikasi dibuka kembali, filter selalu reset ke "All tasks". Hanya data tugas yang dipersistensi. |
| **Tidak ada unit test otomatis** | Quality gap | Verifikasi 100% manual; tidak ada CI/CD. |
| **Deadline tidak divalidasi sebagai tanggal** | Limitation | Deadline disimpan sebagai teks bebas (`"Due May 10"`) — tidak ada parsing/validasi format. Pengurutan berdasarkan deadline mustahil dilakukan dengan reliable. |
| **Tidak ada tampilan tugas yang sudah selesai sebagai bagian terpisah** | Limitation | Tugas selesai tetap di daftar yang sama, hanya beropacity 0.6. |
| **Berkas JSON terkunci selama aplikasi berjalan** | Catatan | Modifikasi `taskflow_data.json` dari luar saat aplikasi berjalan akan ditimpa pada mutasi berikutnya. |
| **Tema gelap tidak tersedia** | Limitation | Hanya tema terang sesuai design system. |
| **Tidak ada shortcut keyboard global** | Limitation | Mis. `Ctrl+N` untuk membuka modal Add Task belum ada. |
| **JavaFX warning pada beberapa platform** | Cosmetic | Pesan `Unsupported JavaFX configuration` mungkin muncul di stderr di platform tertentu — tidak mengganggu fungsi. |

---

## Future Improvements (v2 Roadmap)

Daftar fitur yang dapat ditambahkan setelah versi pertama stabil:

1. **Unit test JUnit 5** untuk `TaskManager` (CRUD + perhitungan progress) dan `JsonStorage` (round-trip serialize/deserialize, recovery dari berkas korup).
2. **Edit Task** — modal dengan prefill dan tombol "Save changes".
3. **Reminder/notifikasi** sistem berbasis `java.util.Timer` saat aplikasi berjalan.
4. **Deadline bertipe tanggal** dengan `LocalDate` + `DatePicker` JavaFX, plus pengurutan dan highlight terlewat.
5. **Pengurutan & pengelompokan** (mis. urut prioritas, kelompok per status).
6. **Pencarian** (search bar di header) dengan filter teks live.
7. **Tema gelap** (dual-theme) dengan token CSS terpisah.
8. **Export / import** ke CSV atau JSON eksternal.
9. **Drag-and-drop** untuk mengubah urutan tugas.
10. **Sub-tugas / checklist** di dalam satu Task.
11. **Migrasi storage ke SQLite** untuk mendukung dataset besar — dengan menggantikan `JsonStorage` saja, lapisan lain tidak perlu berubah.
12. **CI build** (GitHub Actions) yang menjalankan `mvn -B verify` pada setiap push.
13. **Packaging native** dengan `jpackage` agar dapat dibagikan sebagai `.exe` / `.dmg` / `.deb`.
14. **Internasionalisasi (i18n)** dengan resource bundle untuk EN/ID toggle.
15. **Aksesibilitas** — fokus keyboard untuk semua aksi, label ARIA-equivalent untuk screen reader.
