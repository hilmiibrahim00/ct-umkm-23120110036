# 04 · Algorithm Design: Flowchart dan Pseudocode per Fitur Wajib

**Minggu:** PTS−1 · **Dinilai di:** PTS, kriteria *Algorithm (flowchart + pseudocode)* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Algorithm Design.** Setiap Fitur Wajib ditulis sebagai langkah yang cukup kaku untuk diterjemahkan ke kode, dan cukup jelas untuk dibaca pemilik UMKM. Bagian kasus tepi melatih **Evaluation**: kamu mencari di mana algoritmamu bisa salah sebelum kodenya ada.

## 1. Yang harus ada

Untuk **setiap** Fitur Wajib (FW1, FW2, dan seterusnya, sama dengan README bagian 5), ada empat bagian:

- [ ] **Input dan output**: data apa yang masuk (nama atribut dari `03`) dan apa yang keluar, termasuk pesan galat.
- [ ] **1 flowchart Mermaid** dengan node `Mulai` dan `Selesai`, dan **minimal 1 keputusan** (belah ketupat) yang punya **tepat 2 cabang berlabel** (misalnya `Ya` dan `Tidak`).
- [ ] **Pseudocode** yang memakai **nama atribut yang sama persis** dengan model data di `03`.
- [ ] **Minimal 1 kasus tepi**, dengan hasil yang diharapkan.

Ditambah satu bagian untuk seluruh file:

- [ ] **1 uji tangan** untuk FW yang paling rumit: satu contoh input yang kamu jalankan sendiri baris demi baris sampai keluar output.

## 2. Cara mengerjakan

### 2.1 Aturan pseudocode

- Kata kunci: `JIKA ... MAKA ... SELAIN ITU`, `UNTUK SETIAP ... DALAM ...`, `SELAMA`, `KEMBALIKAN`. Nama proses ditulis `NAMA_PROSES(input)`.
- Satu langkah satu baris. Isi blok ditulis menjorok.
- Tidak ada kata yang tidak bisa diprogram: "secukupnya", "segera", "biasanya", "kalau perlu".
- Angka aturan ditulis jelas, dan asalnya ada di `03` (misalnya `estimasiHari` dari pola P2).

### 2.2 Aturan flowchart

- Oval untuk mulai dan selesai: `S(["Mulai"])`. Kotak untuk langkah: `A["Hitung total"]`. Belah ketupat untuk keputusan: `D{"Stok kurang dari 5?"}`.
- Setiap keputusan punya tepat 2 cabang berlabel: `D -- "Ya" --> ...` dan `D -- "Tidak" --> ...`. Cabang tanpa label adalah tempat bug bersembunyi.
- Perulangan digambar sebagai panah yang kembali ke keputusan sebelumnya.
- Label selalu diberi tanda kutip, dan jangan memakai `end` sebagai ID node.

### 2.3 Mencari kasus tepi

Bug paling sering muncul di batas, bukan di tengah. Tanyakan untuk setiap input:

- Bagaimana kalau kosong, nol, atau negatif?
- Bagaimana kalau tepat di batas aturan, dan satu langkah di luar batas?
- Bagaimana kalau datanya sangat banyak atau sangat besar?
- Bagaimana kalau ada dua pilihan sekaligus, atau data yang sama dimasukkan dua kali?
- Bagaimana kalau hasilnya jatuh di hari libur atau jam tutup?

Kasus tepi di sini menjadi bahan kasus uji di `05-testing.md`.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini hanya menunjukkan **satu** fitur (FW2), dan FW2 juga dipilih untuk uji tangan karena paling rumit. File milikmu memuat empat bagian untuk **setiap** FW, ditambah satu uji tangan.

### FW2 · Janji ambil otomatis

**Input:** `tglMasuk` (tanggal), `kodePekerjaan` (daftar kode), tabel `JENIS_PEKERJAAN` (`kode`, `estimasiHari`).
**Output:** `janjiAmbil` (tanggal), atau pesan galat. Kios tutup hari Minggu, jadi lama pengerjaan dihitung dalam hari kerja.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca tglMasuk dan kodePekerjaan"]
    I --> D1{"kodePekerjaan kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Pilih minimal satu pekerjaan"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> L0["lama ← 0"]
    L0 --> D2{"Masih ada kode yang belum dicek?"}
    D2 -- "Ya" --> D3{"Kode ada di JENIS_PEKERJAAN?"}
    D3 -- "Tidak" --> E2["Tampilkan galat: Pekerjaan tidak dikenal"]
    E2 --> X
    D3 -- "Ya" --> M["lama ← MAKS(lama, estimasiHari)"]
    M --> D2
    D2 -- "Tidak" --> J0["janjiAmbil ← tglMasuk; sisa ← lama"]
    J0 --> D4{"sisa > 0?"}
    D4 -- "Ya" --> J1["janjiAmbil ← janjiAmbil + 1 hari"]
    J1 --> D5{"janjiAmbil hari Minggu?"}
    D5 -- "Ya" --> D4
    D5 -- "Tidak" --> J2["sisa ← sisa - 1"]
    J2 --> D4
    D4 -- "Tidak" --> O["Tampilkan janjiAmbil"]
    O --> X
```

**Pseudocode**

```text
HITUNG_JANJI_AMBIL(tglMasuk, kodePekerjaan, JENIS_PEKERJAAN)
  JIKA kodePekerjaan kosong MAKA
    KEMBALIKAN galat "Pilih minimal satu pekerjaan"
  lama ← 0
  UNTUK SETIAP kode DALAM kodePekerjaan
    JIKA kode tidak ada di JENIS_PEKERJAAN MAKA
      KEMBALIKAN galat "Pekerjaan tidak dikenal: " + kode
    lama ← MAKS(lama, JENIS_PEKERJAAN[kode].estimasiHari)
  janjiAmbil ← tglMasuk
  sisa ← lama
  SELAMA sisa > 0
    janjiAmbil ← janjiAmbil + 1 hari
    JIKA janjiAmbil bukan hari Minggu MAKA
      sisa ← sisa - 1
  KEMBALIKAN janjiAmbil
```

`MAKS`, bukan jumlah: jam T11 (mesin dan kaca) selesai dalam 4 hari kerja, sama dengan lama mesin saja. Cek ke data `01`: dengan aturan ini, 20 dari 20 tiket contoh selesai paling lambat pada janji ambilnya.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `kodePekerjaan` kosong | Galat "Pilih minimal satu pekerjaan"; tiket tidak disimpan | FW1: setiap tiket memuat pekerjaan |
| K2 | Masuk Sabtu, pekerjaan `KCA` (1 hari) | `janjiAmbil` = Senin, Minggu dilewati | Kios tutup Minggu (`01`) |
| K3 | Pekerjaan `MSN` dan `KCA` sekaligus | `lama` = 4, bukan 5 | Pola P2 dan tiket T11 |

**Uji tangan (FW2, fitur paling rumit):** masuk Rabu, `kodePekerjaan` = `["MSN", "KCA"]`

| Langkah | `lama` | `janjiAmbil` | `sisa` |
|---|---|---|---|
| Kode `MSN`: MAKS(0, 4) | 4 | | |
| Kode `KCA`: MAKS(4, 1) | 4 | | |
| Mulai hitung hari | 4 | Rabu | 4 |
| +1 hari | 4 | Kamis | 3 |
| +1 hari | 4 | Jumat | 2 |
| +1 hari | 4 | Sabtu | 1 |
| +1 hari, Minggu dilewati | 4 | Minggu | 1 |
| +1 hari | 4 | Senin | 0 |

Output: `janjiAmbil` = **Senin**.

## 4. Cek sebelum commit

- [ ] Setiap FW di README punya bagian di file ini.
- [ ] Setiap flowchart punya Mulai, Selesai, dan keputusan dengan dua cabang berlabel, serta tampil sebagai gambar di github.com.
- [ ] Nama atribut di pseudocode sama persis dengan model data di `03`.
- [ ] Setiap FW punya minimal 1 kasus tepi, dan ada 1 uji tangan untuk FW paling rumit yang sudah kujalankan sendiri.
- [ ] Langkah dan keputusan di flowchart sama dengan pseudocode-nya (cek diri, supaya kode nanti tidak bingung mengikuti yang mana).

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

Salin blok FW di bawah ini sekali untuk setiap FW. Nomori kasus tepi berurutan di seluruh file (K1, K2, dan seterusnya). Uji tangan ditulis sekali saja, di bagian paling bawah.

### FW1 · Pilih lauk

**Input:** `idTransaksi` (teks), `kodeMenu` (teks), `jumlah` (angka), dan data `MENU` (`kodeMenu`, `namaMenu`, `harga`).

**Output:** Data `DETAIL_TRANSAKSI` berupa `idDetail`, `idTransaksi`, `kodeMenu`, `jumlah`, dan `subtotal`, atau pesan galat jika menu tidak ditemukan atau jumlah tidak valid.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Masukkan kodeMenu dan jumlah"]
    I --> D1{"kodeMenu tersedia di MENU?"}
    D1 -- "Tidak" --> E1["Tampilkan galat: Menu tidak ditemukan"]
    E1 --> X(["Selesai"])
    D1 -- "Ya" --> D2{"jumlah lebih dari 0?"}
    D2 -- "Tidak" --> E2["Tampilkan galat: Jumlah harus lebih dari 0"]
    E2 --> X
    D2 -- "Ya" --> P["Ambil namaMenu dan harga dari MENU"]
    P --> H["Hitung subtotal = harga x jumlah"]
    H --> B["Buat DETAIL_TRANSAKSI"]
    B --> O["Tampilkan menu dan subtotal"]
    O --> X
```

**Pseudocode**

```text
PILIH_LAUK(idTransaksi, kodeMenu, jumlah, MENU)
  JIKA kodeMenu tidak ada di MENU MAKA
    KEMBALIKAN galat "Menu tidak ditemukan"
  JIKA jumlah <= 0 MAKA
    KEMBALIKAN galat "Jumlah harus lebih dari 0"
  namaMenu ← MENU[kodeMenu].namaMenu
  harga ← MENU[kodeMenu].harga
  subtotal ← harga * jumlah
  idDetail ← BUAT_ID_UNIK()
  SIMPAN DETAIL_TRANSAKSI(idDetail, idTransaksi, kodeMenu, jumlah, subtotal)
  KEMBALIKAN idDetail, namaMenu, jumlah, subtotal
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `kodeMenu` tidak ditemukan di data `MENU` | Menampilkan galat "Menu tidak ditemukan" dan detail transaksi tidak disimpan. | FW1 |
| K2 | `jumlah` bernilai 0 | Menampilkan galat "Jumlah harus lebih dari 0" dan detail transaksi tidak disimpan. | FW1 |
| K3 | `jumlah` bernilai negatif, misalnya -2 | Menampilkan galat "Jumlah harus lebih dari 0" dan detail transaksi tidak disimpan. | FW1 |

### FW2 · `Hitung total pembayaran`

**Input:** `idTransaksi` (teks) dan daftar `DETAIL_TRANSAKSI` yang berisi `idTransaksi` dan `subtotal` (angka).

**Output:** `total` (angka) yang merupakan hasil penjumlahan seluruh `subtotal`, atau pesan galat jika tidak ada menu yang dipilih.

**Flowchart**

flowchart TD
    S(["Mulai"]) --> I["Baca idTransaksi dan daftar DETAIL_TRANSAKSI"]
    I --> D1{"Ada detail transaksi?"}
    D1 -- "Tidak" --> E["Tampilkan galat: Belum ada menu yang dipilih"]
    E --> X(["Selesai"])
    D1 -- "Ya" --> A["total = 0"]
    A --> B["Ambil subtotal detail transaksi"]
    B --> C["total = total + subtotal"]
    C --> D["Periksa detail transaksi berikutnya"]
    D --> F{"Masih ada detail transaksi?"}
    F -- "Ya" --> B
    F -- "Tidak" --> G["Simpan total ke TRANSAKSI"]
    G --> H["Tampilkan total pembayaran"]
    H --> X
```

**Pseudocode**

```text
HITUNG_TOTAL(idTransaksi, DETAIL_TRANSAKSI)
  daftarDetail ← CARI_DETAIL(idTransaksi)

  JIKA daftarDetail kosong MAKA
    KEMBALIKAN galat "Belum ada menu yang dipilih"

  total ← 0

  UNTUK SETIAP detail DALAM daftarDetail
    total ← total + detail.subtotal

  SIMPAN total KE TRANSAKSI[idTransaksi]
  KEMBALIKAN total
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K4 | Tidak ada menu yang dipilih dalam transaksi | Menampilkan galat "Belum ada menu yang dipilih" dan total tidak disimpan. | FW1, FW2 |
| K5 | Hanya ada satu menu Telur dengan `subtotal` Rp10.000 | `total` menghasilkan Rp10.000. | FW2 |
| K6 | Terdapat tiga menu: Ayam Rp12.000, Sawi Rp3.000, dan Orek Rp3.000 | `total` menghasilkan Rp18.000. | FW2 |

### FW3 · `Hitung kembalian`

**Input:** `idTransaksi` (teks), `total` (angka), dan `uangBayar` (angka).

**Output:** `kembalian` (angka) hasil pengurangan `uangBayar` dengan `total`, atau pesan galat jika uang pembayaran kurang atau tidak valid.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca total dan uangBayar"]
    I --> D1{"uangBayar valid dan lebih dari atau sama dengan total?"}
    D1 -- "Tidak" --> E["Tampilkan galat: Uang pembayaran kurang atau tidak valid"]
    E --> X(["Selesai"])
    D1 -- "Ya" --> A["kembalian = uangBayar - total"]
    A --> B["Simpan kembalian ke TRANSAKSI"]
    B --> C["Tampilkan jumlah kembalian"]
    C --> X
```

**Pseudocode**

```text
HITUNG_KEMBALIAN(idTransaksi, total, uangBayar)
  JIKA uangBayar < 0 ATAU uangBayar < total MAKA
    KEMBALIKAN galat "Uang pembayaran kurang atau tidak valid"

  kembalian ← uangBayar - total
  SIMPAN kembalian KE TRANSAKSI[idTransaksi]
  KEMBALIKAN kembalian
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K7 | `uangBayar` bernilai 0 sedangkan `total` Rp18.000 | Menampilkan galat "Uang pembayaran kurang atau tidak valid" dan kembalian tidak disimpan. | FW3 |
| K8 | `uangBayar` lebih kecil dari `total`, misalnya Rp10.000 sedangkan `total` Rp18.000 | Menampilkan galat "Uang pembayaran kurang atau tidak valid" dan transaksi belum diselesaikan. | FW3 |
| K9 | `uangBayar` sama dengan `total`, yaitu Rp18.000 | `kembalian` menghasilkan Rp0. | FW3 |
| K10 | `uangBayar` Rp20.000 dan `total` Rp18.000 | `kembalian` menghasilkan Rp2.000. | FW3 |

### FW4 · `Rekap penjualan harian`

**Input:** `tanggal` (tanggal), daftar `TRANSAKSI` yang berisi `idTransaksi`, `tanggal`, dan `total`.

**Output:** Daftar transaksi pada tanggal yang dipilih dan jumlah keseluruhan `total` penjualan harian, atau pesan jika belum ada transaksi pada tanggal tersebut.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Masukkan tanggal yang ingin direkap"]
    I --> A["Ambil seluruh data TRANSAKSI"]
    A --> D1{"Ada transaksi pada tanggal tersebut?"}
    D1 -- "Tidak" --> E["Tampilkan pesan: Belum ada transaksi"]
    E --> X(["Selesai"])
    D1 -- "Ya" --> B["totalPenjualan = 0"]
    B --> C["Ambil transaksi pada tanggal yang dipilih"]
    C --> D["totalPenjualan = totalPenjualan + total"]
    D --> F{"Masih ada transaksi berikutnya?"}
    F -- "Ya" --> C
    F -- "Tidak" --> G["Tampilkan daftar transaksi dan totalPenjualan"]
    G --> X
```

**Pseudocode**

```text
REKAP_PENJUALAN_HARIAN(tanggal, TRANSAKSI)
  daftarTransaksi ← CARI_TRANSAKSI_BERDASARKAN_TANGGAL(tanggal)

  JIKA daftarTransaksi kosong MAKA
    totalPenjualan ← 0
    KEMBALIKAN pesan "Belum ada transaksi pada tanggal tersebut", totalPenjualan

  totalPenjualan ← 0

  UNTUK SETIAP transaksi DALAM daftarTransaksi
    totalPenjualan ← totalPenjualan + transaksi.total

  KEMBALIKAN daftarTransaksi, totalPenjualan
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K11 | Tidak ada transaksi pada tanggal yang dipilih | Menampilkan pesan "Belum ada transaksi pada tanggal tersebut" dan total penjualan bernilai 0. | FW4 |
| K12 | Hanya terdapat satu transaksi dengan `total` Rp15.000 pada tanggal yang dipilih | `totalPenjualan` menghasilkan Rp15.000. | FW4 |
| K13 | Terdapat tiga transaksi dengan `total` Rp15.000, Rp20.000, dan Rp10.000 pada tanggal yang sama | `totalPenjualan` menghasilkan Rp45.000. | FW4 |
| K14 | Terdapat transaksi pada tanggal berbeda | Hanya transaksi yang tanggalnya sesuai pilihan yang dimasukkan ke rekap. | FW4 |

### Uji tangan: FW2 – Hitung total pembayaran

Input yang dicoba: `idTransaksi` = `TRX001`, dengan tiga detail transaksi berikut:

- Ayam: `subtotal` Rp12.000
- Sawi: `subtotal` Rp3.000
- Orek: `subtotal` Rp3.000

| Langkah | `subtotal` | `total` |
|---|---:|---:|
| Inisialisasi total | - | Rp0 |
| Menambahkan Ayam | Rp12.000 | Rp12.000 |
| Menambahkan Sawi | Rp3.000 | Rp15.000 |
| Menambahkan Orek | Rp3.000 | Rp18.000 |
| Seluruh detail transaksi selesai diperiksa | - | Rp18.000 |

Output: `total` = **Rp18.000**. Total pembayaran berhasil dihitung dan disimpan pada transaksi `TRX001`.