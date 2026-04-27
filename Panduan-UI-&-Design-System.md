Dokumen ini menjelaskan filosofi desain, palet warna, tipografi, komponen, dan aturan interaksi yang digunakan di TaskFlow. Seluruh nilai berikut adalah **token aktual** yang didefinisikan di [taskflow.css](https://github.com/AzizHanafi/TaskFlow-Manager/blob/main/taskflow/src/main/resources/taskflow.css) dan dipakai oleh kelas-kelas di paket `view/`.

---

## Filosofi Desain

TaskFlow menerapkan prinsip **"calm software"** yang terinspirasi dari Notion dan Linear:

- **Minimalis dan fungsional** tidak ada gradien, tekstur, atau dekorasi yang tidak perlu.
- **Whitespace adalah elemen desain** spasi yang lega membantu fokus pengguna.
- **Warna hanya muncul ketika berarti** hijau hanya untuk status selesai, warna kategori hanya pada badge.
- **Tipografi netral** Inter, sans-serif modern, dengan fallback `Segoe UI` / `system-ui`.
- **Animasi halus** transisi 150 ms untuk hover dan state changes; tidak ada bouncing.
- **Konsistensi melalui token** setiap warna, spasi, dan radius menggunakan token yang dapat diubah serentak.

---

## Layout Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│ ┌─────── Sidebar (220 px) ────────┐ ┌── Content area (fluid) ─────┐ │
│ │                                  │ │                              │ │
│ │  [logo] TaskFlow                 │ │  All tasks         [+ Add]   │ │
│ │  ────────────────────────────    │ │  3 open • 2 done             │ │
│ │  CATEGORIES                      │ │                              │ │
│ │  ☰ All tasks                  3  │ │  ┌─ TaskCard ─────────────┐ │ │
│ │  • Kuliah                     2  │ │  │ [✓] judul ...          │ │ │
│ │  • Kerja                      1  │ │  │   [Kuliah] • Due Apr30 │ │ │
│ │  • Pribadi                       │ │  └────────────────────────┘ │ │
│ │  • Lainnya                       │ │  ┌─ TaskCard ─────────────┐ │ │
│ │                                  │ │  │ ...                    │ │ │
│ │  ────────────────────────────    │ │  └────────────────────────┘ │ │
│ │  Progress       2 / 5 done       │ │                              │ │
│ │  ████████░░░░░░░░░░░             │ │                              │ │
│ └──────────────────────────────────┘ └──────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────┘
```

| Area | Ukuran | Komponen JavaFX |
|---|---|---|
| Window default | 1000 × 680, min 820 × 540 | `Stage` + `Scene` di `Main.java` |
| Sidebar | Lebar tetap **220 px** | `view.SidebarView` (`VBox`) |
| Sidebar header | Padding 24/20/20/20, border bawah | `.tf-sidebar-header` |
| Content area | Fluid (mengisi sisa) | `view.MainView` (`BorderPane.center`) |
| Content padding | 24 atas/bawah, 32 kiri/kanan | `.tf-content` |
| Modal Add Task | Card 440 px lebar, di tengah backdrop | `view.AddTaskModal` (`Stage` transparan) |

---

## Palet Warna (Token Aktual)

| Token (CSS var) | Hex | Penggunaan di UI |
|---|---|---|
| `-tf-bg-base` | `#FAFAFA` | Latar utama window, sidebar, dan scrollpane |
| `-tf-bg-surface` | `#FFFFFF` | Latar kartu tugas, modal, input field |
| `-tf-bg-subtle` | `#F4F4F5` | Latar item sidebar pada hover/active, chip default |
| `-tf-bg-active` | `#E4E4E7` | Latar tombol secondary saat hover |
| `-tf-border` | `#E4E4E7` | Border 1 px universal (kartu, divider sidebar, input) |
| `-tf-border-strong` | `#D4D4D8` | Border checkbox kosong |
| `-tf-fg-primary` | `#18181B` | Teks utama (judul kartu, label sidebar aktif), latar tombol primary |
| `-tf-fg-secondary` | `#71717A` | Label sidebar non-aktif, label form, teks tombol secondary |
| `-tf-fg-tertiary` | `#A1A1AA` | Counter sidebar, deadline, prompt input |
| `-tf-fg-disabled` | `#D4D4D8` | Teks tombol disabled, ikon empty state |
| `-tf-accent` | `#4ADE80` | **Hijau** — checkbox terisi, progress bar, logo mark |
| `-tf-accent-muted` | `#DCFCE7` | Latar badge "Done" |
| `-tf-accent-fg` | `#16A34A` | Teks pada badge "Done" |
| Priority HIGH | `#F87171` (dot), `#FEE2E2` (chip aktif) | Dot di kartu, chip prioritas pilih |
| Priority MEDIUM | `#FBBF24` / `#FEF3C7` | Sda |
| Priority LOW | `#A1A1AA` / `#F4F4F5` | Sda |
| Cat KULIAH | `#2563EB` text on `#EFF6FF` | Badge kartu, chip modal, dot sidebar (`#93C5FD`) |
| Cat KERJA | `#7C3AED` on `#F5F3FF` | Sda (dot sidebar `#C4B5FD`) |
| Cat PRIBADI | `#E11D48` on `#FFF1F2` | Sda (dot sidebar `#FCA5A5`) |
| Cat LAINNYA | `#71717A` on `#F4F4F5` | Sda (dot sidebar `#A1A1AA`) |

---

## Skala Tipografi

Font utama: **Inter** (fallback: `"Segoe UI", system-ui, -apple-system, sans-serif`).

| Elemen | Selector CSS | Size | Weight |
|---|---|---|---|
| Page title (mis. "All tasks") | `.tf-content-title` | 24 px | 700 (bold) |
| Modal title | `.tf-modal-title` | 16 px | 600 |
| Section heading (sidebar) | `.tf-sidebar-section-label` | 10 px | 600 (uppercase) |
| Sidebar item label | `.tf-sidebar-item-label` | 13 px | 400 (500 jika aktif) |
| Body / task title | `.tf-task-title` | 14 px | 500 |
| Empty state title | `.tf-empty-state-title` | 15 px | 600 |
| Form field label | `.tf-field-label` | 12 px | 500 |
| Badge / pill | `.tf-badge`, `.tf-chip` | 11–12 px | 500 |
| Caption (deadline, count) | `.tf-task-deadline`, `.tf-progress-count` | 11 px | 400 |
| Button primary | `.tf-btn-primary` | 13 px | 500 |

Aturan tambahan:
- **Sentence case** untuk semua teks UI (sesuai design system).
- Tidak ada ALL CAPS kecuali label kategori sidebar (`CATEGORIES`) yang menggunakan tracking lebar.
- Tidak ada emoji sebagai elemen branding.

---

## Katalog Komponen

### TaskCard

Selector: `.tf-task-card`. Diimplementasikan oleh `view.TaskCardView` (extends `HBox`).

| State | Ciri Visual |
|---|---|
| **Default** | Latar `#FFFFFF`, border 1 px `#E4E4E7`, radius 8 px, padding 11/16, opacity 1, tanpa shadow. |
| **Hover** | `dropshadow gaussian rgba(0,0,0,0.08)` muncul; ikon aksi (trash + archive) memudar masuk dari opacity 0 → 1. |
| **Done** | Class tambahan `.done` → opacity 0.6, judul mendapat strikethrough dan warna `#A1A1AA`, badge `Done` muncul di baris meta. |

Struktur internal kartu:

```
[Checkbox]  [VBox: title + meta(badge, dot, deadline?, doneBadge?)]   [HBox actions: trash, archive]
```

### Checkbox (custom button)

Selector: `.tf-checkbox`. Bukan `CheckBox` JavaFX bawaan — tetapi sebuah `Button` custom agar gaya dapat diatur penuh.

| State | Ukuran | Border | Background | Text |
|---|---|---|---|---|
| Unchecked | 18 × 18, radius 4 | 1.5 px `#D4D4D8` | transparent | (kosong) |
| Checked | sama | 1.5 px `#4ADE80` | `#4ADE80` | `"✓"` putih, font-size 11 px bold |

Transisi warna mengikuti default JavaFX (instant).

### Category Badge

Selector: `.tf-badge` + modifier `.cat-kuliah` / `.cat-kerja` / `.cat-pribadi` / `.cat-lainnya` / `.done-badge`.

| Variant | Bg | Text |
|---|---|---|
| Kuliah | `#EFF6FF` | `#2563EB` |
| Kerja | `#F5F3FF` | `#7C3AED` |
| Pribadi | `#FFF1F2` | `#E11D48` |
| Lainnya | `#F4F4F5` | `#71717A` |
| Done | `#DCFCE7` | `#16A34A` |

Bentuk: **pill** (`-fx-background-radius: 999`), padding `1 8 1 8`, font 11 px / 500.

### Priority Dot

Selector: `.tf-priority-dot` + modifier `.high` / `.medium` / `.low`. `Region` 6 × 6 px dengan radius 999.

| Priority | Warna |
|---|---|
| HIGH | `#F87171` |
| MEDIUM | `#FBBF24` |
| LOW | `#A1A1AA` |

### Progress Bar

Selector: `.tf-progress-bar`. JavaFX `ProgressBar` dengan custom skin:

- Tinggi 5 px (`pref/min/max-height: 5`).
- Track: `#F4F4F5`, radius 999.
- Bar: `#4ADE80`, radius 999.
- Nilai dari `controller.getCompletedCount() / controller.getTotalCount()` (0 saat total = 0).

### AddTaskModal

Diimplementasikan oleh `view.AddTaskModal` (membuat `Stage` baru bertema `StageStyle.TRANSPARENT`).

| Field | Komponen | State |
|---|---|---|
| Task title | `TextField` `.tf-text-field` | Border fokus berubah ke `#18181B` saat aktif. |
| Category | `HBox` of `Button` `.tf-chip.cat-*` | Chip aktif menampilkan latar dan teks sesuai warna kategori, plus border sub-tone. |
| Priority | `HBox` of `Button` `.tf-chip.pri-*` | Sda. |
| Deadline | `TextField` `.tf-text-field` | Opsional. |
| Cancel | `Button` `.tf-btn-secondary` | Latar `#F4F4F5`. |
| Add task | `Button` `.tf-btn-primary` | **Disabled** (`#E4E4E7` + teks `#A1A1AA`) selama judul kosong; aktif (`#18181B`) ketika judul diisi. |

Backdrop: `StackPane` dengan `-fx-background-color: rgba(0,0,0,0.3)`. Klik di backdrop atau tekan **ESC** menutup modal.

### Sidebar

Diimplementasikan oleh `view.SidebarView`.

| Bagian | Konten |
|---|---|
| Header | Logo (kotak `#18181B` 26×26 dengan tanda centang hijau) + teks "TaskFlow" (14 px / 600). |
| Section label | Teks `CATEGORIES`, 10 px / 600 / uppercase. |
| Item list | "All tasks" + 4 kategori. Active: latar `#F4F4F5`, label dipertebal & berwarna primary. |
| Counter | Angka kecil di kanan jika tugas terbuka > 0; tersembunyi jika 0. |
| Progress block | Border atas 1 px; baris label + count, kemudian progress bar. |

### Empty State

Diimplementasikan oleh `view.EmptyStateView`. Tampil saat `controller.getVisibleTasks()` kosong.

Konten: glyph (`☰`, 36 px) → judul "No tasks here" → subjudul "Add a task to get started." → tombol `+ Add task` (primary).

---

## Aturan Spacing (4 px base unit)

| Token | Nilai | Penggunaan |
|---|---|---|
| `space-1` | 4 px | Jarak terkecil antar elemen mikro |
| `space-2` | 8 px | Gap default antar item; spacing chip |
| `space-3` | 12 px | Gap antar elemen di kartu |
| `space-4` | 16 px | Padding kartu, gap section |
| `space-5` | 20 px | Padding sidebar internal |
| `space-6` | 24 px | Section gap utama, padding modal |
| `space-8` | 32 px | Padding kiri/kanan content area |
| `space-12` | 48 px | Padding besar pada empty state |
| `space-16` | 64 px | Padding atas/bawah empty state |

---

## State Interaksi

| Komponen | Default | Hover | Active / Pressed | Disabled |
|---|---|---|---|---|
| Tombol primary (`+ Add task`) | bg `#18181B`, text putih | bg `#27272A` | (default JavaFX) | bg `#E4E4E7`, text `#A1A1AA` |
| Tombol secondary (Cancel) | bg `#F4F4F5`, text `#71717A` | bg `#E4E4E7` | — | — |
| Icon button (trash, archive, close) | bg transparent, ikon `#A1A1AA` | bg `#F4F4F5`, ikon `#71717A`. Variant `.danger`: bg `#FEE2E2`, ikon `#F87171` | — | — |
| Sidebar item | bg transparent, label `#71717A` | bg `#F4F4F5` | bg `#F4F4F5` (active) + label `#18181B` bold | — |
| TaskCard | shadow off | shadow muncul, action icons fade in | — | (state `done` → opacity 0.6) |
| TextField | border `#E4E4E7` | — | border `#18181B` saat focus | — |
| Chip | bg `#F4F4F5`, text `#71717A` | bg `#E4E4E7` | bg & text mengikuti warna kategori/prioritas (lihat selector `.active`) | — |

Transisi: efek hover (shadow) menggunakan `dropshadow` JavaFX yang ditampilkan/disembunyikan via pseudo-class CSS, bukan animasi eksplisit; ini menghasilkan transisi yang ringan dan native.
