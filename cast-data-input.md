# 🤖 Agent Instruction: Input Data Pemeran (`cast-data.js`)

Dokumen ini berisi panduan bagi agen untuk menambahkan data pemeran (*cast*) dari halaman detail series/film ke dalam database pencarian reaktif di `js/cast-data.js`.

---

## 🎯 Tujuan

Mengekstrak daftar nama pemeran dari file HTML konten (di folder `series/`, `film/`, dll.) dan memasukkannya ke dalam objek `window.CAST_DATA` pada `js/cast-data.js` sesuai urutan abjad (*alphabetical order*).

---

## 📋 Langkah Kerja

1. **Identifikasi File Sumber**:
   - Cari file HTML target di folder `series/` atau `film/` berdasarkan judul atau slug yang diminta pengguna.
   - Ambil **slug** dari nama file (tanpa ekstensi `.html`, misalnya `watashi-ga-hitori-de-ikiteku-nante.html` → `"watashi-ga-hitori-de-ikiteku-nante"`).

2. **Ekstrak Daftar Pemeran**:
   - Cari semua elemen `<p class="nama-pemeran">...</p>` di dalam file HTML tersebut.
   - Ambil teks nama pemeran secara berurutan dan bersihkan spasi berlebih di awal/akhir (*trim*).

3. **Tambahkan ke `js/cast-data.js`**:
   - Buka `js/cast-data.js`.
   - Sisipkan entri baru ke dalam `window.CAST_DATA` **sesuai urutan abjad** berdasarkan key/slug-nya.
   - Gunakan format array string standar dengan indentasi 4 spasi:
     ```javascript
     "slug-judul": [
         "Nama Pemeran 1",
         "Nama Pemeran 2"
     ],
     ```
   - Pastikan tanda koma (`,`) di akhir entri sebelumnya dan entri baru valid (tidak ada koma berlebih di entri terakhir objek).

4. **Verifikasi**:
   - Pastikan tidak ada duplikasi slug.
   - Pastikan urutan abjad dan sintaks JavaScript di `js/cast-data.js` tetap valid.
