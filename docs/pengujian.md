# Laporan Pengujian Aplikasi

## D.1 Tabel 1: Kebutuhan → Kriteria Lulus

| Kebutuhan (P9) | Skenario uji | Kriteria lulus |
| :--- | :--- | :--- |
| Pengguna dapat mengambil nomor antrean puskesmas | uji fungsional: simpan, tampil, input kosong | semua test case lulus |
| Melayani 100 pengguna bersamaan | k6: 25 → 50 → 100 VU, masing-masing 1 menit | p95 < 1 detik pada 100 VU |
| Jarang gagal | `http_req_failed` saat load test | error rate < 1% |
| Selalu bisa diakses | uptime monitor ke `/health` tiap 5 menit, ≥ 24 jam | uptime ≥ 99% |
| Pulih bila ada gangguan | hentikan DB sebentar, catat jam (F.3) | pulih < 5 menit |


# Laporan Pengujian Aplikasi - Kelompok 3 (Sistem Antrean Puskesmas)

* **Peran 3 (Penguji Fungsional & Reliability):** Dewi Lestari (24161562031)
* **Platform Hosting:** blitz.cloud (pengganti Render)

# Laporan Pengujian Aplikasi - Kelompok 3 (Sistem Antrean Puskesmas)

* **Peran 3 (Penguji Fungsional & Reliability):** Dewi Lestari (24161562031)

## D.1 Tabel 1: Kebutuhan → Kriteria Lulus

| Kebutuhan (P9) | Skenario uji | Kriteria lulus |
| :--- | :--- | :--- |
| Pengguna dapat mengambil nomor antrean puskesmas | uji fungsional: simpan, tampil, input kosong | semua test case lulus |
| Melayani 100 pengguna bersamaan | k6: 25 → 50 → 100 VU, masing-masing 1 menit | p95 < 1 detik pada 100 VU |
| Jarang gagal | `http_req_failed` saat load test | error rate < 1% |
| Selalu bisa diakses | uptime monitor ke `/health` tiap 5 menit, ≥ 24 jam | uptime ≥ 99% |
| Pulih bila ada gangguan | hentikan DB/service sebentar, catat jam (F.3) | pulih < 5 menit |

## F.3 Tabel 4: Hasil Uji Pulih (MTTR)

| Uji | Gangguan mulai | Kembali `200` | Lama (detik) |
| :--- | :--- | :--- | :--- |
| 1 | 16:14:49 | 16:15:11 | 22 detik |
| 2 | 16:15:20 | 16:15:44 | 24 detik |
| 3 | 16:15:54 | 16:16:14 | 20 detik |
| **Rata-rata (MTTR)** | | | **22 detik** |
