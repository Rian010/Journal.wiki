## Apa itu `npm run dev`?

`npm run dev` adalah perintah yang digunakan untuk menjalankan skrip yang ditentukan dalam file `package.json` proyek Anda. Skrip ini biasanya digunakan untuk memulai server pengembangan untuk aplikasi Node.js.

**Cara kerja `npm run dev`:**

1. **Buka terminal atau command prompt.**
2. **Navigasi ke direktori proyek Anda.**
3. **Jalankan perintah `npm run dev`.**

Perintah ini akan mencari skrip "dev" dalam file `package.json` dan menjalankannya. Skrip ini biasanya akan memulai server pengembangan pada port tertentu, seperti 3000.

**Contoh:**

```json
{
  "scripts": {
    "dev": "node server.js"
  }
}
```

Dalam contoh ini, skrip "dev" akan menjalankan file `server.js`. File ini biasanya berisi kode untuk memulai server web.

**Manfaat `npm run dev`:**

* Memudahkan untuk memulai server pengembangan.
* Memungkinkan Anda untuk menjalankan skrip khusus untuk proyek Anda.
* Membantu Anda untuk menjaga agar kode Anda tetap terorganisir.

**Catatan:**

* Pastikan Anda memiliki Node.js terinstal di komputer Anda sebelum menggunakan `npm run dev`.
* Anda dapat mengubah nama skrip "dev" dalam file `package.json`.
* Anda dapat menambahkan argumen ke skrip "dev" saat menjalankannya.

**Semoga informasi ini membantu!**

**Sumber daya:**

* **Dokumentasi NPM:** [https://docs.npmjs.com/](https://docs.npmjs.com/)
* **Tutorial NPM:** [URL yang tidak valid dihapus]
