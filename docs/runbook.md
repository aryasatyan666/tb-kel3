# Runbook · Alert: error rate 5xx > 5% (pending 30 s)
Pemilik: Kelompok 3 · Diperbarui: 2026-12-20
Grafana: Alerting › Alert rules › tb-kel3 › error rate 5xx > 5%

## 1. Gejala dan dasbor
- Alert berstatus **Pending** lalu **Firing**; endpoint `/health` menjawab `503`; halaman `/` menjawab `500` (layanan pendaftaran antrean puskesmas gagal memproses permintaan).
- Uji kelompok (D.2): `db` mati pukul `15:04:00` WIB -> **Pending** `+20 s` (`15:04:20`) -> **Firing** `+50 s` (`15:04:50`).

## 2. Cek cepat (<= 5 menit)
```bash
curl -s -o /dev/null -w "%{http_code}\n" \$URL/health
docker compose ps                 # lab: cek apakah db Up (healthy)
docker compose logs app --tail 20 # lab: cek PHP Fatal error / SQLSTATE
```
- Production: cek tab **Logs** di Render; cek apakah ada deploy dalam 1 jam terakhir di tab **Actions** GitHub.

## 3. Mitigasi (jika ... maka ...)
- **Jika** container `db` mati (`Exited` atau tidak *healthy*) **maka** nyalakan ulang database dengan perintah:
  ```bash
  docker compose start db
  ```
  lalu tunggu hingga `/health` kembali menjawab `200`.
- **Jika** gangguan muncul setelah deploy `< 1 jam` lalu **maka** lakukan rollback ke image sebelumnya (ikuti **Langkah 5**).

## 4. Eskalasi
- **Jika** dalam 15 menit layanan belum pulih **maka** panggil IC (**Dwi Sal Sabila Putri Ramadhani**) lewat grup WA kelompok.
- **Jika** data pribadi pasien/antrean terdampak **maka** **Arya Satya Nugraha** memutuskan tindakan lanjutan, dan **Dewi Lestari** menulis pesan pemberitahuan.

## 5. Rollback
- Production (Render): deploy ulang tag image sebelumnya menggunakan fitur **Rollback** di dasbor Render.
- Layanan dinyatakan pulih apabila `/health` merespons `200` dan status alert di Grafana kembali **Normal**.
