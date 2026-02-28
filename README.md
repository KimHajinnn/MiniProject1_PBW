# Mini Project 1 PBW
- Nama : Christian Amsal Asimaro Lumban Tobing
- NIM : 2409116053

# Deskripsi Singkat
Website Portfolio ini merupakan aplikasi berbasis website yang dibuat menggunakan HTML dan CSS sesuai dengan ketentuan tugas.

Website ini menampilkan profil pribadi secara profesional dengan tiga section utama yaitu:
- Home (Hero Section)
- About Me
- Certificates

# Tampilan Setiap Section / Fitur & Penjelasan Code
## Section Home (Hero Section)
### Tampilan:
- Foto Profil
- Nama dan role/profesi
- Deskripsi Singkat
- Tombol navigasi
### Penjelasan Code:
Section ini dibuat menggunakan:
```html
<section id="home">
```
Layout menggunakan:
- container
- row
- col

Data ditampilkan menggunakan interpolation dari Vue.js:
```html
{{ name }}
{{ role }}
{{ description }}
```
Vue dihubungkan ke elemen utama menggunakan:
```javascript
.mount('#app')
```
Section ini berfungsi sebagai tampilan awal untuk memperkenalkan pemilik portfolio.

## Section About Me
### Tampilan:
- Deskripsi diri
- Daftar pengalaman
- Skills dengan progress bar

### Penjelasan Code:
Struktur section:
```html
<section id="about">
```
Daftar pengalaman ditampilkan menggunakan Vue v-for:
```html
<li v-for="exp in experiences">
```
Skills menggunakan progress bar dari Bootstrap 5:
```html
<div class="progress">
  <div class="progress-bar" :style="{ width: skill.level + '%' }"></div>
</div>
```
Lebar progress bar menyesuaikan data yang ada pada Vue.

## Section Certificates
### Tampilan:
- Layout grid
- Card sertifikat
- Gambar sertifikat
- Judul dan penerbit

### Penjelasan Code:
Menggunakan Grid System Bootstrap:
```html
<div class="col-md-4" v-for="cert in certificates">
```
Menggunakan komponen:
- card
- card-body

Efek hover dan styling tambahan diatur dalam file style.css.

Section ini menampilkan sertifikat secara rapi dan responsif.

## Navbar
### Tampilan:
- Fixed di bagian atas
- Responsif (collapse saat mobile)
- Menu navigasi ke Home, About, Certificates

### Penjelasan Code:
Navbar dibuat menggunakan Bootstrap:
```html
<nav class="navbar navbar-expand-lg fixed-top">
```
Navigasi menggunakan anchor:
```html
href="#home"
href="#about"
href="#certificates"
```
Navbar membantu pengguna berpindah antar section dengan mudah.

# Penjelasan File
## index.html
Berisi:
- Struktur dasar HTML (html, head, body)
- Import Bootstrap CDN
- Import Vue CDN
- Navbar
- Section Home
- Section About
- Section Certificates
- Script Vue untuk data statis

## style.css
Digunakan untuk mengatur:
- Background gradient
- Warna dan font
- Layout tambahan
- Hover effect
- Animasi background

# Teknologi yang Digunakan
Project ini menggunakan:
- HTML
- CSS
- Bootstrap 5 (Nilai Tambah)
- Vue JS (Nilai Tambah)

# Dokumentasi Output
## Tampilan Home
<img width="1919" height="1079" alt="Screenshot 2026-02-28 161343" src="https://github.com/user-attachments/assets/7357f2cc-fe75-4cc6-b507-03ae2113a52b" />

## Tampilan About Me
<img width="1864" height="1025" alt="Screenshot 2026-02-28 161402" src="https://github.com/user-attachments/assets/8a6e0239-40ef-4f84-a2cf-66170a4a9a24" />

## Tampilan Certificates
<img width="1864" height="1019" alt="Screenshot 2026-02-28 161414" src="https://github.com/user-attachments/assets/0f8c6fbd-df43-48ce-b615-937b4599333c" />

## Tampilan Home (Mobile)
<img width="633" height="938" alt="Screenshot 2026-02-28 161457" src="https://github.com/user-attachments/assets/d90c0e2d-2013-46fe-ba1e-852fe3dfafd1" />

## Tampilan About Me (Mobile)
<img width="634" height="941" alt="Screenshot 2026-02-28 161511" src="https://github.com/user-attachments/assets/eaeff6ed-e5cd-4756-bd51-1c2e610b40c1" />

## Tampilan Certificates (Mobile)
<img width="633" height="939" alt="Screenshot 2026-02-28 161520" src="https://github.com/user-attachments/assets/46f034bc-a5fc-4a34-963d-3d9271315a0c" />
