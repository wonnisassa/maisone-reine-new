# Inventaris Katalog untuk Section 8

Disiapkan 2026-12-09, sebelum Anisa memilih A, B, atau C. Belum ada yang dibangun.
Semua angka di bawah dicek dari file lokal, bukan dari ingatan.

## Pilihan A: 10 produk baru saja

Nama berbeda ada 10, tapi datanya tersebar di dua tempat di `index.html`:

### Daftar utama (giftProducts, baris 1683-1688): 6 produk
| Produk | Koleksi | Harga |
|---|---|---|
| Aurelia Pleated Gown | Atelier | Rp1.100.000 |
| Sculpted Peplum Ensemble | Atelier | Rp1.150.000 |
| Lumiere Cape Dress | Muse | Rp1.200.000 |
| Celeste Asymmetric Jumpsuit | Muse | Rp1.150.000 |
| Opal Wrap Coat | Muse | Rp1.250.000 |
| Voyage Trench Coat | Voyage | Rp1.050.000 |

Masing-masing punya 1 foto, plus category, style, dan who. Tidak ada bahan atau warna.

### Hanya ada di data cincin (baris 1347-1351): 4 produk
| Produk | Harga |
|---|---|
| Bordeaux Pleated Gown | Rp1.100.000 |
| Emerald Cape Dress | Rp1.200.000 |
| Midnight Sculpted Ensemble | Rp1.150.000 |
| Rose Asymmetric Jumpsuit | Rp1.150.000 |

Keempat ini punya foto depan dan cutout cincin, plus 1 kalimat deskripsi, tapi tidak punya koleksi, kategori, style, atau who. Jadi grid katalog dari daftar utama saja hanya berisi 6 produk, kecuali 4 produk cincin ini digabung dulu ke daftar utama.

### Foto
16 foto yang dirujuk (6 foto daftar utama, 5 foto depan cincin, 5 cutout cincin) semuanya ada di folder lokal `maison_reine-baru`.

## Pilihan B: 65 produk lama saja

Sumber: `maison_reine-main/assets/js/products.js`.
Jumlah per koleksi: Signature 24, Exclusive 30, Japanese 11. Total 65.
Harga: Rp350.000 sampai Rp1.000.000, termasuk 3 syal (Ivory Silk Scarf Rp350.000, Champagne Silk Scarf Rp450.000, Sakura Silk Scarf Rp450.000).
Masing-masing punya 1 foto, nama, harga, koleksi, dan 1 kalimat deskripsi. Tidak ada bahan atau warna.
Semua 65 foto ada di folder lokal `maison_reine-main` (dicek setelah decode URL, jadi nama file dengan spasi tetap ketemu). Foto-foto ini belum ada di repo baru, jadi perlu dipindah atau diunggah ke `maisone-reine-new` sebelum tampil di Vercel.

## Pilihan C: A dulu, lalu tambah produk lama bertahap

Catatan penting: tidak ada satu pun nama yang sama antara 10 produk baru dan 65 produk lama. Jadi katalog gabungan berisi dua set produk yang berbeda total, dengan rentang harga berbeda (baru Rp1.050.000-1.250.000, lama Rp350.000-1.000.000) dan nama koleksi berbeda (baru Atelier/Muse/Voyage, lama Signature/Exclusive/Japanese, sesuai rencana Section 4).

## Yang tetap tidak bisa diisi dari data mana pun

Rencana Section 8 di `rencana-section.md` meminta filter bahan dan warna, detail 3 foto (depan, belakang, detail kain), dan accordion MATERIALS. Tidak satu pun tersedia di data baru maupun data lama, jadi bagian itu tetap ditunda apa pun pilihannya, kecuali Anisa memberi data bahan dan warna.

## Kesimpulan untuk keputusan

- A paling cepat, tapi grid awal hanya 6 produk dari daftar utama sampai 4 produk cincin digabung.
- B paling lengkap dan koleksinya cocok dengan rencana Section 4, tapi butuh pemindahan 65 foto ke repo baru.
- C bisa jalan, tapi katalognya berisi dua kelompok produk yang tidak nyambung nama, harga, dan koleksinya.
