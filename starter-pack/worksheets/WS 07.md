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

##### **Fitur Fungsional Utama 1: Proses transaksi kasir**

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

##### **Fitur Fungsional Utama 2: Pengelolaan stok barang**

* **Input:**
  * Stok awal barang (detergen dan pewangi), dalam ml
  * Takaran pemakaian per kg cucian (1 kg membutuhkan 10 ml)
  * Batas minimum pemakaian stok (500 ml)
  * Berat cucian (kg) yang masuk dari transaksi berhasil
  * Jumlah restok (ml)

- **Processing:** 1. Mulai 2. Input stok awal barang, takaran per kg, batas minimum stok dan berat cucian 3. Jika transaksi tidak berhasil, stok tidak berubah 4. Hitung pemakaian : berat cucian x takaran per kg 5. Cek status : jika stok kurang dari atau sama dengan 500 ml, tampilkan "stok menipis" 6. Input jumlah restok sesuai ml yang dibutuhkan 10. Sistem menampilkan status "Restok Berhasil"  6. restok berhasil lalu kurangi stok = stok - pemakaian 7. stok berkurang 8. Selesai

- **Output:**
  * 1. Notifikasi stok menipis
  * 2. Peringatan kekurangan stok
  * 3. Catatan restock
  * 4. Informasi status stok

- **Storage:**
  * Data stok
  * Data restock
  * Data pemakaian stok
  
- **Control (Error Handling):**
  * Stok tidak berubah jika transaksi tidak berhasil
  * Stok menipis tidak akan dikurangi sampai habis, akan diberikan peringatan / notifikasi
  * Memastikan restock di isi dengan benar
  * Mencegah pencatatan transaksi ganda 

##### **Fitur Fungsional Utama 2: Rekapitulasi keuangan**

* **Input:** 
  * 1. Tanggal transaksi hari ini
  * 2. Data transaksi dengan kriteria status berhasil sesuai tanggal rekap 
  * 3. Data pemakaian stok harian
  * 4. Data restok harian
  * 5. jumlah uang tunai 

* **Processing:** 1. Mulai 2. Input tanggal rekap transaksi 3. Sistem mengambil data transaksi berstatus berhasil 4. Input jumlah total pemasukan harian sesuai metode pembayaran (tunai dan QRIS) 5. Menghitung total biaya restok harian 6. Tampilkan rekap berhasil  7. Sistem menyusun rekap keuangan dan pemakaian stok harian 8. Selesai 
  
* **Output:** 
  * 1. Laporan rekapitulasi keuangan
  * 2. Rincian total pengeluaran restok

* **Storage:**
  * Data transaksi
  * Data rekap keuangan
  * Data stok dan restok

* **Control (Error Handling):**
  * Salah input tanggal akan ditolak
  * Data transaksi belum ada maka rekap tidak dibuat
  * Transaksi dibatalkan tidak dihitung dalam rekap
  * Omzet harus mencakup tunai + QRIS


#### **4\. DIAGRAM ALIR (FLOWCHART) LOGIKA PROGRAM**

_Petunjuk: Gambarkan diagram alir terstruktur menggunakan simbol standar (Persegi Panjang = Proses, Belah Ketupat = Keputusan IF-ELSE, Jajar Genjang = Input/Output, Oval = Start/End). Lampirkan hasil gambaran digital/foto kertas A3 di bawah ini._

([image](https://github.com/2600016005-velyn/pbl-lev-1-laundrywashsmile-2/blob/f71cbca5b6cbd0cec9b7963a1c4df76926b0d5b2/starter-pack/assets/FLOWCHART%20FINAL%20PBL%20USER%20STORY%201.drawio.png))
([image](https://github.com/2600016005-velyn/pbl-lev-1-laundrywashsmile-2/blob/a698acd42b6b01aa3a03e984502ca85fea3d066f/starter-pack/assets/FLOWCHART%20FINAL%20PBL%20USER%20STORY%202.drawio.png))


#### **5\. PSEUDOCODE TERSTRUKTUR (INDEPENDEN TEKNOLOGI)**

Tuliskan kode semu terstruktur (_pseudocode_) untuk modul logika utama solusi Anda:




### **CHECKLIST REFLEKSI & PENGESAHAN WS07**

- [ ] Arsitektur 4 lapisan SI telah terdefinisi konsisten.
- [ ] Tabel IPO mencakup kriteria Storage dan Control (penanganan eror).
- [ ] Flowchart menggambarkan logika percabangan (IF-ELSE) dan perulangan (Loops) tanpa infinite loop.
- [ ] Pseudocode terstruktur dengan rapi dan independen terhadap bahasa pemrograman.
- [ ] Form TPL-07 (AI Usage Disclosure & Verification Note) telah dilampirkan.

Tanggal Pengesahan: 06 November 2026  
Tanda Tangan Phase Lead 4 (Design): Aulia Safitri — 2600016030 ([image](https://github.com/2600016005-velyn/pbl-lev-1-laundrywashsmile-2/blob/f453989b4b9d7aba6ae867b69eb74bd167c3c803/starter-pack/assets/WhatsApp%20Image%202026-12-06%20at%2012.30.31.jpeg))

- Tanda Tangan Dosen Pembimbing /Coach: ________ Imam Azhari, S.Si., M.Cs. 
- [  ] Approved
