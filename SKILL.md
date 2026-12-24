---
name: github-profile
description: Membuat atau memperbarui README profil GitHub Davin, termasuk badge teknologi, statistik, streak, game space shooter, dan tema Thor. Gunakan setiap kali diminta mengubah profil GitHub, README profil, atau workflow pembaruan profil.
---

# Skill: Profil GitHub

## Langkah
1. Baca `PRD.md` dan `AGENTS.md`.
2. Buat `README.md` dari template di bawah.
3. Buat `.github/workflows/update-profile.yml`.
4. Setelah disetujui dan di-push, jalankan workflow lewat tab **Actions > Update Profile > Run workflow**.
5. Periksa halaman profil. Gambar di `profile/` baru muncul setelah workflow pertama sukses.

## Template README.md

````markdown
<div align="center">

# ⚡ Davin Rahmada Adkha 🔨
**Mahasiswa Sistem Informasi**

</div>

## 👋 Tentang Saya
Mahasiswa Sistem Informasi yang memiliki ketertarikan pada Software Development, Backend Engineering, Data Analytics, dan Cybersecurity. Senang mengeksplorasi teknologi, membangun solusi berbasis perangkat lunak, serta mengolah data menjadi informasi yang bernilai. Terus belajar, berkembang, dan berinovasi melalui setiap proyek dan kolaborasi.

- 🔭 **Sedang mengerjakan:** Proyek pengembangan web berbasis Laravel & Vue.js
- 🛡️ **Sedang mendalami:** Keamanan Informasi untuk Website dan Platform Sekolah

## 🧰 Teknologi

**Languages**

![Java](https://img.shields.io/badge/-Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white)
![PHP](https://img.shields.io/badge/-PHP-777BB4?style=flat&logo=php&logoColor=white)

**Frontend**

![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/-React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vue.js](https://img.shields.io/badge/-Vue.js-4FC08D?style=flat&logo=vuedotjs&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/-Tailwind-38B2AC?style=flat&logo=tailwindcss&logoColor=white)
![Bootstrap](https://img.shields.io/badge/-Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white)

**Backend**

![Laravel](https://img.shields.io/badge/-Laravel-FF2D20?style=flat&logo=laravel&logoColor=white)
![CodeIgniter 4](https://img.shields.io/badge/-CodeIgniter_4-EF4223?style=flat&logo=codeigniter&logoColor=white)
![Supabase](https://img.shields.io/badge/-Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-Postgres-336791?style=flat&logo=postgresql&logoColor=white)

**Tools & Dev**

![Vercel](https://img.shields.io/badge/-Vercel-000000?style=flat&logo=vercel&logoColor=white)
![Figma](https://img.shields.io/badge/-Figma-F24E1E?style=flat&logo=figma&logoColor=white)
![Postman](https://img.shields.io/badge/-Postman-FF6C37?style=flat&logo=postman&logoColor=white)
![Cloudflare](https://img.shields.io/badge/-Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white)

## 📊 Statistik GitHub

<div align="center">

![Statistik GitHub Davin](./profile/stats.svg)
![Bahasa terpopuler](./profile/top-langs.svg)

![Streak GitHub Davin](./profile/streak.svg)

</div>

## 🚀 Pertempuran Kontribusi

<div align="center">

![Game tembak dari grafik kontribusi](./profile/game.webp)

</div>
````

## Workflow: .github/workflows/update-profile.yml

Satu workflow dipakai agar beberapa proses tidak saling berebut push.

```yaml
name: Update Profile

on:
  schedule:
    - cron: '0 0 * * *'   # 07.00 WIB
  workflow_dispatch:

permissions:
  contents: write

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 2

      - name: Kartu statistik
        uses: stats-organization/github-readme-stats-action@v2
        with:
          card: stats
          options: username=${{ github.repository_owner }}&show_icons=true&hide_border=true&bg_color=0D1117&title_color=FFC83D&icon_color=4FC3F7&text_color=E6EDF3
          path: profile/stats.svg
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Kartu bahasa
        uses: stats-organization/github-readme-stats-action@v2
        with:
          card: top-langs
          options: username=${{ github.repository_owner }}&layout=compact&hide_border=true&bg_color=0D1117&title_color=FFC83D&text_color=E6EDF3
          path: profile/top-langs.svg
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Kartu streak
        uses: DenverCoder1/github-readme-streak-stats@v1
        with:
          options: user=${{ github.repository_owner }}&hide_border=true&background=0D1117&ring=FFC83D&fire=4FC3F7&currStreakNum=E6EDF3&sideNums=E6EDF3&currStreakLabel=FFC83D&sideLabels=4FC3F7&dates=8B949E
          path: profile/streak.svg
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Commit kartu
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add profile
          git diff --cached --quiet || (git commit -m "chore: update profile cards" && git push)

      - name: Game space shooter
        uses: czl9707/gh-space-shooter@v2
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          output-path: profile/game.webp
          strategy: random
```

## Pemecahan Masalah
- **Push ditolak:** buka Settings > Actions > General > Workflow permissions, pilih *Read and write*.
- **Gambar tidak muncul:** cek log Actions dan pastikan berkas ada di `profile/`.
- **Kontribusi privat tidak terhitung:** aktifkan opsi kontribusi privat di profil. Jika masih kurang, pakai Personal Access Token yang disimpan sebagai secret.
