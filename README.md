# Kasir_FaraCreative_FotoBackup

Repo **[3/5]** dari ekosistem Kasir Fara Creative — **backup foto produk** (dan tempat restore-nya) dari aplikasi.

## Isi repo ini
GitHub Release berisi file `.zip` hasil fitur "Backup dengan Foto" di aplikasi (menu Pengaturan): foto-foto produk per toko/cabang dibundel jadi satu file.

## Siapa yang nulis, siapa yang baca
| | Siapa | Caranya |
|---|---|---|
| **Nulis** (upload backup) | Aplikasi, dari HP mana pun saat tombol "Backup Foto" dipencet | Token GitHub yang diisi di Pengaturan > Atur Akun GitHub (sejak 2026-12-14 ada **nilai default bawaan**, tidak wajib isi manual lagi — tapi bisa diganti) |
| **Baca** (restore) | Aplikasi, saat pulihkan backup | Kalau repo PUBLIK: tanpa token. Kalau PRIVAT: tetap butuh token baca |

## Publik atau privat?
**Boleh dua-duanya** — beda dengan repo rilis/stok yang wajib publik. Nama repo ini diatur per toko lewat Pengaturan aplikasi (field "Nama Repo"), dan nama itu **sinkron otomatis** ke semua HP cabang lewat Firestore. Token-nya **TIDAK ikut sinkron** — tiap HP isi sendiri (demi keamanan, supaya token tidak kebaca semua staff cabang).

## Project terkait
- Source code aplikasi: [Kasir_FaraCreative](https://github.com/FaraCrea/Kasir_FaraCreative) (privat) — lihat `CLAUDE.md` di situ untuk peta lengkap 5 repo yang dipakai ekosistem ini.
- Backup DATABASE (bukan foto) ada di repo terpisah: [Kasir_FaraCreative_BackupData](https://github.com/FaraCrea/Kasir_FaraCreative_BackupData) (privat, wajib).
