# 0001 · Menggunakan Container pada PaaS

Status: Diusulkan · Tanggal: 2026-12-07

## Konteks

Sistem Antrean Puskesmas melayani sekitar 150 pasien
per hari dengan jam sibuk pukul 07.00–10.00 WIB.
Sistem membutuhkan layanan yang mudah dikelola,
terjangkau, dan memenuhi regulasi.

Kriteria utama adalah kepatuhan regulasi (30%)
dan biaya (25%).

## Keputusan

Kami memilih AWS Elastic Beanstalk (PaaS)
dengan model deployment Public Cloud.
Alternatif ini memperoleh skor tertinggi 4,35
dengan estimasi biaya USD 50,11 per bulan.

## Alternatif yang ditolak

- Amazon EC2 (3,90): membutuhkan pengelolaan
  infrastruktur secara lebih mandiri.
- Amazon ECS Fargate (3,45): biaya lebih tinggi
  dibandingkan alternatif PaaS.

## Konsekuensi

- (+) Pengelolaan aplikasi lebih mudah.
- (+) Proses deployment lebih sederhana.
- (+) Tetap unggul pada uji kepekaan ±10 poin.
- (-) Ketergantungan pada konfigurasi AWS.
- (-) Kapasitas perlu ditinjau ketika pengguna meningkat.
- (-) Risiko lock-in dikurangi dengan Docker
  dan PostgreSQL yang dapat dipindahkan.