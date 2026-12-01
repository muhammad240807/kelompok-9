# Toko Hilma Jaya 2 – Website Warung Sembako

Website profil dan katalog pemesanan online untuk **Toko Hilma Jaya 2 (Warung Sembako)** yang dirancang agar mudah diakses melalui HP maupun desktop, membantu pelanggan melihat daftar barang & harga serta memesan langsung melalui WhatsApp.

## Fitur Utama
1. **Halaman Beranda** — Informasi utama warung, keunggulan belanja, dan status buka/tutup secara langsung.
2. **Katalog Barang Sembako** — Tampilan kartu produk lengkap dengan satuan kemasan, status stok, dan label promo.
3. **Kategori Barang** — Filter cepat berdasarkan kategori (Beras & Pokok, Minyak & Mentega, Gula/Garam/Tepung, Telur & Bahan Segar, Mie Instan, Minuman, Bumbu, Kebutuhan Rumah Tangga).
4. **Daftar Harga Produk** — Tabel daftar harga lengkap yang mudah dibandingkan dan dapat dicetak/disimpan PDF.
5. **Pencarian Barang** — Pencarian real-time berdasarkan nama barang, kategori, maupun satuan kemasan.
6. **Keranjang Belanja** — Tambah, ubah jumlah, hapus barang, dan hitung estimasi total otomatis (tersimpan di `localStorage`).
7. **Pemesanan melalui WhatsApp** — Form pemesanan (Nama, Metode Antar/Ambil di Warung, Alamat, Catatan) yang otomatis membuat pesan WhatsApp terformat rapi.
8. **Informasi Alamat & Jam Buka Warung** — Alamat lengkap (`Kali Dadi, Kec. Kalirejo, Kabupaten Lampung Tengah, Lampung 34174`), tombol Google Maps langsung, dan jadwal operasional warung.
9. **Tampilan Responsif untuk HP** — Navigasi mobile, filter kategori geser horizontal, dan bar keranjang melayang di bagian bawah layar HP.

## Struktur Folder
- `index.html` — Halaman utama website Toko Hilma Jaya 2
- `assets/css/style.css` — Stylesheet responsif dan komponen UI
- `assets/js/products.js` — Konfigurasi data warung (alamat, link Maps, jam buka, nomor WA) dan data produk sembako
- `assets/js/app.js` — Logika pencarian, filter, tabel daftar harga, keranjang, dan pemesanan WhatsApp
- `assets/images/hero-warung.jpg` — Gambar ilustrasi warung sembako

## Cara Menyesuaikan Data Warung & Produk
Buka `assets/js/products.js` lalu ubah bagian:
- `STORE_CONFIG.whatsappNumber` dengan nomor WhatsApp pemilik warung (format `628...`)
- `STORE_CONFIG.address`, `STORE_CONFIG.mapsUrl`, dan `STORE_CONFIG.openHours` sesuai hasil survei warung
- `PRODUCTS` untuk menambah, mengubah harga, atau memperbarui stok barang sembako
