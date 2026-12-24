# AGENTS.md

Panduan untuk agen AI yang mengerjakan repositori profil GitHub milik Davin Rahmada Adkha.

## Konteks
- Repositori profil: nama repo sama dengan username GitHub, bersifat publik, dengan `README.md` di root.
- Sumber kebutuhan: `PRD.md`.
- Langkah teknis: `SKILL.md`.

## Struktur
```text
.
├── README.md
├── PRD.md
├── AGENTS.md
├── .claude/skills/github-profile/SKILL.md
├── .github/workflows/update-profile.yml
└── profile/            # dibuat otomatis oleh workflow
```

## Aturan
- Tulis isi README dalam Bahasa Indonesia. Istilah teknis boleh Bahasa Inggris.
- Gunakan teks "Tentang saya" persis seperti di PRD.
- Jangan menambah teknologi, pengalaman, prestasi, atau tautan yang tidak diberikan pemilik. Tanyakan dulu.
- Jangan edit berkas di `profile/` secara manual.
- Jangan menulis token ke berkas. Gunakan GitHub Secrets.
- Jangan memasang gambar, logo, atau karakter Marvel. Tema Thor cukup lewat warna dan emoji.
- Jangan menyebut nama sekolah, alamat sistem, atau celah keamanan.
- Setiap gambar wajib memiliki teks alt.

## Alur Kerja
1. Baca `PRD.md` dan `SKILL.md`.
2. Tampilkan rencana perubahan secara singkat.
3. Ubah hanya berkas yang diperlukan.
4. Periksa YAML, tautan, dan path gambar.
5. Tunggu persetujuan pemilik sebelum commit atau push.

## Definisi Selesai
- Kriteria F1–F7 di PRD terpenuhi.
- Workflow berjalan tanpa error.
- Tidak ada rahasia atau gambar yang rusak.
