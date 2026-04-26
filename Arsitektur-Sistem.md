TaskFlow mengikuti pola **Model–View–Controller (MVC)** dengan tambahan lapisan **Persistence** untuk memisahkan urusan penyimpanan dari logika domain. Setiap paket Java memiliki tanggung jawab tunggal yang jelas.

---

## Diagram Arsitektur (ASCII)

```
                ┌──────────────────────────────────────────┐
                │                  Main.java               │
                │   (entry point — bootstraps semua layer) │
                └──────────────────┬───────────────────────┘
                                   │ instantiates
                ┌──────────────────┴───────────────────────┐
                │                                          │
                ▼                                          ▼
   ┌────────────────────────┐                 ┌────────────────────────┐
   │   persistence/         │                 │     view/  (JavaFX)    │
   │   JsonStorage          │                 │ ┌──────────────────┐   │
   │   (Gson, file I/O)     │                 │ │ MainView         │   │
   └──────────┬─────────────┘                 │ │  ├─ SidebarView  │   │
              │                               │ │  └─ TaskListView │   │
              │ load()/save()                 │ │       ├─ TaskCardView│
              ▼                               │ │       └─ EmptyStateView│
   ┌────────────────────────┐                 │ │ AddTaskModal     │   │
   │   manager/             │◄────────────────┤ └──────────────────┘   │
   │   TaskManager          │   getVisible()  └────────────┬───────────┘
   │   (CRUD + progress)    │   addTask()                  │
   └──────────┬─────────────┘   toggleComplete()           │
              │                                            │
              │ owns                                       │
              ▼                                            │
   ┌────────────────────────┐                              │
   │   model/               │                              │
   │   Task, Category,      │                              │
   │   Priority             │                              │
   └────────────────────────┘                              │
                                                           │
                            ┌──────────────────────────────┴────────┐
                            │       controller/                     │
                            │       TaskController                  │
                            │  (mediator: View ↔ Manager,           │
                            │   menyimpan activeCategory,           │
                            │   memicu RefreshListener pada views)  │
                            └───────────────────────────────────────┘
```

Aliran utama: **View → Controller → Manager → (Model) + Persistence**, dengan event refresh dipancarkan kembali ke seluruh View yang terdaftar sebagai listener.

---

## Tanggung Jawab Lapisan

| Lapisan | Paket | Tanggung Jawab Utama | Yang Tidak Boleh Dilakukan |
|---|---|---|---|
| **Model** | `com.taskflow.model` | Mendefinisikan entitas domain (`Task`) dan enum (`Category`, `Priority`). Validasi data pada level field (mis. judul tidak boleh kosong). | Mengakses storage, JavaFX, atau sistem berkas. Tidak mengetahui controller atau view. |
| **Persistence** | `com.taskflow.persistence` | Membaca/menulis daftar `Task` ke berkas JSON menggunakan Gson. | Memutuskan logika bisnis (mis. validasi atau filter). |
| **Manager (Service)** | `com.taskflow.manager` | Memegang daftar tugas in-memory; menyediakan API CRUD; menghitung progres; memanggil persistence pada setiap mutasi. | Mereferensikan kelas JavaFX. Tidak menyimpan state UI seperti `activeCategory`. |
| **Controller** | `com.taskflow.controller` | Menjadi jembatan tipis antara View dan Manager. Menyimpan state UI ringan (kategori aktif). Menyebarkan event `RefreshListener` setelah mutasi. | Memuat berkas atau melakukan I/O langsung. Tidak menyimpan referensi ke node JavaFX tertentu. |
| **View** | `com.taskflow.view` | Render JavaFX `Scene`/`Node`; menangkap input pengguna; mendaftarkan diri sebagai `RefreshListener`. | Memodifikasi `tasks` secara langsung. Selalu memanggil controller. |

---

## Walkthrough Aliran Data: Aksi "Add Task"

Berikut langkah-langkah aktual yang dilewati ketika pengguna menambahkan tugas baru. Nama kelas dan metode di bawah ini diambil **persis** dari kode sumber.

1. **User mengklik tombol `+ Add task`** di header `MainView`.
   - Handler: `MainView.openAddModal()` membuat instance `AddTaskModal` dengan `getScene().getWindow()` sebagai owner, lalu memanggil `modal.showAndWait()`.

2. **`AddTaskModal` ditampilkan**.
   - Tombol "Add task" di-disable melalui `Bindings.createBooleanBinding(...)` selama `titleInput.getText()` kosong/whitespace.
   - User memilih kategori → handler chip mengeset `selectedCategory` dan memanggil `rerenderChips(...)`.
   - User memilih prioritas → cara yang sama untuk `selectedPriority`.

3. **User menekan tombol "Add task" di modal**.
   - Handler memanggil `controller.addTask(t, selectedCategory, selectedPriority, deadlineString)`.

4. **`TaskController.addTask(...)`** membuat objek baru:
   ```java
   manager.addTask(new Task(title, category, priority, deadline));
   fireRefresh();
   ```

5. **`TaskManager.addTask(Task task)`**:
   - Validasi `task != null` dan `task.getTitle()` tidak blank (lemparan `IllegalArgumentException` jika gagal).
   - `tasks.add(task)` menambahkan ke `ArrayList<Task>` in-memory.
   - `storage.save(tasks)` mengubah daftar menjadi JSON (pretty-printed) dan menulis ke `taskflow_data.json` melalui `Files.writeString(...)`.

6. **`fireRefresh()`** di `TaskController` memanggil `onTasksChanged()` pada setiap `RefreshListener` yang terdaftar:
   - `MainView.refreshHeader()` → memperbarui label "All tasks / X open • Y done".
   - `SidebarView.refresh()` → membangun ulang daftar kategori dan progress bar.
   - `TaskListView.refresh()` → membangun ulang `TaskCardView` untuk setiap tugas hasil `controller.getVisibleTasks()`.

7. **Modal ditutup** (`stage.close()`), kontrol kembali ke MainView yang sudah ter-render ulang.

Pola yang sama berlaku untuk `deleteTask()` dan `toggleComplete()` — perbedaannya hanya pada metode `TaskManager` yang dipanggil. Persistensi selalu otomatis di akhir setiap mutasi.

---

## Dependency Graph

Berikut graf dependensi antar paket berdasarkan `import` aktual di kode:

```
Main.java
  ├── controller.TaskController
  ├── manager.TaskManager
  ├── persistence.JsonStorage
  └── view.MainView

view.MainView
  ├── controller.TaskController
  ├── model.Category
  └── view.{SidebarView, TaskListView, AddTaskModal}

view.SidebarView
  ├── controller.TaskController
  └── model.Category

view.TaskListView
  ├── controller.TaskController
  ├── model.Task
  └── view.{EmptyStateView, TaskCardView}

view.TaskCardView
  ├── controller.TaskController
  └── model.{Task, Category, Priority}

view.AddTaskModal
  ├── controller.TaskController
  └── model.{Category, Priority}

view.EmptyStateView
  └── (no project deps; murni JavaFX)

controller.TaskController
  ├── manager.TaskManager
  └── model.{Category, Priority, Task}

manager.TaskManager
  ├── model.{Category, Task}
  └── persistence.JsonStorage

persistence.JsonStorage
  ├── com.google.gson.Gson
  └── model.Task

model.Task
  └── (no project deps; java.util.UUID, java.time.LocalDateTime)
```

**Aturan ketat yang dijaga:** dependensi hanya mengalir ke atas/ke samping; **tidak ada lapisan bawah yang mengimpor lapisan atas** (mis. `model` tidak pernah `import` dari `view` atau `controller`).

---

## Keputusan Teknologi

| Pilihan | Alternatif yang Dipertimbangkan | Alasan Memilih |
|---|---|---|
| **JavaFX** untuk UI | Java Swing | Styling via CSS (cocok untuk design system tokens), API scene-graph modern, hot-styling, dukungan resmi `javafx-maven-plugin`. Swing dianggap lebih sulit di-styling konsisten. |
| **JSON file** untuk persistensi | SQLite (JDBC) | Lebih sederhana, tanpa driver tambahan, dapat dibaca manusia, dan cukup untuk skala personal (puluhan-ratusan tugas). Migrasi ke SQLite di masa depan hanya memerlukan perubahan pada paket `persistence`. |
| **Gson** untuk serialisasi | Jackson, manual parsing | API sangat ringkas (`gson.toJson(list)` dan `gson.fromJson(json, TYPE)`); footprint kecil; reflektif sehingga tidak butuh anotasi pada model. |
| **Maven** sebagai build tool | Gradle | Ekosistem `javafx-maven-plugin` matang; `pom.xml` deklaratif yang mudah dibaca pemula; sudah umum di kelas pemrograman Java. |
| **Pola MVC murni** dengan tambahan service `TaskManager` | MVVM, MVP | MVC masih ajaran inti dalam mata kuliah RPL; pemisahan `Manager` vs `Controller` mempermudah testing logika tanpa UI. |
| **Pola RefreshListener** | JavaFX `Property`/`ObservableList` binding | Pola listener eksplisit lebih mudah dipahami pemula dan tidak mengikat View ke struktur internal Manager. |
| **Inter font (fallback `Segoe UI`/`system-ui`)** | Font kustom embedded | Mengurangi ukuran build; konsisten dengan design system; fallback bekerja di semua sistem operasi. |
