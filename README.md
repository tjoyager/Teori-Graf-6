<div align="center">

# Teori Graf - Kelompok 6
### Departemen Teknik Informatika | Institut Teknologi Sepuluh Nopember

[![Course](https://img.shields.io/badge/Course-Teori%20Graf-007ACC?style=for-the-badge)](https://www.its.ac.id/informatika/)
[![Semester](https://img.shields.io/badge/Semester-3%20(Ganjil)-orange?style=for-the-badge)](#)

<p align="center">
Repositori kumpulan implementasi tugas dan praktikum mata kuliah <b>Teori Graf</b> oleh Kelompok 6, Departemen Teknik Informatika ITS.
</p>

---

</div>

## Anggota Kelompok 6

| No | Nama | NRP |
| :---: | :--- | :---: |
| 1 | Farrel Marvellino Sugianto | 5025251018 |
| 2 | Hadryan Rizky Dimas Saputra | 5025251027 |
| 3 | Ferdyan Dimas Satria | 5025251034 |

---

## Struktur Repositori

```text
Teori-Graf-6/
├── README.md
├── Tugas_1/
│   └── No_1/
│       ├── A_Algorithm.cpp
│       ├── Bellman-Ford_Algorithm.cpp
│       ├── Dijkstra_Algorithm.cpp
│       ├── Floyd-Warshall_Algorithm.cpp
│       └── Johnson's_Algorithm.cpp
├── Tugas_2/
│   ├── No_1/
│   │   ├── boruvka.cpp
│   │   ├── kruskal.cpp
│   │   └── prim.cpp
│   ├── No_2/
│   │   └── OS.cpp
│   └── No_3/
│       └── minimalPematang.cpp
├── Tugas_3/
│   ├── TSP.py
│   └── fleury.py
├── Tugas_4/
│   └── switch.cpp
├── Praktikum_1/
│   ├── README.md
│   └── lmis.cpp
└── Praktikum_2/
    ├── README.md
    └── KnightTour.cpp
```

---

## Ringkasan Isi

- **`Tugas_1/No_1/`**: Implementasi 5 algoritma *Shortest Path Problem* dalam C++, meliputi Dijkstra (`Dijkstra_Algorithm.cpp`), Bellman-Ford (`Bellman-Ford_Algorithm.cpp`), A* Search (`A_Algorithm.cpp`), Floyd-Warshall (`Floyd-Warshall_Algorithm.cpp`), dan Johnson (`Johnson's_Algorithm.cpp`).
- **`Tugas_2/`**:
  - **`No_1/`**: Implementasi 3 algoritma *Minimum Spanning Tree* (*The Connector Problem*) dalam C++, yaitu Kruskal (`kruskal.cpp`), Prim (`prim.cpp`), dan Boruvka (`boruvka.cpp`).
  - **`No_2/`**: Simulasi pemodelan masalah riil menggunakan struktur *Tree*, yaitu hierarki sistem file pada sistem operasi (`OS.cpp`).
  - **`No_3/`**: Penyelesaian kasus minimal pelubangan pematang pada 6 petak sawah menggunakan konsep *Spanning Tree* (`minimalPematang.cpp`).
- **`Tugas_3/`**: Penyelesaian *minimum-weight tour* menggunakan Python, mencakup *Traveling Salesman Problem* (`TSP.py`) dan Algoritma Fleury untuk lintasan Euler (`fleury.py`).
- **`Tugas_4/`**: Program validasi *Switching Network* hasil reduksi Aljabar Boolean untuk 8 saklar beserta saklar tambahan `k` (`switch.cpp`).
- **`Praktikum_1/`**: Implementasi *Largest Monotonically Increasing Subsequence* (LMIS) dalam C++ (`lmis.cpp`). Dokumentasi lengkap tersedia pada [Praktikum_1/README.md](./Praktikum_1/README.md).
- **`Praktikum_2/`**: Implementasi *The Knight's Tour* (Open Tour dan Closed Tour pada papan catur 8x8) dalam C++ (`KnightTour.cpp`). Dokumentasi lengkap tersedia pada [Praktikum_2/README.md](./Praktikum_2/README.md).

---

## Cara Menjalankan Singkat

### 1. Program C++

Pastikan kompiler `g++` sudah terpasang, kemudian kompilasi dan jalankan file sumber yang diinginkan:

```bash
g++ -O2 <nama_file>.cpp -o <nama_program>
./<nama_program>
```

> Catatan: Untuk nama file yang mengandung karakter spasi atau tanda petik (seperti `Johnson's_Algorithm.cpp`), gunakan tanda kutip pada nama file saat kompilasi, misalnya `g++ -O2 "Johnson's_Algorithm.cpp" -o johnson`. Di Windows PowerShell/CMD, jalankan hasil kompilasi dengan `.\<nama_program>.exe`.

### 2. Program Python

Pastikan Python 3 sudah terpasang, kemudian jalankan skrip secara langsung:

```bash
python3 <nama_file>.py
```

---

<div align="center">
  <sub>Kelompok 6 &bull; Teknik Informatika ITS</sub>
</div>
