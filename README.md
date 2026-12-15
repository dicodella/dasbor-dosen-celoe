# Dasbor Dosen CeLOE — Purwarupa Tugas Akhir

Purwarupa perancangan ulang dasbor analitik CeLOE.
Dibuat dengan Next.js 16, TypeScript, dan Tailwind CSS 4.

## Menjalankan di komputer (VS Code)

1. Buka folder proyek ini di VS Code (**File → Open Folder…**).
2. Buka terminal: **Terminal → New Terminal**.
3. Pasang paket (cukup sekali, atau setiap ada paket baru):
   ```
   npm install
   ```
4. Jalankan dasbor:
   ```
   npm run dev
   ```
5. Buka **http://localhost:3000** di browser. Hentikan dengan `Ctrl + C` di terminal.

Perintah lain:
- `npm test` — menjalankan tes perhitungan nilai akhir dan indeks.
- `npm run build` — memeriksa apakah proyek bisa dibangun tanpa galat.

## Struktur folder penting

| Folder / file | Isi |
|---|---|
| `src/app/globals.css` | Design system dari Figma (warna, teks). Nama variabel = code syntax di Figma. |
| `src/app/(dasbor)/` | Halaman-halaman dasbor. `page.tsx` = Kelas yang Saya Ampu; `kelas/[kelasId]/` = halaman kelas (tab Nilai, tab Sub-CLO dan Bobot). |
| `src/components/nilai/` | Tabel nilai, progres perkuliahan, ringkasan kelas, grafik rata-rata per activity, menu atur kolom, panel detail activity. |
| `src/lib/domain/ringkasan-kelas.ts` | Progres perkuliahan, mahasiswa perlu perhatian, rata-rata per activity dan sub-CLO. |
| `src/lib/domain/tampilan-nilai.ts` | Menyusun data tabel nilai, statistik activity, dan perhitungan KKM. |
| `src/components/` | Komponen tampilan (Header, Sidebar, Button, Field, Kartu Kelas, …). |
| `src/lib/domain/nilai.ts` | Aturan perhitungan nilai akhir, indeks, dan validasi bobot. |
| `src/lib/domain/nilai.test.ts` | Tes otomatis aturan di atas (dicocokkan dengan contoh di Figma). |
| `src/lib/data/` | "Pintu data". Sumber yang dipakai dipilih di `src/lib/data/index.ts`. |
| `src/lib/data/moodle-api/` | Pembaca data langsung dari Moodle lewat Web Services (bukti kelayakan integrasi). |
| `src/lib/data/ekspor-lms/` | Pembaca file ekspor LMS (Moodle 4.5): ekspor nilai per course dan daftar course dari Report builder. |
| `data/ekspor-lms/` | File ekspor LMS yang sedang dipakai dasbor (CSV). |

## Sumber data

Dasbor membaca file CSV hasil ekspor LMS di folder `data/ekspor-lms/`:

1. **Ekspor nilai, satu file per course**: Grades > Export > Plain text file, centang tampilan
   *Real* dan *Percentage*, pemisah koma. Nama file diawali short name course
   (contoh `IFW201-IF-47-02_Grades-....csv`).
2. **Daftar course**: Report builder, sumber *Courses*, kolom Category name, Course short name,
   Course full name, Course start date, diunduh sebagai CSV.

Isi folder saat ini adalah data simulasi yang dimasukkan ke Moodle 4.5 lokal lalu diekspor.
Semua nama, NIM, dan nilai **fiktif**. Dasbor tidak menyimpan data mahasiswa atau nilai di kode;
semuanya diambil dari LMS (file ekspor atau Web Services).

Untuk memakai data lain (misalnya data asli dari CeLOE), ganti isi folder itu dengan file
ekspor yang baru, lalu jalankan ulang `npm run dev`.

### Tersambung langsung ke Moodle (Web Services)

Sebagai bukti kelayakan integrasi, dasbor juga bisa mengambil data langsung dari Moodle 4.5
lokal tanpa ekspor CSV (`src/lib/data/moodle-api/`):

1. Di Moodle (admin): nyalakan *Enable web services for mobile devices*, dan centang
   *ID number* pada *Show user identity*.
2. Ambil token akun dosen:
   `http://localhost/login/token.php?username=rina.kusumawati&password=Dummy%232026&service=moodle_mobile_app`
3. Buat file `.env.local` di akar proyek berisi:
   ```
   SUMBER_DATA=moodle-api
   MOODLE_URL=http://localhost
   MOODLE_TOKEN=<token akun dosen>
   ```
   lalu jalankan ulang `npm run dev`.
4. Cek bahwa data dari Moodle sama dengan file ekspor: `npx vitest run moodle-api`.

Untuk kembali ke CSV, hapus baris `SUMBER_DATA=moodle-api` di `.env.local`.

## Catatan

- Tes otomatis memakai salinan file ekspor di `src/lib/data/ekspor-lms/data-uji/` (tidak dibaca dasbor).
- Pengaturan sub-CLO dan bobot awal per kelas ada di `src/lib/data/bersama.ts` (milik dasbor, bukan LMS).
- Kelas simulasi untuk melihat setiap kondisi:
  - **IF-47-01**: sama dengan contoh di Figma (1 mahasiswa perlu perhatian).
  - **IF-47-02**: kelas lengkap — 40 mahasiswa, 16 activity (grafik perlu digeser), semua warna indeks, 3 mahasiswa perlu perhatian.
  - **IF-48-04**: bobot belum diatur.
  - **IF-46-01**: belum ada activity.
- Status buka/tutup grafik dan pengaturan bobot disimpan di browser. Untuk mengembalikan ke awal,
  hapus data situs `localhost` di pengaturan browser.
- Aturan normalisasi bobot ketika sebagian sub-CLO belum berjalan masih perlu dikonfirmasi.
