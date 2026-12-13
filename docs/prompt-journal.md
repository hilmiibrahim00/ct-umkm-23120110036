# AI Prompt Journal

**Minggu:** sepanjang proyek, dari kickoff sampai PAS · **Dinilai di:** PTS, kriteria *AI Prompt Journal* (30 poin) dan PAS, kriteria *AI Prompt Journal lanjutan* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Evaluation**, ditambah pilar apa pun yang sedang kamu kerjakan saat bertanya ke AI. AI boleh dipakai sebebasnya. Nilaimu datang dari **menemukan dan membuktikan** kesalahannya, bukan dari seberapa sering kamu bertanya.

## 1. Yang harus ada

**Sampai PTS (rilis `v-pts`)**

- [ ] **Minimal 5 entri**, termasuk **minimal 3 kesalahan AI** yang ditemukan dan dikoreksi dengan bukti (aturannya di bawah).

**Sampai PAS (rilis `v-pas`)**

- [ ] **Minimal 3 entri baru** setelah rilis `v-pts`, termasuk **minimal 1 kesalahan AI baru** yang ditemukan dan dikoreksi dengan bukti.

**Setiap entri** memuat tujuh bagian ini, dengan urutan ini: **Tanggal · Tujuan · Prompt · Ringkasan jawaban AI · Penilaian saya · Koreksi & alasan · Pilar CT.**

**Satu entri dihitung sebagai "kesalahan AI dikoreksi"** kalau memenuhi ketiganya:

1. Penilaian saya: `salah` atau `kurang`.
2. Koreksi & alasan menulis **jawaban yang benar** dan **bukti pemeriksaan** yang bisa diulang orang lain: output kode yang kamu jalankan, kode baris data dari `01` (misalnya T05), uji tangan, atau jawaban narasumber.
3. Koreksi itu **dipakai**: sebut file atau commit tempat hasil koreksinya ada.

Penilaian `salah` atau `kurang` tanpa bukti tidak dihitung sebagai kesalahan AI. Dosen boleh menanyakan entri mana pun saat tanya jawab PAS, jadi tulis hanya yang benar-benar kamu alami dan pahami.

Anjuran (tidak dinilai sebagai minimum): sebarkan entri PTS ke minimal 3 pilar CT berbeda, supaya AI dipakai di setiap tahap blueprint, bukan hanya untuk kode.

## 2. Cara mengerjakan

1. **Tulis entri saat itu juga**, bukan di akhir minggu. Prompt dan jawabannya cepat terlupa.
2. **Salin prompt persis** seperti yang kamu kirim. Sebut nama tool AI-nya di awal. Prompt yang sangat panjang boleh dipotong dengan `[...]`, asal bagian pentingnya tetap ada.
3. **Ringkas jawaban AI** dengan kalimatmu sendiri, maksimal 5 kalimat. Kode boleh ditempel kalau pendek.
4. **Periksa sebelum menilai.** Jalankan kodenya, hitung ulang dari datamu, atau telusuri pseudocode-nya dengan satu contoh. Jangan menilai `benar` hanya karena jawabannya terdengar meyakinkan.
5. **Pilih satu pilar CT** yang paling dilatih di entri itu: Decomposition, Pattern Recognition, Abstraction, Algorithm Design, atau Evaluation.
6. Isi tabel rekap di bagian 5 setiap kali menambah entri.

Kesalahan AI yang sering ditemukan mahasiswa:

- Salah menghitung dari tabel yang ditempel ("7 dari 20", padahal 5).
- Mengarang jawaban narasumber atau data yang terdengar masuk akal.
- Flowchart dengan keputusan yang hanya punya satu cabang, atau cabang tanpa label.
- Memakai nama atribut yang tidak ada di model datamu.
- Kode yang lulus untuk contoh biasa tetapi gagal di kasus tepi: input kosong, data dihapus, hari libur.
- Menyebut sumber atau angka statistik yang tidak bisa dicek.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini adalah satu entri fase PTS. Kesalahan AI-nya halus: kodenya berjalan tanpa error dan lulus untuk contoh biasa.

### J03 · Nomor tiket otomatis untuk FW1

**Tanggal:** `<tanggal sesi kerja>`, minggu PTS−1

**Tujuan:** Mendapatkan cara membuat nomor tiket berikutnya untuk FW1, lalu menuliskannya di pseudocode FW1.

**Prompt:**

> (tool AI: `<nama tool>`) Saya membuat aplikasi tiket servis jam untuk kios kecil. Data tiket disimpan di localStorage sebagai array objek dengan atribut noTiket, panggilan, ciriJam. Buatkan fungsi JavaScript buatNoTiket(daftarTiket) yang menghasilkan nomor tiket berikutnya dengan format D-001, D-002, dan seterusnya. Nomor tiket tidak boleh dipakai ulang.

**Ringkasan jawaban AI:** AI memberi fungsi yang mengambil panjang daftar tiket, menambah 1, lalu menambahkan nol di depan. Menurut AI, nomornya "selalu bertambah sehingga tidak akan dipakai ulang".

```js
function buatNoTiket(daftarTiket) {
  const urut = daftarTiket.length + 1;
  return "D-" + String(urut).padStart(3, "0");
}
```

**Penilaian saya:** salah

**Koreksi & alasan:**

Nomor hanya bertambah selama tidak ada tiket yang dihapus. Saya menyalin fungsi dari AI ke file `uji-tiket.js`, menambahkan tiga baris di bawah ini (satu tiket dihapus), lalu menjalankan `node uji-tiket.js`:

```js
let daftar = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];
daftar = daftar.filter((t) => t.noTiket !== "D-002"); // D-002 dihapus (salah input)
console.log(buatNoTiket(daftar)); // nomor baru
```

Output: `D-003`. Nomor itu sudah dipakai jam lain. Di kios, label kertas D-003 masih terikat di jam lama, jadi dua jam berlabel sama: persis masalah jam tertukar di pola P3.

Ada dua cara memperbaiki, dan masing-masing sendirian masih bolong:

- "Nomor terbesar di data + 1": kalau tiket terakhir (D-003) yang dihapus, nomor D-003 keluar lagi.
- Penghitung `nomorTerakhir` yang hanya naik: kalau cadangan JSON diimpor di HP lain, penghitung di HP itu masih 0, jadi nomor D-001 keluar lagi padahal sudah ada di data.

Koreksinya memakai keduanya: nomor baru = yang terbesar di antara `nomorTerakhir` dan nomor di data, ditambah 1. `nomorTerakhir` disimpan di koleksi data yang sama (misalnya koleksi `pengaturan`), supaya ikut terekspor. Saya menjalankan `node koreksi-tiket.js`:

```js
const assert = require("node:assert");

// Versi koreksi: lanjut dari yang terbesar di antara penghitung dan nomor yang ada di data
function nomorDari(noTiket) {
  return Number(noTiket.slice(2)); // "D-017" menjadi 17
}

function buatNoTiket(daftarTiket, nomorTerakhir) {
  let terbesar = nomorTerakhir;
  for (const t of daftarTiket) {
    terbesar = Math.max(terbesar, nomorDari(t.noTiket));
  }
  const urut = terbesar + 1;
  return { noTiket: "D-" + String(urut).padStart(3, "0"), nomorTerakhir: urut };
}

const tiga = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];

// 1. D-002 dihapus
let daftar = tiga.filter((t) => t.noTiket !== "D-002");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 2. Tiket terakhir (D-003) dihapus: nomor D-003 tidak boleh keluar lagi
daftar = tiga.filter((t) => t.noTiket !== "D-003");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 3. Cadangan diimpor di HP lain: penghitung di HP itu masih 0
assert.strictEqual(buatNoTiket(tiga, 0).noTiket, "D-004");

// 4. Lewat 999
assert.strictEqual(buatNoTiket([{ noTiket: "D-999" }], 999).noTiket, "D-1000");
assert.strictEqual(buatNoTiket([{ noTiket: "D-1000" }], 0).noTiket, "D-1001");

console.log("semua uji lulus");
```

Output: `semua uji lulus`. Keempat uji mewakili hapus di tengah, hapus tiket terakhir, impor di HP lain, dan nomor di atas 999. Koreksi ini dipakai di pseudocode FW1 (`04-algorithm.md`) dan menjadi kasus uji U01 di `05-testing.md`.

**Pilar CT:** Evaluation

## 4. Cek sebelum commit

- [ ] Setiap entri punya ketujuh bagian, dengan prompt yang disalin persis.
- [ ] Setiap penilaian `salah` atau `kurang` punya bukti pemeriksaan yang bisa diulang dan menyebut file atau commit tempat koreksinya dipakai.
- [ ] Tabel rekap sesuai dengan isi entri.
- [ ] Menjelang PTS: minimal 5 entri, termasuk 3 kesalahan AI dikoreksi. Menjelang PAS: minimal 3 entri baru, termasuk 1 kesalahan AI baru.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### Rekap

| Fase | Jumlah entri | Kesalahan AI dikoreksi (kode entri) | Pilar CT yang tercakup |
|---|---|---|---|
| PTS | `<isi>` | `<isi: misalnya J02, J03, J05>` | `<isi: anjuran 3 pilar atau lebih>` |
| PAS | `<isi>` | `<isi>` | `<isi>` |

### Fase PTS

Salin blok di bawah ini untuk setiap entri. Nomori berurutan (J01, J02, dan seterusnya) dan lanjutkan nomornya di fase PAS.

#### J01 · Penyusunan pertanyaan wawancara narasumber

**Tanggal:** 7 Desember 2026, minggu PTS

**Tujuan:** Membuat daftar pertanyaan wawancara untuk tiga narasumber (N1, N2, dan N3) sebagai bahan pengumpulan data lapangan pada file `docs/01-data-lapangan.md`.

**Prompt:**

> (tool AI: ChatGPT) bantu buat 5 pertanyaan untuk n1, n2 dan n3, dan cari berdasarkan jurnal penelitian terdahulu boleh dari scholar dsb

**Ringkasan jawaban AI:** AI membantu menyusun daftar pertanyaan wawancara untuk tiga narasumber (N1, N2, dan N3) dengan mengacu pada kebutuhan penelitian dan referensi penelitian terdahulu. Pertanyaan disesuaikan dengan peran masing-masing narasumber agar informasi yang diperoleh mencakup proses pengelolaan warung, pencatatan pesanan, penghitungan pembayaran, dan pengalaman pelanggan. Hasilnya digunakan sebagai panduan dalam proses pengumpulan data lapangan.

**Penilaian saya:** benar

**Koreksi & alasan:** Tidak ada koreksi karena hasil AI sudah sesuai dengan kebutuhan penyusunan pertanyaan wawancara. Pertanyaan digunakan sebagai panduan setelah disesuaikan dengan peran masing-masing narasumber.

**Pilar CT:** Pattern Recognition

#### J02 · Pemeriksaan data lapangan sebelum decomposition

**Tanggal:** 10 Desember 2026, minggu PTS

**Tujuan:** Memeriksa apakah data lapangan pada `docs/01-data-lapangan.md` sudah sesuai dan dapat digunakan sebagai bukti untuk setiap cabang dekomposisi pada `docs/02-decomposition.md`.

**Prompt:**

> (tool AI: ChatGPT) Bantu periksa data-lapangan apa sudah sesuai untuk setiap cabang decom agar bisa lanjut ke decom

**Ringkasan jawaban AI:** AI membantu memeriksa kesesuaian hasil wawancara dengan cabang-cabang permasalahan yang akan disusun dalam dekomposisi. Pemeriksaan dilakukan dengan menghubungkan jawaban narasumber N1, N2, dan N3 dengan permasalahan yang relevan.

**Penilaian saya:** benar

**Koreksi & alasan:** AI hanya membantu memeriksa kesesuaian hasil wawancara agar tidak ada yang terlewat

**Pilar CT:** Evaluation

#### J03 · Penyusunan decomposition berdasarkan masalah dan data lapangan

**Tanggal:** 10 Desember 2026, minggu PTS

**Tujuan:** Menyusun dekomposisi masalah berdasarkan permasalahan dan hasil wawancara yang telah dikumpulkan, sekaligus mengidentifikasi bagian-bagian yang perlu diperiksa secara manual sebelum hasil decomposition digunakan.

**Prompt:**

> (tool AI: ChatGPT) buat decom berdasarkan masalah dan data lapangan yang sudah saya kirim, apa saja yang perlu nanti saya cek manual

**Ringkasan jawaban AI:** AI membantu menyusun pohon decomposition berdasarkan masalah utama dan data lapangan. Permasalahan dibagi menjadi tiga cabang, yaitu proses pemilihan lauk oleh pelanggan, penghitungan pembayaran oleh kasir, dan pencatatan penjualan oleh pemilik. AI juga memberikan bagian-bagian yang perlu diperiksa secara manual, terutama kesesuaian setiap cabang dengan hasil wawancara, ketepatan bukti narasumber, hubungan antara submasalah dengan fitur aplikasi, serta kelengkapan struktur dekomposisi.

**Penilaian saya:** salah

**Koreksi & alasan:** Hasil decomposition dari AI masih banyak tidak di isi. Saya sudah melengkapi secara manual datanya . Perbaikan ada pada docs/02-decomposition.md.

**Pilar CT:** Decomposition

#### J04 · Penyusunan Pattern Recognition dan Abstraction

**Tanggal:** 12 Desember 2026, minggu PTS

**Tujuan:** Menyusun dokumen Pattern Recognition dan Abstraction berdasarkan data lapangan, memahami perhitungan pola X dari Y, serta membuat visualisasi pola menggunakan Mermaid.

**Prompt:**

> (tool AI: ChatGPT)
>
> **Prompt 1:** lanjut ke 03, disini ada hitungan x dari y dll maksudnya gmn
>
> **Prompt 2:** buat mermaid dari isian 5.1 yang sudah saya isi 

**Ringkasan jawaban AI:** AI membantu mengerjakan docs/03-pattern-abstraction.md, menjelaskan maksud perhitungan X dari Y dalam analisis pola, serta membuat diagram Mermaid berdasarkan isian pada bagian 5.1 Pola.

**Penilaian saya:** salah

**Koreksi & alasan:** Ada beberapa bagian mermaid yang perlu di ganti dan AI juga lupa pakai "```" sehingga sempat error

**Pilar CT:** Pattern Recognition / Abstraction

#### J05 · Penyusunan Algorithm Design

**Tanggal:** 13 Desember 2026, minggu PTS

**Tujuan:** Melanjutkan penyusunan dokumen Algorithm Design untuk menjabarkan langkah-langkah penyelesaian setiap fitur POS Warteg ke dalam bentuk algoritma, flowchart, dan pseudocode.

**Prompt:**

> (tool AI: ChatGPT) lanjut sesuai yang saya kirim
>
> **Konteks:** Mengunggah dokumen `04-algorithm.md` sebagai bahan pengerjaan lanjutan.

**Ringkasan jawaban AI:** AI membantu melanjutkan pengerjaan dokumen Algorithm Design dengan mengacu pada struktur dan kebutuhan yang terdapat dalam file `04-algorithm.md`. Pembahasan mencakup algoritma fitur FW1 sampai FW4, termasuk langkah-langkah proses, flowchart, dan pseudocode.

**Penilaian saya:** salah

**Koreksi & alasan:** Banyak kesalahan pada mermaidnya dan FW harus di edit manual karena ada beberapa yang salah dan tidak sesuai, data harga juga banyak yang salah dan sudah di ganti manual

**Pilar CT:** Algorithm Design

### Fase PAS

Entri setelah rilis `v-pts` ditulis di sini, dengan format yang sama.
