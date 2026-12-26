# GoPay PWA — siap deploy ke Vercel

Situs statis (tanpa build). Halaman: `index.html` (Beranda), `akun.html`, `masuk.html`, `onboarding.html`, `pin.html`, `qris.html` (alur scan QRIS).
Semua CSS/JS/gambar halaman sudah tertanam di HTML, jadi hanya perlu folder `icons/` dan berkas PWA berikut.

| Berkas | Fungsi |
|---|---|
| `manifest.webmanifest` | Nama, ikon, `background_color` splash Android (`#00aed6`) |
| `icons/splash/` | 13 gambar splash iOS (`apple-touch-startup-image`, sudah ditautkan di `<head>` tiap halaman) |
| `icons/` | Ikon aplikasi, maskable, monochrome, apple-touch-icon, favicon, badge |
| `sw.js` | Service worker (cache + offline). Daftar halaman di `CORE`; **tambahkan halaman baru ke sana** |
| `js/install.js` + `css/install.css` | Popup "Pasang GoPay di perangkatmu" di awal halaman (`index.html`, `akun.html`). Android/desktop: tombol Pasang memanggil dialog instal browser. iOS: langkah Bagikan > Tambah ke Layar Utama. **Tidak pernah muncul** bila dibuka dari app terpasang (display-mode standalone, `navigator.standalone`, TWA) |
| `push.js` | `aktifkanNotifikasi()`: minta izin, subscribe web push (VAPID), simpan perangkat ke Supabase lewat RPC `daftar_perangkat` |
| `js/notif.js` | Banner + suara realtime saat app terbuka (INSERT `history` dengan `gx_id`), dan tawaran "Aktifkan notifikasi" |
| `js/config.js` | URL + anon key Supabase (dipakai `notif.js`) |
| `mynotification.mp3` | Suara notifikasi (dibunyikan `update.js` saat app terbuka) |
| `update.js` | Mendaftarkan `sw.js` + toast pembaruan (dipakai `index.html`; halaman lain sudah menanamnya) |
| Rincian transaksi (di `index.html`) | Overlay `#gxr`: ketuk list **Layanan Via GoPay** (`history.jenis = bayar_teman`) di tab Riwayat membuka halaman rincian. Logo dari `layanan_history.icon_data`; rincian (status, ditambahkan ke, waktu, tanggal, ID transaksi, jumlah, total) dari tabel `gx` lewat `history.gx_id`. Ketuk list **Layanan Top Up** (`history.jenis = topup`, semua Via: bank, gerai, Mitra GoPay, kustom) memakai overlay yang sama dengan varian `#gxr.tu`: judul "GoPay Top Up" (Via tidak ditampilkan), tombol Chat dengan CS, rincian langsung terbuka, baris **Order ID** (`gx.order_id`) di bawah ID transaksi, dan panel bawah hanya Bagi bukti bayar. Jenis lain tetap tidak bisa diketuk; tambahkan jenis di `HIST_CFG.rincian`. Tombol Kembali/back perangkat menutup halaman rincian |
| `qris.html` | Alur QRIS: scan kamera / Upload QR (parser QRIS EMV: nama, kota, kode pos, Merchant PAN, terminal) -> Isi nominal -> Review pembayaran (animasi loading, promo, rincian) -> PIN -> simpan ke tabel `gcx` lewat RPC `input_gcx` (saldo `g` berkurang). Dibuka dari tombol QRIS di bar bawah beranda. Uji tanpa QR: `qris.html?demo=1`. Aset hasil ekstraksi screenshot di `assets/qris/` dan font di `assets/fonts/` |
| `offline.html` | Cadangan saat offline dan halaman belum ter-cache |
| `vercel.json` | Header cache untuk `sw.js`, manifest, ikon |

## Deploy
1. Push folder ini ke GitHub.
2. Vercel > Add New > Project > pilih repo. Framework Preset: **Other**. Build Command dan Output Directory dikosongkan (root).
3. Deploy. Wajib HTTPS (otomatis di Vercel) agar service worker dan install PWA jalan.

Uji lokal: `npx serve .`

## Popup pasang aplikasi
- Muncul ~1,2 dtk setelah halaman terbuka (kunjungan pertama) atau ~0,4 dtk (berikutnya).
- "Nanti saja" / tutup = disembunyikan 3 hari (`SNOOZE_MS` di `js/install.js`). Terpasang = tidak muncul lagi.
- Uji ulang di konsol: `GPInstall.reset()` lalu muat ulang.
- Tidak muncul di tab browser bila Chrome belum menganggap app layak-pasang (butuh HTTPS + manifest + service worker, sudah ada) atau sudah terpasang.

## Notifikasi (hanya di `index.html`)
- Urutan script: supabase-js -> `js/config.js` -> `push.js` -> `js/notif.js` -> `update.js` -> `js/install.js`.
- Banner "Aktifkan notifikasi" muncul ~2,5 dtk setelah halaman terbuka, **menunggu popup Pasang selesai** agar tidak bertumpuk. "Nanti" = disembunyikan 3 hari (`SKIP_MS`). Tidak muncul bila izin sudah diberikan/ditolak, browser tanpa `PushManager` (mis. iPhone di tab Safari: push iOS hanya jalan setelah app ditambahkan ke Layar Utama), **atau halaman belum berjalan dalam mode terpasang** (lihat poin di bawah).
- **Notifikasi tampil sebagai app GoPay, bukan browser**: ini ditentukan Android berdasarkan apakah situs sudah terpasang (WebAPK via "Tambah ke Layar Utama", atau TWA/APK) **saat notifikasi tampil** — bukan oleh `icon`/`badge` di `sw.js` (itu sudah benar). Diaktifkan dari tab Chrome biasa akan **selalu** muncul dengan identitas Chrome ("via domain.com"), apa pun isi payload-nya; ini batasan Android, bukan bug di kode. Karena itu `aktifkanNotifikasi()` (`push.js`) menolak berjalan bila `standalone()` bernilai false, dan banner "Aktifkan" (`js/notif.js`) tidak muncul sama sekali sebelum GoPay terpasang — supaya pengguna selalu mengaktifkan push dari dalam app yang sudah terpasang. Pengujian manual: pasang dulu ke layar utama (atau buka APK/AAB TWA), baru tekan "Aktifkan" dari sana.
- Teks notifikasi: Top Up = `you have received Rp<nominal> on GoPay`; Via GoPay/Kirim ke teman = `<Nama_Pengirim> has sent Rp<nominal> to you on GoPay` (nama dari `history.judul` "Diterima dari <nama>"). Sama di `js/notif.js` dan fungsi SQL `history_pesan_notifikasi`.
- Suara: `update.js` men-decode `mynotification.mp3` sekali (Web Audio, volume pemutar 1.0) dan memutarnya seketika; browser mewajibkan satu sentuhan pertama untuk membuka kunci audio. Volume perangkat tidak bisa diatur dari web.
- App terbuka: banner + bunyi dari Supabase Realtime (dua jalur: koneksi realtime `index.html` dan `js/notif.js`, dideduplikasi per id) (id yang sama dari push tidak dobel). App tertutup: notifikasi sistem dari `sw.js`.
- `HALAMAN_RIWAYAT` di `js/notif.js` kosong (repo ini belum punya `riwayat.html`); isi bila halaman itu dibuat agar ketuk banner membukanya.
- **Butuh sisi server di proyek Supabase Anda** (tidak ada di repo ini): tabel `history`, tabel `push_perangkat`, RPC `daftar_perangkat`, trigger `history_notifikasi_push`, dan edge function `kirim-push` (+ kunci VAPID privat). Tanpa itu, banner realtime tetap jalan bila `history` ada, tetapi web push tidak terkirim.

## Catatan
- Kalau mengubah halaman, naikkan `CACHE` di `sw.js` (mis. `app-runtime-7`) bila ingin memaksa semua pengguna mengambil ulang.
- Supabase (URL + anon key) tertanam di `akun/masuk/onboarding/pin.html` (blok `js/config.js`).

## Pembacaan server & realtime (revisi)
- **Jalur utama**: WebSocket Supabase Realtime di `index.html` (tabel `g`, `profil`, `history`). Event dipakai langsung dari payload tanpa fetch ulang; banyak event beruntun digambar ulang sekali per frame (`renderSoon`). DELETE pada `history` ikut menghapus baris dari daftar.
- **Sambung ulang cepat**: jeda awal 0,3 dtk, naik sampai maksimal 5 dtk (dulu 30 dtk), dengan acakan kecil. Heartbeat tiap 15 dtk; tanpa frame apa pun 8 dtk sesudahnya = soket dianggap mati dan diganti segera (tidak menunggu `close()`). Sambungan yang tak terbuka dalam 8 dtk dibatalkan.
- **Bangun dari latar belakang**: saat layar menyala / jaringan kembali / app fokus / bfcache, soket diuji (`wsProbe`) dan data disegarkan; bila app tersembunyi < 15 dtk cukup sinkron ringan.
- **Sinkron ringan vs penuh** (`syncAll(false|true)`): ringan = saldo + profil + hanya `history` dengan `id` lebih baru; penuh = 200 baris riwayat. Ikon layanan (`layanan_history.icon_data`, base64 berat) kini diambil sekali dan disegarkan tiap 5 menit, tidak lagi tiap sinkron.
- **Jaring pengaman**: realtime tersambung -> cek ringan tiap 15 dtk (penuh tiap 60 dtk); terputus -> tiap 2 dtk (penuh tiap 20 dtk). Sinkron penuh juga dijalankan tiap realtime (re)join untuk menambal data selama terputus.
- `js/config.js` (`GP_CFG.opts`) menyetel klien supabase-js: heartbeat 15 dtk, sambung ulang 0,25 -> 5 dtk. Dipakai `push.js`, `js/notif.js`, dan `akun/masuk/onboarding/pin.html`.
- `akun.html`: payload realtime profil langsung dipakai (fetch ulang hanya cadangan).
- `<link rel="preconnect">` ke host Supabase di semua halaman agar fetch/WebSocket pertama lebih cepat.
- Syarat sisi server (tidak ada di repo): tabel `g`, `profil`, `history` harus ada di publication `supabase_realtime`. Cek: `select tablename from pg_publication_tables where pubname='supabase_realtime';`

## Android TWA / tampilan native
- Digital Asset Links tersedia langsung di `/.well-known/assetlinks.json` dan salinan root `assetlinks.json`.
- `assetlinks.json` diselaraskan dengan identitas paket pada AAB yang disertakan: `app.vercel.gopayindonesiaby_gojek.twa`, serta SHA-256 sertifikat APK yang diperiksa dari paket Android.
- Pastikan domain deploy tetap `gopayindonesiaby-gojek.vercel.app` (domain yang tertanam pada AAB). Domain berbeda perlu dibuatkan Digital Asset Links dan konfigurasi TWA yang sesuai.
- `manifest.webmanifest` memakai warna hitam untuk theme/splash agar konsisten dengan shell aplikasi; cache service worker dinaikkan ke `app-runtime-19` agar aset baru diambil.
- Setelah deploy, verifikasi URL `https://gopayindonesiaby-gojek.vercel.app/.well-known/assetlinks.json` harus mengembalikan JSON (HTTP 200), bukan halaman HTML atau redirect.
- Verifikasi TWA menghilangkan UI browser/URL bar. Warna dan perilaku status bar/navigation bar Android tetap dipengaruhi konfigurasi TWA/Android dan versi Android; `assetlinks.json` sendiri tidak dapat mengubahnya.
- Jika aplikasi dipublikasikan melalui Google Play App Signing, tambahkan juga SHA-256 **App signing certificate** dari Play Console ke `sha256_cert_fingerprints` (sertifikat Play dapat berbeda dari sertifikat APK lokal/upload).

### Perbaikan toolbar TWA
- Penyebab toolbar/URL bar muncul: `/.well-known/assetlinks.json` tidak ada di proyek (hanya salinan di root `/assetlinks.json`), sehingga Digital Asset Links gagal terverifikasi dan Chrome menampilkan Custom Tab. Sekarang ada `.well-known/assetlinks.json` **dan** rewrite di `vercel.json` sebagai cadangan.
- Cek setelah deploy: buka `https://gopayindonesiaby-gojek.vercel.app/.well-known/assetlinks.json` -> harus JSON (HTTP 200, tanpa redirect).
- Jika memakai Play App Signing, tambahkan SHA-256 *App signing certificate* dari Play Console ke `sha256_cert_fingerprints`.
- Setelah deploy, hapus data aplikasi / uninstall lalu pasang ulang (Chrome menyimpan hasil verifikasi lama).
- Cache SW dinaikkan ke `app-runtime-20`.
- `assetlinks.json` diselaraskan dengan paket PWABuilder terbaru (`GoPay.apk/.aab`): SHA-256 sertifikat penanda tangan `4B:76:D9:...:41:98` ditambahkan (fingerprint lama `A9:83:...` dipertahankan). Fingerprint yang tidak cocok dengan keystore pembuat APK = toolbar muncul.
- Berkas `signing.keystore` dan `signing-key-info.txt` bersifat rahasia: jangan di-commit ke repo.
