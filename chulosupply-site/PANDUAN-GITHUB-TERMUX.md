# Panduan Deploy: GitHub Pages, Termux (HP Android), dan WSL (Windows)

Beberapa jalur tanpa laptop Mac: **GitHub Pages** (gratis dari github.io), **Termux** (terminal Linux di HP), dan **WSL** (Ubuntu di Windows).

---

## A. GitHub Pages — lewat browser HP (paling mudah)

1. Buat akun gratis di <https://github.com>
2. **New repository**:
   - Repository name: `chulosupply`
   - Visibility: **Public**
   - Jangan centang “Add a README file” → **Create repository**
3. Unggah file:
   - Klik **Add file → Upload files**
   - Pilih **semua isi folder** `chulosupply-site` (index.html, folder `assets/`, dan file konfigurasi)
   - Klik **Commit changes**
4. Aktifkan Pages:
   - **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: `main`, folder: `/ (root)` → **Save**
5. Tunggu 1–2 menit. Situs tampil di:
   `https://<username-anda>.github.io/chulosupply/`

### Domain sendiri di GitHub Pages
1. Edit file `CNAME` di repo, isi satu baris: `chulosupply.id` (ganti dengan domain Anda) → commit.
2. Di pengelola DNS domain, tambah record:
   - Apex `@` → **A**: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Subdomain `www` → **CNAME**: `<username-anda>.github.io`
3. Tunggu propagasi DNS (beberapa menit s.d. 24 jam); HTTPS otomatis setelah aktif.

### Repo ini juga bisa dipakai Vercel / Netlify
- **Vercel**: vercel.com → Add New Project → import repo `chulosupply` → Framework preset **Other** → Deploy → `chulosupply.vercel.app`.
- **Netlify**: app.netlify.com → Add new site → Import from GitHub → pilih repo → Deploy.
- Setiap kali `git push`, situs langsung diperbarui otomatis.

---

## B. Push ke GitHub lewat git (perintah dasar)

```bash
git init
git add .
git commit -m "Chulo.Supply landing page"
git branch -M main
git remote add origin https://github.com/<username-anda>/chulosupply.git
git push -u origin main
```

Saat diminta password, **bukan password akun GitHub**, melainkan **Personal Access Token**:

1. GitHub → **Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token**
2. Beri nama, masa berlaku, centang scope **`repo`** → Generate → salin token (disimpan sekali).
3. Tempel token saat `git push` diminta password.

---

## C. Termux (terminal di HP Android)

### 1. Pasang Termux
- Gunakan **F-Droid** (versi Google Play sudah usang dan bermasalah): <https://f-droid.org/packages/com.termux/>
- Buka Termux, lalu update paket:

```bash
pkg update && pkg upgrade -y
pkg install git nodejs-lts unzip -y
termux-setup-storage
```

`termux-setup-storage` memberi izin akses penyimpanan HP (sekali saja, izinkan saat muncul).

### 2. Ambil file paket
- Salin `chulosupply-site.zip` ke folder `Download` HP.
- Di Termux:

```bash
cd /sdcard/Download
unzip chulosupply-site.zip
cd chulosupply-site
```

### 3. Push ke GitHub dari Termux

```bash
git init
git add .
git commit -m "Chulo.Supply landing page"
git branch -M main
git remote add origin https://github.com/<username-anda>/chulosupply.git
git push -u origin main
```

Masukkan username GitHub dan **Personal Access Token** (lihat bagian B). Selesai, aktifkan GitHub Pages seperti bagian A.4.

### 4. Deploy langsung ke Vercel dari Termux

```bash
npx vercel login
# login terbuka di browser; ikuti verifikasi email/GitHub
npx vercel --prod
```

Jawaban konfigurasi:
- Set up and deploy? **Y**
- Which scope? akun Anda
- Link to existing project? **N**
- Project name: `chulosupply`
- Framework preset: **Other**
- Output directory: `./`

Hasil: `https://chulosupply.vercel.app` (jika nama tersedia).

### 5. (Alternatif) Deploy ke Netlify dari Termux

```bash
npm install -g netlify-cli
netlify login
netlify deploy --prod --dir=.
```

Login terbuka di browser; setelah selesai URL situs langsung terbit dan bisa diganti nama di dashboard Netlify.

---

## D. WSL (Windows Subsystem for Linux)

WSL adalah Ubuntu/Linux di dalam Windows, jadi perintahnya sama seperti Linux biasa.

### 1. Pasang WSL
1. Buka **PowerShell sebagai Administrator**, jalankan:

```powershell
wsl --install
```

2. Restart komputer, lalu buka **Ubuntu** dari Start Menu; buat username dan password Linux (terpisah dari akun Windows).

### 2. Pasang git, Node.js, dan unzip (di Ubuntu WSL)

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git nodejs npm unzip
git --version && node -v
```

> Jika versi Node lama dan Vercel CLI menolak: pasang Node 20 via
> `curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -` lalu `sudo apt install -y nodejs`.

### 3. Ambil file dari Windows ke rumah WSL

File zip Windows ada di drive `C:` yang terlihat di WSL lewat `/mnt/c/...`.
Disarankan menyalinnya ke folder home WSL (`~`) agar git cepat dan tidak bermasalah izin:

```bash
mkdir -p ~/sites
cd /mnt/c/Users/<nama-windows-anda>/Downloads
unzip chulosupply-site.zip -d ~/sites/
cd ~/sites/chulosupply-site
ls
```

> Ganti `<nama-windows-anda>` dengan nama folder user Windows (cek dengan `ls /mnt/c/Users`).

### 4. Push ke GitHub dari WSL

```bash
git config --global user.name "chulo"
git config --global user.email "email@anda.com"
git config --global credential.helper store

git init
git add .
git commit -m "Chulo.Supply landing page"
git branch -M main
git remote add origin https://github.com/<username-anda>/chulosupply.git
git push -u origin main
```

Saat diminta password, tempel **Personal Access Token** GitHub (bukan password akun). `credential.helper store` menyimpan token agar tidak diminta ulang.

Setelah push, aktifkan GitHub Pages: repo → **Settings → Pages** → branch `main`, folder `/ root`.

### 5. Deploy langsung ke Vercel dari WSL

```bash
sudo npm i -g vercel
vercel login
vercel --prod
```

Konfigurasi: link project lama? **N**; project name `chulosupply`; framework **Other**; output `./`. Hasil: `https://chulosupply.vercel.app`.

### 6. Alternatif: Netlify dari WSL

```bash
sudo npm i -g netlify-cli
netlify login
netlify deploy --prod --dir=.
```

Login terbuka di browser Windows; setelah itu URL situs langsung terbit.

---

## Catatan

- GitHub Pages cukup untuk situs statis ini; tidak perlu database atau backend.
- Ubah konten: edit `index.html`, lalu `git add . && git commit -m "update" && git push`.
- Video dan foto ikut terunggah karena berada di folder `assets/`.
- Jika URL `chulosupply.vercel.app` sudah dipakai orang, gunakan varian seperti `chulosupply-id` atau `chulosupplyofficial`.
