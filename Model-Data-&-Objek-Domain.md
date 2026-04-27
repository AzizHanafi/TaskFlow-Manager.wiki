Bagian ini mendokumentasikan struktur entitas yang digunakan TaskFlow secara internal maupun yang dipersistensi ke berkas JSON. Seluruh nama field dan metode di bawah diambil **persis** dari kode sumber pada paket `com.taskflow.model`.

---

## Diagram Kelas (ASCII)

```
┌───────────────────────────────────────────────────────────┐
│                          Task                             │
├───────────────────────────────────────────────────────────┤
│  - id          : String   (UUID)                          │
│  - title       : String   (non-blank, di-trim)            │
│  - category    : Category (enum)                          │
│  - priority    : Priority (enum)                          │
│  - deadline    : String   (nullable, plain text)          │
│  - isCompleted : boolean                                  │
│  - createdAt   : String   (ISO LocalDateTime.toString())  │
├───────────────────────────────────────────────────────────┤
│  + Task()                                                 │
│  + Task(title, category, priority, deadline)              │
│  + getId() / setId(String)                                │
│  + getTitle() / setTitle(String)  ← validasi non-blank    │
│  + getCategory() / setCategory(Category)                  │
│  + getPriority() / setPriority(Priority)                  │
│  + getDeadline() / setDeadline(String)                    │
│  + isCompleted() / setCompleted(boolean)                  │
│  + getCreatedAt() / setCreatedAt(String)                  │
└───────────────────┬───────────────────────────┬───────────┘
                    │                           │
                    │ uses                      │ uses
                    ▼                           ▼
        ┌──────────────────────┐    ┌──────────────────────┐
        │      Category        │    │      Priority        │
        ├──────────────────────┤    ├──────────────────────┤
        │  KULIAH ("Kuliah")   │    │  HIGH   ("High")     │
        │  KERJA  ("Kerja")    │    │  MEDIUM ("Medium")   │
        │  PRIBADI("Pribadi")  │    │  LOW    ("Low")      │
        │  LAINNYA("Lainnya")  │    │                      │
        ├──────────────────────┤    ├──────────────────────┤
        │  + getLabel():String │    │  + getLabel():String │
        └──────────────────────┘    └──────────────────────┘
```

---

## Spesifikasi Field `Task`

| Field | Tipe | Nullable | Default | Deskripsi | Validasi |
|---|---|---|---|---|---|
| `id` | `String` | tidak | `UUID.randomUUID().toString()` saat constructor 4-arg | Identitas unik tugas; juga dipakai sebagai kunci pada operasi `delete` / `toggle`. | Tidak divalidasi eksplisit; di-set otomatis. |
| `title` | `String` | tidak | (wajib diisi) | Judul tugas yang ditampilkan di kartu. | `setTitle()` melempar `IllegalArgumentException` jika `null` atau blank; nilai akhir di-`trim()`. |
| `category` | `Category` (enum) | tidak | `Category.LAINNYA` jika `null` di constructor | Kategori utama tugas. | Tidak ada batasan tambahan; harus salah satu nilai enum. |
| `priority` | `Priority` (enum) | tidak | `Priority.MEDIUM` jika `null` di constructor | Tingkat prioritas tugas. | Harus salah satu nilai enum. |
| `deadline` | `String` | ya | `null` jika input `null`/blank | Teks bebas (mis. `"Due May 10"`); bukan tipe tanggal — disimpan apa adanya. | Setter mengubah `null`/blank menjadi `null`; selain itu di-`trim()`. |
| `isCompleted` | `boolean` | tidak | `false` saat constructor 4-arg | Status penyelesaian tugas. | Hanya bisa `true`/`false`. |
| `createdAt` | `String` | tidak | `LocalDateTime.now().toString()` saat constructor 4-arg | Timestamp pembuatan dalam format ISO-8601 (tanpa zona). | Tidak divalidasi; bersifat informasi historis. |

> **Catatan:** kelas `Task` menyediakan dua constructor — constructor tanpa argumen (`Task()`) yang dipakai oleh **Gson** saat deserialisasi, dan constructor 4-argumen yang dipakai oleh kode aplikasi saat membuat tugas baru.

---

## Enum `Category`

| Konstanta | Label (`getLabel()`) | Warna Aksen UI | Latar Badge |
|---|---|---|---|
| `KULIAH` | `"Kuliah"` | `#2563EB` (biru) | `#EFF6FF` |
| `KERJA` | `"Kerja"` | `#7C3AED` (ungu) | `#F5F3FF` |
| `PRIBADI` | `"Pribadi"` | `#E11D48` (merah marun) | `#FFF1F2` |
| `LAINNYA` | `"Lainnya"` | `#71717A` (abu-abu) | `#F4F4F5` |

Label dipakai di sidebar, badge kartu tugas, dan chip pemilih kategori di modal. Pemetaan warna didefinisikan baik di [taskflow.css](https://github.com/Feayes/TaskFlow-Manager/blob/main/taskflow/src/main/resources/taskflow.css) (untuk styling) maupun di `SidebarView.CAT_DOT_COLOR` (untuk dot kategori di sidebar).

---

## Enum `Priority`

| Konstanta | Label (`getLabel()`) | Warna Dot | Latar Chip Aktif |
|---|---|---|---|
| `HIGH` | `"High"` | `#F87171` (merah lembut) | `#FEE2E2` |
| `MEDIUM` | `"Medium"` | `#FBBF24` (amber) | `#FEF3C7` |
| `LOW` | `"Low"` | `#A1A1AA` (abu-abu) | `#F4F4F5` |

Dot prioritas berukuran 6×6 px ditampilkan di setiap `TaskCardView` di samping badge kategori.

---

## Skema JSON yang Dipersistensi

Berkas: `taskflow_data.json` di direktori kerja saat aplikasi dijalankan.

Struktur akar adalah **JSON array** dari objek `Task`. Setiap objek berisi field-field berikut **dengan nama yang persis sama** dengan field Java (Gson menggunakan refleksi tanpa anotasi):

```json
[
  {
    "id": "string (UUID)",
    "title": "string",
    "category": "KULIAH | KERJA | PRIBADI | LAINNYA",
    "priority": "HIGH | MEDIUM | LOW",
    "deadline": "string | (null jika tidak ada)",
    "isCompleted": true,
    "createdAt": "string (ISO datetime, mis. 2026-04-27T13:42:11.123)"
  }
]
```

Nilai enum diserialisasi sebagai **nama konstanta** (mis. `"KULIAH"`, bukan `"Kuliah"`) — ini adalah perilaku default Gson untuk enum.

### Contoh Data

```json
[
  {
    "id": "9d2b6f9c-7a01-4f7b-8c0a-3a8a2f1e9b71",
    "title": "Kerjakan tugas algoritma bab 4",
    "category": "KULIAH",
    "priority": "HIGH",
    "deadline": "Due Apr 30",
    "isCompleted": false,
    "createdAt": "2026-04-27T08:15:32.118"
  },
  {
    "id": "5e6c0a44-4b2c-4d1e-9c2a-12cd3f7b81aa",
    "title": "Kirim laporan mingguan ke supervisor",
    "category": "KERJA",
    "priority": "MEDIUM",
    "deadline": "Due May 02",
    "isCompleted": true,
    "createdAt": "2026-04-26T17:00:01.402"
  },
  {
    "id": "7a83d019-9f53-4ec8-aae2-2f4f9b001234",
    "title": "Beli kado ulang tahun adik",
    "category": "PRIBADI",
    "priority": "LOW",
    "deadline": null,
    "isCompleted": false,
    "createdAt": "2026-04-25T20:32:50.901"
  }
]
```

> Berkas selalu ditulis ulang sepenuhnya pada setiap mutasi (lihat `JsonStorage.save(List<Task>)`), sehingga tidak ada operasi append parsial.

---

## Aturan Validasi

| Aturan | Lokasi (file:metode) | Perilaku saat Gagal |
|---|---|---|
| `title` tidak boleh `null` atau blank. | `Task.setTitle(String)` (juga dipanggil oleh constructor 4-arg). | Melempar `IllegalArgumentException("Task title cannot be blank")`. |
| `Task` yang ditambahkan ke manager tidak boleh `null`. | `TaskManager.addTask(Task)` | `IllegalArgumentException("Task cannot be null")`. |
| `Task.title` (lewat manager) divalidasi ulang sebelum simpan. | `TaskManager.addTask(Task)` | `IllegalArgumentException("Task title cannot be blank")`. |
| Tombol submit modal di-disable selama judul kosong/whitespace. | `AddTaskModal` (binding pada `submit.disableProperty()`). | Tombol non-interaktif; tidak ada panggilan `controller.addTask`. |
| `deadline` blank/`null` dinormalkan ke `null`. | `Task` constructor & `setDeadline(String)`. | Tidak gagal — hanya membersihkan input. |
| `deleteTask(null)` / `toggleComplete(null)` adalah no-op. | `TaskManager` | Tidak ada error; tidak melakukan apa-apa. |
| Berkas JSON yang hilang saat `load()` menghasilkan list kosong. | `JsonStorage.load()` | Tidak melempar; mengembalikan `new ArrayList<>()`. |
| Kategori `null` saat filter berarti "semua". | `TaskManager.getByCategory(Category)` & `getOpenCountByCategory(Category)`. | Mengembalikan seluruh daftar / total open count. |
