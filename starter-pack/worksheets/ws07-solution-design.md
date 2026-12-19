# **WORKBOOK: LEMBAR KERJA MAHASISWA (WS07)**

## **Simple Solution Design — IPO, Flowchart & Pseudocode**

### **INFORMASI UTAMA**

- **Mata Kuliah**: Konsep Sistem Informasi (KSI)
- **Kerangka Kerja**: Project-Based Learning (PBL) Level 1
- **Learning Moment**: _Fase 4: Design (Minggu 5–6)_
- **Sub-CPMK / SFIA**: S-03.1 (Intermediate) | SFIA ARCH L2, DESN L2
- **Keterkaitan Deliverable**: Sumber utama pembuatan **Deliverable D2 (System & Solution Design - TPL-02)**
- **Phase Lead: Aulia Safitri — 2600016030 (Phase Lead 4 — Design)**

### **RUANG KERJA TIM (WORKSPACE)**

#### **1\. IDENTIFIKASI KELOMPOK & SOLUSI**

- **Nama Tim:** Lauvi (Kelas A)
- **Nama UMKM Mitra:** Wash Smile Laundry
- **Judul Solusi SI:** Sistem Kasir & Manajemen Operasional Wash Smile Laundry Berbasis Python (CLI Laundry System)
- **Phase Lead 4 (Design):** Aulia Safitri — 2600016030

#### **2\. PEMETAAN ARSITEKTUR 4 LAPISAN SI (M05)**

Petakan solusi Anda ke dalam 4 lapisan arsitektur terintegrasi:

| **Lapisan Arsitektur**                           | **Komponen Solusi Tim**                                                                                                                                                                                                                                                                 | **Keterangan & Batasan**                                                                                                        |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **1\. Process Layer** _(Alur Kerja To-Be)_       | 1. Kasir input data pelanggan  2. Sistem menerima pembayaran tunai atau QRIS 3. Sistem otomatis menyimpan ke data rekap 4. Kasir memberikan nota kepada pelanggan | Pelayanan lebih cepat dan mengurangi kesalahan hitung manual |
| **2\. Data Layer** _(Struktur Data Logis)_       | 1. Data pelanggan 2. Data jenis pembayaran 5. Data rekap harian | Data ini mencakup seluruh data yang dibutuhkan oleh tiga user story di WS05. |
| **3\. Application Layer** _(Modul Program)_      | 1. Python untuk mengolah data 2. Template nota pembayaran | 1. Menerima data pelanggan dan berat cucian, cek batas 8 kg, proses pembayaran, dan buat nota 2. Lihat transaksi yang berhasil, hitung omzet, susun dan tampilkan laporan |
| **4\. Infrastructure Layer** _(Perangkat Fisik)_ | 1. Laptop/PC kasir 2. Data Internet dan Wi-F 3. Handphone | Program dapat berjalan offline di laptop/pc kasir dan tanpa wajib menggunakan internet |

#### **3\. SPESIFIKASI IPO (INPUT - PROCESSING - OUTPUT - STORAGE - CONTROL)**

##### **Fitur Fungsional Utama 1: Pembukuan dan Pembayaran**

* **Input:**
  * Data pelanggan : Nama, No HP.
  * Data transaksi & layanan : Berat cucian (kg), jenis layanan (complete / tidak), jasa setrika (5 jam : Rp. 8.000/ kg, 1 hari : Rp. 4.500/ kg, 2 hari : Rp. 4.000/ kg), serta batas kapasitas mesin (maksimal 8 kg).
  * Data pembayaran :
     * Metode pembayaran Tunai : Nominal bayar, total tagihan, kembalian,
     * Metode pembayaran QRIS : Status pembayaran QRIS (berhasil atau tidak berhasil).

* **Processing:** 1. Mulai 2. Input data pelanggan 3. Input data transaksi & layanan 4. Sistem mengecek batas kapasitas mesin (maksimal 8 kg per mesin) 5. Memilih metode pembayaran (tunai / QRIS) 6. Sistem menghitung total tagihan secara otomatis 7. Sistem menyimpan data transaksi ke dalam rekapitulasi keuangan 8. Selesai

* **Output:**
  * Total tagihan yang harus dibayar pelanggan
  * Informasi pembagian muatan mesin
  * Info kembalian (jika membayar tunai) atau status pembayaran QRIS (berhasil / dibatalkan jika tidak berhasil).
  * Nota / struk transaksi

* **Storage:**
  * Data pelanggan
  * Data transaksi (riwayat pesanan)
  * Data pembayaran
  * Nota / struk
    
* **Control (Error Handling):**
  * Nama dan No HP tidak boleh kosong
  * Berat(kg) harus bilangan bulat
  * Berat lebih dari 8 kg harus dibagi ke mesin lain
  * Tunai kurang dari total tagihan, maka diminta masukkan nominal ulang
  * Transaksi gagal, tidak disimpan sebagai berhasil dan nota tidak dibuat.

##### **Fitur Fungsional Utama 2: Manajemen Stok Deterjen / Pewangi**

- **Input:** 1. Berat cucian (kg) 2. Takaran per kg 3. Batas ROP 4. Data restock: jumlah, tanggal, dan supplier

- **Processing:** 1. Mulai 2. Input transaksi berat cucian per kg 3. Jika berhasil langsung hitung konsumsi per kg dikali takaran per kg 4. Jika tidak berhasil maka stok tidak berubah 5. Hitung konsumsi per kg dikali takaran deterdper kg 6. Jika stok deterjen/pewangi cukup maka lanjut lalu potong stok per kg dikali takaran per kg 7. Jika stok deterjen/pewangi tidak cukup maka catat kekurangan stok dan beri peringatan 8. Cek sisa deterjen/pewangi 9. Jika stok deterjen/pewangi masih ada maka lanjut kebawah dan transaksi selesai 10. Jika stok deterjen/pewangi menipis maka kirim notifikasi hanya sekali 11. Terima notifikasi stok deterjen/pewangi menipis 11. Catat restock yaitu jumlah, tanggal, dan supplier 12. Tambah stok deterjen/pewangi 13. Status aman dan reset notifikasi 14. Selesai

- **Output:** 1. Notifikasi stok menipis 2. Peringatan kekurangan stok 3. Catatan restock 4. Informasi status stok

- **Storage:**
  * Data stok
  * Data restock
  
- **Control (Error Handling):**
  * Stok tidak berubah jika transaksi tidak berhasil
  * Stok menipis tidak akan dikurangi sampai minus, akan diberikan peringatan/ notifikasi
  * Memastikan restock di isi dengan benar

##### **Fitur Fungsional Utama 2: Rekap Harian**

-**Input:** 1. Tanggal 2. Data transaksi dengan kriteria status berhasil dan per shift 3. Data hasil ringkasan : omzet, tunai vs QRIS, kas, total kg, dan jumlah transaksi

-**Processing:** 1. Mulai 2. Buka rekap harian lalu pilih tanggal 3. Ambil data transaksi dengan status berhasil, per sift 4. Hitung seluruh ringkas omzet, tunai, QRIS, total kg, dan jumlah transaksi 5. Susun laporan rekap 6. Lihat hasil rekap lalu periksa omzet dan kas 6. Kemudian jika perlu dicetak dibuat dokumen cetak format rekap harian 7. Jika tidak, hanya dilihat saja 8. Terima cetakan lalu bagikan ke pemilik usaha 9. Selesai
  
-**Output:** 1. Laporan rekap harian 2. Dokumen cetak

-**Storage:**
 * Data transaksi
 * Data Rekap
-**Control (Error Handling):**
 * Salah input tanggal akan ditolak
 * Data transaksi belum ada maka rekap tidak dibuat
 * Transaksi dibatalkan tidak dihitung dalam rekap
 * Omzet harus mencakup tunai + QRIS
   


#### **4\. DIAGRAM ALIR (FLOWCHART) LOGIKA PROGRAM**

_Petunjuk: Gambarkan diagram alir terstruktur menggunakan simbol standar (Persegi Panjang = Proses, Belah Ketupat = Keputusan IF-ELSE, Jajar Genjang = Input/Output, Oval = Start/End). Lampirkan hasil gambaran digital/foto kertas A3 di bawah ini._

([image](https://github.com/2600016005-velyn/pbl-lev-1-laundrywashsmile-2/blob/de657aa6b5770828e41a224c0ddf0f7b655c56bc/starter-pack/assets/flowchart.png))



#### **5\. PSEUDOCODE TERSTRUKTUR (INDEPENDEN TEKNOLOGI)**

Tuliskan kode semu terstruktur (_pseudocode_) untuk modul logika utama solusi Anda:





### **CHECKLIST REFLEKSI & PENGESAHAN WS07**

- \[ X \] Arsitektur 4 lapisan SI telah terdefinisi konsisten.
- \[ X \] Tabel IPO mencakup kriteria Storage dan Control (penanganan eror).
- \[ X \] Flowchart menggambarkan logika percabangan (IF-ELSE) dan perulangan (Loops) tanpa infinite loop.
- \[ X \] Pseudocode terstruktur dengan rapi dan independen terhadap bahasa pemrograman.
- \[ X \] Form TPL-07 (AI Usage Disclosure & Verification Note) telah dilampirkan.

Tanggal Pengesahan: 06 November 2026  
Tanda Tangan Phase Lead 4 (Design): Aulia Safitri — 2600016030 ([image](https://github.com/2600016005-velyn/pbl-lev-1-laundrywashsmile-2/blob/f453989b4b9d7aba6ae867b69eb74bd167c3c803/starter-pack/assets/WhatsApp%20Image%202026-12-06%20at%2012.30.31.jpeg))

Tanda Tangan Dosen Pembimbing / Coach: Imam Azhari, S.Si., M.Cs. \[ X \] Approved
