# Laporan Pengujian Aplikasi - Kelompok 3 (Sistem Antrean Puskesmas)

## D.1 Tabel 1: Kebutuhan → Kriteria Lulus

| Kebutuhan (P9) | Skenario uji | Kriteria lulus |
| :--- | :--- | :--- |
| Pasien dan petugas dapat mengambil serta mengelola nomor antrean puskesmas | Uji fungsional: simpan, tampil, input kosong, tipe salah | Semua test case lulus |
| Melayani 100 pengguna bersamaan saat puncak | k6: 25 → 50 → 100 VU, masing-masing 1 menit | p95 < 1 detik pada 100 VU |
| Jarang gagal saat lonjakan beban pagi hari | `http_req_failed` saat load test | Error rate < 1% |
| Selalu bisa diakses saat jam pelayanan | Uptime monitor ke `/health` tiap 5 menit, ≥ 24 jam | Uptime ≥ 99% |
| Cepat pulih bila terjadi gangguan database | Hentikan DB sebentar 3 kali, catat jam (F.3) | Rata-rata pulih (MTTR) < 5 menit |
