# Praktikum 2 Teori Graf — The Knight's Tour

Dokumentasi penyelesaian tugas Praktikum 2 mata kuliah **Teori Graf**, Departemen Teknik Informatika, Institut Teknologi Sepuluh Nopember.

---

## Identitas Kelompok 6

| No | Nama | NRP |
| :---: | :--- | :---: |
| 1 | Farrel Marvellino Sugianto | 5025251018 |
| 2 | Hadryan Rizky Dimas Saputra | 5025251027 |
| 3 | Ferdyan Dimas Satria | 5025251034 |

---

## Deskripsi Masalah

**The Knight's Tour** adalah permasalahan klasik pada papan catur berukuran `8 x 8` (`N = 8`), di mana sebuah bidak kuda ditempatkan pada sebarang kotak awal `(baris, kolom)` dan harus melangkah sesuai aturan sah bidak kuda (membentuk huruf L: 2 kotak pada satu sumbu dan 1 kotak pada sumbu tegak lurusnya) untuk mengunjungi seluruh **64 kotak tepat satu kali**.

Program mendukung dua mode tur:
1. **Open Tour (Mode 1)**: Bidak kuda mengunjungi seluruh 64 kotak tepat satu kali dan dapat mengakhiri perjalanan pada sebarang kotak.
2. **Closed Tour (Mode 2)**: Bidak kuda mengunjungi seluruh 64 kotak tepat satu kali dan kotak terakhir (langkah ke-63) berada pada *attacking square* yang dapat kembali ke kotak awal (langkah ke-0) dalam satu lompatan sah kuda.

---

## Pemodelan Teori Graf

Permasalahan The Knight's Tour dapat direpresentasikan sebagai graf tak berarah $G = (V, E)$:
- **Vertex ($V$)**: Seluruh 64 kotak pada papan catur `8 x 8` (`|V| = 64`).
- **Edge ($E$)**: Menghubungkan dua simpul $(u, v)$ apabila bidak kuda dapat berpindah secara sah dari kotak $u$ ke kotak $v$ dalam satu langkah, sesuai 8 vektor arah langkah kuda pada `langkahBaris` dan `langkahKolom`.

Berdasarkan definisi lintasan dan siklus pada teori graf:
- **Open Tour** ekuivalen dengan pencarian **Hamiltonian Path**, yaitu lintasan yang mengunjungi setiap simpul tepat satu kali.
- **Closed Tour** ekuivalen dengan pencarian **Hamiltonian Cycle**, yaitu siklus tertutup yang mengunjungi setiap simpul tepat satu kali dan kembali ke simpul awal.

---

## Algoritma yang Digunakan

Pencarian rute menggunakan *brute-force* murni memiliki kompleksitas eksponensial yang sangat besar ($O(8^n)$). Untuk mempercepat pencarian pada papan `8 x 8`, program menggabungkan dua teknik utama:

1. **Depth-First Search (DFS) dengan Backtracking (`cariRuteKuda`)**:
   - Menelusuri pilihan langkah secara mendalam hingga `urutan == 64`.
   - Apabila menemui jalan buntu sebelum seluruh 64 kotak terisi (atau pada langkah ke-64 untuk Mode 2 tidak terhubung kembali ke titik awal), program melakukan *backtrack* dengan mengembalikan status kotak menjadi belum dikunjungi (`-1`) dan mencoba kandidat langkah berikutnya.
2. **Warnsdorff's Heuristic Rule (`hitungDerajat` dan pengurutan `OpsiLangkah`)**:
   - Pada setiap posisi, seluruh kandidat langkah sah (`posisiValid`) dihitung derajatnya (`hitungDerajat`), yaitu jumlah langkah valid berikutnya yang masih tersedia dari kotak kandidat tersebut.
   - Daftar kandidat (`langkahSelanjutnya`) diurutkan menaik berdasarkan nilai `derajat`.
   - Dengan mendahulukan kotak berderajat terkecil, bidak kuda cenderung mengisi area pinggir dan sudut papan terlebih dahulu, sehingga mencegah terbentuknya kotak terisolasi dan menekan jumlah *backtrack* secara drastis.

### Mekanisme Closed Tour pada Implementasi

Pada **Mode 2 (Closed Tour)**, pencarian siklus tertutup dimulai dari koordinat `(0, 0)` terlebih dahulu agar heuristik Warnsdorff dapat menemukan *Hamiltonian Cycle* secara cepat dan stabil. Setelah siklus ditemukan, program mencari nilai langkah pada koordinat awal pilihan pengguna (`geser = papan[awalX][awalY]`), lalu menggeser seluruh nomor langkah pada papan secara siklik dengan rumus:

```text
nilai = (nilai - geser + 64) % 64
```

Karena rute yang ditemukan membentuk siklus tertutup, pergeseran siklik tersebut tetap mempertahankan urutan lompatan sah kuda sekaligus menempatkan langkah `0` tepat pada koordinat awal yang diminta pengguna dan langkah `63` pada kotak yang terhubung langsung ke langkah `0`.

---

## Fitur, Input/Output & Cara Menjalankan

- **File Sumber**: [`KnightTour.cpp`](./KnightTour.cpp)

### Kompilasi dan Eksekusi

```bash
g++ -O2 KnightTour.cpp -o KnightTour && ./KnightTour
```

> Catatan: Pada Windows PowerShell/CMD, jalankan hasil kompilasi dengan perintah `.\KnightTour.exe`.

### Input Program

1. **Pilihan Mode**: `1` untuk *Open Tour* atau `2` untuk *Closed Tour*.
2. **Koordinat Awal**: Dua bilangan bulat `baris` dan `kolom` masing-masing bernilai `0` sampai `7`.

Program memvalidasi tipe input, rentang koordinat `0..7`, serta pilihan mode (`1` atau `2`). Jika tidak valid, program menampilkan `"Input koordinat atau mode tidak valid."` dan berhenti.

### Format Output Program

Apabila rute ditemukan, program menampilkan:
- Pesan `"Rute berhasil ditemukan."` (serta keterangan `"Closed Tour: Koordinat akhir terhubung langsung dengan koordinat awal"` pada Mode 2).
- Matriks langkah berukuran `8 x 8` berisi indeks langkah `0` hingga `63` (`Matriks Langkah Bidak (0 - 63):`).
- Penanda warna terminal ANSI untuk memudahkan pembacaan:
  - **Hijau** (`\033[1;32m`): Titik awal bidak kuda (langkah `0`).
  - **Merah** (`\033[1;31m`): Titik akhir bidak kuda (langkah `63`).

Apabila rute tidak ditemukan, program menampilkan `"Gagal menemukan rute."`.

### Contoh Interaksi

```text
The Knight's Tour
1. Open Tour
2. Closed Tour
Pilih mode (1/2): 2
Masukkan koordinat awal bidak kuda (baris 0-7, kolom 0-7): 0 0

Rute berhasil ditemukan.
Closed Tour: Koordinat akhir terhubung langsung dengan koordinat awal

Matriks Langkah Bidak (0 - 63):
...
```
