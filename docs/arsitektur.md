# Arsitektur Sistem Antrean Puskesmas

Sistem ini membantu pasien mengambil nomor antrean
melalui HP tanpa harus mengantre langsung di Puskesmas.
Petugas mengelola antrean melalui aplikasi web.
Sistem menyediakan notifikasi WhatsApp dan dirancang
untuk mendukung integrasi SATUSEHAT pada masa mendatang.

## Dokumen Terkait

- [Analisis Kebutuhan](kebutuhan.md)
- [Keputusan Arsitektur](keputusan.md)
- [ADR](adr/)

## 1. Diagram Konteks (C4 Level 1)

```mermaid
flowchart LR
    P["Pasien"]
    T["Petugas Puskesmas"]
    S["Sistem Antrean Puskesmas<br/>Mengelola antrean pasien secara online"]
    W["WhatsApp"]
    H["SATUSEHAT"]

    P -- "Mengambil nomor dan melihat antrean" --> S
    T -- "Mengelola dan memanggil antrean" --> S
    S -- "Mengirim permintaan notifikasi" --> W
    W -- "Memberi informasi giliran" --> P
    S -. "Integrasi data kunjungan mendatang" .-> H

    classDef kita fill:#0B1250,stroke:#0B1250,color:#fff
    classDef luar fill:#EEF0F8,stroke:#8A8FA0,color:#222,stroke-dasharray:5 5
    class S kita
    class W,H luar
```

## 2. Diagram Container (C4 Level 2)

```mermaid
flowchart TB
    P["Pasien"]
    T["Petugas Puskesmas"]
    W["WhatsApp Gateway"]
    H["SATUSEHAT"]

    subgraph S["Sistem Antrean Puskesmas - AWS Jakarta (ap-southeast-3)"]
        A["Aplikasi Web<br/>PHP + Apache + Docker<br/>AWS Elastic Beanstalk"]
        D[("Amazon RDS PostgreSQL")]
        N["Worker Notifikasi<br/>Rencana"]
        F[("Amazon S3<br/>Penyimpanan Rujukan - Rencana")]
    end

    P -- "HTTPS: ambil nomor antrean" --> A
    T -- "HTTPS: kelola antrean" --> A
    A -- "SQL/TLS: simpan dan baca data" --> D
    A -. "HTTPS: simpan rujukan" .-> F
    A -. "Antrean tugas notifikasi" .-> N
    N -. "SQL/TLS: baca data antrean" .-> D
    N -. "API/HTTPS: kirim notifikasi" .-> W
    W -. "Informasi giliran" .-> P
    A -. "API/HTTPS: integrasi mendatang" .-> H

    classDef kita fill:#0B1250,stroke:#0B1250,color:#fff
    classDef rencana fill:#fff,stroke:#0B1250,color:#0B1250,stroke-dasharray:2 2
    classDef luar fill:#EEF0F8,stroke:#8A8FA0,color:#222,stroke-dasharray:5 5

    class A,D kita
    class N,F rencana
    class W,H luar
```