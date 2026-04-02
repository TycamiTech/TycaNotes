# Personal Notes Dashboard

<p align="center">
  <img src="https://via.placeholder.com/400x300.png?text=Layar+Login" width="45%"/>
  <img src="https://via.placeholder.com/400x300.png?text=Dasbor+Utama" width="45%"/>
</p>
> "A clean, minimalist space for organizing your thoughts... Updated at the source."

Website **Personal Notes** ini adalah dasbor catatan statis yang aman, dirancang dengan antarmuka gelap yang elegan untuk menampung pengetahuan teknis tentang Server, Jaringan, dan Panduan Umum.

Fitur utama dari proyek ini adalah kesederhanaan dan keamanan statisnya. Situs ini **wajib login** sebelum dapat diakses. Tidak ada backend atau database dinamis di sini. Semua data catatan dikelola secara manual langsung di dalam file kode JavaScript (`notes.js`). Untuk memperbarui catatan, saya perlu mengubah kode tersebut dan melakukan deployment ulang.

---

## Fitur Utama (Key Features)

* **Layar Login Wajib:** Antarmuka login minimalis untuk membatasi akses ke seluruh dasbor. Validasi dilakukan sepenuhnya di sisi klien secara statis.
* **Kategori Terorganisir:** Navigasi samping dengan kategori dinamis (Panduan, Server, Jaringan, Semua Catatan) lengkap dengan jumlah catatan.
* **Pencarian Cepat:** Input pencarian di bilah sisi untuk menemukan catatan tertentu berdasarkan judul atau kata kunci.
* **Kartu Catatan Terperinci:** Setiap catatan menampilkan metadata (tanggal, waktu baca, jumlah kata), tag kategori (GUIDE, SERVER, NETWORK), dan ringkasan singkat.
* **Mode Gelap/Terang:** Tombol toggle mode di bilah sisi untuk kenyamanan visual.
* **Akses Admin Statis:** Input terpisah untuk akses administratif di bilah sisi, juga dikelola secara statis.

---

## 🛠️ Arsitektur & Alur Kerja (Architecture & Workflow)

Berikut adalah diagram alur yang menjelaskan bagaimana situs web statis ini beroperasi, dari login pengguna hingga rendering catatan dari kode.

```mermaid
graph TD
    User([Pengguna]) -->|1. Akses Website| LoginUI[Halaman Login]
    LoginUI -->|2. Masukkan Kredensial| Validate{{Validasi Statis di JS}}
    Validate -- Benar --> DashboardUI[Dasbor Catatan]
    Validate -- Salah --> LoginUI
    
    subgraph Static Site Structure
        direction TB
        DashboardUI -.->|3a. Muat Data Catatan| NotesJS[notes.js]
        DashboardUI -.->|3b. Render UI| StaticFiles[HTML/CSS/JS]
    end
    
    subgraph Note Update Workflow
        direction TB
        Developer([Developer Tycami Tech]) -->|A. Tambah/Ubah Catatan| EditJS[Edit notes.js]
        EditJS -->|B. Commit & Push| Deploy{Re-deployment}
        Deploy --> StaticSite[Situs Web Diperbarui]
    end
    
    classDef user fill:#2d3436,stroke:#74b9ff,stroke-width:2px,color:#fff;
    classDef ui fill:#1e1e1e,stroke:#fff,stroke-width:2px,color:#fff;
    classDef logic fill:#2d3436,stroke:#fab1a0,stroke-width:2px,color:#fff;
    classDef storage fill:#ff7675,stroke:#fff,stroke-width:2px,color:#fff;
    classDef dev fill:#fff,stroke:#1e1e1e,stroke-width:2px,color:#1e1e1e;
    
    class User user;
    class LoginUI,DashboardUI ui;
    class Validate logic;
    class NotesJS,StaticFiles storage;
    class Developer,EditJS dev;
