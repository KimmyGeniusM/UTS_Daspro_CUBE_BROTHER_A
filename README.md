# Boncos.EXE (Pelacak Pengeluaran Keuangan)

Program Pascal untuk mencatat pengeluaran dan menjaga agar tidak melebihi anggaran bulanan. Pengguna menentukan batas anggaran, mencatat pengeluaran, lalu melihat daftar, sisa anggaran, dan pengeluaran terbesar. Dibuat untuk UTS Dasar Pemrograman (DP1) Semester Ganjil T.A. 2026/2027.

## Anggota Kelompok

Kelompok: CUBE BROTHER

| Nama | NIM | KOM | Lab |
|------|-----|-----|-----|
| Evan Sebastian | 261401005 | A | 1 |
| Gratio Apint Situmorang | 261401046 | A | 1 |
| Askar Rasyid Habib Ayatullah | 261401121 | A | 2 |

## Fitur Utama

Program punya menu yang terus muncul dengan `repeat-until` sampai pengguna memilih 0 untuk keluar. Pilihan menu diproses dengan `case-of`.

1. **Atur anggaran bulanan**
   Pengguna memasukkan batas anggaran. Kalau angkanya 0, negatif, atau lebih kecil dari total pengeluaran yang sudah tercatat, program meminta input ulang.

2. **Catat pengeluaran**
   Pengguna mengisi nama dan nominal. Nominal harus lebih dari 0, dicek dengan `while` dan `break`. Kalau nominal lebih besar dari sisa anggaran, pengeluaran ditolak dan tidak disimpan. Kalau cukup, data disimpan ke array dan total bertambah. Setelah itu program menanyakan mau mencatat lagi atau tidak (y/n).

3. **Lihat daftar pengeluaran**
   Menampilkan semua pengeluaran yang sudah dicatat dengan nomor, nama, dan nominal, menggunakan `for`. Kalau belum ada data, program memberi tahu.

4. **Lihat total dan sisa anggaran**
   Program menghitung total, sisa anggaran, dan persen anggaran yang terpakai. Status keuangan ditentukan dengan nested-if: aman, sudah separuh lebih (50% ke atas), hampir habis (80% ke atas), atau habis.

5. **Cari pengeluaran terbesar**
   Pengeluaran pertama dianggap yang terbesar, lalu dibandingkan satu per satu dengan yang lain menggunakan `for`. Kalau ada yang lebih besar, posisinya disimpan. Di akhir, nama dan nominalnya ditampilkan.

## File di Repositori

- `PelacakPengeluaran.pas` : kode program
- `PROYEK_UTS_LABORATORIUM.pdf` : screenshot hasil jalannya program
- `README.md` : dokumentasi ini

## Catatan

Program mengasumsikan pengguna memasukkan angka pada bagian yang meminta angka.
