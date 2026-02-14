# Frontend Mentor - QR Code Component

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). 

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

## Overview

### Screenshot

![](./design/desktop-design.jpg)

*Note: Gambar di atas adalah referensi desain asli. Hasil akhir sangat mendekati desain dengan penerapan layout yang responsif.*

### Links

- Live Site URL: [https://alizikrullah.github.io/frontend-mentor-qr-code/](https://alizikrullah.github.io/frontend-mentor-qr-code/)

## My process

### Built with

- Semantic HTML5 markup
- Pure CSS (Custom properties & Box Model)
- Flexbox
- Mobile-first approach

### What I learned

Dalam *challenge* ini, saya memantapkan fondasi *layouting* CSS yang bersih dan efisien. Fokus utamanya adalah membangun struktur *Box Model* yang *maintainable* tanpa bergantung pada *hard-coding* ukuran layar. Beberapa teknik kunci yang saya pelajari dan terapkan:

1. **Strategic Spacing & Box Model:** Mengatur jarak (spacing) di awal menggunakan properti `gap` dan `padding` pada elemen induk (`.kartu`), sehingga tidak perlu menuliskan `margin` secara berulang pada elemen anak.

2. **Responsive Image Handling:**
   Menghilangkan "ruang kosong misterius" di bawah gambar bawaan browser dengan menerapkan `display: block` pada tag `<img>`.

3. **Fluid Text Wrapping:**
   Mengganti penggunaan tag statis `<br>` dengan pengaturan `padding` pada pembungkus teks. Ini memastikan teks dapat turun (wrap) secara natural dan rapi di berbagai ukuran layar perangkat.

4. **Efficient Mobile Optimization:**
   Membuat komponen yang 100% responsif menggunakan kombinasi `width: 100%` dan `max-width: 320px`. Teknik ini membuat komponen bisa menyusut di layar HP yang sangat kecil, sekaligus mencegahnya melar berlebihan di layar desktop, bahkan tanpa perlu menggunakan `@media` query yang berlebihan.

## Author

- GitHub - [@alizikrullah](https://github.com/alizikrullah)
- Frontend Mentor - [@alizikrullah](https://www.frontendmentor.io/profile/alizikrullah)