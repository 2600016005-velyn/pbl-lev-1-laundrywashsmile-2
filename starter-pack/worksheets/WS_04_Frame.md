## WS04: Problem Identification & Scope

**Mata Kuliah**: Konsep Sistem Informasi (KSI)
**Kerangka Kerja**: Project-Based Learning (PBL) Level 1
**Fase Learning Spine**: **Fase 2 — Frame (Problem Discovery & Scope) 
**Minggu / Alokasi Waktu**: Minggu 2 / 14 Jam Belajar
**Sub-CPMK / SFIA**: S-01.1 (Introduce - Problem Framing) | SFIA BUSA L1 (_Business Analysis_), IRMG L1
**Penanggung Jawab Fase**: Phase Lead 2 (Frame — Fira Safitri)
**Keterkaitan Deliverable**: Sumber Utama Penyusunan **Deliverable D1 (Problem Brief - TPL-01)**

## Identifikasi Tim & Objek Proyek

| **Elemen Informasi**          | **Rincian Identitas Kelompok & Mitra** |
| ----------------------------- | -------------------------------------- |
| **Nama Kelompok / Kelas**     |  Lauvi / Kelas A                       |
| **Phase Lead 2 (Frame - M2)** |  Fira Safitri (2600016042)              |
| **Nama UMKM Mitra Lapangan**  |  Wash Smile Laundry                    |
| **Pemilik / Kontak Mitra**    |  Nandya Aripta Sukma Yanti ( Staf ) / No Hp. 083895130541          |

## Matriks Problem Framing & Analisis Akar Masalah (Root Cause Analysis)

Gunakan temuan kuantitatif dari WS03 untuk memisahkan antara **Gejala Permukaan (_Symptoms_)** dan **Akar Masalah Utama (_Root Cause_)** operasional bisnis mitra:

| **No** | **Kategori Observasi**      | **Gejala Permukaan (_Symptoms_)**                                                    | **Akar Masalah Operasional (_Root Cause_)**                                                             | **Bukti Kuantitatif (_Baseline Data_)** |
| ------ | --------------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| **1**  | **Proses Transaksi Kasir**  | Transaksi masih dicatat manual pada nota berlapis | Belum tersedia sistem pencatatan kasir digital | Masih membutuhkan waktu 1,5 sampai 2 menit |
| **2**  | **Pengelolaan Stok Barang** | Pasokan stok tertunda karena bergantung pada mengiriman dari pemilik usaha.  | Tidak adanya SOP pengadaan barang mandiri oleh staf | - |
| **3**  | **Rekapitulasi Keuangan**   | Masih merekap nota transaksi secara manual | Memisahkan transaksi tunai dan QRIS dengan menjumlahkan total masing-masing transaksi, membutuhkan waktu yang relaif lama | - |

## Perumusan Problem Statement Kontekstual

##### Berdasarkan analisis di atas, rumuskan **Problem Statement** utama dalam 1–2 paragraf terstruktur

_Petunjuk_: Hindari mendefinisikan masalah sebagai _"Mitra belum memiliki aplikasi Python/komputer"_. Definisikan dari hambatan bisnis nyata mitra!

**Rumusan Problem Statement Kelompok:**

**_"_**_Pencatatan transaksi yang masih dilakukan secara manual menggunakan nota berlapis di WWash Smile Laundry, setiap transaksi dicatat secara tertulis pada nota berlapis menyebabkan waktu transaksi kasir yang lambat (1,5 - 2 menit/pelanggan), serta pencatatann stock masih dilakukan oleh pemilik laundry sehingga staf tidak mengetahui peerisis stock yang disediakan, rekapitulasi harian pemilik usaha masih dilakukan secara manual menggunakan nota berlapis,sehingga kurang efisien dilakukan pada saat merekap karena memakan waktu yang relatif lama."_

## Menetapkan Batasan Sistem (System Boundary / Scope Alignment)

Untuk mencegah terjadinya pembengkakan fitur (_Scope Creep_) yang membahayakan penyelesaian proyek dalam 1 semester, tentukan secara tegas apa yang **Masuk Cakupan (_In-Scope_)** dan apa yang **Di Luar Cakupan (_Out-of-Scope_)**:

None

```
┌───────────────────────────────────────────┐
      SYSTEM BOUNDARY (BATASAN SISTEM)

│ [ IN-SCOPE: Fitur yang Akan Dibangun ]                       │
│  1. Proses transaksi kasir.                                  │
│  2. Rekaptulasi keuangan.                                    │                                                     │
│─────────────────────────────────────────── │                 │
│                                                              │
│  [ OUT-OF-SCOPE: Di Luar Cakupan Proyek ]                    │
│  1. Pengelolaan stok barang.                                 │
│  2. Pengantaran dan pengambilan barang                       │   
│  3. Pembayaran Qris.                                         │
└────────────────────────────────────────────┘
```

**Tabel Penegasan Cakupan Proyek (_Scope Alignment Table_)**

| **No** | **Modul / Fitur Sistem** | **Status Cakupan (In-Scope / Out-of-Scope)** | **Alasan Pertimbangan Kelayakan (O'Brien)** |
| ------ | -------------------------| -------------------------------------------- | ------------------------------------------- |
| **1**  | Proses transaksi kasir   | **IN-SCOPE**                                 | karena ingin mempercepat pelayanan di kasir meminimalisir kesalahan hitung secara manual      |      
| **2**  | Rekapitulasi keuangan    | **IN-SCOPE**                                 | Karna ingin mempercepat proses hitung rekap transaksi antara tunai dan Qris, serta meminimalisir kesalahan hitung                                          |                
| **No** | **Modul / Fitur Sistem** | **Status Cakupan (In-Scope / Out-of-Scope)** | **Alasan Pertimbangan Kelayakan (O'Brien)** |
| ------ | ------------------------ | ---------------------------------------------| --------------------------------------------|
| **1**  | Pengelolaan stok barang. | **OUT-OF-SCOPE**                             |  Karna restok barang masih di lakukan oleh pemilik dan itu di luar dari tanggung jawab staff                                            |
| **2**  | Pengantaran dan pengambilan barang | **OUT-OF-SCOPE**                   | Karna masalah ini di luar dari batasan sistem dan pengantaran atau pengambilan barang harus di lakukan secara langsung/ face to face                                            | 
| **3**  | Pembayaran Qris.         |  **OUT-OF-SCOPE**                            |  Karna sistem pembayaran Qris sudah di sediakan secara langsung dari E-wallet atau bank sehingga tidak perlu di rancang ke dalam alur program                                           |


##### Tentukan target kuantitatif perbaikan yang ingin dicapai melalui solusi sistem informasi To-Be

| **Indikator Kinerja** | **Kondisi As-Is (Baseline)** | **Target To-Be (Expected)** | **Estimasi Persentase Peningkatan** |
| ----------------------| ---------------------------- | --------------------------- | ----------------------------------- |
| **Waktu Pelayanan Transaksi Kasir** | 1,5 - 2 menit / pelanggan | **< 1,5 menit / pelanggan**  | Peningkatan efisiensi<br><br>**30%** |
| **Durasi Rekapitulasi Harian**      | -   | **< 5 menit / hari**        | Penghematan waktu<br><br>**80%**   |
| **Akurasi Pencatatan Stok**         | -   | **Akurasi > 80%**           | - |


## Refleksi & Lembar Pengesahan Phase Lead

### Pertanyaan Refleksi Tim

- - 1. _Bagaimana tim memastikan bahwa batasan proyek yang ditetapkan realistis untuk diselesaikan dalam 16 minggu?_

##### **Jawab**: \[ kami akan semaksimal mungkin untuk menyelesaikannya dalam waktu 16 minggu dan menghasilkan yang terbaik dalam projek ini dan menjaga kerja sama antara mitra kami \]

- - 1. _Apakah pemilik usaha mitra telah menyetujui batasan sistem yang diusulkan oleh kelompok?_ - **Jawab**: \[ Mitra kami telah menyetujui sistem yang kami buat dengan mengunakan masalah traksaksi yang masih manual pada buku laporan yang akan kami bawah sampai akhir. \]

### Tanda Tangan Pengesahan Phase Lead 2

```
None

Disusun oleh Phase Lead 2 (Frame): [ Fira Safitri — 2600016042] Tanggal Penyusunan: [ 16 Oktober 2026 ]
Tanda Tangan Phase Lead 2:
Diverifikasi oleh Dosen Pengampu / Coach:
Tanggal: [ Tanggal ] | Status Checkpoint: [ APPROVED / REVISION NEEDED ] Catatan Dosen:

