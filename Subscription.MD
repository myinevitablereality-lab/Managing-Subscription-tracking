# Subscription Tracker

Dokumentasi singkat untuk aplikasi `subscription-tracker.html`.

## Ringkasan

Subscription Tracker adalah aplikasi web sederhana (single file HTML) untuk:
- mencatat layanan langganan,
- menghitung total biaya bulanan dan tahunan,
- mengonversi mata uang non-IDR ke IDR,
- menampilkan ringkasan dashboard dan kategori,
- menyimpan data secara lokal di browser.

## Fitur Utama

- **Dashboard biaya**
  - Total biaya bulanan (hasil konversi ke IDR).
  - Estimasi biaya tahunan.
  - Jumlah langganan aktif.
- **Pie chart kategori**
  - Menampilkan distribusi pengeluaran berdasarkan kategori.
- **Manajemen langganan**
  - Tambah, edit, hapus, aktif/nonaktifkan langganan.
  - Detail langganan dapat dibuka/tutup.
- **Dukungan multi-currency**
  - Mendukung `IDR`, `USD`, `EUR`, `JPY`, `SGD`.
  - Jika bukan `IDR`, user wajib isi nilai tukar.
- **Data persisten lokal**
  - Data disimpan di `localStorage` dengan key `subscriptions`.
- **Lampiran gambar**
  - Dapat menambahkan beberapa gambar per langganan.

## Struktur Data Langganan

Setiap item langganan secara umum memiliki field:

- `id`
- `serviceName`
- `price`
- `currency`
- `exchangeRate`
- `billingCycle` (Monthly / Yearly)
- `nextBillingDate`
- `category`
- `paymentMethod`
- `features`
- `reason`
- `images` (array base64/data URL)
- `isActive`
- `showDetails` (state UI)

## Cara Pakai

1. Buka file `subscription-tracker.html` di browser.
2. Klik tab **Subscriptions** lalu pilih **Tambah Subscription**.
3. Isi data layanan, harga, siklus tagihan, kategori, dan tanggal tagihan berikutnya.
4. Untuk mata uang selain IDR, isi **nilai tukar**.
5. Simpan data; dashboard akan ter-update otomatis.
6. Gunakan opsi sort untuk mengurutkan daftar langganan.

## Logika Perhitungan

- Harga dikonversi ke IDR:
  - `price * exchangeRate` (untuk non-IDR).
  - `price` langsung (untuk IDR).
- Nilai bulanan:
  - Jika `Monthly`, gunakan nilai konversi langsung.
  - Jika `Yearly`, dibagi 12 untuk estimasi bulanan.
- Nilai tahunan:
  - Total bulanan x 12.

## Catatan Teknis

- Arsitektur: HTML + CSS + JavaScript vanilla dalam satu file.
- Fungsi render utama:
  - `renderDashboard()`
  - `renderCategoryPieChart()`
  - `renderSubscriptionsList()`
  - `renderUI()`
- Penyimpanan data dilakukan oleh class tracker yang memuat/simpan data dari `localStorage`.

## Pengembangan Lanjutan (Opsional)

- Tambah export/import data (`JSON`/`CSV`).
- Validasi tanggal tagihan lebih ketat.
- Tambah notifikasi pengingat sebelum jatuh tempo.
- Sinkronisasi cloud (supaya data lintas device).

