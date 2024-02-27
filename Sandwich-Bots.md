## Sandwich Bots: Penjelasan Singkat

Sandwich bot adalah jenis bot perdagangan yang memanfaatkan perbedaan harga di bursa terdesentralisasi (DEX) untuk menghasilkan keuntungan. Bot ini bekerja dengan "menjepit" transaksi target di antara dua transaksi lainnya, yang dinamakan "sandwich".

**Cara Kerja Sandwich Bot:**

1. **Memantau Mempool:** Sandwich bot memantau mempool, yaitu kumpulan transaksi yang menunggu untuk dikonfirmasi di blockchain.
2. **Menargetkan Transaksi:** Bot mencari transaksi target yang besar, biasanya pembelian atau penjualan aset dalam jumlah besar.
3. **Menyisipkan Transaksi:** Bot kemudian menempatkan dua transaksi di sekitar transaksi target:
    - **Transaksi Beli:** Bot membeli aset sebelum transaksi target, mendorong harga aset naik.
    - **Transaksi Jual:** Bot menjual aset setelah transaksi target, memanfaatkan kenaikan harga.
4. **Keuntungan:** Dengan membeli aset di harga rendah dan menjualnya di harga tinggi, bot mendapatkan keuntungan dari selisih harga.

**Contoh:**

Misalkan Alice ingin membeli 100 ETH dengan USDT di DEX. Sandwich bot:

1. Memantau mempool dan melihat transaksi Alice.
2. Menempatkan transaksi beli untuk 100 ETH sebelum transaksi Alice.
3. Menempatkan transaksi jual untuk 100 ETH setelah transaksi Alice.

Ketika transaksi Alice dikonfirmasi, bot membeli 100 ETH dengan harga lebih rendah dan menjualnya dengan harga lebih tinggi kepada Alice. Bot mendapatkan keuntungan dari selisih harga yang dibuatnya.

**Risiko Sandwich Bots:**

* **Ketidakpastian:** Keuntungan bot tidak dijamin karena volatilitas pasar dan kecepatan transaksi.
* **Biaya Gas:** Bot membutuhkan biaya gas yang tinggi untuk menyelesaikan transaksi dengan cepat.
* **Etika:** Sandwich bot dapat dianggap sebagai manipulasi pasar dan merugikan trader lain.

**Kesimpulan:**

Sandwich bot adalah alat yang canggih untuk menghasilkan keuntungan di DEX. Namun, bot ini memiliki risiko dan dapat dianggap tidak etis. Penting untuk memahami cara kerja bot ini dan risikonya sebelum menggunakannya.

**Sumber Informasi:**

* [https://ethereum.org/developers/docs/mev](https://ethereum.org/developers/docs/mev)
* [https://medium.com/coinmonks/defi-sandwich-attack-explain-776f6f43b2fd](https://medium.com/coinmonks/defi-sandwich-attack-explain-776f6f43b2fd)
* [https://medium.com/cryptocurrencies-ups-and-down/creating-your-first-mev-sandwich-bot-a-comprehensive-guide-9c14fd880203](https://medium.com/cryptocurrencies-ups-and-down/creating-your-first-mev-sandwich-bot-a-comprehensive-guide-9c14fd880203)
