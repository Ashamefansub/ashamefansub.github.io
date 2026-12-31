# Format Pembuatan File Drama Series / Movie dari MyDramaList

Saat pengguna meminta membuatkan file halaman drama (`series/*.html` atau `movie/*.html`) menggunakan referensi link MyDramaList:

1. **Template**: Contoh struktur HTML, CSS, dan metadata SEO (Open Graph, Twitter Card, JSON-LD `TVSeries` / `Movie`) dari file series/movie yang sudah ada di repo (misalnya `series/dekiai-kareshi-no-tsukurikata.html`).
2. **Sinopsis, Genre & Info Tayang**:
   - Ambil sinopsis dari MyDramaList lalu terjemahkan ke bahasa Indonesia yang natural.
   - Sertakan tag genre (`.genre-tag`) sesuai MyDramaList.
   - Di bawah `.movie-genres`, wajib sertakan `<div class="movie-meta-info">` berisi **Tayang** (format tanggal Indonesia, misal `30 Oktober 2026 - 18 Desember 2026`), **Original Network**, dan **Durasi** (misal `30 menit`) yang diambil dari MyDramaList:
     ```html
     <div class="movie-meta-info">
         <div class="meta-row"><span class="meta-label">Tayang</span><span class="meta-colon">:</span><span class="meta-value">...</span></div>
         <div class="meta-row"><span class="meta-label">Original Network</span><span class="meta-colon">:</span><span class="meta-value">...</span></div>
         <div class="meta-row"><span class="meta-label">Durasi</span><span class="meta-colon">:</span><span class="meta-value">...</span></div>
     </div>
     ```
3. **Poster & Link**: Gunakan URL gambar hosting yang diberikan pengguna dan pasang link MyDramaList pada tombol `Detail Info`.
4. **Episode**: Jika link download belum diberikan, buat tombol Episode `01` dengan `href="####"`.
5. **Daftar Pemeran (Cast)**:
   - Ambil **semua** cast (Main Role, Side Role, Guest Role) dari halaman `/cast` MyDramaList (`<link_mdl>/cast`).
   - Setiap `.cast-card` harus berupa tag `<a>` yang mengarah ke halaman profil MyDramaList masing-masing cast (`https://mydramalist.com/people/...`).
   - Foto profil cast (`i.mydramalist.com/...`) wajib **menghapus huruf `s` di akhir nama file sebelum ekstensi** (contoh: `_5s.jpg` -> `_5.jpg`) agar gambar jernih.
   - Sertakan nama tokoh yang diperankan beserta keterangan episodenya (jika ada) di `<p class="cast-karakter">` (contoh: `Kazumi (Ep. 1)`).
