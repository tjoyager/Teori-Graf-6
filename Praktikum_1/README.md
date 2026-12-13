# Praktikum 1 Teori Graf — Largest Monotonically Increasing Subsequence (LMIS)

Dokumentasi penyelesaian tugas Praktikum 1 mata kuliah **Teori Graf**, Departemen Teknik Informatika, Institut Teknologi Sepuluh Nopember.

---

## Identitas Kelompok 6

| No | Nama | NRP |
| :---: | :--- | :---: |
| 1 | Farrel Marvellino Sugianto | 5025251018 |
| 2 | Hadryan Rizky Dimas Saputra | 5025251027 |
| 3 | Ferdyan Dimas Satria | 5025251034 |

---

## Deskripsi Masalah

Permasalahan **Largest Monotonically Increasing Subsequence (LMIS)** (atau *Longest Increasing Subsequence*) bertujuan untuk mencari *subsequence* terpanjang dari suatu deret bilangan bulat yang nilainya selalu naik secara ketat (*strictly increasing*).

Aturan pemilihan elemen dalam *subsequence*:
1. Setiap elemen yang dipilih harus bernilai lebih besar dari elemen sebelumnya pada *subsequence* tersebut.
2. Urutan kemunculan elemen harus mengikuti urutan asli deret masukan, meskipun posisi antar elemen pada deret asli tidak harus bersebelahan.

Sebagai ilustrasi, pada deret `4 2 7 3 8 5 11`, panjang LMIS adalah `4` dengan 4 kemungkinan *subsequence* terpanjang:
- `4 -> 7 -> 8 -> 11`
- `2 -> 7 -> 8 -> 11`
- `2 -> 3 -> 8 -> 11`
- `2 -> 3 -> 5 -> 11`

Program pada implementasi ini tidak hanya menghitung panjang maksimum LMIS, tetapi juga menghitung jumlah seluruh *subsequence* terpanjang yang terbentuk dan menampilkan semua kombinasi *subsequence* tersebut.

---

## Pemodelan Masalah (Dynamic Programming)

Permasalahan LMIS dimodelkan menggunakan pendekatan **Dynamic Programming (DP)** sebagai berikut:

- **Input**: Jumlah elemen `n` (`n > 0`) dan deret bilangan `angka[0..n-1]`.
- **Subproblem & State**: `dp[i]` menyatakan panjang LMIS yang berakhir tepat pada elemen indeks `i`.
- **Base Case**: Setiap elemen dapat berdiri sendiri sebagai *subsequence* sepanjang `1`, sehingga seluruh `dp[i]` diinisialisasi dengan nilai `1`.
- **Transisi**: Untuk setiap pasangan indeks `(j, i)` dengan `0 <= j < i < n`, apabila `angka[j] < angka[i]`, maka *subsequence* yang berakhir di indeks `j` dapat diperpanjang ke indeks `i` dengan panjang `dp[j] + 1`:
  - Jika `dp[j] + 1 > dp[i]`, maka `dp[i]` diperbarui menjadi `dp[j] + 1` dan daftar pendahulu `sebelumnya[i]` dikosongkan lalu diisi dengan `j`.
  - Jika `dp[j] + 1 == dp[i]`, maka `j` ditambahkan ke `sebelumnya[i]` sehingga seluruh jalur optimal tetap tercatat.
- **Struktur Pendahulu (`sebelumnya`)**: `vector<vector<int>> sebelumnya(n)` menyimpan seluruh indeks pendahulu yang menghasilkan panjang optimal pada `dp[i]`, memungkinkan rekonstruksi semua kombinasi *subsequence* terpanjang.

---

## Alur Algoritma

1. Program membaca nilai `n` (jumlah elemen). Jika `n <= 0`, program menampilkan pesan `"Jumlah elemen harus lebih dari 0."` dan berhenti.
2. Program membaca `n` bilangan bulat ke dalam vektor `angka`, menginisialisasi `dp` bernilai `1` untuk setiap indeks, serta menyiapkan vektor `sebelumnya`.
3. Program melakukan iterasi bersarang untuk setiap `i` dari `0` hingga `n - 1` dan `j` dari `0` hingga `i - 1`. Apabila `angka[j] < angka[i]`, nilai `dp[i]` dan `sebelumnya[i]` diperbarui sesuai aturan transisi DP.
4. Selama iterasi, program mencatat nilai maksimum dari `dp[i]` ke dalam variabel `panjangMax`.
5. Program melakukan rekonstruksi seluruh *subsequence* terpanjang menggunakan fungsi rekursif *backtracking* `cariJalur` mulai dari setiap indeks `i` yang memenuhi `dp[i] == panjangMax`. Karena penelusuran dilakukan dari belakang ke depan hingga `sebelumnya[indeks]` kosong, hasil jalur dibalik dengan `reverse` sebelum disimpan ke `semuaHasil`.
6. Program mencetak deret awal, panjang LMIS (`panjangMax`), jumlah *subsequence* terpanjang (`semuaHasil.size()`), dan daftar lengkap setiap *subsequence* terpanjang.

---

## File Program & Cara Menjalankan

- **File Sumber**: [`lmis.cpp`](./lmis.cpp)

### Kompilasi dan Eksekusi

```bash
g++ -O2 lmis.cpp -o lmis && ./lmis
```

> Catatan: Pada Windows PowerShell/CMD, jalankan hasil kompilasi dengan perintah `.\lmis.exe`.

### Contoh Input

```text
9
4 1 13 7 0 2 8 11 3
```

### Format Output Program

Saat dijalankan secara interaktif, program akan meminta `Masukkan jumlah elemen:` dan `Masukkan elemen:`, lalu menampilkan hasil dengan format berikut sesuai implementasi pada `lmis.cpp`:

```text
Largest Monotonically Increasing Subsequence
Masukkan jumlah elemen: 9
Masukkan elemen:
4 1 13 7 0 2 8 11 3

Deret awal: 4 1 13 7 0 2 8 11 3 
Panjang LMIS: 4
Jumlah subsequence: 4
Semua subsequence terpanjang:
1. 4 -> 7 -> 8 -> 11
2. 1 -> 7 -> 8 -> 11
3. 1 -> 2 -> 8 -> 11
4. 0 -> 2 -> 8 -> 11
```

Penjelasan bagian output:
- **`Deret awal`**: Menampilkan kembali seluruh elemen input sesuai urutan asli.
- **`Panjang LMIS`**: Panjang maksimum *subsequence* naik yang ditemukan.
- **`Jumlah subsequence`**: Banyaknya kombinasi *subsequence* yang mencapai panjang maksimum tersebut.
- **`Semua subsequence terpanjang`**: Daftar bernomor seluruh kombinasi *subsequence* terpanjang dengan pemisah panah (` -> `) antar elemen.
