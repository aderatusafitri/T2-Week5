# Portfolio Web

## Deskripsi
Website ini halaman portfolio Ratu yang dibuat pakai HTML dan CSS dengan bantuan Bootstrap lokal. Website ini menampilkan informasi pribadi, skills, project, dan contact dalam satu halaman (single page).

---

## Penjelasan

### 1. Penggunaan External CSS
Website ini menggunakan CSS eksternal, yaitu:
- `style.css` untuk styling utama buatan sendiri
- `assets/css/bootstrap.min.css` sebagai framework Bootstrap lokal

```html
<link rel="stylesheet" href="assets/css/bootstrap.min.css">
<link rel="stylesheet" href="style.css">
```

---

### 2. Implementasi Box Model (margin, padding, border)
Konsep box model diterapkan pada beberapa elemen untuk mengatur jarak dan tampilan, seperti:

```css
.project-card {
    padding: 25px;
    margin: 15px;
    border: 1px solid #eee;
}
```

```css
.skill-box {
    padding: 20px;
}
```

Penggunaan ini membuat tampilan lebih rapi dan terstruktur.

---

### 3. Penggunaan Flexbox atau CSS Grid
Layout website menggunakan Bootstrap yang berbasis Flexbox dan Grid:

- Flexbox (ini di Hero Section):
```html
<section class="hero d-flex align-items-center">
```

- Grid (kalo ini di awal layout):
```html
<div class="row">
    <div class="col-md-6">
```

Digunakan untuk mengatur posisi elemen agar sejajar dan responsif.

---

### 4. Minimal 5 Class Berbeda
Website menggunakan lebih dari 5 class, di antaranya:
- `custom-navbar`
- `hero`
- `hero-img`
- `btn-custom`
- `about-box`
- `skill-box`
- `project-card`
- `contact-box`
- `footer`

---

### 5. Implementasi Hover Effect
Hover effect digunakan untuk meningkatkan interaktivitas:

```css
.nav-link:hover {
    color: #ddd;
}

.btn-custom:hover {
    transform: scale(1.1);
}

.project-card:hover {
    transform: translateY(-15px);
}
```

---

### 6. Struktur Halaman
Website telah memiliki struktur lengkap:
- Navbar → Navigasi menu
- Hero Section → Bagian utama (judul, deskripsi, gambar)
- Content → About, Skills, Projects, Contact
- Footer → Informasi penutup

---

### 7. Responsive Design
Menggunakan media query untuk menyesuaikan tampilan pada layar kecil:

```css
@media (max-width: 768px) {
    .hero {
        height: auto;
        padding: 100px 0;
    }

    .hero-img {
        margin-top: 20px;
    }
}
```

Di sini, Bootstrap juga membantu dalam membuat layout responsif.

---

## Catatan Tambahan
- Menggunakan animasi pada gambar hero dengan `@keyframes`
- Menggunakan progress bar untuk menampilkan skill
- Menggunakan efek visual seperti shadow dan gradient untuk memperindah tampilan (biar aesthetic)

---

## The Last
Simple dan terpenuhi
