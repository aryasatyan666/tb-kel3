# 0003 · Memilih AWS Region Indonesia

Status: Diusulkan · Tanggal: 2026-12-07

## Konteks

Puskesmas merupakan layanan kesehatan publik
yang mengelola data pribadi dan data kesehatan.

Pemilihan lokasi penyimpanan data harus
memperhatikan PP 71/2019, UU PDP,
dan Permenkes 24/2022.

## Keputusan

Kami memilih Amazon Web Services (AWS)
region Jakarta (ap-southeast-3)
dengan model deployment Public Cloud.

## Alternatif yang ditolak

- Region luar Indonesia: tidak memenuhi
  syarat lokasi penyimpanan data untuk kasus ini.
- Google Cloud Jakarta: tidak dipilih karena
  rancangan solusi dan estimasi biaya kelompok
  menggunakan layanan AWS.

## Konsekuensi

- (+) Mendukung persyaratan lokasi data di Indonesia.
- (+) Lokasi server lebih dekat dengan pengguna.
- (-) Ketergantungan pada layanan AWS.
- (-) Kepatuhan tetap membutuhkan pengaturan
  keamanan dan pengelolaan data yang tepat.

Lingkungan praktikum menggunakan laptop,
Kubernetes kind, dan layanan gratis dengan
data contoh, bukan data pasien sungguhan.