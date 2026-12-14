# Praktikum 2 — The Knight's Tour

Program C++ untuk menyelesaikan *The Knight's Tour* pada papan catur 8x8 (Open Tour dan Closed Tour) menggunakan DFS Backtracking dan *Warnsdorff's Heuristic*. Pembahasan teori dan analisis lengkap tersedia pada file laporan PDF di folder ini.

## File dalam Folder

- [`KnightTour.cpp`](./KnightTour.cpp) — kode sumber program.
- [`Kelompok 6_Praktikum 2.pdf`](./Kelompok%206_Praktikum%202.pdf) — laporan penugasan Praktikum 2.

## Cara Penggunaan

Kompilasi dan jalankan program menggunakan `g++`:

```bash
g++ -O2 KnightTour.cpp -o KnightTour
./KnightTour
```

> Pada Windows PowerShell/CMD, jalankan dengan `.\KnightTour.exe`.

## Format & Contoh Input

Program membaca input secara berurutan melalui terminal:
1. **Mode**: `1` untuk *Open Tour* atau `2` untuk *Closed Tour*.
2. **Koordinat awal**: `baris kolom` berbasis indeks `0` sampai `7` (contoh: `0 0`).

Contoh input Mode 1 (Open Tour) dari posisi `(0, 0)`:

```text
1
0 0
```

Contoh input Mode 2 (Closed Tour) dari posisi `(0, 0)`:

```text
2
0 0
```

## Contoh Output

Program menampilkan matriks 8x8 berisi urutan langkah `0` sampai `63`. Pada terminal yang mendukung kode warna ANSI, langkah `0` (posisi awal) ditampilkan berwarna hijau dan langkah `63` (posisi akhir) ditampilkan berwarna merah.

Contoh output untuk input Mode `2` (Closed Tour) dengan koordinat awal `0 0`:

```text
The Knight's Tour
1. Open Tour
2. Closed Tour
Pilih mode (1/2): 2
Masukkan koordinat awal bidak kuda (baris 0-7, kolom 0-7): 0 0

Rute berhasil ditemukan.
Closed Tour: Koordinat akhir terhubung langsung dengan koordinat awal

Matriks Langkah Bidak (0 - 63):

  0  33   2  17  48  31  12  15 

  3  18  63  32  13  16  49  30 

 62   1  34  47  54  51  14  11 

 19   4  55  52  35  46  29  50 

 40  61  36  45  56  53  10  25 

  5  20  41  60  37  26  57  28 

 42  39  22   7  44  59  24   9 

 21   6  43  38  23   8  27  58 
```
