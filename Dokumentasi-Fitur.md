Menjabarkan **setiap fitur yang benar-benar terimplementasi** di kode TaskFlow. Untuk setiap fitur, <br> dijelaskan: deskripsi singkat, user story, alur pengguna, alur logika (pseudocode), kelas/metode terkait, edge case, dan placeholder screenshot.

---

## 1. Add Task — Tambah Tugas Baru

Membuat tugas baru lewat modal khusus yang berisi judul, kategori, prioritas, dan deadline opsional.

**User story:** *Sebagai mahasiswa, saya ingin menambahkan tugas baru lengkap dengan kategori dan prioritas, sehingga saya tidak lupa pekerjaan yang harus dilakukan.*

### Alur Pengguna

1. Klik tombol `+ Add task` di header `MainView` (atau di tombol pada empty state).
2. Modal `AddTaskModal` terbuka di tengah layar dengan latar gelap semi-transparan.
3. Isi field **Task title** (wajib).
4. Pilih **Category** dari chip (default: Kuliah).
5. Pilih **Priority** dari chip (default: Medium).
6. Opsional: isi **Deadline** dalam teks bebas (mis. `Due May 10`).
7. Klik tombol **Add task**. Tombol hanya aktif setelah judul tidak kosong.
8. Modal tertutup; daftar tugas, sidebar count, dan progress bar terupdate seketika.

### Alur Logika

```
ON click(Add task button in modal):
  title  ← trim(titleInput.text)
  IF title == "" THEN return  // safety, walau tombol di-disable
  controller.addTask(title, selectedCategory, selectedPriority, trim(deadlineInput.text))
  stage.close()

controller.addTask(...):
  manager.addTask(new Task(title, category, priority, deadline))
  fireRefresh()  // memicu re-render seluruh listener

manager.addTask(task):
  IF task == null OR isBlank(task.title) THEN throw IllegalArgumentException
  tasks.add(task)
  storage.save(tasks)
```

### Kelas & Metode Terlibat

| Kelas | Metode |
|---|---|
| `view.AddTaskModal` | constructor `AddTaskModal(controller, owner)`, handler tombol submit |
| `controller.TaskController` | `addTask(String, Category, Priority, String)`, `fireRefresh()` |
| `manager.TaskManager` | `addTask(Task)` |
| `model.Task` | constructor 4-arg, `setTitle(String)` (validasi) |
| `persistence.JsonStorage` | `save(List<Task>)` |

### Edge Case yang Ditangani

- Judul kosong/whitespace → tombol submit otomatis disabled (binding ke `titleInput.textProperty()`).
- Kategori / prioritas `null` (jika dipanggil terprogram) → default ke `LAINNYA` / `MEDIUM` di constructor `Task`.
- Deadline kosong → disimpan sebagai `null` (tidak dirender pada kartu).
- Tekan `ESC` atau klik backdrop modal → modal tertutup tanpa menambah tugas.

<img width="438" height="420" alt="feature-add-task" src="https://github.com/user-attachments/assets/dd31d62c-7560-42b6-b6c0-dd0d352dab00" />

---

## 2. Delete Task — Hapus Tugas

Menghapus tugas dari daftar setelah konfirmasi pengguna.

**User story:** *Sebagai pengguna, saya ingin menghapus tugas yang sudah tidak relevan, namun terlindungi dari penghapusan tidak sengaja.*

### Alur Pengguna

1. Arahkan mouse ke `TaskCardView`. Ikon aksi (trash & archive) muncul di sisi kanan dengan transisi opasitas.
2. Klik ikon **trash** (`🗑`).
3. Sebuah dialog konfirmasi (JavaFX `Alert`) muncul dengan teks `Delete this task?`.
4. Klik **OK** untuk menghapus, atau **Cancel** untuk membatalkan.
5. Setelah OK: kartu hilang dari daftar, sidebar count menurun, progress bar terupdate.

### Alur Logika

```
ON click(trash icon on card):
  result ← Alert(CONFIRMATION, "Delete this task?").showAndWait()
  IF result == OK THEN controller.deleteTask(task.id)

controller.deleteTask(id):
  manager.deleteTask(id)
  fireRefresh()

manager.deleteTask(id):
  IF id == null THEN return
  removed ← tasks.removeIf(t.id == id)
  IF removed THEN storage.save(tasks)
```

### Kelas & Metode Terlibat

| Kelas | Metode |
|---|---|
| `view.TaskCardView` | `confirmAndDelete(Task, TaskController)` |
| `controller.TaskController` | `deleteTask(String)` |
| `manager.TaskManager` | `deleteTask(String)` |
| `persistence.JsonStorage` | `save(List<Task>)` |

### Edge Case yang Ditangani

- `id` `null` atau tugas tidak ditemukan → no-op (tidak ada exception, tidak ada simpan).
- Tutup dialog konfirmasi dengan **Cancel** atau X → tugas tidak dihapus.
- Kartu yang sedang di-hover lalu dihapus → daftar di-render ulang sehingga tidak ada referensi mati.

<img width="415" height="137" alt="feature-delete-task" src="https://github.com/user-attachments/assets/35eb4853-790d-4db5-b3ff-aa80b23c7b18" />

---

## 3. Toggle Complete — Tandai Selesai / Belum Selesai

Mengubah status `isCompleted` sebuah tugas dengan mengklik checkbox di kartu.

**User story:** *Sebagai pengguna, saya ingin menandai tugas yang sudah saya kerjakan sehingga progres harian saya terlihat secara visual.*

### Alur Pengguna

1. Klik checkbox di sisi kiri kartu.
2. Jika sebelumnya **belum selesai**: checkbox berubah menjadi hijau (`#4ADE80`) dengan tanda centang, judul mendapat strikethrough, opacity kartu turun ke 0.6, dan badge **"Done"** muncul di baris meta.
3. Jika sebelumnya **selesai**: kartu kembali ke tampilan normal.
4. Sidebar count dan progress bar terupdate secara serentak.

### Alur Logika

```
ON click(checkbox):
  controller.toggleComplete(task.id)

controller.toggleComplete(id):
  manager.toggleComplete(id)
  fireRefresh()

manager.toggleComplete(id):
  IF id == null THEN return
  FOREACH t IN tasks:
    IF t.id == id THEN
      t.isCompleted ← NOT t.isCompleted
      storage.save(tasks)
      RETURN
```

### Kelas & Metode Terlibat

| Kelas | Metode |
|---|---|
| `view.TaskCardView` | constructor (handler `checkbox.setOnAction`) |
| `controller.TaskController` | `toggleComplete(String)` |
| `manager.TaskManager` | `toggleComplete(String)` |

### Edge Case yang Ditangani

- ID tidak ditemukan → no-op.
- Karena selalu memanggil `storage.save`, status terbaru langsung tertulis ke disk pada toggle pertama.
- Tugas yang sudah selesai tetap dapat dibuka kembali (toggle bersifat dua arah).

<img width="238" height="67" alt="feature-toggle-done" src="https://github.com/user-attachments/assets/b5c220a3-b7d5-4534-a447-b496b37cec6b" />

---

## 4. Filter by Category — Filter Berdasarkan Kategori

Menyaring daftar tugas berdasarkan kategori yang dipilih di sidebar.

**User story:** *Sebagai pengguna multi-konteks, saya ingin melihat hanya tugas dari satu kategori (mis. Kuliah saja) untuk fokus pada satu konteks.*

### Alur Pengguna

1. Lihat sidebar di kiri. Item paling atas adalah **All tasks**, diikuti **Kuliah**, **Kerja**, **Pribadi**, **Lainnya**.
2. Klik salah satu item. Item tersebut mendapat status `active` (latar `#F4F4F5`, label dipertebal).
3. Header konten berubah judul ke nama kategori (mis. *"Kuliah"*).
4. Daftar di tengah hanya menampilkan tugas dengan kategori tersebut.
5. Klik **All tasks** untuk kembali melihat semua.

### Alur Logika

```
ON click(sidebar item with category C):
  controller.setActiveCategory(C)   // C = null jika "All tasks"

controller.setActiveCategory(C):
  this.activeCategory ← C
  fireRefresh()

controller.getVisibleTasks():
  RETURN manager.getByCategory(activeCategory)

manager.getByCategory(cat):
  IF cat == null THEN return new ArrayList(tasks)
  RETURN tasks WHERE t.category == cat
```

### Kelas & Metode Terlibat

| Kelas | Metode |
|---|---|
| `view.SidebarView` | `buildItem(...)` (handler `setOnMouseClicked`) |
| `controller.TaskController` | `setActiveCategory(Category)`, `getActiveCategory()`, `getVisibleTasks()` |
| `manager.TaskManager` | `getByCategory(Category)` |
| `view.MainView` | `refreshHeader()` (memperbarui judul) |
| `view.TaskListView` | `refresh()` (membangun ulang kartu sesuai filter) |

### Edge Case yang Ditangani

- Filter menghasilkan daftar kosong → `TaskListView` menampilkan `EmptyStateView` alih-alih daftar kosong.
- Kategori aktif diingat selama sesi (state ada di `TaskController.activeCategory`); reset saat aplikasi ditutup (tidak dipersistensi).

<img width="217" height="215" alt="feature-filter" src="https://github.com/user-attachments/assets/7e1eb5d4-ef08-43e8-942e-996c4bb68e19" />

---

## 5. Progress Tracking — Indikator Progres

Menampilkan rasio tugas yang selesai vs total, dalam bentuk teks dan progress bar.

**User story:** *Sebagai pengguna, saya ingin melihat seberapa jauh saya sudah maju hari ini sebagai motivasi visual.*

### Alur Pengguna

1. Lihat bagian bawah sidebar.
2. Baris teks menampilkan: *"Progress"* di kiri, *"X / Y done"* di kanan.
3. Di bawahnya, sebuah **progress bar** berisi proporsi bagian yang selesai dengan warna hijau aksen (`#4ADE80`).
4. Nilai diperbarui otomatis setiap kali tugas ditambah, dihapus, atau di-toggle.

### Alur Logika

```
ON refresh:
  done   ← controller.getCompletedCount()       // = manager.getCompletedCount()
  total  ← controller.getTotalCount()           // = manager.getTotalCount()
  percent ← controller.getProgressPercent()     // (done * 100 / total) atau 0
  progressCount.text  ← "{done} / {total} done"
  progressBar.value   ← (total == 0) ? 0 : (done / total)
```

Rumus persen dihitung di `TaskManager.getProgressPercent()`:

```java
if (total == 0) return 0;
return (int) Math.round((getCompletedCount() * 100.0) / total);
```

### Kelas & Metode Terlibat

| Kelas | Metode |
|---|---|
| `view.SidebarView` | `refresh()` (set teks dan `progressBar.setProgress(...)`) |
| `controller.TaskController` | `getCompletedCount()`, `getTotalCount()`, `getProgressPercent()` |
| `manager.TaskManager` | `getCompletedCount()`, `getTotalCount()`, `getProgressPercent()` |

### Edge Case yang Ditangani

- **Total = 0** → progress bar di-set ke 0 (mencegah pembagian nol).
- Persentase dibulatkan dengan `Math.round` agar tampilan integer rapih.
- Progress otomatis menurun jika tugas yang sudah selesai dihapus → karena listener refresh selalu dipanggil setelah mutasi.

<img width="219" height="64" alt="feature-progress" src="https://github.com/user-attachments/assets/7068bb03-979a-4d0e-a7bf-2c56b63d0854" />

---

## 6. Data Persistence — Auto-save & Load on Startup

Setiap perubahan data ditulis ke `taskflow_data.json`; saat aplikasi dibuka, data dipulihkan secara otomatis.

**User story:** *Sebagai pengguna, saya ingin tugas yang saya buat tetap ada setelah saya menutup dan membuka kembali aplikasi, tanpa perlu menekan tombol simpan.*

### Alur Pengguna

1. Tambah/hapus/toggle tugas — tidak ada tombol "Save" yang perlu ditekan.
2. Tutup aplikasi.
3. Buka kembali aplikasi: seluruh tugas muncul persis seperti saat ditutup, termasuk status selesai dan kategori filter (catatan: filter aktif **tidak** dipersistensi, hanya data tugas).

### Alur Logika (Save)

```
SETIAP setelah mutasi (add/delete/toggle):
  storage.save(tasks)

storage.save(tasks):
  IF file.parent != null THEN Files.createDirectories(file.parent)
  json ← Gson(prettyPrinting).toJson(tasks, ArrayList<Task>)
  Files.writeString(file, json, UTF_8)
```

### Alur Logika (Load on Startup)

```
ON Main.start():
  storage   ← new JsonStorage()                           // path "./taskflow_data.json"
  manager   ← new TaskManager(storage)
       └─ tasks ← new ArrayList(storage.load())

storage.load():
  IF NOT exists(file) THEN return empty list
  json ← Files.readString(file, UTF_8)
  IF isBlank(json) THEN return empty list
  TRY return gson.fromJson(json, ArrayList<Task>)
  CATCH IOException → log + return empty list
```

### Kelas & Metode Terlibat

| Kelas | Metode |
|---|---|
| `Main` | `start(Stage)` |
| `persistence.JsonStorage` | constructor `JsonStorage()`, `JsonStorage(Path)`, `load()`, `save(List<Task>)`, `getFile()` |
| `manager.TaskManager` | constructor `TaskManager(JsonStorage)` (memanggil `storage.load()`) |

### Edge Case yang Ditangani

- **Berkas belum ada** (run pertama kali) → `load()` mengembalikan list kosong, tanpa exception.
- **Berkas ada tapi isi kosong/whitespace** → list kosong dikembalikan.
- **`IOException` saat baca/tulis** → ditangkap, dicetak ke `System.err`, aplikasi tetap berjalan.
- **Direktori induk tidak ada** → `Files.createDirectories(...)` akan membuatnya saat save.
- Format JSON ditulis **pretty-printed** sehingga dapat diaudit pengguna jika perlu.

<img width="450" height="365" alt="feature-persistence" src="https://github.com/user-attachments/assets/eb3cc9cc-17bb-4fdc-8496-e6f295055916"/>

---

## Fitur Tambahan / Pendukung

| Fitur | Status | Lokasi |
|---|---|---|
| **Empty state** ketika daftar/ filter kosong | Terimplementasi | `view.EmptyStateView` |
| **Tampilan kartu hover** dengan shadow + reveal action icons | Terimplementasi | `taskflow.css` (`.tf-task-card:hover`, `.tf-task-actions`) |
| **Tutup modal via ESC / klik backdrop** | Terimplementasi | `view.AddTaskModal` |
| **Kategori dot di sidebar** dengan warna semantik | Terimplementasi | `view.SidebarView.CAT_DOT_COLOR` |
| **Tombol archive** (ikon di kartu) | **Partially implemented** — ikon ada namun handler kosong (placeholder, di luar scope) | `view.TaskCardView` |
| **Edit tugas** | Tidak diimplementasi | — |
