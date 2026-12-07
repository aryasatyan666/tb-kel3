# Kebutuhan Sistem · Sistem Antrean Puskesmas (Kasus No. 3)

## 1. Workload

- Jenis workload: Web, karena pasien mengambil nomor antrean melalui HP dan petugas mengelola antrean secara online.
- Pola beban: Lonjakan harian pada pagi hari dan menurun pada siang hari.
- Waktu dan rasio beban puncak: Pukul 07.00–10.00, dengan asumsi 3 kali beban normal.
- Sumber daya yang paling dulu habis: CPU, karena banyak permintaan antrean diproses secara bersamaan.
- Strategi kapasitas: Terjadwal, karena waktu ramai dapat diprediksi. 

## 2. Asumsi

| Asumsi | Nilai | Sumber / alasan |
|---|---|---|
| Pengguna bersamaan saat puncak | 10% | Asumsi pengguna aktif |
| Jeda antar request | 5 detik | Asumsi pengecekan antrean |
| Waktu CPU per request | 50 ms | Asumsi sesuai modul P9 |
| RAM aplikasi saat dibebani | 256 MB | Asumsi sementara |
| Data per pengguna per bulan | 1 MB | Asumsi penyimpanan data kunjungan |
| Headroom | 30% | Sesuai modul P9 |
| Data awal | 1 GB | Asumsi penyimpanan awal |
| Ukuran halaman | 100 KB | Asumsi halaman web sederhana |

## 3. Tabel Kebutuhan

| Kebutuhan | 1.000 pengguna | 10.000 pengguna |
|---|---:|---:|
| Bersamaan saat puncak | 100 | 1.000 |
| Request per detik | 20 RPS | 200 RPS |
| vCPU (+ headroom) | 2 vCPU | 16 vCPU (4 x 4 vCPU) |
| RAM per server | 1 GB | 1 GB |
| Disk 1 tahun (+ backup) | 26 GB | 242 GB |
| Bandwidth puncak | 16 Mbps | 160 Mbps |

### Langkah Perhitungan

#### 1.000 Pengguna
- Pengguna bersamaan = 1.000 x 10% = 100
- RPS = 100 / 5 = 20
- vCPU = 20 x 0,05 x 1,3 = 1,3, dibulatkan menjadi 2 vCPU.
- RAM = (256 + 500) x 1,3 = 982,8 MB, dibulatkan menjadi 1 GB.
- Disk = (1 + 12) x 2 = 26 GB.
- Bandwidth = 20 x 0,1 x 8 = 16 Mbps.

#### 10.000 Pengguna
- Pengguna bersamaan = 10.000 x 10% = 1.000
- RPS = 1.000 / 5 = 200
- vCPU = 200 x 0,05 x 1,3 = 13, menggunakan 4 server dengan masing-masing 4 vCPU.
- RAM = 1 GB per server, total 4 GB.
- Disk = (1 + 120) x 2 = 242 GB.
- Bandwidth = 200 x 0,1 x 8 = 160 Mbps.

## 4. Target Layanan

- Uptime: 99,9%.
- Latency: p95 halaman utama di bawah 2 detik.

## 5. Kebutuhan Fungsional

1. Pasien dapat mengambil nomor antrean melalui HP.
2. Pasien dapat melihat status antrean secara online.
3. Petugas dapat mengelola dan memanggil nomor antrean.
4. Sistem mengirim notifikasi WhatsApp ketika giliran pasien mendekat.
5. Sistem menyimpan data kunjungan pasien untuk integrasi SATUSEHAT.
