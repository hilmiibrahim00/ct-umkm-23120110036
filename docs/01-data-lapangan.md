# 01 · Data Lapangan

**Minggu:** PTS−4 · **Dinilai di:** PTS, kriteria *Pattern & data lapangan* (15 poin, bersama bagian pola di `03`)

> [!TIP]
> **Pilar CT yang dilatih: Pattern Recognition.** Pola hanya bisa ditemukan dari data yang nyata. Minggu ini kamu mengumpulkan bahan mentahnya: kejadian, angka, dan kutipan. Kamu belum menyimpulkan apa-apa; menghitung pola dilakukan di `03`.

## 1. Yang harus ada

Pilih **satu jalur**. Minimum terpenuhi kalau satu jalur lengkap. Dua jalur yang sama-sama setengah jadi (misalnya 2 narasumber dan 10 transaksi) **tidak** memenuhi minimum.

**Jalur A: minimal 3 narasumber**

- [ ] 3 orang berbeda (kode `N1`, `N2`, `N3`) yang benar-benar terlibat dengan jenis UMKM kasusmu: pemilik, karyawan, atau pelanggan tetap.
- [ ] Setiap narasumber menjawab **minimal 5 pertanyaan** tentang kejadian yang sudah terjadi (bukan pendapat atau rencana).
- [ ] Setiap narasumber punya **minimal 1 kutipan langsung**.

**Jalur B: minimal 20 data transaksi**

- [ ] **20 baris** transaksi nyata (kode `T01` sampai `T20`), dari catatan pemilik (dengan izin) atau dari pengamatanmu langsung.
- [ ] Setiap baris punya **minimal 5 kolom** terisi.

**Kedua jalur**

- [ ] Bagian "Sumber dan izin" terisi: dari mana data didapat, bagaimana caranya, dan izin yang diberikan.
- [ ] **Minimal 3 temuan awal**, masing-masing menyebut kode buktinya (misalnya `N2`, `T05`).
- [ ] Tidak ada data pribadi (lihat 2.3).

Data yang dikarang, oleh kamu sendiri atau oleh AI, tidak dihitung. Nilai plus: minimal satu narasumber (Jalur A) adalah **pemilik** UMKM nyata yang sejenis dengan kasusmu, dan izinnya tercatat. Plus ini menaikkan nilai satu tingkat, hanya kalau hitungan polamu di `03` cocok dengan data di file ini.

## 2. Cara mengerjakan

### 2.1 Wawancara singkat: tanya kejadian, bukan pendapat

Pakai tiga aturan dari Rob Fitzpatrick, *The Mom Test* (2013):

1. Bicarakan hidup dan pekerjaan mereka, bukan ide aplikasimu.
2. Tanyakan kejadian spesifik yang sudah terjadi, bukan pendapat atau rencana ke depan.
3. Lebih banyak mendengar daripada bicara.

Orang cenderung menjawab "iya, bagus" kalau ditanya pendapat, supaya sopan. Kejadian nyata lebih sulit dikarang. Bandingkan:

| Pertanyaan buruk (pendapat atau masa depan) | Pertanyaan baik (kejadian nyata) |
|---|---|
| "Bapak butuh aplikasi tiket servis?" | "Kapan terakhir ada jam pelanggan yang tertukar? Ceritakan dari awal." |
| "Janji ambil sering meleset, ya?" | "Minggu lalu, berapa pelanggan yang datang tapi jamnya belum jadi?" |
| "Berapa lama biasanya servis mesin?" | "Jam terakhir yang diservis mesinnya, masuk hari apa dan selesai hari apa?" |
| "Kalau ada aplikasinya, Bapak mau pakai?" | "Sekarang titipan jam dicatat di mana? Boleh saya lihat?" |

Tips praktis:

- 10 sampai 15 menit per narasumber cukup. Siapkan 6 sampai 8 pertanyaan, pakai minimal 5.
- Setiap jawaban yang menarik, susul dengan "Lalu apa yang Bapak/Ibu lakukan?" atau "Itu terjadi berapa kali bulan ini?"
- Catat angka, nama hari, dan kejadian. Jangan mencatat kesimpulanmu sendiri sebagai jawaban.
- Jangan menceritakan ide aplikasimu sampai wawancara selesai.

### 2.2 Mengumpulkan 20 transaksi

1. Tentukan kolom dulu (minimal 5), misalnya waktu, barang atau jasa, jumlah, harga, dan catatan masalah.
2. Ambil 20 transaksi **berturut-turut**, bukan memilih yang menarik saja. Pilihan yang disaring membuat pola palsu.
3. Tulis sumbernya: buku nota pemilik, rekap kasir, atau pengamatan langsung di jam tertentu.

### 2.3 Izin dan privasi

Repo kamu **public**. Siapa pun bisa membacanya.

- Minta izin lisan, jelaskan bahwa data dipakai untuk tugas kuliah dan akan tampil di internet tanpa nama. Tulis hasilnya: `Izin: ya (lisan)`.
- Pakai kode: narasumber `N1`, pelanggan `P-01`, transaksi `T01`.
- **Jangan** menulis nama lengkap, nomor HP, alamat rumah, plat nomor, atau foto wajah. Jangan mengunggah foto nota yang memuat nama atau nomor pelanggan.
- Nama usaha hanya ditulis kalau pemiliknya mengizinkan. Kalau tidak, tulis jenis dan wilayahnya, misalnya "laundry kiloan dekat kampus".

Dasar hukumnya: UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi.

> [!CAUTION]
> **Data pribadi nyata di repo menurunkan nilai.** Kalau nama lengkap, nomor HP, alamat rumah, plat nomor, atau foto wajah narasumber atau pelanggan ada di file mana pun di repo, kriteria *Pattern & data lapangan* di PTS langsung bernilai Kurang. Di PAS, data pribadi nyata di repo atau di video membuat kriteria *Prototipe* langsung Kurang.

### 2.4 Peran AI minggu ini

AI boleh membantu menyusun daftar pertanyaan atau memeriksa apakah pertanyaanmu menanyakan pendapat. AI **tidak boleh** mengarang jawaban atau transaksi. Catat pemakaiannya di `prompt-journal.md`.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto** (kios servis jam kecil; masalahnya: jam pelanggan tertukar dan janji ambil sering meleset). Kasus ini tidak ada di bank kasus. **Data fiktif untuk keperluan pembelajaran.** Contoh ini memakai Jalur B.

**Jalur:** B (transaksi)

**Sumber dan izin:** buku nota Pak Darto, 20 tiket berturut-turut sejak Senin pekan pertama pengamatan. Disalin di kios dengan izin lisan Pak Darto (`Izin: ya (lisan)`). Nama dan nomor HP pelanggan tidak disalin. Hari ditulis sebagai "hari ke-": hari ke-1 = Senin, hari ke-7 = Minggu (kios tutup).

<details>
<summary><b>Lihat 20 baris transaksi contoh</b></summary>

| Kode | Masuk (hari ke-) | Pekerjaan | Ciri jam | Janji ambil (hari ke-) | Selesai (hari ke-) | Biaya (Rp) | Catatan |
|---|---|---|---|---|---|---|---|
| T01 | 1 | Baterai | analog perak, rantai | 1 | 1 | 25.000 | |
| T02 | 1 | Mesin | analog hitam, kulit | 3 | 4 | 150.000 | pelanggan datang hari ke-3, belum jadi |
| T03 | 2 | Tali | digital hitam, karet | 2 | 2 | 35.000 | |
| T04 | 2 | Kaca | analog emas, rantai | 4 | 3 | 60.000 | |
| T05 | 2 | Baterai | digital biru, karet | 2 | 2 | 25.000 | |
| T06 | 3 | Mesin | analog hitam, kulit | 5 | 8 | 150.000 | tertukar dengan T02 |
| T07 | 3 | Baterai | analog putih, kulit | 3 | 3 | 25.000 | |
| T08 | 4 | Kaca | digital hitam, karet | 6 | 5 | 60.000 | |
| T09 | 4 | Baterai | analog perak, rantai | 4 | 4 | 25.000 | |
| T10 | 4 | Tali | analog cokelat, kulit | 4 | 4 | 40.000 | |
| T11 | 5 | Mesin + Kaca | analog perak, rantai | 8 | 10 | 200.000 | pelanggan tanya lewat WA 2 kali |
| T12 | 5 | Baterai | digital hitam, karet | 5 | 5 | 25.000 | |
| T13 | 6 | Kaca | analog emas, kulit | 8 | 8 | 60.000 | |
| T14 | 6 | Baterai | analog hitam, kulit | 6 | 6 | 25.000 | |
| T15 | 8 | Mesin | analog hitam, kulit | 10 | 11 | 150.000 | hampir tertukar dengan T16 |
| T16 | 8 | Kaca | analog hitam, kulit | 10 | 9 | 60.000 | hampir tertukar dengan T15 |
| T17 | 9 | Tali | digital putih, karet | 9 | 9 | 35.000 | |
| T18 | 9 | Baterai | analog emas, rantai | 9 | 9 | 25.000 | |
| T19 | 10 | Mesin | digital hitam, karet | 12 | 13 | 150.000 | |
| T20 | 11 | Baterai | analog perak, kulit | 11 | 11 | 25.000 | |

</details>

**Temuan awal**

| Kode | Temuan | Bukti |
|---|---|---|
| TA1 | Ganti baterai dan ganti tali selalu selesai di hari yang sama dengan hari masuk. | T01, T03, T05, T07, T09, T10, T12, T14, T17, T18, T20 |
| TA2 | Janji ambil yang meleset selalu pekerjaan mesin. | T02, T06, T11, T15, T19 |
| TA3 | Jam yang tertukar atau hampir tertukar sama-sama analog hitam bertali kulit, dan semuanya menginap. | T02, T06, T15, T16 |

Perhatikan: temuan awal hanya menyebut apa yang terlihat. Menghitung dan menyimpulkan baru dilakukan di `03`.

## 4. Cek sebelum commit

- [ ] Satu jalur sudah lengkap: 3 narasumber dengan masing-masing 5 pertanyaan dan 1 kutipan, **atau** 20 baris transaksi dengan 5 kolom.
- [ ] Setiap pertanyaan menanyakan kejadian yang sudah terjadi, bukan pendapat atau rencana.
- [ ] Ada 3 temuan awal dan setiap temuan menyebut kode buktinya.
- [ ] Tidak ada nama lengkap, nomor HP, alamat, plat nomor, atau foto wajah di file ini.
- [ ] Bagian jalur yang tidak dipakai (5.3A atau 5.3B) sudah dihapus.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### 5.1 Jalur yang dipilih

`A Narasumber`

### 5.2 Sumber dan izin

`Data diperoleh melalui wawancara langsung secara tatap muka dengan tiga narasumber, yaitu pemilik warung (N1), penjaga/kasir (N2), dan pembeli (N3). Wawancara dilakukan pada 8 Desember 2026. Seluruh narasumber telah memberikan izin secara lisan untuk menggunakan jawaban wawancara sebagai data tugas kuliah. Identitas pribadi narasumber tidak dicantumkan.`

### 5.3A Narasumber 

#### N1

| | |
|---|---|
| Peran | `pemilik warung` |
| Hubungan dengan kasus | `Sama-sama mengelola warung nasi dan masih manual untuk mencatat penjualan` |
| Cara dan lama | `tatap muka selama sekitar 15 menit` |
| Izin | `assalamualaikum bu, saya izin untuk wawancara sebentar untuk kegiatan kampus mengenai warteg bapak ibu` |

| No | Pertanyaan | Jawaban ringkas |
|---|---|---|
| 1 | `Selama ini gimana cara ibu mencatatan penjualan?` | `Saya memperhatikan bahan yang habis. Untuk sayuran, pembelian dilakukan setiap hari, sedangkan daging dibeli setiap minggu.` |
| 2 | `Kira-kira gimana cara ibu tahu penjualan harian dapat berapa atau omset hariannya kira-kira berapa?` | `Saya belum mengetahui jumlah omzet harian secara pasti. Perkiraannya hampir Rp1 juta, tetapi biasanya saya menghitung pemasukan dan pengeluaran bahan secara mingguan.` |
| 3 | `Apa ibu pernah susah atau punya kendala dalam mencatat penjualan harian?` | `Untuk mengetahui hasil penjualan, saya biasanya membandingkan pengeluaran bahan dengan hasil penjualan hari itu. Namun, yang dicatat hanya nominalnya saja.` |
| 4 | `Bagaimana ibu tau menu mana yang paling sering dibeli oleh pelanggan ibu?` | `Menu yang paling sering dibeli biasanya telur dadar dan orek basah. Sementara itu, pilihan lauk lainnya bergantung pada selera masing-masing pelanggan.` |
| 5 | `Kalau misal ibu punya aplikasi untuk kasir, fitur apa yang ibu mau untuk membantu ibu mengelola warung?` | `Saya ingin aplikasi kasir yang menyediakan daftar menu lauk. Saya juga berharap pembayaran melalui QRIS dapat dilakukan.` |

Kutipan langsung: "`Kalau untuk penjualan harian biasanya ibu hitung dari Pengeluaran bahan dikurang sama hasil penjualan hari ini, yang dicatat cuma nominal aja.`"

#### N2

| | |
|---|---|
| Peran | `Penjaga/kasir` |
| Hubungan dengan kasus | `Terlibat dalam melayani pelanggan, menghitung pembayaran, dan membantu kegiatan penjualan warung` |
| Cara dan lama | `Dengan melakukan wawancara langsung pada 8 Desember 2026` |
| Izin | `assalamualaikum pak, saya izin untuk wawancara sebentar untuk kegiatan kampus mengenai warteg bapak dan ibu` |

| No | Pertanyaan | Jawaban ringkas |
|---|---|---|
| 1 | `Ketika menjaga warung, bagaimana biasanya Anda mencatat pesanan dan lauk yang dipilih pelanggan?` | `Pelanggan biasanya menyebutkan nasi dan lauk yang dipilih. Saya kemudian mencatat pesanannya di kertas atau nota sebelum menyiapkan pesanan tersebut.` |
| 2 | `Bagaimana cara Anda menghitung total harga makanan ketika pelanggan membeli beberapa lauk?` | `Saya menjumlahkan harga nasi dan setiap lauk yang dipilih pelanggan untuk mengetahui total pembayaran. Penghitungan dilakukan secara manual atau dengan bantuan kalkulator.` |
| 3 | `Apakah pernah terjadi kesalahan atau kebingungan saat menghitung total pembayaran pelanggan? Bisa ceritakan contohnya?` | `Ketika warung sedang ramai, terkadang saya mengalami kesalahan dalam mencatat pesanan atau menghitung pembayaran. Contohnya, ada lauk yang terlewat sehingga saya perlu memeriksa dan menghitung ulang pesanan.` |
| 4 | `Bagaimana biasanya Anda menghitung dan memberikan uang kembalian kepada pelanggan?` | `Saya menghitung uang kembalian dengan mengurangi uang yang dibayarkan pelanggan dengan total harga makanan. Penghitungan dilakukan secara manual dan terkadang menggunakan kalkulator.` |
| 5 | `Setelah selesai menjaga warung, bagaimana Anda menyampaikan atau mencatat hasil penjualan kepada pemilik?` | `Setelah selesai menjaga warung, saya menyampaikan hasil penjualan kepada pemilik berdasarkan uang yang terkumpul dan catatan transaksi. Rekapitulasi masih dilakukan secara sederhana dan belum merinci penjualan setiap menu.` |

Kutipan langsung: "`Biasanya pelanggan menyebutkan lauk yang diambil, nanti saya catat di kertas atau nota`"

#### N3

| | |
|---|---|
| Peran | `Pembeli` |
| Hubungan dengan kasus | `Melakukan proses pemilihan lauk dan melakukan pembayaran` |
| Cara dan lama | `Dengan melakukan wawancara langsung pada 8 Desember 2026` |
| Izin | `selamat sore mas, saya boleh izin melakukan wawancara sebentar untuk kegiatan kampus mengenai pembelian di warteg ini?` |

| No | Pertanyaan | Jawaban ringkas |
|---|---|---|
| 1 | `Ketika membeli makanan di warteg ini, bagaimana biasanya Anda memilih lauk yang ingin dibeli?` | `Saya melihat lauk yang tersedia di etalase, memilih beberapa lauk sesuai selera, lalu menyampaikan pilihan tersebut kepada penjaga warung.` |
| 2 | `Bagaimana Anda mengetahui total harga makanan setelah memilih beberapa lauk?` | `Setelah memilih nasi dan lauk, saya menunggu penjaga warung menghitung total harganya. Setelah itu, penjaga warung memberi tahu jumlah yang harus saya bayar.` |
| 3 | `Pernahkah Anda mengalami proses penghitungan harga yang cukup lama ketika membeli makanan? Bisa ceritakan pengalaman tersebut?` | `Pernah, terutama ketika warung sedang ramai. Saya harus menunggu penjaga warung menghitung harga setiap lauk yang saya pilih sebelum mengetahui total pembayaran.` |
| 4 | `Ketika membayar dengan uang tunai, bagaimana proses Anda menerima uang kembalian dari penjaga warung?` | `Saya menyerahkan uang tunai kepada penjaga warung, kemudian menunggu penjaga menghitung uang kembalian berdasarkan total harga makanan yang saya beli.` |
| 5 | `Pernahkah Anda mengalami kesalahan dalam perhitungan harga atau uang kembalian saat membeli makanan? Bisa ceritakan kejadiannya?` | `Saya pernah memastikan kembali jumlah pembayaran dan uang kembalian yang diterima, terutama ketika warung sedang ramai karena khawatir terjadi kesalahan perhitungan.` |

Kutipan langsung: "`Pernah, apalagi pas lagi ramai. Saya terkadang harus menunggu penjaga warung menghitung harga setiap lauk yang saya pilih sebelum mengetahui total pembayaran`"


### 5.4 Temuan awal

| Kode | Temuan | Bukti |
|---|---|---|
| TA1 | `Pemilik belum memiliki pencatatan penjualan harian secara terperinci` | `N1` |
| TA2 | `Pemilik memperkirakan omzet harian mendekati Rp1 juta, tetapi tidak mengetahui angka pastinya` | `N1` |
| TA3 | `Pembelian bahan memiliki periode berbeda: sayuran harian dan daging mingguan` | `N1` |