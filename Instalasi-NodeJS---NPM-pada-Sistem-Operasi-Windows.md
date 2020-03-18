Instalasi NodeJS / NPM pada Sistem Operasi Windows

Langkah 1 : Download NodeJS

Bagi pengguna Windows, NodeJS Installer tersedia pada situs resmi NodeJS, yakni dialamat https://nodejs.org/download/. Pilih Windows Installer dan jangan lupa untuk menyesuaikan kondisi versi Windows pembaca, apakah sistem dengan 32 bit atau 64 bit ?

Langkah 2 : Memasang NodeJS
Cukup mudah memasang NodeJS pada komputer dengan spesifikasi Windows begitu juga Linux. Pada praktik ini Penulis menggunakan OS Windows 7. Berikut adalah detail langkah-langkah yang perlu pembaca ketahui :

Lakukan instalasi step by step seperti biasa.
Sesampai pada bagian Custom Setup, pembaca perlu berhenti sejenak dan memahami bahwa Installer NodeJS akan melakukan pengesetan otomatis Path NPM / Node pada environment variable Windows.

Klik Next dan tunggu hingga instalasi usai.

Langkah 3 : Cek Instalasi NodeJS
Untuk melakukan verifikasi apakah NodeJS / NPM telah terpasang dengan sempurna di Windows, pembaca hanya cukup membuka CMD (Command Line) Windows dan mengetikkan perintah npm  kemudian Enter, 


Langkah 4 : Mengetes Servis NodeJS
Perlu pembaca ketahui bahwa selain berupa Framework, NodeJS juga memiliki web server sendiri yang terpasang otomatis setelah instalasi NodeJS berhasil. Pembaca tidak perlu melakukan instalasi web server semacam XAMPP ataupun AppServ untuk melakukan uji coba ini.

Buat folder baru di dalam folder Documents user dengan nama NodeTest atau apapun
Buka editor kesukaan pembaca dan tulis kode berikut :
var http = require('http');
http.createServer(function (req, res) {
  res.writeHead(200, {'Content-Type': 'text/html'});
  res.end('Hello John\n');
}).listen(9001, '127.0.0.1');
console.log('Server running at http://127.0.0.1:9001/');
Simpan di dalam folder yang tadi telah pembaca buat dengan nama index.js atau terserah pembaca (dengan catatan harus berekstensi .js).
Buka CMD dan masuklah ke folder yang telah pembaca buat melalui Command CMD (Asumsikan bahwa default folder saat CMD dibuka pertama kali adalah C:\User\[Computer Name]\) :

Setelah berhasil masuk ke dalam foder NodeTest kemudian ketik perintah berikut :
node index.js

Buka browser dan masuklah ke alamat http://127.0.0.1:9001 atau http://localhost:9001, berikut adalah hasil tampilannya :

Langkah 5 : Memasang Library Cordova / Phonegap
Melalui NPM kita pun bisa dengan mudah memasang library Cordova Phonegap yang nantinya dapat kita pakai untuk melakukan development aplikasi mobile berbasis Phonegap.

Pada CMD ketik perintah berikut : npm install -g cordova
Tunggu beberapa saat, karena proses ini membutuhkan “koneksi internet” dimana NPM akan melakukan request dan mendownload library Cordova dari server NPM ke OS Windows pengguna secara otomatis.
Jika berhasil, kemudian ketik perintah cordova create aplikasiku. Perintah tersebut akan membuat folder project Cordova baru bernama aplikasiku
Jika folder aplikasiku tersedia, maka Pembaca telah berhasil melakukan instalasi Cordova melalui NPM NodeJS
Untuk tutorial selanjutnya, penulis akan membahas lebih dalam mengenai development Phonegap menggunakan CLI dengan Integrasi Eclipse dan Genymotion untuk simulasi aplikasi.

Selamat mencoba dan Keeep coding ! 🙂
