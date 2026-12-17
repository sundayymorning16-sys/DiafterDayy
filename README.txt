ABDI & NUR — OUR LITTLE UNIVERSE
Versi: Dashboard editor prototipe

APA YANG SUDAH ADA
- Website romantis responsif, cream/beige.
- Nama awal Abdi Mulyadi & Nur Hidayah.
- Anniversary counter mulai 12 Mei 2020.
- Dashboard editor melalui tombol pensil di kanan bawah.
- Editor nama, tagline, teks pembuka, tanggal, tema, aksen, background image URL.
- Tambah/hapus timeline, foto/video, love letter, bucket list, dan musik.
- Export/import backup JSON.
- Perubahan demo tersimpan di localStorage browser.

CARA MENCOBA
1. Ekstrak ZIP.
2. Buka index.html di Chrome/Edge.
3. Klik tombol pensil kanan bawah.
4. Saat pertama masuk, buat PIN demo minimal 8 karakter.
5. Buka tab-tab dashboard untuk mengedit.

BATASAN KEAMANAN YANG PENTING
PIN ini hanya gerbang antarmuka di browser, BUKAN login aman. Data tersimpan di browser yang sama, tidak otomatis sinkron ke HP/laptop lain, dan tidak aman untuk website online privat. Jangan unggah foto atau surat pribadi ke versi ini pada hosting publik.

TAHAP ONLINE YANG BENAR
Untuk hasil yang diminta (domain gratis + website privat + hanya Abdi admin), perlu backend:
- Supabase Auth untuk akun Abdi.
- Supabase Database untuk konten.
- Supabase Storage bucket privat untuk foto/video/audio.
- Row Level Security (RLS) agar hanya user ID Abdi yang bisa mengelola data.
- Hosting seperti Vercel atau Netlify dengan subdomain gratis.
- Env vars untuk Supabase URL dan anon key; service-role key tidak boleh masuk frontend.
- Undang Nur sebagai viewer hanya jika kelak diinginkan; saat ini hak dashboard admin dibatasi ke Abdi.

CATATAN
File ini adalah prototipe frontend, belum tersambung ke Supabase dan belum dipublikasikan. Langkah selanjutnya adalah membuat proyek Supabase dan menghubungkan autentikasi/database/storage. Jangan kirim password atau secret key lewat chat. Ikuti dokumentasi resmi:
https://supabase.com/docs
https://vercel.com/docs
