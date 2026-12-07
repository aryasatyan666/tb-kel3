# 0002 · Menggunakan PostgreSQL Terkelola

Status: Diusulkan · Tanggal: 2026-12-07

## Konteks

Sistem Antrean Puskesmas membutuhkan penyimpanan
data pasien dan tiket antrean secara terstruktur.

Kapasitas penyimpanan mengacu pada analisis
1.000 dan 10.000 pengguna di kebutuhan.md.
Data kesehatan harus dilindungi sesuai regulasi.

## Keputusan

Kami memilih Amazon RDS PostgreSQL sebagai
database terkelola dengan kapasitas awal
yang direncanakan sebesar 20 GB.

## Alternatif yang ditolak

- PostgreSQL mandiri: membutuhkan pengelolaan,
  pemeliharaan, dan backup secara mandiri.
- SQLite: kurang sesuai untuk kebutuhan akses
  bersamaan dan pengembangan sistem berskala besar.

## Konsekuensi

- (+) Mendukung transaksi data terstruktur.
- (+) Mempermudah pengelolaan backup database.
- (+) Mendukung pengaturan keamanan dan enkripsi.
- (-) Membutuhkan biaya layanan database.
- (-) Kapasitas penyimpanan perlu ditinjau
  seiring pertumbuhan data.