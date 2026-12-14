# Teori Graf — Kelompok 6

Repositori implementasi praktikum dan tugas mata kuliah **Teori Graf**, Departemen Teknik Informatika, Institut Teknologi Sepuluh Nopember (ITS).

## Identitas Kelompok 6

| No | Nama | NRP |
| :---: | :--- | :---: |
| 1 | Farrel Marvellino Sugianto | 5025251018 |
| 2 | Hadryan Rizky Dimas Saputra | 5025251027 |
| 3 | Ferdyan Dimas Satria | 5025251034 |

## Daftar Praktikum

| Praktikum | Topik | Dokumentasi | Kode Sumber | Laporan |
| :--- | :--- | :--- | :--- | :--- |
| `Praktikum_1/` | Largest Monotonically Increasing Subsequence (LMIS) | [Praktikum_1/README.md](./Praktikum_1/README.md) | [lmis.cpp](./Praktikum_1/lmis.cpp) | [Kelompok 6_Praktikum 1.pdf](./Praktikum_1/Kelompok%206_Praktikum%201.pdf) |
| `Praktikum_2/` | The Knight's Tour (Open & Closed Tour 8x8) | [Praktikum_2/README.md](./Praktikum_2/README.md) | [KnightTour.cpp](./Praktikum_2/KnightTour.cpp) | [Kelompok 6_Praktikum 2.pdf](./Praktikum_2/Kelompok%206_Praktikum%202.pdf) |

### Prasyarat Kompilasi Umum

Pastikan kompiler C++ (`g++`) sudah terpasang, lalu kompilasi dan jalankan file `.cpp` pada masing-masing folder praktikum:

```bash
g++ -O2 <nama_file>.cpp -o <nama_program>
./<nama_program>
```

> Pada Windows PowerShell/CMD, jalankan hasil kompilasi dengan `.\<nama_program>.exe`.

## Arsip Tugas Mingguan

- [`Tugas_1/`](./Tugas_1): Implementasi algoritma *Shortest Path* (A*, Bellman-Ford, Dijkstra, Floyd-Warshall, Johnson).
- [`Tugas_2/`](./Tugas_2): Implementasi *Minimum Spanning Tree* (Boruvka, Kruskal, Prim) serta pemodelan *Tree* dan *Spanning Tree*.
- [`Tugas_3/`](./Tugas_3): Implementasi *Traveling Salesman Problem* (TSP) dan Algoritma Fleury dalam Python.
- [`Tugas_4/`](./Tugas_4): Validasi *Switching Network* hasil reduksi Aljabar Boolean.
