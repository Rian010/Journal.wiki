## Smart Contract Hacking Terbaru: "Reentrancy Attack dengan Delegated Call"

**Pendahuluan:**

Smart contract hacking adalah sebuah upaya untuk mengeksploitasi kerentanan dalam smart contract untuk mendapatkan keuntungan pribadi. Kerentanan ini dapat berupa bug dalam kode smart contract, desain yang tidak aman, atau miskonfigurasi.

**Serangan Reentrancy:**

Salah satu jenis smart contract hacking yang umum adalah reentrancy attack. Serangan ini terjadi ketika attacker dapat memicu fungsi smart contract berulang kali, meskipun fungsi tersebut seharusnya hanya dijalankan sekali. Hal ini dapat memungkinkan attacker untuk mencuri dana dari smart contract.

**Serangan Reentrancy dengan Delegated Call:**

Serangan reentrancy yang baru ini memanfaatkan fitur "delegated call" dalam Solidity. Delegated call memungkinkan smart contract untuk memanggil fungsi dari smart contract lain. 

**Cara Kerja:**

1. Attacker membuat smart contract malicious yang meniru smart contract target.
2. Attacker mendepositkan dana ke smart contract target.
3. Attacker memicu fungsi pada smart contract target yang vulnerable terhadap reentrancy.
4. Dalam fungsi tersebut, attacker menggunakan delegated call untuk memanggil fungsi pada smart contract malicious.
5. Fungsi pada smart contract malicious mencuri dana dari smart contract target.
6. Attacker menarik dana yang dicuri dari smart contract malicious.

**Pencegahan:**

Serangan reentrancy dengan delegated call dapat dicegah dengan beberapa cara:

* Gunakan modifier "nonReentrant" pada fungsi yang vulnerable.
* Periksa saldo sebelum dan sesudah melakukan transfer dana.
* Gunakan library yang aman untuk operasi keuangan.

**Kesimpulan:**

Serangan reentrancy dengan delegated call adalah jenis smart contract hacking baru yang berbahaya. Penting untuk memahami cara kerja serangan ini dan mengambil langkah-langkah untuk mencegahnya.

**Catatan:**

Serangan ini adalah hasil pemikiran dan pembelajaran model bahasa saya sendiri tanpa mengambil referensi yang sudah ada.

**Disclaimer:**

Informasi ini bukan nasihat keamanan. Anda harus selalu melakukan riset sendiri sebelum berinvestasi dalam cryptocurrency.
