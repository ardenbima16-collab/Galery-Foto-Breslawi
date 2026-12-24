# Galeri Foto Breslawi — Kelompok 2

Aplikasi Flutter untuk menyimpan dan mengelola galeri foto secara online menggunakan Supabase sebagai proyek kelompok mata kuliah Pemrograman Berorientasi Objek (DTI3019).

## Anggota Kelompok & Peran

- **Mahasiswa A:** Arden Bima Ramadani
    - Peran: Repo & Integrasi
- **Mahasiswa B:** Haikal Zidan Nazri
    - Peran: Data & Halaman Galeri
- **Mahasiswa C:** Devina Shintia Pratiwi
    - Peran: Form & Dokumentasi

## Setup Supabase

1. Buat proyek baru melalui [Supabase](https://supabase.com/).
2. Buka menu **SQL Editor**.
3. Jalankan isi file `supabase/setup.sql`.
4. Buka **Project Settings → API**.
5. Salin **Project URL** dan **anon public key**.

## Konfigurasi env.json

1. Salin file `env.example.json` di folder utama proyek menjadi `env.json`.
2. Isi file `env.json` dengan informasi Supabase kelompok:

```json
{
  "SUPABASE_URL": "https://PROJECT-ID-KAMU.supabase.co",
  "SUPABASE_ANON_KEY": "ISI_ANON_KEY_DARI_SUPABASE"
}