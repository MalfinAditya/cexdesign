# CEX Design — Website

Website satu halaman untuk brand **CEX Design** (studio desain grafis digital).
Dibuat dengan HTML, CSS, dan JavaScript murni — tanpa framework, tanpa build step —
supaya langsung siap di-push ke GitHub dan di-deploy lewat Netlify.

## Struktur folder

```
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── assets/
    └── img/        # contoh karya (poster) untuk galeri
```

## Menjalankan secara lokal

Tidak butuh instalasi apa pun. Buka `index.html` langsung di browser,
atau jalankan server statis kecil (opsional, supaya path relatif konsisten):

```bash
# Python
python3 -m http.server 8080

# atau Node
npx serve .
```

Lalu buka `http://localhost:8080`.

## Deploy ke GitHub

```bash
git init
git add .
git commit -m "Initial commit: CEX Design website"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

## Deploy ke Netlify

1. Buka [app.netlify.com](https://app.netlify.com) → **Add new site → Import an existing project**.
2. Hubungkan ke repo GitHub yang baru dibuat.
3. Build command: kosongkan (tidak perlu build).
4. Publish directory: `.` (root folder).
5. Klik **Deploy site** — selesai.

Situs ini murni statis (tidak ada dependency/build tool), jadi deploy akan langsung jalan
tanpa konfigurasi tambahan.

## Kustomisasi cepat

- **Warna & font**: semua token warna & tipografi ada di bagian `:root` pada `css/style.css`.
- **Teks/copy**: langsung edit di `index.html`, sudah dalam Bahasa Indonesia sesuai brand.
- **Tautan sosial media**: cari elemen `.social-link` dan `.nav__cta` di `index.html`, ganti `href="#"` dengan link asli TikTok, Pinterest, Facebook, Behance, Dribbble.
- **Galeri karya**: tambah/ganti gambar di `assets/img/`, lalu duplikasi blok `<figure class="work-card">` di bagian `#work` pada `index.html`. Atribut `data-cat` mengatur filter (`football`, `esports`, `automotive`).
