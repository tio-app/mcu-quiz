# THE MCU QUIZ — TIO APP
Versi 1.2 · Proyek fan tidak resmi. Website statis, tanpa server atau akun.

## Upload GitHub Pages
1. Buat repository PUBLIC bernama `mcu-quiz` pada akun `tio-app` melalui GitHub Desktop atau GitHub.
2. Ekstrak isi ZIP langsung ke folder repository, bukan ke subfolder. Pastikan `index.html` ada di root.
3. Commit lalu Push origin. Di GitHub: Settings > Pages > Deploy from a branch > main > /(root) > Save.
4. Setelah deployment sukses, buka https://tio-app.github.io/mcu-quiz/ .

## File
- `index.html`: struktur halaman.
- `style.css`: desain retro terminal responsive.
- `app.js`: game, timer, rank, review, kartu PNG, Saweria, GA4.
- `questions.js`: satu bank 500 soal (150 mudah, 200 menengah, 150 sulit). E/M/H hanya kategori internal.
- `favicon.svg`: ikon asli sederhana.

## Update bank soal
Edit `questions.js`. Pertahankan `id` unik, `difficulty` (E/M/H), `source`, `question`, `correct`, `wrong` (tiga pilihan salah berbeda), dan `explanation`. Semua teks akan ditampilkan sebagai teks biasa. Permainan mengambil 5 mudah, 10 sedang, 5 sulit. Urutan soal dan opsi diacak, mengutamakan pertanyaan yang tidak muncul di sesi sebelumnya. Referensi pada setiap soal adalah judul film atau serial terkait. Soal baru mencakup plot, karakter, dunia cerita dan kredit pemeran, termasuk film Marvel di luar MCU utama. Sebagian penjelasan soal baru berupa konfirmasi singkat jawaban, bukan pembahasan mendalam. Semua soal belum menjalani review fakta independen satu per satu. Tidak ada soal plot Doomsday. Semua aset visual terminal dibuat sendiri dengan CSS/SVG. Tidak menggunakan gambar atau audio film.

## Pengaturan
- 20 soal × 5 poin; 20 detik wajib per soal. Best score menggunakan skor mode timed yang sudah ada. Timer berhenti saat pembahasan.
- Popup donasi sukarela muncul setelah 4 detik aktif pada halaman hasil, setelah transisi tampilan selesai (sekitar 250 ms). Maksimal sekali per sesi tab, judul dan isi menyesuaikan rank. Timer dijeda saat tab tidak terlihat/tidak fokus, dialog lain terbuka, native share belum selesai, atau kartu PNG sedang dibuat. Saat pemain kembali, sisa waktu dilanjutkan. Jika bermain ulang sebelum popup muncul, waktu dimulai lagi dari nol setelah hasil berikutnya. Reload atau penutupan tab dapat menghilangkan hasil dan sisa waktu; status sudah ditawari menggunakan sessionStorage. Tidak ada popup selama tes. Tombol Saweria permanen di footer dan hasil.
- Saweria: `https://saweria.co/TioAndriansyahPP`.
- Google Analytics: `G-LYB9PVCTSQ`, baru dimuat setelah opt-in; event `quiz_start`, `quiz_complete`, `quiz_abandon`, `quiz_review`, `quiz_share`, `quiz_card_download`, `support_prompt_view`, `support_click`, `flipbook_click`, parameter `product_id=mcu_quiz`. Klik donasi bukan bukti transaksi. Analytics tidak dimuat dari file lokal. Uji Realtime setelah deploy dan opt-in. Tidak ada leaderboard global atau penyimpanan akun. Daily challenge belum termasuk.
- Share memakai menu share perangkat jika tersedia, atau salin teks ke clipboard. Kartu PNG 1080×1350 bisa diunggah ke Threads secara manual.
- Periksa link, kebijakan privasi, persetujuan analytics dan fakta soal sebelum publikasi. Aplikasi ini bukan produk resmi Marvel/Disney.
