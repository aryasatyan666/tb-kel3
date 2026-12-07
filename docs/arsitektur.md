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

## 2. Diagram Container 


```mermaid
flowchart TB
    P["Pasien"]
    T["Petugas Puskesmas"]
    W["WhatsApp"]
    H["SATUSEHAT"]

    subgraph S["Sistem Antrean Puskesmas"]
        A["Aplikasi Web<br/>PHP + Apache, container Docker"]
        D[("PostgreSQL 17<br/>Menyimpan tiket antrean")]
        N["Worker Notifikasi<br/>Rencana"]
        F[("Penyimpanan Rujukan<br/>Object storage, rencana")]
    end

    P -- "HTTPS: ambil nomor dan lihat antrean" --> A
    T -- "HTTPS, login: kelola dan panggil antrean" --> A
    A -- "Simpan dan baca tiket" --> D
    A -. "Simpan surat rujukan" .-> F
    A -. "Antrean tugas notifikasi" .-> N
    N -- "Baca nomor antrean dan nomor HP" --> D
    N -- "Mengirim permintaan notifikasi" --> W
    W -. "Memberi informasi giliran" .-> P
    A -. "Integrasi data kunjungan mendatang" .-> H

    classDef kita fill:#0B1250,stroke:#0B1250,color:#fff
    classDef rencana fill:#fff,stroke:#0B1250,color:#0B1250,stroke-dasharray:2 2
    classDef luar fill:#EEF0F8,stroke:#8A8FA0,color:#222,stroke-dasharray:5 5
    class A,D kita
    class N,F rencana
    class W,H luar
    ```