# Evaluasi keamanan · Kelompok 3 · 2026-12-25 (P12)
Alat: Trivy 0.76.0, composer 2.10.3, PHPStan 2.3.1, Semgrep 1.182.1

## 1. Ringkasan
Audit keamanan menyeluruh telah dilakukan terhadap aplikasi Laravel Kelompok 3 (`tb-kel3`) beserta infrastruktur CI/CD dan berkas konfigurasi Terraform. Hasil pemeriksaan menunjukkan 19 dari 20 butir daftar periksa keamanan telah lulus (skor kepatuhan 95,0%, melampaui target minimal 90%). Berkas sensitif tertutup dari akses publik (`403`/`404`), koneksi database produksi memakai TLS (`sslmode=require`), seluruh anggota aktif menggunakan 2FA GitHub, serta pemindaian otomatis (Composer audit, Semgrep, Trivy config/secret/image) telah terpasang di GitHub Actions. Temuan tersisa berupa kerentanan bawaan paket Debian 13 pada *base image* yang belum memiliki perbaikan resmi serta miskonfigurasi simulasi S3 LocalStack yang telah dicatat keputusannya pada dokumen ini.

## 2. Temuan (Tabel 7)

| ID | Gejala | Bukti | Penyebab · dampak | Tingkat |
| :--- | :--- | :--- | :--- | :--- |
| **T-01** | Berkas sensitif & rahasia tertutup dari URL publik (`403`/`404`) | A.2 `curl` (lokal & produksi) | Konfigurasi Apache & blokir file tersembunyi aktif · informasi server aman | Rendah (`K1 × D1 = 1`), selesai |
| **T-02** | *Image*: 2–5 `CRITICAL` & 166–189 `HIGH` (`0` *fixed*) | B.1–B.2 Trivy 0.76.0 | Paket bawaan Debian 13 belum merilis *patch* · kerentanan terbawa ke *image* | Sedang (`K2 × D3 = 6`), dipantau |
| **T-03** | Simulasi `phpmailer:6.4.1` memicu 9 CVE; PHPStan 3 alarm palsu | C.2 `composer audit`, C.3 PHPStan | Paket rentan ditolak; `vendor/` ada di dalam *image* · dependensi rentan dicegah | Rendah (`K1 × D2 = 2`), selesai |
| **T-04** | Terraform `bucket-p4` memiliki 3 temuan (`AWS-0089`, `0090`, `0132`) | D.1 `trivy config bucket-p4` | Simulasi LocalStack P6 tanpa enkripsi KMS & *versioning* · hanya dipakai di lab | Sedang (`K2 × D2 = 4`), terima risiko |
| **T-05** | *Secret* di *repo* bersih (`0` temuan) & seluruh akun memakai 2FA | D.2–D.3 `trivy fs`, E.3 GitHub | Pemindaian *secret* aktif di CI & 2FA aktif · risiko kebocoran kredensial minim | Rendah (`K1 × D1 = 1`), selesai |

## 3. Temuan per tingkat (Tabel 8)

| Sumber | CRITICAL | HIGH | MEDIUM | LOW | Tingkat gabungan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Trivy image (B.2) | 2 (5) | 166 (189) | - | - | Sedang |
| trivy config (D.1) | 0 | 1 | 1 | 1 | Sedang |
| Secret (D.2–D.3) | 0 | 0 | 0 | 0 | Rendah |
| composer audit, PHPStan, Semgrep (C) | 0 | 0 | 3 (alarm palsu) | 0 | Rendah |
| Checklist (A, butir gagal) | 0 | 0 | 1 (Butir 20) | 0 | Rendah |

Gabungan Tabel 7: Tinggi 0, Sedang 2, Rendah 3.

## 4. Skor kepatuhan
* **Lulus:** butir 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19 = **19 dari 20**
* **Skor:** 19 ÷ 20 = 0,95 = **95,0%**
* **Target:** 0,90 × 20 = 18 → **minimal 18 butir lulus**
* **Kurang:** 0 butir (gagal: **butir 20** — `bucket-p4` memiliki 3 temuan simulasi yang diputuskan terima risiko pada Bagian 6)

## 5. Target vs hasil (Tabel 9)

| Metrik | Target | Hasil | Selisih | Status | Sumber |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CVE CRITICAL di image | 0 | 2 (5) | +2 (+5) | Belum (tanpa perbaikan: dipantau) | Trivy 0.76.0 |
| CVE HIGH di image | ada rencana | 166 (189), 0 *fixed* | 0 *fixed* | Tercapai dengan catatan (dipantau) | Trivy 0.76.0 |
| Kepatuhan konfigurasi | ≥ 90% | 95,0% (19/20) | +5,0 poin | Tercapai | Tabel 2 |
| Port DB terbuka ke internet | 0 | 0 | 0 | Tercapai | butir 11 |
| Akun dengan MFA | 100% | 100% | 0% | Tercapai | butir 16–17 |
| Secret di repo | 0 | 0 | 0 | Tercapai | trivy fs |
| Dependensi rentan | 0 | 0 | 0 | Tercapai | composer audit |
| Waktu perbaikan | CRITICAL ≤ 3 hari, HIGH ≤ 14 hari | < 1 hari | Memenuhi target | Tercapai | tanggal temuan → PR |

## 6. Risiko yang diterima

| Temuan | Keputusan | Alternatif ditolak | Akibat yang diterima & jadwal tinjau ulang |
| :--- | :--- | :--- | :--- |
| **AWS-0089** (`bucket-p4` tanpa *server access logging*, LOW) | **Terima risiko** | Mengaktifkan bucket terpisah khusus *access log* di simulasi Terraform | Tidak ada catatan log akses bucket S3 pada lingkungan latihan LocalStack; ditinjau ulang pada Pertemuan 13 atau sebelum migrasi ke AWS produksi. |
| **AWS-0090** (`bucket-p4` tanpa *versioning*, MEDIUM) | **Terima risiko** | Mengaktifkan `aws_s3_bucket_versioning` secara permanen di lab | Riwayat versi objek tidak disimpan untuk menghemat kapasitas lokal saat latihan; ditinjau ulang sebelum penggunaan produksi. |
| **AWS-0132** (`bucket-p4` tanpa enkripsi KMS CMK, HIGH) | **Terima risiko** | Membuat *Customer Managed Key* (KMS) berbayar | Data pengujian di LocalStack memakai enkripsi standar tanpa kunci KMS khusus sehingga tidak ada biaya *cloud*; wajib diganti ke KMS/SSE-S3 jika memakai bucket produksi nyata. |

## 7. Prioritas untuk P13 (Tabel 11)

| No | ID temuan | Kuadran | Jenis optimasi P13 | Rencana perbaikan | Ukuran sebelum (alat · angka) | Target | NIM |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | T-01 | Kerjakan dulu | hardening | Pertahankan pemblokiran berkas sensitif (`403`/`404`) & uji otomatis di CI/CD | Loop A.2 · `4 × 404, 3 × 403` | 0 berkas bocor (`200`) | <ISI-NIM-TEMAN-COWOKMU> |
| 2 | T-02 | Kerjakan dulu | hardening | *Rebuild image* dengan digest `php:8.4-apache` terbaru & pantau CVE Debian 13 | Trivy B.2 · `2 CRITICAL, 166 HIGH` | 0 CRITICAL (saat *patch* rilis) | 24161562015 |
| 3 | T-03 | Kerjakan dulu | hardening | Jalankan PHPStan level 5 di dalam *container image* bersama direktori `vendor/` | PHPStan C.3 · `3 class.notFound` | `[OK] No errors` (0 temuan) | 24161562006 |
| 4 | T-04 | Kalau sempat | hardening | Tambahkan konfigurasi *versioning* & *logging* pada *template* Terraform S3 (`bucket-p4`) | Trivy config D.1 · `3 temuan (AWS-0089, 0090, 0132)` | 0 temuan konfigurasi S3 | 24161562031 |
