# Kelola Uang

Aplikasi pencatatan keuangan pribadi dan keluarga dalam satu file HTML (`index.html`).

## Cara pakai

- **Online:** buka `index.html` melalui GitHub Pages.
- **Luring:** simpan `index.html` ke perangkat, lalu buka langsung di browser. Aplikasi berjalan tanpa internet, kecuali font dari Google.

## Penyimpanan data

Data disimpan di browser perangkat masing-masing (penyimpanan lokal), bukan di server. Hosting tidak menyimpan data pengguna apa pun.

## Mode luring (opsional)

`sw.js` adalah service worker untuk cache luring. Letakkan di folder yang sama dengan `index.html` saat dihosting melalui HTTPS.

## Berkas

- `index.html`: aplikasi lengkap
- `sw.js`: service worker untuk mode luring
- `.nojekyll`: mencegah GitHub Pages memproses berkas dengan Jekyll
