# INGDEV CMS

Laravel 12-berbasis CMS untuk situs berita **infonanggroe.com**.

> Seluruh gambar disajikan melalui CDN (Cloudflare R2 atau SFTP). Untuk uji
> coba lokal tanpa hosting CDN, setel `CDN_PROTOCOL=local` dan isi `CDN_ROOT`
> ke folder lokal.

## Prasyarat

- PHP ^8.2 (rekomendasi 8.3+)
- Composer
- Node.js + npm (untuk build asset)
- MySQL 8

## Instalasi

1. Salin isi folder ini ke webroot (mis. `htdocs` XAMPP / `public_html`).
2. Install dependensi PHP:

   ```bash
   composer install
   ```

3. Buat file lingkungan bila belum ada:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. Edit `.env`:

   - `DB_HOST`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` — sesuaikan database lokal.
   - `APP_URL` — `http://localhost/` (atau path proyek Anda).
   - `CDN_URL` — kosongkan (otomatis pakai mode local), atau isi URL publik CDN.
   - `CDN_PROTOCOL` — `r2` (Cloudflare R2), `local`, `ftp`, atau `sftp`.
   - `R2_*` — kredensial R2 saat `CDN_PROTOCOL=r2` (lihat `.env.example`).
   - `SESSION_DRIVER` — `file` (tanpa DB) atau `database`.
   - `QUEUE_CONNECTION` — `sync` / `database` / `redis`.
   - `FILESYSTEM_DISK` — `public`.

5. Buat symbolic link storage:

   ```bash
   php artisan storage:link
   ```

6. Import database, lalu jalankan migrasi + seeder:

   ```bash
   php artisan migrate --seed
   ```

7. Build asset frontend:

   ```bash
   npm install
   npm run build
   ```

8. Atur web server (Apache/Nginx) untuk mengarahkan ke folder `public/`.

## Menjalankan proyek lokal

```bash
php artisan serve --port=8000
npm run dev
```

Panel administrator tersedia di `/administrator` (login: `/administrator/login`).

## Optimasi performa

Setelah impor data besar, segarkan statistik tabel:

```bash
php artisan ingdev:optimize
```

Detail indeks, cache, dan hasil pengukuran ada di
[`docs/PERFORMANCE.md`](docs/PERFORMANCE.md). Alat profil query:

```bash
php scripts/profile.php /
```

## Konfigurasi CDN

Seluruh gambar dimuat dari disk CDN. Mode yang tersedia:

- `r2` — Cloudflare R2 (S3-compatible). Isi `R2_*` dan set `CDN_URL` ke URL
  publik bucket (custom domain atau domain `r2.dev`).
- `local` — baca dari `CDN_ROOT` (tidak butuh hosting CDN).
- `ftp` / `sftp` — isi `CDN_HOST`, `CDN_USERNAME`, `CDN_PASSWORD`, `CDN_ROOT`.

### Cloudflare R2

```dotenv
CDN_PROTOCOL=r2
CDN_DISK=r2
CDN_URL=https://cdn.contoh.com        # URL publik bucket (wajib)
R2_ACCOUNT_ID=...
R2_BUCKET=infonanggroe
R2_ACCESS_KEY_ID=...
R2_SECRET_ACCESS_KEY=...
R2_ENDPOINT=https://<ACCOUNT_ID>.r2.cloudflarestorage.com
R2_REGION=auto
```

Sinkronkan seluruh gambar lama ke R2 (idempoten, aman diulang):

```bash
php artisan cdn:sync-r2 --dry-run          # lihat rencana
php artisan cdn:sync-r2 --concurrency=32   # unggah + verifikasi
php artisan cdn:check                       # cek kredensial + URL publik
```

> Bucket R2 harus punya **Public Access** aktif (r2.dev) atau **custom domain**
> yang terhubung, karena endpoint S3 hanya untuk akses terautentikasi.

## Troubleshooting

- `The application key has not been set.` — jalankan `php artisan key:generate`.
- `storage` symlink gagal — jalankan `php artisan storage:link`.
- Cache kacau — jalankan `php artisan config:clear` lalu `cache:clear`.
- Gambar tidak tampil — pastikan `CDN_PROTOCOL` sesuai, `CDN_ROOT` terisi, dan file ada di folder CDN.
- Database gagal terhubung — cek `DB_HOST`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`.
