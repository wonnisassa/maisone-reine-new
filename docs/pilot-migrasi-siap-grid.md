# Pilot migrasi gambar: siap masuk grid belanja

Disiapkan 2026-12-12 malam, menunggu pilihan Anisa antara model orang (v2) dan patung display (v4). Belum ada yang dimasukkan ke belanja.html dan belum push.

## Data 3 produk dari katalog lama

| Produk | Koleksi lama | Harga lama | File v2 model orang | File v4 patung display |
|---|---|---|---|---|
| Ivory Tweed Cropped Blazer | Signature | Rp700.000 | assets/migrasi-pilot/media-generation-pilot2-blazer-signature-model-0-202a2703-b156-46eb-b125-6444a0b15baf.webp | assets/migrasi-pilot/media-generation-pilot4-display-blazer-signatur-0-d5fefc41-30c0-4138-990f-66dfffc7f99b.webp |
| Ivory Wisteria Kimono | Japanese | Rp800.000 | assets/migrasi-pilot/media-generation-pilot2-kimono-japanese-model-0-7c4d8c24-899a-4a77-9b6e-7de4210b37f7.webp | assets/migrasi-pilot/media-generation-pilot4-display-kimono-japanese-0-90feb2cc-7ee0-4238-a144-0da9771154a0.webp |
| Ivory Crystal-Embellished Asymmetrical Gown | Exclusive | Rp1.000.000 | assets/migrasi-pilot/media-generation-pilot2-gaun-kristal-exclusive-0-cdee1ed3-b902-44b6-ae10-228932bc6ee4.webp | assets/migrasi-pilot/media-generation-pilot4-display-gaun-kristal-ex-0-1bc2b099-3ab3-458c-b9a9-391e89def4fc.webp |

Sumber nama dan harga: workspace/maison_reine-main/assets/js/products.js baris 14, 50, dan 63.

## Yang sudah dicek

- Keenam file v2 dan v4 berukuran 1344 x 1792, rasio tepat 3:4, sama dengan sel grid belanja.html sekarang. Tidak perlu crop ulang.
- Grid sekarang 6 produk dalam 3 kolom x 2 baris. Ditambah 3 produk pilot menjadi 9 produk, 3 kolom x 3 baris, tetap rata tanpa sel kosong.
- Catatan cacat yang masih berlaku: blazer v4 kancingnya 4, aslinya 3, perlu diperbaiki dulu kalau arah display dipilih. Blazer v2 sudah tepat 3 kancing.

## Dua hal yang perlu diputuskan Anisa sebelum masuk grid

1. Arah gambar: model orang v2 atau patung display v4.
2. Harga dan koleksi. Harga lama ketiga produk ini Rp700.000 sampai Rp1.000.000, lebih rendah dari 6 produk grid baru yang Rp1.050.000 sampai Rp1.250.000, jadi di grid yang sama akan terlihat beda kelas harga. Pilihannya: pakai harga lama apa adanya, atau sesuaikan ke kisaran produk baru. Koleksi lama Signature, Exclusive, Japanese juga belum dipetakan ke Atelier, Muse, Voyage.

## Langkah setelah Anisa memilih

1. Perbaiki kancing blazer bila arah display yang dipilih.
2. Salin 3 file terpilih ke assets belanja, tambahkan 3 entri produk ke belanja.html dengan nama, harga, dan koleksi sesuai keputusan.
3. Push ke maisone-reine-new sesuai aturan tetap, lalu cek live grid 3 x 3 dan popup detailnya.
