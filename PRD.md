# PRD: Pembaruan Profil GitHub Davin Rahmada Adkha

## 1. Ringkasan
Memperbarui README profil GitHub agar memperkenalkan Davin, menampilkan teknologi dan aktivitasnya, serta bernuansa Thor.

## 2. Tujuan
- Pengunjung memahami minat dan fokus Davin dalam waktu kurang dari 30 detik.
- Statistik, streak, dan game diperbarui otomatis setiap hari.
- Tampilan terbaca di mode terang, mode gelap, dan ponsel.

## 3. Target Pembaca
Rekruter, dosen, rekan mahasiswa, dan calon kolaborator.

## 4. Konten
**Nama:** Davin Rahmada Adkha

**Tentang saya:**
> Mahasiswa Sistem Informasi yang memiliki ketertarikan pada Software Development, Backend Engineering, Data Analytics, dan Cybersecurity. Senang mengeksplorasi teknologi, membangun solusi berbasis perangkat lunak, serta mengolah data menjadi informasi yang bernilai. Terus belajar, berkembang, dan berinovasi melalui setiap proyek dan kolaborasi.

- **Sedang mengerjakan:** Proyek pengembangan web berbasis Laravel & Vue.js.
- **Sedang mendalami:** Keamanan Informasi untuk Website dan Platform Sekolah.

**Teknologi:**

| Kategori | Daftar |
| --- | --- |
| Languages | Java, JavaScript, Python, PHP |
| Frontend | Next.js, React, Vue.js, Tailwind CSS, Bootstrap |
| Backend | Laravel, CodeIgniter 4, Supabase, PostgreSQL |
| Tools & Dev | Vercel, Figma, Postman, Cloudflare |

## 5. Kebutuhan Fungsional
| ID | Fitur | Kriteria diterima | Prioritas |
| --- | --- | --- | --- |
| F1 | Header dan perkenalan | Nama dan deskripsi tampil di bagian atas | Wajib |
| F2 | Fokus saat ini | Dua poin fokus tampil | Wajib |
| F3 | Badge teknologi | Semua item pada tabel tampil per kategori | Wajib |
| F4 | Statistik GitHub | Kartu statistik dan bahasa terpopuler tampil | Wajib |
| F5 | Streak | Total kontribusi, streak saat ini, dan terpanjang tampil | Wajib |
| F6 | Game tembak | Animasi dari `czl9707/gh-space-shooter` memakai grafik kontribusi | Wajib |
| F7 | Pembaruan otomatis | Workflow berjalan harian dan bisa dijalankan manual | Wajib |

## 6. Desain: Tema Thor
| Peran | Warna |
| --- | --- |
| Latar | `#0D1117` |
| Emas (judul) | `#FFC83D` |
| Biru petir (aksen) | `#4FC3F7` |
| Teks | `#E6EDF3` |

Aksen ⚡ dan 🔨 dipakai seperlunya. Tema tidak memakai poster, logo, atau gambar karakter Marvel karena merupakan materi berhak cipta.

## 7. Kebutuhan Non-Fungsional
- Kartu dan game disimpan sebagai berkas di repositori, sehingga tidak bergantung pada server publik saat profil dibuka.
- Tidak ada token atau data pribadi di dalam berkas.
- Tidak mencantumkan nama sekolah, alamat sistem, atau temuan celah keamanan.

## 8. Di Luar Lingkup
Website portofolio terpisah dan mengubah desain pesawat atau musuh di dalam game.

## 9. Risiko
| Risiko | Penanganan |
| --- | --- |
| Data hanya mencakup yang bisa diakses `GITHUB_TOKEN` | Terima data publik, atau pakai Personal Access Token sebagai secret |
| Versi action berubah | Periksa README masing-masing action bila workflow gagal |
| Riwayat repo membengkak karena animasi | Biarkan perilaku amend bawaan game tetap aktif |

## 10. Selesai Jika
Workflow sukses, semua gambar tampil di halaman profil, dan teks sudah diperiksa di desktop serta ponsel.
