# Dompet Terkendali — Paket PWA

## Isi paket
- `index.html`: aplikasi keuangan
- `manifest.webmanifest`: metadata instalasi aplikasi
- `sw.js`: cache aplikasi agar shell dapat dibuka offline
- `icons/`: ikon aplikasi

## Penting
Agar dapat ditambahkan ke Home Screen iPhone sebagai web app dan service worker berjalan, aplikasi harus diakses melalui HTTPS (bukan sekadar membuka file HTML dari Files).

Data transaksi tetap disimpan di LocalStorage Safari pada perangkat tersebut. Data tidak dikirim ke hosting. Jangan menghapus data situs Safari sebelum membuat backup JSON dari menu Anggaran.

## Publikasikan dengan GitHub Pages
1. Buat repositori GitHub baru, misalnya `dompet-terkendali`.
2. Unggah seluruh isi folder paket ini ke root repositori (pastikan `index.html` ada di root).
3. Di GitHub, buka Settings → Pages.
4. Pada Build and deployment, pilih Deploy from a branch.
5. Pilih branch `main` dan folder `/ (root)`, lalu Save.
6. Tunggu hingga GitHub memberikan alamat HTTPS Pages untuk repositori tersebut.

## Pasang di iPhone
1. Buka alamat HTTPS aplikasi di Safari.
2. Tekan tombol Share.
3. Pilih Add to Home Screen.
4. Aktifkan Open as Web App jika pilihan tersebut muncul.
5. Tekan Add.

## Backup dan pemulihan
Buka aplikasi → Anggaran → Backup data untuk mengunduh file JSON.
Untuk pemulihan, buka Anggaran → Pulihkan backup dan pilih file JSON sebelumnya.

## Catatan privasi dan batasan
- LocalStorage terikat pada origin/domain dan browser. Jika domain atau browser berubah, data lama tidak otomatis ikut pindah.
- Mode Home Screen menggunakan penyimpanan web aplikasi pada iPhone. Hindari menghapus data website/aplikasi.
- Service worker menyimpan file aplikasi agar dapat dibuka offline setelah kunjungan online pertama berhasil.
- Ini paket statis; tidak ada akun, sinkronisasi cloud, maupun database server.
