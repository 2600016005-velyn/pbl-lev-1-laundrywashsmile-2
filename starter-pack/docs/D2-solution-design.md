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
| **User Story 1 Pembukuan dan Pembayaran** | Sebagai (As a): staff Shift Wash Smile Laundry, Saya ingin (I want to): mencatat transaksi penerimaan laundry kiloan dan satuan secara digital, memvalidasi batas kapasitas mesin cuci (maksimal 8 kg per mesin sesuai aturan 1 mesin 1 pelanggan), serta menghitung otomatis total tagihan tarif layanan dan uang kembalian secara presisi, Sehingga (So that): waktu pelayanan di meja kasir berkurang drastis dari 60–90 detik menjadi < 30 detik per pelanggan, serta mengeliminasi risiko kesalahan perhitungan tarif maupun uang kembalian fisik.| Tinggi |
| 2 | **User Story 2 stok barang**|Sebagai (As a) : staff laundry, Saya ingin (I want to):memantau persediaan stok bahan baku (deterjen cair dan pewangi laundry) yang terpotong otomatis secara real-time berdasarkan beban berat cucian setiap transaksi berhasil, serta menerima notifikasi peringatan jika stok menipis di bawah ambang batas minimum (reorder point) Sehingga (So that): operasional pencucian tidak pernah terhenti akibat kehabisan bahan baku mendadak, pengadaan stok mandiri lebih terkontrol, dan selisih pencatatan stok bulanan dapat ditekan dari 3% menjadi di bawah 1%.
|
| 3 |**User Story 3 pengambilan pakaian**

- **Sebagai (As a):** staff Usaha Wash Smile Laundry (Ibu Nandya Aripta Sukma Yanti)
- **Saya ingin (I want to):** melihat dan mencetak ringkasan laporan rekapitulasi harian (total omzet uang masuk, rincian pembayaran tunai vs QRIS, total akumulasi berat cucian kg, dan jumlah transaksi yang diproses per shift) secara otomatis melalui sistem
- **Sehingga (So that):** pemilik dan staf tidak perlu lagi merekap tumpukan nota kertas fisik dan menghitung buku kas secara manual selama 10–30 menit setiap malam saat penutupan toko.
 | |
| 4 | *(tambah jika perlu)* | |

## 2. Kriteria Penerimaan

| # | Kriteria Penerimaan (terukur & dapat diuji) |
|---|---|
| 1 |**Skenario 1A: Transaksi Penjualan Berhasil (Happy Path)**| [Diberikan (Given):** Kasir berada pada layar menu transaksi utama aplikasi CLI Wash Smile Laundry, stok deterjen dan pewangi tersedia mencukupi (deterjen > 5.000 ml), dan tarif layanan Reguler Cuci-Setrika adalah Rp 4.500/kg.
- **Ketika (When):** Kasir menginput nama pelanggan "Fira", nomor HP "081234567890", memilih jenis layanan "1. Cuci Setrika Reguler", memasukkan berat cucian "4.5" kg (sesuai batas kapasitas mesin <= 8 kg), serta memasukkan nominal pembayaran tunai Rp 25.000 (total tagihan Rp 20.250).
- **Maka (Then):** Sistem memvalidasi transaksi berhasil, menampilkan struk bukti pembayaran digital di layar dengan nomor ID Transaksi (misal: TRX-001), rincian tagihan Rp 20.250, uang bayar Rp 25.000, uang kembalian Rp 4.750, memotong stok deterjen otomatis sebanyak 450 ml (100 ml/kg), dan menyimpan rekaman transaksi ke file data transaksi.csv.
] |
| 2 |**Skenario 1B: Penanganan Pembayaran Kurang / Overload Beban Mesin (Exception Path)**|[Diberikan (Given):** kasir memproses transaksi laundry kiloan dengan total tagihan yang dihitung sistem sebesar Rp 36.000 (untuk paket cucian reguler 8.0 kg) pada sistem kasir Wash Smile Laundry.
- **Ketika (When):** Kasir memasukkan nominal pembayaran tunai sebesar Rp 30.000 (atau jika kasir menginput berat beban cucian melebihi batas maksimal 8.0 kg dalam satu mesin tanpa split nota).
- **Maka (Then):** Sistem menolak proses penyimpanan transaksi, menampilkan pesan peringatan eror: "ERROR: Nominal pembayaran kurang Rp 6.000! Transaksi dibatalkan / silakan input ulang nominal yang valid", data transaksi tidak disimpan ke file database, dan persediaan stok deterjen tidak berkurang.
] |
| 3 | |

## 3. Success Metrics

| Metrik | Baseline (Sekarang) | Target | Cara Mengukur |
|---|---|---|---|
| [Durasi pelayanan transaksi per pelanggan] | [60-90 detik] | [<30 detik] | [Stopwatch sampel 10 transaksi kasir] |
| [Durasi rekapitulasi harian pemilik] | [10-30 menit] | [<5 menit] | [Uji coba langsung eksekusi fitur rekapitulasi harian] |

## 4. Desain Solusi

### 4.1 Konsep Solusi (ringkasan)

Prototipe CLI berbasis Python mencatat transaksi penerimaan laundry kiloan dan satuan secara digital, memvalidasi batas kapasitas mesin cuci (maksimal 8 kg per mesin sesuai aturan 1 mesin 1 pelanggan), serta menghitung otomatis total tagihan tarif layanan dan uang kembalian secara presisi, Sehingga waktu pelayanan di meja kasir berkurang drastis dari 60–90 detik menjadi < 30 detik per pelanggan, serta mengeliminasi risiko kesalahan perhitungan tarif maupun uang kembalian fisik yang lebih membantu kasir untuk lebih cepat menyelesaikan transaksi ke file data transaksi.csv.

### 4.2 Peta Komponen (IPO)

```
Input  ──▶  Proses  ──▶  Output
  │                           │
  └───── Data/Penyimpanan ────┘
```

- **Input**: [ID Transaksi (auto-generate TRX-XXX), Nama Pelanggan, Nomor HP/WhatsApp, Pilihan Kode Layanan (1: Cuci Setrika Reguler Rp 4.500/kg; 2: Setrika Saja Rp 3.500/kg; 3: Cuci Kering Rp 3.000/kg; 4: Express Cuci Setrika Rp 7.000/kg), Berat Cucian (kg), Nominal Uang Pembayaran Tunai (Rp).]
- **Proses**: [(1) Validasi berat cucian: jika berat_kg > 8.0 kg, berikan peringatan aturan 1 mesin 1 pelanggan (maks 8 kg) dan sarankan split 2 nota; (2) Hitung subtotal = berat_kg * tarif_layanan; (3) Cek nominal pembayaran: validasi uang_bayar >= subtotal; hitung uang_kembali = uang_bayar - subtotal; (4) Hitung konsumsi bahan baku: deterjen_terpakai = berat_kg * 100 ml, pewangi_terpakai = berat_kg * 50 ml; (5) Potong sisa stok pada data persediaan; (6) Generate record transaksi baru dengan timestamp.]
- **Output**: [Struk Nota Digital pada layar terminal kasir (menampilkan ID Transaksi, Tanggal/Jam, Nama Pelanggan, Jenis Layanan, Berat Cucian, Total Tagihan, Uang Bayar, Kembalian, Status "Dalam Proses Pencucian"), serta notifikasi peringatan jika sisa stok deterjen/pewangi mendekati batas minimum.]
- **Data/Penyimpanan**: [Menambahkan baris rekaman baru ke file data transaksi.csv (Append mode), dan memperbarui sisa volume deterjen dan pewangi pada file stok_bahan.csv (Overwrite mode).]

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
