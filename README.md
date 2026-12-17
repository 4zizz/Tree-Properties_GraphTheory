# Largest Monotonically Increasing Subsequence (LMIS) – Tree Visualizer

## Deskripsi Proyek

Notebook ini merupakan implementasi algoritma **Largest Monotonically Increasing Subsequence (LMIS)** menggunakan struktur data **Tree** dengan pendekatan rekursi (*recursion*) dan *backtracking*.

Program digunakan untuk mencari seluruh *subsequence* naik dengan panjang maksimum dari suatu barisan bilangan. Setiap kemungkinan subsequence direpresentasikan sebagai jalur dari root menuju simpul pada tree.

Selain mencari solusi terpanjang, program juga menyediakan visualisasi tree interaktif untuk memperlihatkan proses pembentukan subsequence serta memeriksa sifat-sifat dasar tree berdasarkan teori graf.

## Tujuan

1. Menemukan subsequence naik dengan panjang maksimum dari suatu barisan bilangan.
2. Mengimplementasikan struktur data Tree menggunakan pendekatan rekursif.
3. Menerapkan algoritma *Depth-First Search (DFS)* dan *Backtracking* untuk mengeksplorasi kemungkinan subsequence.
4. Menampilkan seluruh solusi yang memiliki panjang maksimum.
5. Memvisualisasikan struktur tree dan menandai jalur yang termasuk dalam solusi optimal.
6. Memeriksa sifat tree berdasarkan Teorema 2-1 dan Teorema 2-2.

## Konsep dan Metode

### 1. Largest Monotonically Increasing Subsequence

LMIS merupakan subsequence yang memiliki panjang maksimum dengan urutan elemen yang meningkat secara monoton.

Program menyediakan dua aturan:

- **Strictly Increasing:** setiap elemen berikutnya harus lebih besar dari elemen sebelumnya (`a[j] > a[i]`).
- **Non-decreasing:** setiap elemen berikutnya harus lebih besar atau sama dengan elemen sebelumnya (`a[j] >= a[i]`).

### 2. Struktur Tree

Tree dibangun menggunakan aturan berikut:

- Root merupakan simpul kosong.
- Setiap simpul merepresentasikan satu elemen dari barisan beserta indeksnya.
- Anak dari suatu simpul adalah elemen berikutnya yang memenuhi aturan peningkatan dan memiliki indeks lebih besar.
- Setiap jalur dari root menuju suatu simpul merepresentasikan sebuah subsequence naik.
- Jalur terpanjang dari root merupakan solusi LMIS.

### 3. Algoritma

Metode yang digunakan dalam implementasi:

- **Recursion:** mengeksplorasi kemungkinan elemen berikutnya secara berulang.
- **Backtracking:** menambahkan indeks elemen ke jalur sementara, mengeksplorasi cabang, kemudian menghapus elemen tersebut ketika kembali ke tingkat sebelumnya.
- **Depth-First Search (DFS):** menelusuri kemungkinan jalur secara mendalam untuk membentuk seluruh tree.
- **Tree Traversal (BFS):** digunakan dalam visualisasi untuk menyusun simpul berdasarkan tingkat kedalaman tree.

Program menyimpan semua subsequence yang memiliki panjang maksimum, bukan hanya satu solusi.

## Fitur Program

| Fitur | Deskripsi |
|---|---|
| Contoh Soal | Menggunakan barisan bilangan bawaan dari soal. |
| Input Manual | Memasukkan barisan bilangan secara langsung. |
| Upload File | Mengunggah file TXT atau CSV yang berisi barisan bilangan. |
| Strictly Increasing | Mencari subsequence dengan elemen yang selalu meningkat secara ketat. |
| Non-decreasing | Memungkinkan elemen yang berurutan memiliki nilai sama. |
| Tree Visualization | Menampilkan visualisasi struktur tree. |
| Optimal Path Highlight | Menandai simpul yang termasuk dalam jalur solusi optimal. |
| Tree Node Limit | Mengatur jumlah maksimum simpul yang ditampilkan pada visualisasi. |
| Result Analysis | Menampilkan panjang maksimum, jumlah solusi optimal, seluruh subsequence optimal, dan indeksnya. |
| Tree Properties | Menampilkan jumlah simpul dan sisi serta pemeriksaan hubungan `E = V - 1`. |
| Input Validation | Memeriksa input kosong, angka tidak valid, nilai non-finite, dan batas jumlah elemen. |

## Teknologi dan Library

Program dibuat menggunakan Python dengan beberapa library berikut:

- `math` – memvalidasi nilai numerik.
- `matplotlib` – membuat visualisasi tree.
- `ipywidgets` – menyediakan antarmuka interaktif.
- `IPython.display` – menampilkan dan memperbarui komponen antarmuka.
- `collections.deque` – mendukung traversal BFS pada proses visualisasi.

## Cara Menjalankan

1. Buka file `Praktikum_1_TG.ipynb` menggunakan Google Colab atau Jupyter Notebook yang mendukung `ipywidgets`.
2. Pastikan library yang diperlukan sudah tersedia. Apabila belum, jalankan:

   ```python
   %pip install matplotlib ipywidgets
