# Keputusan
# Keputusan Arsitektur · Sistem Antrean Puskesmas (Kasus No. 3)

## 1. Cek Regulasi

| Regulasi | Ketentuan |
|---|---|
| PP 71/2019 | Sistem lingkup publik wajib menggunakan region Indonesia. |
| UU PDP | Data pribadi dan data kesehatan pasien wajib dilindungi. |
| Permenkes 24/2022 | Mendukung penyelenggaraan rekam medis elektronik. |
| SATUSEHAT | Mendukung integrasi data kunjungan pasien pada pengembangan berikutnya. |

Alternatif yang menggunakan region di luar Indonesia dinyatakan GUGUR.

## 2. Alternatif

| Alternatif | AWS | Google Cloud (Padanan) | Biaya AWS/bulan | Lolos? |
|---|---|---|---|---|
| ALT 1 - IaaS | Amazon EC2 | Compute Engine | $50.11 | Ya, bersyarat |
| ALT 2 - PaaS | Elastic Beanstalk | App Engine | $50.11 | Ya, bersyarat |
| ALT 3 - Container | ECS Fargate | Cloud Run | $154.48 | Ya, bersyarat |

### ALT 1 - Amazon EC2
- CPU: 2 vCPU.
- RAM: 1 GB.
- Storage: 13 GB gp3.
- Database: RDS PostgreSQL 20 GB.
- Biaya bulanan: $50.11.
- Biaya tahunan: $601.32.

### ALT 2 - Elastic Beanstalk
- CPU: 2 vCPU.
- RAM: 1 GB.
- Storage: 13 GB gp3.
- Database: RDS PostgreSQL 20 GB.
- Environment: Single Instance.
- Biaya bulanan: $50.11.
- Biaya tahunan: $601.32.

### ALT 3 - ECS Fargate
- CPU: 2 vCPU.
- RAM: 4 GB.
- Ephemeral storage: 20 GB.
- Database: RDS PostgreSQL 20 GB.
- Jumlah task: 1.
- Application Load Balancer.
- Amazon ECR.
- Biaya bulanan: $154.48.
- Biaya tahunan: $1,853.76.

### Catatan Estimasi Biaya

- Estimasi biaya menggunakan skenario awal 1.000 pengguna.
- Kebutuhan penyimpanan data utama sebesar 13 GB
  dan cadangan sebesar 13 GB.
- Kapasitas dan biaya backup perlu divalidasi.
- Transfer data keluar 100 GB per bulan merupakan
  asumsi awal.
- Skenario 10.000 pengguna memerlukan penyesuaian
  kapasitas dan estimasi ulang biaya.
- Uptime 99,9% merupakan target layanan,
  bukan jaminan konfigurasi awal.
- Biaya dan kapasitas akan dievaluasi kembali
  berdasarkan hasil pengujian.

### Region
- AWS Jakarta (ap-southeast-3).
- Google Cloud Jakarta (asia-southeast2).

### Sumber Estimasi
https://calculator.aws/

Biaya ALT 1 berdasarkan AWS Pricing Calculator.
ALT 2 menggunakan resource yang sama dengan ALT 1.
ALT 3 menggunakan hasil kalkulator Fargate dan
estimasi manual komponen tambahan.

Biaya belum termasuk pajak, IP publik, dan
integrasi WhatsApp. Kepatuhan regulasi dan
ketersediaan layanan perlu diverifikasi.

## 3. Kriteria dan Bobot

| Kriteria | Bobot |
|---|---:|
| Kepatuhan regulasi | 30 |
| Biaya | 25 |
| Keamanan | 15 |
| Keahlian tim | 10 |
| Skalabilitas | 10 |
| Kontrol | 5 |
| Waktu rilis | 5 |
| Total | 100 |

Bobot tertinggi adalah kepatuhan regulasi (30%)
karena sistem menangani data pribadi dan kesehatan
pasien yang wajib dilindungi sesuai regulasi
yang berlaku di Indonesia.

## 4. Matriks Keputusan

| Kriteria | Bobot | ALT 1 | ALT 2 | ALT 3 |
|---|---:|---:|---:|---:|
| Kepatuhan regulasi | 30 | 4 | 4 | 4 |
| Biaya | 25 | 5 | 5 | 2 |
| Keamanan | 15 | 3 | 4 | 4 |
| Keahlian tim | 10 | 3 | 5 | 3 |
| Skalabilitas | 10 | 3 | 4 | 5 |
| Kontrol | 5 | 5 | 3 | 3 |
| Waktu rilis | 5 | 3 | 5 | 4 |
| Nilai total | 100 | 3.90 | 4.35 | 3.45 |

### Alasan Skor

- Kepatuhan: Ketiga alternatif mendukung region Jakarta,
  tetapi kepatuhan penuh masih perlu diverifikasi.
- Biaya: EC2 dan Beanstalk lebih ekonomis daripada Fargate.
- Keamanan: EC2 membutuhkan pengelolaan OS mandiri,
  sedangkan Beanstalk dan Fargate mengurangi beban pengelolaan.
- Keahlian tim: EC2 membutuhkan administrasi server,
  Beanstalk lebih mudah dikelola, dan Fargate membutuhkan
  pemahaman orkestrasi container.
- Skalabilitas: EC2 membutuhkan konfigurasi tambahan,
  Beanstalk mendukung auto scaling, dan Fargate
  mendukung penskalaan task tanpa mengelola server.
- Kontrol: EC2 memberikan kontrol penuh terhadap OS,
  sedangkan Beanstalk dan Fargate lebih terbatas.
- Waktu rilis: EC2 membutuhkan konfigurasi manual,
  Beanstalk mempermudah deployment, dan Fargate
  membutuhkan konfigurasi container.

### Hasil

ALT 2 - AWS Elastic Beanstalk memperoleh nilai
tertinggi sebesar 4.35 dari skala 5.

## 5. Uji Kepekaan

Uji kepekaan dilakukan dengan mengubah bobot
kepatuhan regulasi sebesar ±10 poin dan
menyesuaikan bobot biaya agar total tetap 100.

| Kriteria | Awal | Skenario 1 | Skenario 2 |
|---|---:|---:|---:|
| Kepatuhan regulasi | 30 | 40 | 20 |
| Biaya | 25 | 15 | 35 |
| Keamanan | 15 | 15 | 15 |
| Keahlian tim | 10 | 10 | 10 |
| Skalabilitas | 10 | 10 | 10 |
| Kontrol | 5 | 5 | 5 |
| Waktu rilis | 5 | 5 | 5 |
| Total | 100 | 100 | 100 |

### Hasil Uji Kepekaan

| Alternatif | Awal | Skenario 1 | Skenario 2 |
|---|---:|---:|---:|
| ALT 1 - EC2 | 3.90 | 3.80 | 4.00 |
| ALT 2 - Beanstalk | 4.35 | 4.25 | 4.45 |
| ALT 3 - Fargate | 3.45 | 3.65 | 3.25 |

### Kesimpulan

ALT 2 - AWS Elastic Beanstalk tetap memperoleh
nilai tertinggi pada kedua skenario.

Pergeseran bobot antara kepatuhan regulasi dan
biaya tidak mengubah pemenang dalam rentang
bobot yang memungkinkan.

Keputusan relatif stabil terhadap perubahan
kedua bobot tersebut.

## 6. Keputusan

- Alternatif: ALT 2 - AWS Elastic Beanstalk.

- Alasan pemilihan:
  1. Memperoleh skor matriks tertinggi sebesar 4.35.
  2. Biaya relatif ekonomis, yaitu $50.11 per bulan.
  3. Mempermudah pengelolaan dan deployment aplikasi.

- Model deployment: Public Cloud.

- Provider: Amazon Web Services (AWS).

- Region: Asia Pacific (Jakarta).

- Kode region: ap-southeast-3.

- Risiko vendor lock-in:
  Ketergantungan terhadap konfigurasi Elastic Beanstalk.

- Exit plan:
  Menggunakan Docker dan PostgreSQL agar aplikasi
  dapat dipindahkan ke provider lain.

- Ditinjau ulang bila:
  Jumlah pengguna meningkat menjadi 10.000,
  biaya operasional meningkat, target layanan tidak
  tercapai, atau terjadi perubahan regulasi.