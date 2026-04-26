Halaman ini mencatat seluruh pustaka, dokumentasi resmi, dan inspirasi desain yang dirujuk selama pengembangan TaskFlow. Format mengikuti gaya APA edisi 7.

---

## Referensi Akademik & Dokumentasi Resmi

1. Oracle. (2024). *Java® Platform, Standard Edition & Java Development Kit Version 17 API Specification*. Oracle Corporation. https://docs.oracle.com/en/java/javase/17/docs/api/
2. Oracle. (2024). *The Java® Language Specification, Java SE 17 Edition*. Oracle Corporation. https://docs.oracle.com/javase/specs/jls/se17/html/index.html
3. OpenJFX. (2024). *JavaFX 21 API Documentation*. The OpenJFX Project. https://openjfx.io/javadoc/21/
4. OpenJFX. (2024). *JavaFX CSS Reference Guide*. The OpenJFX Project. https://openjfx.io/javadoc/21/javafx.graphics/javafx/scene/doc-files/cssref.html
5. Google. (2024). *Gson User Guide*. Google LLC. https://github.com/google/gson/blob/main/UserGuide.md
6. Apache Software Foundation. (2024). *Apache Maven 3.9 Documentation*. The Apache Software Foundation. https://maven.apache.org/guides/index.html
7. Reenskaug, T., & Coplien, J. O. (2009). *The DCI Architecture: A New Vision of Object-Oriented Programming*. Artima Developer. _(Pembanding historis untuk pola MVC.)_
8. Krasner, G. E., & Pope, S. T. (1988). A Cookbook for Using the Model-View-Controller User Interface Paradigm in Smalltalk-80. *Journal of Object-Oriented Programming, 1*(3), 26–49.
9. Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley. _(Rujukan pola Observer dan MVC.)_
10. Bloch, J. (2017). *Effective Java* (3rd ed.). Addison-Wesley Professional. _(Rujukan praktik penulisan kode Java idiomatis: builder, validasi, immutability.)_
11. Sommerville, I. (2016). *Software Engineering* (10th ed.). Pearson. _(Rujukan metodologi pengembangan iteratif & dokumentasi.)_
12. Pressman, R. S., & Maxim, B. R. (2020). *Software Engineering: A Practitioner's Approach* (9th ed.). McGraw-Hill Education. _(Buku ajar mata kuliah RPL — referensi siklus hidup perangkat lunak.)_

> Lengkapi nomor 11–12 dengan **buku ajar yang benar-benar dipakai** di kelas Anda; ganti judul/penulis bila berbeda.

---

## Pustaka & Tooling

| Pustaka / Tool | Versi | Tujuan | Tautan |
|---|---|---|---|
| **OpenJDK / Eclipse Temurin** | 17+ (diuji pada 21.0.10) | Java runtime & compiler | https://adoptium.net/ |
| **JavaFX (`org.openjfx:javafx-controls`)** | 21.0.2 | Komponen UI scene-graph | https://openjfx.io/ |
| **JavaFX Graphics (`org.openjfx:javafx-graphics`)** | 21.0.2 | Layer rendering & native binding | https://openjfx.io/ |
| **Google Gson (`com.google.code.gson:gson`)** | 2.10.1 | Serialisasi/deserialisasi JSON ↔ Java | https://github.com/google/gson |
| **Apache Maven** | 3.9.x | Build tool & dependency manager | https://maven.apache.org/ |
| **`javafx-maven-plugin` (`org.openjfx`)** | 0.0.8 | Menyediakan goal `mvn javafx:run` | https://github.com/openjfx/javafx-maven-plugin |
| **`maven-compiler-plugin`** | 3.13.0 | Mengkompilasi sumber dengan target Java 17 | https://maven.apache.org/plugins/maven-compiler-plugin/ |
| **Inter Font** | Versi terbaru (CDN) | Font UI primer (fallback `Segoe UI`/`system-ui`) | https://rsms.me/inter/ |
| **Lucide Icons** (referensi gaya, bukan dependensi runtime) | — | Inspirasi gaya ikon stroke 1.5 px | https://lucide.dev |

> Versi tepat dapat diverifikasi di [pom.xml](../../pom.xml).

---

## Inspirasi Desain

| Sumber | Aspek yang Diadopsi |
|---|---|
| **Notion** (https://www.notion.so) | Filosofi minimalis, whitespace yang lega, sentence case di seluruh UI, tipografi netral. |
| **Linear** (https://linear.app) | Sidebar fixed dengan navigasi kategori, badge pill warna lembut, hover state dengan shadow halus, transisi 150 ms. |
| **Things 3** (Cultured Code) | Konsistensi padding kartu, pemisahan visual antara open vs done dengan opacity, bukan warna mencolok. |
| **GitHub Primer Design System** | Pendekatan token-based (warna & spacing) yang konsisten antar komponen. |

---

## Sumber Online yang Dirujuk Selama Pengembangan

1. *JavaFX 21 — Getting Started*. OpenJFX. https://openjfx.io/openjfx-docs/
2. *Styling JavaFX Applications with CSS*. JavaFX Tutorials, Oracle. https://docs.oracle.com/javafx/2/css_tutorial/jfxpub-css_tutorial.htm
3. *JavaFX Modal Stage / Transparent Window*. StackOverflow Q&A koleksi. https://stackoverflow.com/questions/tagged/javafx
4. *Gson — Working with Generic Types via TypeToken*. Baeldung. https://www.baeldung.com/gson-typetoken
5. *Java NIO — Reading & Writing Text Files with `Files.writeString` / `readString`*. Oracle JDK Tutorials. https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/nio/file/Files.html
6. *Maven JavaFX Plugin — Configuration*. OpenJFX. https://github.com/openjfx/javafx-maven-plugin#usage
7. *MDN Web Docs — CSS Reference*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/CSS _(rujukan token warna & semantika padding/margin yang kemudian diadaptasi ke JavaFX CSS.)_
8. *Refactoring Guru — Observer Pattern*. https://refactoring.guru/design-patterns/observer _(rujukan pola RefreshListener.)_

---

## Aset & Lisensi Pihak Ketiga

| Aset | Sumber | Lisensi |
|---|---|---|
| Inter font | Google Fonts | SIL Open Font License 1.1 |
| Lucide icon style | Lucide.dev | ISC License |
| Gson | Google | Apache License 2.0 |
| JavaFX | Gluon / Oracle | GPLv2 with Classpath Exception |

Tidak ada aset komersial atau aset berlisensi terbatas yang digunakan dalam proyek ini. Seluruh ikon yang muncul di UI ditampilkan sebagai karakter Unicode (mis. `✓`, `🗑`, `⏱`, `☰`) — tidak menyertakan berkas font ikon apa pun.

---

## Catatan Akhir

Seluruh dokumentasi ini disusun dengan referensi langsung pada kode sumber TaskFlow versi 1.0.0. Apabila terdapat perbedaan antara dokumentasi dan kode, **kode adalah sumber kebenaran**. Mohon perbarui wiki ini setiap kali ada perubahan signifikan pada arsitektur, API publik, atau design system.
