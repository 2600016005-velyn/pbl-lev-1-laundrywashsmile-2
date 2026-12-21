# **WORKBOOK: LEMBAR KERJA MAHASISWA WS05**

## **Formulasi Kebutuhan Fungsional: User Story & Acceptance Criteria**

Mata Kuliah: **Konsep Sistem Informasi (KSI)**  
Kerangka Kerja: **Project-Based Learning (PBL) Level 1**  
Fase Learning Spine: **Fase 3 — Define (Minggu 3)**  
Sub-CPMK / SFIA: **S-01.1 (Intermediate - Problem Framing) & S-03.1 (Intermediate - Pemetaan SI)** | **SFIA BUSA L1, REQM L2**  
Keterkaitan Deliverable: **Bahan Utama Deliverable D2 (System & Solution Design - TPL-02)**

### **1\. Identifikasi Kelompok & Rotasi Kepemimpinan**

- **Nama Kelompok:** Lauvi (Kelas A)
- **Objek UMKM Mitra:** Wash Smile Laundry
- **Phase Lead 3 (Define):** Difa Lilensia 2600016041 (Mahasiswa C)
- **Anggota Tim:**
  * 1. Felyna Irma Najwa (2600016005)
  * 2. Fira Safitri (2600016042)
  * 3. Aulia Safitri (2600016030)
  * 4. Ni'mah Laeli Sundari (2600016004)

### **2\. Landasan Konseptual: Analisis Sistem "What" vs "How"**

Dalam tahap _Systems Analysis_, fokus utama tim adalah menentukan **APA (_What_)** yang dibutuhkan pengguna bisnis untuk memecahkan masalahnya, **BUKAN BAGAIMANA (_How_)** sistem dibangun secara teknis (Marakas & O'Brien, 2013).

- **User Story** merepresentasikan kebutuhan fungsional dari sudut pandang pengguna bisnis dengan pola:  
  \$\$\\text{"Sebagai \[Peran Pengguna\], Saya ingin \[Kemampuan/Fitur\], Sehingga \[Manfaat Bisnis Nyata\]"}\$\$
- **Acceptance Criteria (Given-When-Then)** mendefinisikan batas kondisi kapan sebuah fitur dinyatakan selesai dan memenuhi syarat penerimaan pengguna (Rainer et al., 2021).

### **3\. Workspace A: Formulasi User Story Fungsional**

Petakan minimal **3 User Story Utama** yang langsung menjawab akar masalah pada D1 / WS04:

#### **User Story 1 proses transaksi kasir**

- **Sebagai (As a):** staf (Ibu Nandya)
- **Saya ingin (I want to):** Mencatat data pelanggan lebih cepat dan praktis dengan berat maksimal 8kg per-mesin.

- **Sehingga (So that):** Saya tidak perlu repot menulis di nota berlapis dan meminalisir kesalahan pencacatan data pelanggan.
  
#### **User Story 2 pengelolahan stok barang **

- **Sebagai (As a):**  staf (Ibu Nandya)
- **Saya ingin (I want to):** Ikut berkonstribusi dalam proses penyentokan barang dan melihat secara lansung agar mengetahui jika stok berkurang.
 
- **Sehingga (So that):** Saya tahu sisa stok yang masih tersedia agar saya bisa segera menyiapkan daftar stok barang sebelum habis saat sedang banyak cucian.

#### **User Story 3 Rekapitulasi keuangan**

- **Sebagai (As a):**  staf (Ibu Nandya)
- **Saya ingin (I want to):** Memasukan pembayaran tunai dan QRIS dengan mudah serta terjumlahkan secara langsung.


- **Sehingga (So that):** Proses rekapitulasi keuangan harian jauh lebih cepat tanpa harus menghitung manual satu-persatu.

### **4\. Workspace B: Acceptance Criteria Berbasis Skenario (Given-When-Then)**

Susun kriteria penerimaan terstruktur untuk **User Story 1** (mencakup Skenario Sukses dan Skenario Penanganan Eror):

#### **Skenario 1A: Transaksi Penjualan Berhasil (Happy Path)**

- **Diberikan (Given):** Total tagihan adalah Rp. 30.000, metode yang dipilih tunai
- **Ketika (When):** Kasir memasukkan nominal Rp. 25.000
- **Maka (Then):** Sistem secara otomatis menampilkan "TRANSAKSI BERHASIL"

#### **Skenario 1B: Penanganan Pembayaran Kurang / Overload Beban Mesin (Exception Path)**

- **Diberikan (Given):** Total tagihan adalah Rp. 30.000, metode yang dipilih QRIS 
- **Ketika (When):** Pelanggan melakukan scan QRIS tetapi memasukkan nominal Rp. 25.000
- **Maka (Then):** Sistem secara otomatis menolak  dan menampilkan "GAGAL" 

### **5\. Workspace C: Catatan Validasi Kebutuhan dengan Mitra (Field Confirmation)**

- **Tanggal Validasi:** 21 Oktober 2026
- **Narahubung Mitra:** Nandya Aripta Sukma Yanti (staf Wash Smile Laundry)
- **Hasil Konfirmasi User Story:  
  **\[ X \] Seluruh User Story disetujui mitra  
  \[ √ \] Terdapat penyesuaian/revisi kebutuhan:  
  Catatan Validasi Lapangan: Staf menyetujui dari projek yang kami buat tapi Mitra kami menekankan bahwa pembayaran harus di awal (kasir tidak memproses cucian jika belum lunas tunai/QRIS).

### **6\. Verifikasi Integritas AI (TPL-07) & Pengesahan**

- **Penggunaan AI Co-pilot:  
  **Apakah tim menggunakan AI untuk membantu merumuskan skenario Given-When-Then? \[ \] Ya \[X\] Tidak  
  (Catatan: -).

**Tanda Tangan Tim & Pengesahan Dosen**:

- **Phase Lead 3:** Difa Lilensia — 2600016041 (Tanggal: 23 Oktober 2026) \[ Disetujui \]
- **Dosen Coach:** Imam Azhari, S.Si., M.Cs. (Tanggal: 24 Oktober 2026) \[ X \] Approved
