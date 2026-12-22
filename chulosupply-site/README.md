# Chulo.Supply — Paket Website Siap Upload

Website landing page kaos **Return Destination** (tema gelap hitam-merah, gaya gothic streetwear).
Semua foto dan video sudah termasuk di folder `assets/`. File utama: **`index.html`**.

## Isi folder

| File / Folder | Fungsi |
| --- | --- |
| `index.html` | Seluruh halaman (struktur, gaya, animasi, skrip) |
| `assets/` | Semua foto produk, lookbook, dan video hero |
| `netlify.toml` | Konfigurasi bawaan untuk Netlify (cache aset) |
| `vercel.json` | Konfigurasi bawaan untuk Vercel (cache aset, URL bersih) |
| `CNAME` | Pengaturan domain khusus untuk GitHub Pages (ganti isinya dengan domain Anda) |
| `.nojekyll` | Mematikan proses Jekyll otomatis di GitHub Pages |

---

## Opsi 1 — Netlify Drop (paling cepat, gratis)

1. Buka <https://app.netlify.com/drop>
2. Seret seluruh folder `chulosupply-site` ke halaman tersebut.
3. Situs langsung online dengan alamat acak seperti `https://random-name.netlify.app`.
4. Ganti nama situs: **Site configuration → Change site name**, ketik `chulosupply` → alamat menjadi `https://chulosupply.netlify.app` (jika belum dipakai orang lain).

## Opsi 2 — Vercel (gratis, bisa tanpa kartu kredit)

**Cara A — CLI (paling langsung):**
1. Pasang Node.js, lalu buka folder ini di terminal.
2. Jalankan `npx vercel`; pertama kali akan diminta login/daftar gratis.
3. Jawaban konfigurasi: link to existing project? **No**; Project name: `chulosupply`; Framework preset: **Other**; Output directory: `./`; konfirmasi deploy.
4. Muncul URL preview. Untuk produksi jalankan `npx vercel --prod` → situs di `https://chulosupply.vercel.app` (jika nama belum dipakai).

**Cara B — lewat GitHub (tanpa terminal):**
1. Unggah folder ini ke repo GitHub.
2. vercel.com → **Add New → Project** → import repo tersebut; Framework preset: **Other** → **Deploy**.

Berkas `vercel.json` sudah disertakan untuk cache aset dan URL bersih.

## Opsi 3 — Cloudflare Pages (gratis)

1. Masuk dasbor Cloudflare → **Workers & Pages → Create → Pages → Upload assets**.
2. Unggah isi folder ini; nama proyek: `chulosupply`.
3. Situs tampil di `https://chulosupply.pages.dev` (sesuai ketersediaan nama).

## Opsi 4 — GitHub Pages (gratis)

1. Buat repo publik bernama `chulosupply`, lalu unggah semua isi folder ini.
2. **Settings → Pages → Source: branch `main`, folder root `/`**.
3. File `CNAME` sudah berisi `chulosupply.id`; ganti dengan domain Anda bila memakai domain sendiri, atau hapus file itu bila hanya memakai `username.github.io/chulosupply`.

---

## Memakai domain sendiri (mis. `chulosupply.id` / `chulosupply.com`)

1. **Beli domain** di penyedia seperti Niagahoster, Rumahweb, Cloudflare, atau Namecheap (sekitar Rp150–350 ribu/tahun untuk `.id` / `.com`).
2. Buka pengaturan situs Anda (Netlify / Vercel / Cloudflare Pages) → tambahkan custom domain, masukkan domain tersebut.
3. Pada pengelola DNS domain, tambahkan record yang diminta panel:
   - **Netlify:** `CNAME` dari `www` ke `<nama-situs>.netlify.app`, dan record `A` untuk `@` sesuai IP yang ditampilkan Netlify.
   - **Vercel:** `A` record untuk `@` (apex) ke `76.76.21.21`; `CNAME` untuk `www` ke `cname.vercel-dns.com`.
   - **Cloudflare Pages:** `CNAME` ke `<proyek>.pages.dev`.
4. Tunggu propagasi DNS (umumnya beberapa menit s.d. 24 jam), lalu aktifkan HTTPS (otomatis di Netlify/Vercel/Cloudflare).

> Catatan: domain berbayar terpisah dari hosting. Hosting statis seperti Netlify, Vercel, dan Cloudflare Pages gratis; hanya nama domain yang berbayar.

---

## Mengubah isi halaman

- **Tulisan / judul:** edit langsung di `index.html` (cari teks Indonesia seperti "Kami Kembali").
- **Foto:** ganti file di `assets/` dengan nama yang sama, atau tambah file baru lalu ubah `src` pada `<img>`.
- **Video hero:** `assets/hero-loop.mp4`.
- **Tombol order / WhatsApp:** belum tersedia; beri nomor WhatsApp bila ingin ditambahkan.

## Teknis

- Satu file HTML tunggal (CSS dan JS menyatu), tanpa framework atau build step.
- Berjalan di semua host statis: Netlify, Vercel, Cloudflare Pages, GitHub Pages, hosting cPanel biasa.
- Animasi: video hero autoplay (mute, loop), marquee teks, muncul saat scroll, zoom hover foto, dan lightbox klik-perbesar.
