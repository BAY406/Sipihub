# Sipihub - Sistem Pelanggan Internet Megahub 🌐

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/GUI-Swing-orange?style=for-the-badge)
![NetBeans](https://img.shields.io/badge/IDE-NetBeans-1B6AC6?style=for-the-badge&logo=apache-netbeans&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

<p align="center">
  <a href="#english-description">🇺🇸 English</a> | <a href="#deskripsi-indonesia">🇮🇩 Indonesia</a>
</p>

---

<div id="english-description"></div>

## 🇺🇸 English Description

**Sipihub** is a Java Desktop Application designed to manage customer subscriptions for an Internet Service Provider (ISP) named "Megahub".

This project demonstrates strong logic implementation by combining **2D Arrays** for static data (Packages) and **ArrayLists** for dynamic data (Customers), wrapped in a clean Swing GUI. It also features file handling to export reports.

### ✨ Key Features

1.  **📋 Dynamic Data Management:**
    * Uses `ArrayList<Pelanggan>` to store unlimited customer data in memory.
    * Real-time updates to the GUI Table (`JTable`).
2.  **💰 Smart Billing Logic:**
    * **Auto-Discount:** System automatically calculates a **10% discount** for packages priced above Rp 400,000.
    * Calculates Net Price (Price - Discount).
3.  **📂 File Export (I/O):**
    * Generates a `.txt` report file (`Laporan_Sipihub.txt`) containing the list of registered customers.
4.  **📦 Internet Packages (Array Implementation):**
    * **Paket Hemat:** 10 Mbps (Rp 150.000)
    * **Paket Kebut:** 20 Mbps (Rp 250.000)
    * **Paket Gamer:** 50 Mbps (Rp 450.000) *[Eligible for Discount]*
    * **Paket Sultan:** 100 Mbps (Rp 750.000) *[Eligible for Discount]*

### 🚀 How to Run

1.  Clone this repository.
2.  Open **NetBeans IDE**.
3.  Go to **File > Open Project** and select the folder.
4.  Find `guiSipihub.java` inside the Source Packages.
5.  Right-click and select **Run File** (Shift+F6).
6.  To export data, fill in the table first, then click "Export Laporan".

---

<div id="deskripsi-indonesia"></div>

## 🇮🇩 Deskripsi Indonesia

**Sipihub** adalah Aplikasi Desktop Java yang dirancang untuk mengelola pendaftaran pelanggan penyedia layanan internet (ISP) "Megahub".

Project ini mendemonstrasikan penerapan logika pemrograman yang kuat dengan menggabungkan **Array 2 Dimensi** untuk data statis (Paket Internet) dan **ArrayList** untuk data dinamis (Pelanggan), yang dikemas dalam tampilan GUI Swing. Aplikasi ini juga memiliki fitur penanganan file untuk mencetak laporan.

### ✨ Fitur Utama

1.  **📋 Manajemen Data Dinamis:**
    * Menggunakan `ArrayList<Pelanggan>` untuk menampung data pelanggan tanpa batas.
    * Update tabel GUI (`JTable`) secara *real-time* saat data disimpan.
2.  **💰 Logika Tagihan Cerdas:**
    * **Diskon Otomatis:** Sistem otomatis memberikan **Diskon 10%** jika harga paket di atas Rp 400.000.
    * Menghitung Total Bersih (Harga Paket - Diskon).
3.  **📂 Ekspor File (I/O):**
    * Dapat mencetak laporan ke dalam file `.txt` (`Laporan_Sipihub.txt`) menggunakan `FileWriter`.
4.  **📦 Paket Internet (Implementasi Array):**
    * **Paket Hemat:** 10 Mbps (Rp 150.000)
    * **Paket Kebut:** 20 Mbps (Rp 250.000)
    * **Paket Gamer:** 50 Mbps (Rp 450.000) *[Dapat Diskon]*
    * **Paket Sultan:** 100 Mbps (Rp 750.000) *[Dapat Diskon]*

### 🚀 Cara Menjalankan

1.  Clone atau Download repository ini.
2.  Buka **NetBeans IDE**.
3.  Pilih **File > Open Project** dan cari folder project ini.
4.  Cari file `guiSipihub.java` di dalam Source Packages.
5.  Klik Kanan -> **Run File** (atau tekan Shift+F6).
6.  Untuk export laporan, isi data ke tabel terlebih dahulu, lalu klik tombol "Export Laporan".

---

## 📸 Screenshots

<p align="center">
  <b>User Interface (Input & Table)</b><br>
  <img src="media/GUISipihub.png" alt="Main Interface" width="100%">
</p>

<p align="center">
  <b>Export Result (.txt)</b><br>
  <img src="media/Laporan.png" alt="Txt Output" width="100%">
</p>

---

<p align="center">
  Created with ❤️ by <b>BAY</b>
</p>
