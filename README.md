# 🖨️ Printing Cost Calculator (Kalkulator Estimasi Biaya Cetak Dokumen)

Aplikasi kalkulator perhitungan biaya cetak dokumen percetakan (*Printing Cost Calculator*) berbasis JavaScript murni untuk memperkirakan total biaya cetak berdasarkan jumlah halaman, pilihan warna, dan jenis bahan kertas.

---

## 🎯 Konsep Pembelajaran RPL / Pemrograman Web

1. **Conditional Pricing Logic:**
   Menerapkan struktur logika pemilihan harga dasar per halaman berdasarkan preferensi cetak hitam-putih (*B/W*) atau penuh warna (*Color*).
2. **Material Multiplier Calculation:**
   Mengalikan harga satuan dengan faktor pengali bahan kertas (*paper multiplier*) guna menyesuaikan estimasi biaya secara akurat.
3. **Currency Formatting (`Intl.NumberFormat`):**
   Menggunakan utilitas pemformatan angka standar mata uang Rupiah (`IDR`) untuk menampilkan hasil nominal uang dengan rapi.

---

## 📂 Struktur Folder Proyek

```text
├── index.html       # Input halaman, pilihan mode cetak, jenis kertas, & kotak hasil
├── style.css        # Desain Neobrutalism ungu-pop, grid hasil, & bayangan keras
└── script.js        # Logika kalkulasi tarif cetak, formatter Rupiah, & DOM handler
