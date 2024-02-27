MEV (Miner Extractable Value) order flow, juga dikenal sebagai MEV traffic, mengacu pada data dan informasi yang terkait dengan peluang ekstraksi nilai oleh penambang di jaringan blockchain, seperti Ethereum.  

Sumber MEV order flow bisa berasal dari berbagai tempat, yang umumnya dapat dikategorikan menjadi:

**1. On-chain data:**

* **Mempool:** Ini adalah sumber utama MEV order flow. Mempool berisi semua transaksi yang belum dikonfirmasi dan menunggu untuk ditambang ke dalam blok. Penambang dapat menganalisis transaksi dalam mempool untuk menemukan peluang MEV, seperti front-running, back-running, dan sandwich attacks.
* **Smart contracts:** Banyak smart contract diprogram untuk melakukan tindakan tertentu berdasarkan kondisi tertentu. Penambang dapat memantau smart contract untuk mengidentifikasi peluang MEV, seperti arbitrase dan liquidations.
* **Blockchain explorer:** Platform blockchain explorer seperti Etherscan dan Blockchair menyediakan akses ke data on-chain, termasuk transaksi dan smart contract code. Ini dapat digunakan oleh penambang dan pemburu MEV untuk menemukan peluang MEV.

**2. Off-chain data:**

* **Flashbots Relay Network:** Ini adalah jaringan off-chain yang memungkinkan penemu MEV (disebut "pemburu MEV") untuk secara pribadi mengirimkan transaksi MEV ke penambang tertentu. Ini sering kali melewati mempool dan memberikan penambang keuntungan yang lebih besar karena tidak perlu dibagikan dengan pemburu MEV lainnya.
* **Decentralized Execution Layer (DEL)**: Ini adalah lapisan off-chain yang memungkinkan eksekusi smart contract secara paralel. Ini dapat digunakan oleh penambang untuk mengeksekusi transaksi MEV secara pribadi sebelum memasukkannya ke dalam blok.
* **Data pasar:** Data pasar dari bursa dan agregator dapat digunakan untuk mengidentifikasi peluang arbitrase dan liquidations, yang merupakan jenis umum dari MEV.

**3. Riset dan pengembangan:**

* Banyak tim pengembang dan peneliti sedang mengerjakan pengembangan alat dan teknik baru untuk menemukan dan mengeksekusi peluang MEV. Hasil penelitian dan pengembangan ini dapat dipublikasikan dan dibagikan dengan komunitas, yang pada akhirnya dapat meningkatkan ketersediaan MEV order flow.

**Catatan:**

* Akses ke MEV order flow sering kali terbatas pada penambang besar, kelompok penambang, dan pemburu MEV profesional.
* Sumber MEV order flow terus berkembang seiring dengan perkembangan teknologi blockchain dan ekosistem DeFi.
* MEV adalah topik yang kompleks dan kontroversial, dan ada perdebatan tentang dampaknya terhadap keamanan dan keadilan jaringan blockchain.

**Sumber daya tambahan:**

* [https://arxiv.org/abs/2311.05367](https://arxiv.org/abs/2311.05367)
* [https://medium.com/@liamzhang/mev-a-deep-dive-part-1-3f389ef16d32](https://medium.com/@liamzhang/mev-a-deep-dive-part-1-3f389ef16d32)
* [https://www.youtube.com/watch?v=I6uz5BMjZlg](https://www.youtube.com/watch?v=I6uz5BMjZlg)
* [https://docs.flashbots.net/new-to-mev](https://docs.flashbots.net/new-to-mev)
