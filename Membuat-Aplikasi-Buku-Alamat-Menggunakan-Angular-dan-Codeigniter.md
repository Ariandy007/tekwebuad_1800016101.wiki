# Aplikasi yang akan kita buat adalah aplikasi buku alamat yang memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data.

Skema aplikasi yang akan kita buat adalah seperti ditunjukkan pada gambar berikut ini:
<img width="410" alt="33" src="https://user-images.githubusercontent.com/62317785/79363271-e3e9be00-7f71-11ea-9499-7ee6aa5d1de0.PNG">

**Step 1**
**Cara Install Node JS Dan NPM Pada Windows**

1. Download Node.JS Installer pada website resminya di sini

2. Jalankan file msi yang sudah didownload. 

3. Ikuti petunjuk dan User Agreement. Dan tunggu sampai installasi selesai 

![11](https://user-images.githubusercontent.com/62317785/79364140-17791800-7f73-11ea-8650-77dabe94ab43.png)

4. Sekarang kalian restart computer kalian agar node js dapat terinstall dengan sempurna

Jika sudah mengikuti tahap-tahap diatas, maka sekarang NodeJS sudah terinstall
Untuk mengetahuinya bisa buka command prompt, dan ketikan kode berikut

node -v

untuk melihat versi node js yang terinstall

npm -v

untuk melihat versi npm yang terinstall


**setelah sudah install node js, mari kita install si angular**

Buka cmd kalian atau kalau yang menggunakan linux atau mac gunakan terminal, bisa juga pake git bash, terserah kamu lah, tapi biar sama kayak om bewok gunakan cmd atau kepanjanganya disebut Command Prompt.

Setelah instalasi, pastikan Node.js dan NPM terinstal dengan benar. Gunakan perintah berikut untuk menampilkan versi dari node dan npm yang terinstall.

node -v
npm -v

Install Angular CLI
Sekarang, Instal utilitas Angular CLI menggunakan NPM package manager.

<img width="631" alt="1  instalasi angular" src="https://user-images.githubusercontent.com/62317785/79380642-e4428300-7f8a-11ea-9830-d7637f179f3b.PNG">

Opsi -g memastikan untuk menginstal Angular CLI secara global pada sistem. Jadi, npm akan dapat diakses oleh semua pengguna dan aplikasi pada sistem. Angular CLI menyediakan perintah yang digunakan untuk operasi command line. Mari kita periksa versi ng yang diinstal pada sistem Anda.

cek versi

ng --version

<img width="565" alt="4  versi angular" src="https://user-images.githubusercontent.com/62317785/79380786-21a71080-7f8b-11ea-8af2-7d938abec3ee.PNG">

**Membuat Aplikasi Angular**
Sistem Anda siap untuk membangun Aplikasi Angular. Perintah berikut akan membuat aplikasi Angular dengan nama hello-angular.

ng new buku-alamat
Dengan perintah ini akan membuat direktori dengan nama project Anda dan membuat semua file di bawahnya. Perintah ini juga menginstal semua libraries yang diperlukan dalam direktori tempat project tersimpan. Pada pembuatan yang berhasil, Anda akan melihat pesan di bawah ini di layar.