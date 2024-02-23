## Apa itu `npm run build`?

`npm run build` adalah perintah yang digunakan untuk menjalankan skrip "build" yang ditentukan dalam file `package.json` proyek Anda. Skrip ini biasanya digunakan untuk membangun aplikasi JavaScript Anda untuk produksi.

**Cara kerja `npm run build`:**

1. **Buka terminal atau command prompt.**
2. **Navigasi ke direktori proyek Anda.**
3. **Jalankan perintah `npm run build`.**

Perintah ini akan mencari skrip "build" dalam file `package.json` dan menjalankannya. Skrip ini biasanya akan melakukan beberapa tugas berikut:

* Mengkompilasi kode JavaScript Anda.
* Menggabungkan file JavaScript Anda menjadi satu file.
* Mengoptimalkan file JavaScript Anda untuk kinerja.
* Menyalin file statis Anda ke direktori build.

**Contoh:**

```json
{
  "scripts": {
    "build": "webpack --config webpack.prod.config.js"
  }
}
```

Dalam contoh ini, skrip "build" akan menjalankan `webpack` dengan konfigurasi `webpack.prod.config.js`. Konfigurasi ini biasanya akan mengoptimalkan kode JavaScript untuk produksi.

**Manfaat `npm run build`:**

* Memudahkan untuk membangun aplikasi JavaScript Anda untuk produksi.
* Memungkinkan Anda untuk menjalankan skrip khusus untuk proyek Anda.
* Membantu Anda untuk menjaga agar kode Anda tetap terorganisir.

**Catatan:**

* Pastikan Anda memiliki Node.js terinstal di komputer Anda sebelum menggunakan `npm run build`.
* Anda dapat mengubah nama skrip "build" dalam file `package.json`.
* Anda dapat menambahkan argumen ke skrip "build" saat menjalankannya.

**Semoga informasi ini membantu!**

**Sumber daya:**

* **Dokumentasi NPM:** [https://docs.npmjs.com/](https://docs.npmjs.com/)
* **Tutorial NPM:** [URL yang tidak valid dihapus]
