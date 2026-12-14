# Praktikum 1 — Largest Monotonically Increasing Subsequence (LMIS)

Program C++ untuk mencari panjang, jumlah, dan seluruh *Largest Monotonically Increasing Subsequence* (LMIS) dari suatu deret bilangan bulat menggunakan *Dynamic Programming*. Pembahasan teori dan analisis lengkap tersedia pada file laporan PDF di folder ini.

## File dalam Folder

- [`lmis.cpp`](./lmis.cpp) — kode sumber program.
- [`Kelompok 6_Praktikum 1.pdf`](./Kelompok%206_Praktikum%201.pdf) — laporan penugasan Praktikum 1.

## Cara Penggunaan

Kompilasi dan jalankan program menggunakan `g++`:

```bash
g++ -O2 lmis.cpp -o lmis
./lmis
```

> Pada Windows PowerShell/CMD, jalankan dengan `.\lmis.exe`.

## Format & Contoh Input

Program membaca input secara berurutan melalui terminal:
1. **Baris 1**: Jumlah elemen `n` (`n > 0`).
2. **Baris 2**: `n` bilangan bulat yang dipisahkan oleh spasi.

Contoh input (`n = 7`):

```text
7
4 2 7 3 8 5 11
```

## Contoh Output

```text
Largest Monotonically Increasing Subsequence
Masukkan jumlah elemen: 7
Masukkan elemen:
4 2 7 3 8 5 11

Deret awal: 4 2 7 3 8 5 11 
Panjang LMIS: 4
Jumlah subsequence: 4
Semua subsequence terpanjang:
1. 4 -> 7 -> 8 -> 11
2. 2 -> 7 -> 8 -> 11
3. 2 -> 3 -> 8 -> 11
4. 2 -> 3 -> 5 -> 11
```
