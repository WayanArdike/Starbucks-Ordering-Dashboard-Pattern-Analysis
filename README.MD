# Dashboard Starbucks Ordering

Dashboard interaktif untuk melihat performa pemesanan Starbucks, mulai dari revenue dan order per channel, performa toko dan produk, perilaku customer, sampai penggunaan Mobile App.

Link dashboard: [Buka di Looker Studio](https://datastudio.google.com/u/0/reporting/12459309-d3ff-45e6-8503-f28d247070db)

## Tentang Proyek

Dashboard ini dibuat dari data transaksi pemesanan Starbucks selama Januari 2024 sampai Desember 2025. Datanya mencakup sekitar 100K order dari 15K customer di 500 toko.

Tujuannya supaya pola pemesanan lebih mudah dibaca: channel mana yang paling besar kontribusinya, seperti apa performa toko dan menu, siapa customer yang paling aktif, dan seberapa jauh Mobile App dipakai.

## Isi Dashboard

Dashboard terdiri dari 5 halaman:

1. Overview: KPI utama (revenue, order, AOV, item), tren order dan revenue bulanan, serta performa channel dan region.
2. Store Performance: performa toko per tipe lokasi, tren revenue per toko, dan 10 toko terbaik.
3. Product Performance: pola order per hari dan jam, order dengan makanan, kustomisasi, dan performa kategori minuman.
4. Customer: kepuasan, gender, usia, jam sibuk, serta status member dan order ahead per kelompok customer.
5. Mobile App: tren order lewat app, pengguna per usia dan lokasi, kustomisasi, dan porsi member.

Hampir semua halaman punya filter Date, Region, dan Locations, jadi datanya bisa dilihat per periode dan wilayah.

## Dataset

Satu baris mewakili satu order. Kolom yang dipakai:

- Order dan toko: customer id, order id, day of week, order datetime, order channel, store id, store location type, region
- Customer: customer age group, customer gender, is rewards member
- Detail order: cart size, num customizations, total spend, fulfillment time min, drink category, has food item, order ahead, customer satisfaction

## Kesimpulan

- Mobile App jadi channel utama: 43% order dan 51% revenue, AOV tertinggi.
- Performa toko dan produk merata, jadi pertumbuhan bukan dari lokasi atau menu.
- Pengguna muda (18-34) paling aktif dan puas, usia 45+ masih jarang pakai app.
- Order ahead (29,8%) dan order dengan makanan (31,6%) masih punya ruang tumbuh.

## Catatan

Data ini adalah data dummy untuk latihan analisis, bukan data operasional perusahaan sungguhan.
