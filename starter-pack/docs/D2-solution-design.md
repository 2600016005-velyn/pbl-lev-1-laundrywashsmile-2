# D2 — System & Solution Design

**Project**: Digital Problem Framing Mini Project — Wash Smile Laundry
- **Tim**:
|---|---|---|---|---|
| **Anggota 1** | **Anggota 2** | **Anggota 3** | **Anggota 4** | **Anggota 5** |
| Aulia Safitri (2600016030) | Difa Lilensia (2600016041) | Fira Safitri (2600016042) | Ni'mah Laeli Sundari (2600016004) | Felyna Irma Najwa (2600016005) |
- **Tanggal**: 11-11-2026
- **Versi**: v1.0
- **Template**: TPL-02

> **Petunjuk**: Hapus teks dalam `[...]` setelah diisi.
> Worksheet terkait: WS05, WS06, WS07

---

## 1. Daftar Kebutuhan (User Story)

| # | User Story | Prioritas |
|---|---|---|
| 1 | **User Story 1 Pembukuan dan Pembayaran** |   
**Sebagai (As a):** staf (Ibu Nandya)

Saya ingin (I want to): Mencatat data pelanggan lebih cepat dan praktis dengan berat maksimal 8kg per-mesin.

Sehingga (So that): Saya tidak perlu repot menulis di nota berlapis dan meminalisir kesalahan pencacatan data pelanggan.| Tinggi |
| 2 | **User Story 2 stok barang**|   **Sebagai (As a) :**  staf (Ibu Nandya)

Saya ingin (I want to): Ikut berkonstribusi dalam proses penyentokan barang dan melihat secara lansung agar mengetahui jika stok berkurang.

Sehingga (So that): Saya tahu sisa stok yang masih tersedia agar saya bisa segera menyiapkan daftar stok barang sebelum habis saat sedang banyak cucian.|
| sedang |

| 3 |**User Story 3 pengambilan pakaian**| **Sebagai (As a):**  staf (Ibu Nandya)

Saya ingin (I want to): Memasukan pembayaran tunai dan QRIS dengan mudah serta terjumlahkan secara langsung.

Sehingga (So that): Proses rekapitulasi keuangan harian jauh lebih cepat tanpa harus menghitung manual satu-persatu.|
 | sedang |
| 4 | *(tambah jika perlu)* | |

## 2. Kriteria Penerimaan

| # | Kriteria Penerimaan (terukur & dapat diuji) |
|---|---|
| 1 |**Skenario 1A: Transaksi Penjualan Berhasil (Happy Path)**| [Diberikan (Given):** Total tagihan adalah Rp. 30.000, metode yang dipilih tunai
**Ketika (When):** Kasir memasukkan nominal Rp. 25.000
**Maka (Then):** Sistem secara otomatis menampilkan "TRANSAKSI BERHASIL"] |
| 2 |**Skenario 1B: Penanganan Pembayaran Kurang / Overload Beban Mesin (Exception Path)**|[Diberikan (Given):** Total tagihan adalah Rp. 30.000, metode yang dipilih QRIS
**Ketika (When):** Pelanggan melakukan scan QRIS tetapi memasukkan nominal Rp. 25.000
**Maka (Then):** Sistem secara otomatis menolak dan menampilkan "GAGAL"] |
| 3 | |

## 3. Success Metrics

| Metrik | Baseline (Sekarang) | Target | Cara Mengukur |
|---|---|---|---|
| [Durasi pelayanan transaksi per pelanggan] | [1,5 menit sampai 2 menit /pelanggan] | [< 1,5 menit / pelanggan] | [Mengunakan stopwach waktu observasi pelayanan per pelanggan] |
| [Durasi rekapitulasi harian pemilik] | [ - ] | [ < 8 menit/per-pelanggan] | [ - ] |

## 4. Desain Solusi

### 4.1 Konsep Solusi (ringkasan)

Prototipe CLI berbasis Python mencatat transaksi penerimaan laundry kiloan dan satuan secara digital, memvalidasi batas kapasitas mesin cuci (maksimal 8 kg per mesin sesuai aturan 1 mesin 1 pelanggan), serta menghitung otomatis total tagihan tarif layanan dan uang kembalian secara presisi, Sehingga waktu pelayanan di meja kasir berkurang drastis dari 1,5 -2 menit menjadi < 1,5 menit per pelanggan, serta mengeliminasi risiko kesalahan perhitungan tarif maupun uang kembalian.

### 4.2 Peta Komponen (IPO)

```
Input  ──▶  Proses  ──▶  Output
  │                           │
  └───── Data/Penyimpanan ────┘
```

- **Input**: [Data pelanggan : Nama, No HP.
Data transaksi & layanan : Berat cucian (kg), jenis layanan (complete / tidak), jasa setrika (5 jam : Rp. 8.000/ kg, 1 hari : Rp. 4.500/ kg, 2 hari : Rp. 4.000/ kg), serta batas kapasitas mesin (maksimal 8 kg).]

- **Proses**: [1. Mulai 2. Input data pelanggan 3. Input data transaksi & layanan 4. Sistem mengecek batas kapasitas mesin (maksimal 8 kg per mesin) 5. Memilih metode pembayaran (tunai / QRIS) 6. Sistem menghitung total tagihan secara otomatis 7. Sistem menyimpan data transaksi ke dalam rekapitulasi keuangan 8. Selesai.]

- 
- **Output**: [Total tagihan yang harus dibayar pelanggan
Informasi pembagian muatan mesin
Info kembalian (jika membayar tunai) atau status pembayaran QRIS (berhasil / dibatalkan jika tidak berhasil).
Nota / struk transaksi
**Storage:**

Data pelanggan
Data transaksi (riwayat pesanan)
Data pembayaran
Nota / struk.]

**Control (Error Handling):**

Nama dan No HP tidak boleh kosong
Berat(kg) harus bilangan bulat
Berat lebih dari 8 kg harus dibagi ke mesin lain
Tunai kurang dari total tagihan, maka diminta masukkan nominal ulang
Transaksi gagal, tidak disimpan sebagai berhasil dan nota tidak dibuat.


### 4.3 Flowchart & Pseudocode

_[Tempel flowchart di `assets/` dan tulis pseudocode di bawah]_

```
[PSEUDOCODE]
import datetime
import os
import csv
import re

# --- Inisialisasi State dan Konstanta ---
MAX_KAPASITAS_MESIN = 8.0
stok_deterjen_ml = 5000  # contoh stok awal
stok_pewangi_ml = 3000   # contoh stok awal
tgl_trx = datetime.date.today().strftime("%Y-%m-%d")

def Inisialisasi_Basis_Data():
    # Membuat file database CSV jika belum ada
    if not os.path.exists('transaksi.csv'):
        with open('transaksi.csv', mode='w', newline='') as file:
            writer = csv.writer(file)
            writer.writerow(['id_trx', 'tgl_trx', 'nama_pelanggan', 'no_hp', 'nama_layanan', 'berat_kg', 'total_bayar', 'uang_tunai', 'kembalian', 'status_cucian'])

    if not os.path.exists('stok.csv'):
        with open('stok.csv', mode='w', newline='') as file:
            writer = csv.writer(file)
            writer.writerow(['stok_deterjen_ml', 'stok_pewangi_ml'])
            writer.writerow([stok_deterjen_ml, stok_pewangi_ml])
    print("Basis data berhasil diinisialisasi.\n")

def Generate_ID_Transaksi():
    now = datetime.datetime.now()
    return f"TRX{now.strftime('%Y%m%d%H%M%S')}"

def Simpan_Transaksi_CSV(id_trx, tgl_trx, nama_pelanggan, no_hp, nama_layanan, berat_kg, total_bayar, uang_tunai, kembalian, status_cucian):
    with open('transaksi.csv', mode='a', newline='') as file:
        writer = csv.writer(file)
        writer.writerow([id_trx, tgl_trx, nama_pelanggan, no_hp, nama_layanan, berat_kg, total_bayar, uang_tunai, kembalian, status_cucian])

def Update_Stok_CSV(deterjen, pewangi):
    with open('stok.csv', mode='w', newline='') as file:
        writer = csv.writer(file)
        writer.writerow(['stok_deterjen_ml', 'stok_pewangi_ml'])
        writer.writerow([deterjen, pewangi])

def bersihkan_input_uang(teks_input):
    """Membersihkan karakter non-angka seperti Rp, titik pemisah ribuan, atau koma"""
    # Hapus teks 'Rp', 'rp', spasi, titik (biasanya pemisah ribuan di ID), dan koma
    teks_bersih = re.sub(r'[Rr][Pp]\.?|\s+', '', teks_input)
    # Hapus pemisah ribuan berupa titik atau koma
    teks_bersih = teks_bersih.replace(',', '').replace('.', '')
    return teks_bersih

# --- Alur Program Utama ---
def main():
    global stok_deterjen_ml, stok_pewangi_ml

    Inisialisasi_Basis_Data()

    print("=== INPUT TRANSAKSI BARU WASH SMILE LAUNDRY ===")
    nama_pelanggan = input("Nama Pelanggan: ")
    no_hp = input("No. HP: ")

    print("\nPilih Paket: 1.Cuci-Setrika (4500) | 2.Setrika (3500) | 3.Cuci Kering (3000) | 4.Express (7000)")
    kode_layanan = input("Masukkan kode layanan (1-4): ")

    if kode_layanan == '1':
        nama_layanan = "Cuci Setrika Reguler"
        tarif_per_kg = 4500
    elif kode_layanan == '2':
        nama_layanan = "Setrika Saja"
        tarif_per_kg = 3500
    elif kode_layanan == '3':
        nama_layanan = "Cuci Kering"
        tarif_per_kg = 3000
    elif kode_layanan == '4':
        nama_layanan = "Express Cuci Setrika"
        tarif_per_kg = 7000
    else:
        print("ERROR: Kode layanan tidak valid!")
        return

    try:
        berat_kg = float(input("Berat (kg): "))
    except ValueError:
        print("ERROR: Input berat harus berupa angka!")
        return

    if berat_kg <= 0:
        print("ERROR: Berat pakaian harus lebih besar dari 0 kg!")
        return

    if berat_kg > MAX_KAPASITAS_MESIN:
        print("\nPERINGATAN: Beban cucian melebihi kapasitas maksimal mesin (8.0 kg)!")
        print("Sesuai SOP 1 Mesin 1 Pelanggan, cucian disarankan dipisah menjadi 2 mesin.\n")

    deterjen_butuh = berat_kg * 100   # 100 ml per kg
    pewangi_butuh  = berat_kg * 50    # 50 ml per kg

    if (stok_deterjen_ml < deterjen_butuh) or (stok_pewangi_ml < pewangi_butuh):
        print("PERINGATAN: Persediaan bahan baku menipis! Harap segera lakukan restock.\n")

    subtotal = berat_kg * tarif_per_kg
    total_bayar = subtotal
    print(f"Total Tagihan: Rp {total_bayar:,.0f}")

    raw_uang_tunai = input("Uang Tunai Pembayaran: ")
    cleaned_uang_tunai = bersihkan_input_uang(raw_uang_tunai)

    try:
        uang_tunai = float(cleaned_uang_tunai)
    except ValueError:
        print("ERROR: Input pembayaran harus berupa angka! (Contoh: 36000 atau Rp 36.000)")
        return

    if uang_tunai >= total_bayar:
        kembalian = uang_tunai - total_bayar
        stok_deterjen_ml -= deterjen_butuh
        stok_pewangi_ml -= pewangi_butuh
        status_cucian = "Dalam Proses Pencucian"
        id_trx = Generate_ID_Transaksi()

        Simpan_Transaksi_CSV(id_trx, tgl_trx, nama_pelanggan, no_hp, nama_layanan, berat_kg, total_bayar, uang_tunai, kembalian, status_cucian)
        Update_Stok_CSV(stok_deterjen_ml, stok_pewangi_ml)

        print("\n==================================================")
        print("        NOTA TRANSAKSI WASH SMILE LAUNDRY        ")
        print("==================================================")
        print(f"No. Nota   : {id_trx}")
        print(f"Pelanggan  : {nama_pelanggan} ({no_hp})")
        print(f"Layanan    : {nama_layanan}")
        print(f"Berat      : {berat_kg} kg")
        print(f"Total      : Rp {total_bayar:,.0f}")
        print(f"Bayar      : Rp {uang_tunai:,.0f}")
        print(f"Kembalian  : Rp {kembalian:,.0f}")
        print(f"Status     : {status_cucian}")
        print("==================================================")
        print("Terima Kasih atas Kepercayaan Anda di Wash Smile! ")
    else:
        print(f"ERROR: Uang tunai pembayaran kurang Rp {total_bayar - uang_tunai:,.0f}")
        print("Transaksi dibatalkan. Data tidak disimpan.")

if __name__ == '__main__':
    main()
```

## 5. Hasil Validasi Pemilik Usaha

- **Tanggal validasi**: [21-10-2026]
- **Feedback pemilik**: [Pemilik menyetujui seluruh kebutuhan fungsional (pencatatan transaksi kasir, pembatasan beban 8 kg per mesin cuci, pemotongan stok deterjen otomatis, dan laporan rekap omzet harian). Mitra menekankan bahwa pembayaran harus di awal (kasir tidak memproses cucian jika belum lunas tunai/QRIS).]
- **Perubahan setelah validasi**: [23-11-2026]
---

**Status**: ⬜ Draf → ⬜ Review Tim → ⬜ Validasi Pemilik → ⬜ Final (GATE 1)
