# Postmortem (latihan): /health gagal 1,65 menit
2026-12-20 · SEV-2 · status: draf · tanpa menyalahkan

## Ringkasan
Layanan aplikasi antrean puskesmas mengalami gangguan total (HTTP 500 pada `/` dan 503 pada `/health`) selama ±1,65 menit (99 detik) akibat terhentinya koneksi ke database PostgreSQL. Layanan berhasil dipulihkan setelah tim mendeteksi alert Grafana dan menjalankan prosedur pemulihan database pada `docs/runbook.md`.

## Dampak
- Permintaan pada endpoint pendaftaran antrean puskesmas mengalami kegagalan 5xx selama ±1,65 menit (99 detik) saat simulasi beban `k6` berjalan.
- Mengonsumsi ±1,65 menit dari total 216 menit *error budget* bulanan (SLO 99,5%), atau sebesar **0,76%** dari *error budget* bulanan.

## Linimasa (WIB)
- `15:17:21`: Container database berhenti saat trafik `k6` berjalan -> layanan mulai mengembalikan error 5xx.
- `15:17:30`: Alert `error rate 5xx > 5%` berstatus Pending, lalu menjadi Firing pada `15:18:00`.
- `15:18:10`: IC menetapkan insiden sebagai **SEV-2**, merujuk `docs/runbook.md`, dan Komunikasi mengabarkan ke grup WA.
- `15:18:36`: Operasi menjalankan pemeriksaan dan menyalakan ulang database (`docker compose start db`).
- `15:19:00`: Endpoint `/health` kembali merespons `200` dan status alert Grafana pulih menjadi Normal.

## Akar masalah dan faktor pendukung
- **Akar masalah:** Aplikasi bergantung pada satu instance database tunggal tanpa mekanisme *auto-restart* atau *failover* otomatis ketika proses database terhenti.
- **Faktor pendukung:** Jeda waktu evaluasi metrik OpenTelemetry dan *pending period* alert (30 detik) menyebabkan alert baru berstatus Firing setelah 39 detik gangguan berlangsung.

## Yang berjalan baik / kurang / beruntung
- **Berjalan baik:** Alert Grafana menyala akurat sesuai ambang batas, pembagian peran insiden jelas, dan perintah mitigasi di `docs/runbook.md` langsung memulihkan layanan dalam 24 detik setelah dieksekusi.
- **Berjalan kurang:** Pemeriksaan kesehatan awal masih dilakukan secara manual setelah alert Firing sehingga ada jeda sebelum perintah mitigasi dijalankan.
- **Beruntung:** Gangguan terjadi pada lingkungan simulasi sehingga tidak ada data antrean pasien sungguhan yang hilang atau terganggu.

## Tindak lanjut

| Tindakan | Pemilik | Tenggat |
| :--- | :--- | :--- |
| Menambahkan kebijakan `restart: unless-stopped` pada layanan `db` di `docker-compose.yml` | Arya Satya Nugraha | 2026-12-27 |
| Memperjelas langkah verifikasi log Render pada bagian Cek Cepat di `docs/runbook.md` | Dewi Lestari | 2026-12-27 |
| Menambahkan pemantauan metrik kesehatan koneksi database secara berkala | Dwi Sal Sabila | 2026-12-27 |
