Dokumen ini ditujukan bagi pengembang yang akan membaca, memodifikasi, atau memperluas TaskFlow. Seluruh tanda tangan metode di bawah ini diambil **persis** dari kode sumber.

---

## Prasyarat

| Alat | Versi Minimal | Catatan |
|---|---|---|
| **JDK** | 17 | Konfigurasi `maven.compiler.source/target = 17`. JDK 21 (Eclipse Temurin) telah diuji. |
| **Apache Maven** | 3.9+ | Diperlukan untuk membangun, mengunduh dependensi, dan menjalankan `javafx:run`. |
| **IDE** (opsional) | IntelliJ IDEA Community / Eclipse / VS Code (Extension Pack for Java) | IntelliJ direkomendasikan karena auto-impor JavaFX & Maven sangat mulus. |
| **Internet** | Untuk unduhan dependensi pertama kali | Setelah cache Maven terisi, aplikasi bisa dibangun offline. |

---

## Setup Instructions

```bash
# 1. (Jika belum) clone repo
git clone <repo-url>
cd Task-Manager/taskflow

# 2. Pastikan JAVA_HOME mengarah ke JDK 17+
java -version
mvn -v

# 3. Compile (mengunduh dependensi pertama kali)
mvn -q compile

# 4. Jalankan aplikasi
mvn javafx:run
```

> **Catatan Windows:** Jika `JAVA_HOME` mengandung newline atau karakter tidak valid, Maven akan menampilkan pesan _"JAVA_HOME environment variable is not defined correctly"._ Atur variabel sistem ke path JDK tanpa baris baru, mis. `C:\Users\<user>\AppData\Local\Programs\Eclipse Adoptium\jdk-21.0.10.7-hotspot`.

---

## Struktur Paket

| Paket | Tujuan |
|---|---|
| `com.taskflow` | Hanya berisi `Main.java` — entry point JavaFX yang merangkai semua lapisan dan menampilkan window utama. |
| `com.taskflow.model` | Entitas domain murni: `Task`, dan dua enum `Category` & `Priority`. Tidak bergantung pada lapisan lain. |
| `com.taskflow.persistence` | `JsonStorage` — bertanggung jawab atas baca/tulis berkas JSON melalui Gson. |
| `com.taskflow.manager` | `TaskManager` — sumber kebenaran tunggal untuk daftar tugas in-memory; menyediakan API CRUD dan agregasi (count, progress). |
| `com.taskflow.controller` | `TaskController` — mediator tipis antara View dan Manager; menyimpan state UI ringan (`activeCategory`) dan memancarkan event refresh. |
| `com.taskflow.view` | Seluruh kelas UI JavaFX: `MainView`, `SidebarView`, `TaskListView`, `TaskCardView`, `EmptyStateView`, `AddTaskModal`. |

---

## Referensi Kelas Kunci

Bagian ini hanya menampilkan API publik yang digunakan oleh paket lain. Semua signatur berasal dari kode sumber.

### `com.taskflow.model.Task`

**Tujuan:** Entitas tugas dengan validasi judul.

```java
public Task();                                                          // dipakai Gson
public Task(String title, Category category, Priority priority, String deadline);

public String   getId();                public void setId(String id);
public String   getTitle();             public void setTitle(String title);   // throws IllegalArgumentException jika blank
public Category getCategory();          public void setCategory(Category category);
public Priority getPriority();          public void setPriority(Priority priority);
public String   getDeadline();          public void setDeadline(String deadline);
public boolean  isCompleted();          public void setCompleted(boolean completed);
public String   getCreatedAt();         public void setCreatedAt(String createdAt);
```

### `com.taskflow.model.Category` & `com.taskflow.model.Priority`

```java
public enum Category { KULIAH("Kuliah"), KERJA("Kerja"), PRIBADI("Pribadi"), LAINNYA("Lainnya"); 
    public String getLabel(); }

public enum Priority { HIGH("High"), MEDIUM("Medium"), LOW("Low");
    public String getLabel(); }
```

### `com.taskflow.persistence.JsonStorage`

**Tujuan:** Membaca/menulis daftar `Task` ke berkas JSON menggunakan Gson.

```java
public JsonStorage();                       // path default ./taskflow_data.json
public JsonStorage(java.nio.file.Path file);

public java.util.List<Task> load();         // empty list jika berkas hilang/blank/IOException
public void save(java.util.List<Task> tasks);  // pretty-printed JSON, UTF-8, otomatis buat parent dir
public java.nio.file.Path getFile();
```

### `com.taskflow.manager.TaskManager`

**Tujuan:** Sumber tunggal kebenaran untuk daftar tugas; semua mutasi otomatis disimpan ke storage.

```java
public TaskManager(JsonStorage storage);     // memuat tasks dari storage saat instansiasi

public void addTask(Task task);              // validasi non-null & title non-blank, lalu simpan
public void deleteTask(String id);           // no-op jika id null atau tidak ditemukan
public void toggleComplete(String id);       // membalik isCompleted dan simpan

public java.util.List<Task> getAll();        // unmodifiable view
public java.util.List<Task> getByCategory(Category cat);  // null = semua

public int getTotalCount();
public int getCompletedCount();
public int getProgressPercent();             // (completed*100/total), 0 jika total=0
public int getOpenCountByCategory(Category cat);  // null = total open
```

### `com.taskflow.controller.TaskController`

**Tujuan:** Mediator tipis antara View dan Manager.

```java
public interface RefreshListener { void onTasksChanged(); }

public TaskController(TaskManager manager);

public void addRefreshListener(RefreshListener listener);

public Category getActiveCategory();
public void     setActiveCategory(Category category);   // memicu fireRefresh()

public void addTask(String title, Category category, Priority priority, String deadline);
public void deleteTask(String id);
public void toggleComplete(String id);

public java.util.List<Task> getVisibleTasks();    // = manager.getByCategory(activeCategory)
public int getTotalCount();
public int getCompletedCount();
public int getProgressPercent();
public int getOpenCountByCategory(Category cat);
public int getTotalOpenCount();                   // = getOpenCountByCategory(null)
```

### `com.taskflow.view.MainView` (extends `BorderPane`)

```java
public MainView(TaskController controller);
// (private) void refreshHeader();
// (private) void openAddModal();
```

### `com.taskflow.view.SidebarView` (extends `VBox`)

```java
public SidebarView(TaskController controller);
// (private) void refresh();
```

### `com.taskflow.view.TaskListView` (extends `StackPane`)

```java
public TaskListView(TaskController controller, Runnable onAddRequested);
// (private) void refresh();
```

### `com.taskflow.view.TaskCardView` (extends `HBox`)

```java
public TaskCardView(Task task, TaskController controller);
// (private) void confirmAndDelete(Task task, TaskController controller);
```

### `com.taskflow.view.EmptyStateView` (extends `VBox`)

```java
public EmptyStateView(Runnable onAdd);
```

### `com.taskflow.view.AddTaskModal`

```java
public AddTaskModal(TaskController controller, Window owner);
public void showAndWait();
```

### `com.taskflow.Main` (extends `javafx.application.Application`)

```java
public static void main(String[] args);
public void start(Stage stage);   // bootstraps JsonStorage → TaskManager → TaskController → MainView
```

---

## Menambahkan Fitur Baru — Langkah demi Langkah

Misalnya Anda ingin menambahkan fitur **"Edit Task"**. Urutan file yang perlu disentuh:

1. **`model/Task.java`** — pastikan setter yang relevan sudah ada (sudah ada untuk semua field).
2. **`manager/TaskManager.java`** — tambahkan metode `updateTask(String id, ...)` yang memperbarui field berdasarkan id, lalu memanggil `storage.save(tasks)`.
3. **`controller/TaskController.java`** — tambahkan `updateTask(...)` yang memanggil `manager.updateTask(...)` dan `fireRefresh()`.
4. **`view/AddTaskModal.java`** — buat overload constructor yang menerima `Task existing` untuk meng-prefill field. Ubah judul modal menjadi "Edit task".
5. **`view/TaskCardView.java`** — tambah ikon edit (mis. di sebelah trash) yang membuka modal dengan tugas terkait.
6. **CSS** — biasanya tidak perlu perubahan besar; gunakan kelas yang sama (`.tf-icon-btn`).
7. **Pengujian manual** — verifikasi semua skenario di [07-testing.md](07-testing.md) tetap lulus.

Pola ini berlaku umum: **ubah dari bawah ke atas** (model → manager → controller → view).

---

## Menambahkan Kategori Baru

Misal Anda ingin menambahkan kategori `OLAHRAGA`:

1. **`model/Category.java`** — tambahkan konstanta:
   ```java
   OLAHRAGA("Olahraga"),
   ```
2. **`view/SidebarView.java`** — tambahkan entri di `CAT_DOT_COLOR`:
   ```java
   CAT_DOT_COLOR.put(Category.OLAHRAGA, "#86EFAC"); // contoh hijau muda
   ```
3. **`view/TaskCardView.java`** — tambahkan case di `switch` `categoryClass`:
   ```java
   case OLAHRAGA -> "cat-olahraga";
   ```
4. **`view/AddTaskModal.java`** — tambahkan case serupa di `categoryChipClass`.
5. **`src/main/resources/taskflow.css`** — tambahkan dua selector:
   ```css
   .tf-badge.cat-olahraga         { -fx-background-color: #DCFCE7; -fx-text-fill: #16A34A; }
   .tf-chip.cat-olahraga.active   { -fx-background-color: #DCFCE7; -fx-text-fill: #16A34A; -fx-border-color: rgba(22,163,74,0.27); }
   ```
6. **Tidak perlu perubahan storage** — Gson otomatis menangani konstanta enum baru.

---

## Konvensi Kode

| Aspek | Konvensi |
|---|---|
| **Penamaan paket** | huruf kecil semua: `com.taskflow.<lapisan>`. |
| **Penamaan kelas** | `PascalCase` (mis. `TaskManager`); kelas view berakhiran `View` atau `Modal`. |
| **Penamaan metode/field** | `camelCase`. Boolean dimulai dengan `is*` (mis. `isCompleted`). |
| **Konstanta** | `UPPER_SNAKE_CASE` (mis. `DEFAULT_FILE`, `TASK_LIST_TYPE`). |
| **Javadoc** | Wajib pada metode publik di `TaskManager` dan `JsonStorage`. Dianjurkan pada kelas view. |
| **Komentar inline** | Hanya saat alasan (WHY) tidak terbaca dari nama. Hindari menjelaskan apa (WHAT). |
| **Import** | Selalu eksplisit; tidak menggunakan wildcard. |
| **Switch expression** | Java 17 style (`switch (x) { case A -> ...; }`) digunakan di `TaskCardView` & `AddTaskModal`. |
| **Validasi** | Berasal dari setter atau metode mutator; lemparkan `IllegalArgumentException` dengan pesan yang jelas. |

---

## Bagaimana Persistensi Bekerja (Lifecycle)

```
                 Run aplikasi
                      │
                      ▼
      Main.start(Stage)
                      │
                      ▼
   new JsonStorage()          ── default path: ./taskflow_data.json
                      │
                      ▼
   new TaskManager(storage)
        │
        └─► storage.load()
              │
              ├─ file tidak ada     → return new ArrayList<>()
              ├─ isi blank          → return new ArrayList<>()
              ├─ IOException        → log to stderr, return empty list
              └─ valid JSON         → Gson.fromJson(json, ArrayList<Task>)
        │
        ▼
   tasks (ArrayList<Task> in-memory)
```

Setiap kali `addTask`, `deleteTask`, atau `toggleComplete` dipanggil di `TaskManager`:

```
    mutate tasks
          │
          ▼
    storage.save(tasks)
          │
          ├─ Files.createDirectories(file.parent)   // jika ada parent
          ├─ json = gson.toJson(tasks, ArrayList<Task>)   // pretty-printed
          └─ Files.writeString(file, json, UTF_8)
```

Karena `save` selalu mengoverwrite seluruh berkas, tidak ada keadaan parsial pada disk. Trade-off-nya: untuk dataset sangat besar (ribuan tugas) penulisan berulang dapat menjadi lambat — namun dalam skala personal hal ini tidak signifikan.

Lokasi berkas dapat di-override dengan `new JsonStorage(Path)` (berguna untuk unit test).
