## Praktek Tools Kali Linux dan Information Gathering terhadap Infrastruktur dan Server

Kali Linux adalah sistem operasi Linux yang dirancang khusus untuk tujuan testing keamanan. Saat melakukan testing keamanan, information gathering adalah langkah penting yang harus dilakukan terlebih dahulu. Hal ini bertujuan untuk mendapatkan informasi mengenai target yang akan dicek. Berikut adalah beberapa tools yang dapat digunakan untuk melakukan information gathering terhadap infrastruktur dan server.

### 1. Nmap

Nmap adalah tools yang digunakan untuk mengmapping jaringan dan melakukan scanning host. Dengan Nmap, kita dapat mengetahui informasi mengenai host, operating system, dan port yang dibuka. Untuk menginstall Nmap, gunakan perintah berikut:

```
sudo apt update && sudo apt install nmap
```

Berikut adalah contoh penggunaan Nmap:

```
nmap <target>
```

### 2. Nikto

Nikto adalah tools yang digunakan untuk menguji keamanan server web. Dengan Nikto, kita dapat mengetahui informasi mengenai versi software, parameter yang dapat diedit, dan lain-lain. Untuk menginstall Nikto, gunakan perintah berikut:

```
sudo apt update && sudo apt install nikto
```

Berikut adalah contoh penggunaan Nikto:

```
nikto -h <target>
```

### 3. Nexpose

Nexpose adalah tools yang digunakan untuk menganalisis keamanan jaringan dan aplikasi. Dengan Nexpose, kita dapat mengetahui informasi mengenai kelemahan keamanan, misalnya, versi software yang kurang update, port yang terbuka, dan lain-lain. Untuk menginstall Nexpose, gunakan perintah berikut:

```
sudo apt update && sudo apt install nexpose
```

Berikut adalah contoh penggunaan Nexpose:

```
nexpose-console
```

### 4. Wireshark

Wireshark adalah tools yang digunakan untuk menganalisis packet network. Dengan Wireshark, kita dapat melihat semua aktivitas yang terjadi di jaringan, misalnya, paket yang dikirim dan diterima oleh host. Untuk menginstall Wireshark, gunakan perintah berikut:

```
sudo apt update && sudo apt install wireshark
```

Berikut adalah contoh penggunaan Wireshark:

```
wireshark
```

Demikian beberapa tools yang dapat digunakan untuk melakukan information gathering terhadap infrastruktur dan server menggunakan Kali Linux. Selamat mencoba!