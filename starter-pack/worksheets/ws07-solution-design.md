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
| **1\. Process Layer** _(Alur Kerja To-Be)_       | 1. Kasir input data pelanggan  2. cek berat (jika lebih dari 8 kg, dibagi ke mesin lain) 3. Terima pembayaran tunai atau QRIS 4. Potong stok (beri peringatan jika stok menipis) 5. Kasir melakukan rekapitulasi harian | Pelayanan lebih cepat dan mengurangi kesalahan hitung manual |
| **2\. Data Layer** _(Struktur Data Logis)_       | 1. Data transaksi 2. Data layanan 3. Data stok 4. Data restock 5. Data rekap harian | Data ini mencakup seluruh data yang dibutuhkan oleh tiga user story di WS05. |
| **3\. Application Layer** _(Modul Program)_      | 1. Modul transaksi 2. Modul stok  3. Modul rekap | 1. Menerima data pelanggan dan berat cucian, cek batas 8 kg, proses pembayaran, dan buat nota 2. Mengurangi stok detergen/ pewangi, cek sisa stok, kirim notifikasi menipis, dan catat restock 3. Lihat transaksi yang berhasil, hitung omzet, susun dan tampilkan laporan |
| **4\. Infrastructure Layer** _(Perangkat Fisik)_ | 1. Laptop/PC kasir 2. Data Internet dan Wi-F | Program dapat berjalan offline di laptop/pc kasir dan tanpa wajib menggunakan internet |

#### **3\. SPESIFIKASI IPO (INPUT - PROCESSING - OUTPUT - STORAGE - CONTROL)**

##### **Fitur Fungsional Utama 1: Pembukuan dan Pembayaran**

* **Input:**
  * Data pelanggan : nomor HP dan nama
  * Data transaksi & layanan : jenis layanan (kiloan atau satuan), berat cucian (kg), jumlah item (untuk satuan), tarif per kg / tarif per item, serta batas kapasitas mesin (maksimal 8 kg).
  * Data pembayaran :  metode pembayaran (tunai atau QRIS), nominal bayar, total tagihan, kembalian, dan status pembayaran QRIS (berhasil atau tidak berhasil).

* **Processing:** 1. Mulai 2. Input data pelanggan seperti nomer hp dan nama 3. Input transaksi berisi layanan kiloan (berat(kg))/satuan (jumlah item) 4. Jika kiloan dan beratnya lebih dari 8 kg maka bagi ke mesin lain karena kapasitas per mesin maksimal 8 kg 5. Tarif kiloan berat dikali tarif perkilo 6. jika tidak lebih dari 8 kg maka langsung ke tarif kiloan yaitu berat dikali tarif per kg 7. Jika bukan kiloan maka tarif satuan dengan jumlah item dikali tarif per item 8. lalu hitung total tagihan 9. Konfirmasi total ke pelanggan 10. Terima pembayaran tunai atau QRIS 11. Jika tunai maka hitung kembalian bayar dan total 12. Jika QRIS maka verifikasi QRIS status pembayaran 13. Jika pembayaran QRIS berhasil maka simpan transaksi 14. Jika pembayaran QRIS tidak berhasil maka dibatalkan 15. Simpan transaksi dan buat nota 16. Serahkan nota ke pelanggan 17. Selesai

- **Output:**
  * Total tagihan
  * Info kembalian (jika membayar tunai) atau status pembayaran QRIS (berhasil / dibatalkan jika tidak berhasil).
  * Nota / struk transaksi

* **Storage:**
  * Data transaksi
* **Control (Error Handling):**
  * Nama dan No HP tidak boleh kosong
  * Berat/jumlah item (jika satuan) harus bilangan bulat
  * Berat lebih dari 8 kg harus dibagi ke mesin lain
  * Tunai kurang dari total tagihan, maka diminta masukkan nominal ulang
  * transaksi gagal, tidak disimpan sebagai berhasil dan nota tidak dibuat.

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
