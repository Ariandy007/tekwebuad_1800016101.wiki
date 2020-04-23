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

...
...
added 1011 packages from 1041 contributors and audited 19005 packages in 55.774s
found 0 vulnerabilities

    Successfully initialized git.

**Menjalankan Aplikasi Angular**
Aplikasi Angular dasar Anda siap untuk dijalankan. Ubah ke direktori buku-alamat dan jalankan aplikasi Angular Anda menggunakan perintah ng serve.

cd buku-alamat
ng serve

<img width="747" alt="ttt" src="https://user-images.githubusercontent.com/62317785/79582094-81b9c600-80f5-11ea-81e0-3015a075fbd4.PNG">

Anda dapat mengakses aplikasi angular Anda di localhost port 4200, Yang merupakan host dan port default yang digunakan oleh aplikasi Angular.

  http://localhost:4200

<img width="960" alt="5  buku alamat" src="https://user-images.githubusercontent.com/62317785/79381724-a0507d80-7f8c-11ea-906d-df81ed149cfa.PNG">

Anda dapat mengubah host dan port untuk menjalankan aplikasi Angular dengan memberikan argumen –host dan –port pada command line.

ng serve --host 0.0.0.0 --port 8080
Alamat IP 0.0.0.0 listens pada semua interface dan dapat diakses secara publik.


**Memasang Template**

Secara default Angular tidak menyedikan template yang memungkinkan bagi pengembang untuk membuat desain user interface dengan mudah. Angular hanya menyediakan arsitektur utama. Namun pengembang dapat menggabungkan sistem Angular dengan beberapa framework user interface seperti Material Desain, Bootstrap, Uikit, maupun Onsen.

Pada poject kali ini kita akan menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan framework UI yang dibangun oleh Google untuk memudahkan pengembang membuat desain UI. Pengembang tidak perlu lagi membuat CSS untuk membuat aspek-aspek dasar UI seperti Button, Card, Navbar, Dialog, dll.

ng add @angular/material

<img width="681" alt="7777" src="https://user-images.githubusercontent.com/62317785/79580143-c859f100-80f2-11ea-85e9-c2e1e8f83c54.PNG">

MD memberikan pilihan untuk tema yang akan digunakan. MD memberikan 4 pilihan tema yang dapat kita pilih. Selain pilihan tema, MD juga menyediakan pilihan untuk memasukkan library untuk animasi.

**Menerapkan Template dalam Aplikasi**
Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:

1.Memasukkan modul komponen Material Desain kedalam modul app.module.ts
Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:

<img width="608" alt="ssss" src="https://user-images.githubusercontent.com/62317785/79382383-9e3aee80-7f8d-11ea-8d17-da9991d34ca6.PNG">

2.Memasukkan komponen desain pada app.component.html
Modul Toolbar sudah dimasukkan pada tahap pertama. Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:

<img width="628" alt="11  menambahkan app componen html" src="https://user-images.githubusercontent.com/62317785/79382509-d04c5080-7f8d-11ea-9764-ab9be784774f.PNG">

Gambar di atas adalah hasil setelah melakukan dua langkah penerapan komponen desain.Dua langkah tersebut merupakan posedur umum untuk memasukkan komponen kedalam desain aplikasi yang akan dibuat. Selebihnya Anda dapat memasukkan komponen sesuai dengan kebutuhan dengan melihat referensi di situs resmi Material Desain untuk Angular (http://material.angular.io).

**Membuat Desain UI**

Alur aktivitas yang akan kita buat adalah sebagai berikut:

1.Pengguna menekan tombol Tambah Alamat untuk membuat alamat baru kemudian sistem membuka dialog yang berisi formulir data alamat.
2.Setiap daftar alamat berisi 3 menu yaitu DETAIL, EDIT, dan DELETE. Menu detail akan membuka dialog detail alamat. Menu Edit akan membuka dialog edit data. Menu delete akan membuka dialog konfirmasi penghapusan data.

**Membuat Toolbar**

Modul komponen toolbar sudah dimasukkan pada tahap sebelum ini. Sekarang kita akan tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut:

1.Tambahkan CSS pada file app.component.css dengan kode berikut ini:

<img width="359" alt="1" src="https://user-images.githubusercontent.com/62317785/79586727-b6308080-80fb-11ea-9d95-429f7d6c7c4f.PNG">

2.Tambahkan modul komponen Button pada app.module.ts

<img width="608" alt="2" src="https://user-images.githubusercontent.com/62317785/79587347-9ea5c780-80fc-11ea-858d-01653ce2a8c3.PNG">

3.Tambahkan button pada app.component.html didalam Toolbar

<img width="437" alt="3" src="https://user-images.githubusercontent.com/62317785/79587785-3f948280-80fd-11ea-92f9-8e42a028c3b8.PNG">

**8. Membuat Card Daftar Alamat**

Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.

1.Memasukkan komponen Card, List, dan Icon kedalam app.module.ts

<img width="620" alt="4" src="https://user-images.githubusercontent.com/62317785/79588523-4243a780-80fe-11ea-90f9-5243b1219343.PNG">

2.Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.

<img width="512" alt="5" src="https://user-images.githubusercontent.com/62317785/79589125-2096f000-80ff-11ea-8884-73e7f35cd7d4.PNG">

3. Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

<img width="405" alt="6" src="https://user-images.githubusercontent.com/62317785/79589442-9d29ce80-80ff-11ea-8caa-1cd253085cee.PNG">

**Membuat List Menu**

List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. Untuk lebih detail, lihat referensi pada https://material.angular.io/components/menu/examples.

Tahap sebelumnya sudah memasukkan MatListModule kedalam app.module.ts. Maka untuk menambahkan menu pada list, kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian berikut ini:

Pada app.module.ts

<img width="586" alt="7" src="https://user-images.githubusercontent.com/62317785/79590275-f7775f00-8100-11ea-8bd2-50549272bf66.PNG">

Pada app.component.html

<img width="485" alt="8" src="https://user-images.githubusercontent.com/62317785/79590656-8c7a5800-8101-11ea-91b3-d2082dc4d406.PNG">

**9. Dialog Penambahan Alamat**

Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts

<img width="537" alt="9" src="https://user-images.githubusercontent.com/62317785/79591110-440f6a00-8102-11ea-8afa-bafa96e94bc3.PNG">

Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.

 ng generate component tambah-alamat

Pastikan terminal sudah mengarah pada project Angular. Perintah diatas akan membuat beberapa file secara otomatis seperti tampak pada gambar berikut:

<img width="549" alt="10" src="https://user-images.githubusercontent.com/62317785/79591477-c730c000-8102-11ea-9ab9-21f2f98e92e6.PNG">

Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:

Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:

<img width="598" alt="11" src="https://user-images.githubusercontent.com/62317785/79592295-00b5fb00-8104-11ea-8a67-d135ce2d5e2f.PNG">

Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts

<img width="609" alt="12" src="https://user-images.githubusercontent.com/62317785/79592998-006a2f80-8105-11ea-9ff9-c2696f4a9521.PNG">

Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.

Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.

<img width="537" alt="13" src="https://user-images.githubusercontent.com/62317785/79593809-33f98980-8106-11ea-86b0-44ba48d9ff21.PNG">

Perintah (click)="tambahAlamat() adalah trigger untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan.

**10. Dialog Detail Alamat**

Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut:

Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.

ng generate component detail-alamat

Tambahkan kode HTML berikut ini pada detail-alamat.component.html:

<img width="467" alt="14" src="https://user-images.githubusercontent.com/62317785/79594248-e5002400-8106-11ea-8b47-166c8f1f24f2.PNG">

Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.

<img width="500" alt="15" src="https://user-images.githubusercontent.com/62317785/79595153-8b005e00-8108-11ea-8d9a-bfba0b25428c.PNG">

Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

**11. Membuat Dialog Edit Data**

Dialog edit data para prinsipnya sama dengan dialog membuat data baru. Oleh sebab itu kita akan memanfaatkan desain UI membuat data baru untuk keperluan edit data. Langkah teknis untuk melakukan hal tersebut akan kita bahas secara spesifik pada bagian edit data. Oleh sebab itu, menu EDIT pada list alamat akan kita kerjakan pada tahap selanjutnya.

**12. Komunikasi Angular dengan Server**

Angular merupakan framework yang berorientasi pada perangkat klien seperti browser. Aplikasi angular dapat berjalan tanpa server, meskipun dapat juga berjalan pada server. Namun jika aplikasi yang kita buat memerlukan kemampuan untuk penyimpanan data secara online maka data-data tersebut harus tersedia pada server.

Angular menyediakan modul agar aplikasi dapat berkomunikasi dengan server melalui HTTP. Kali ini kita akan membuat koneksi sederhana antara aplikasi Angular dengan server yang akan kita buat menggunakan PHP.

**13. Membuat API menggunakan Codeigniter**

Pada tahap ini saya asumsikan Anda sudah memiliki Apache web service. Jika aplikasi tersebut belum terpasang pada perangkat Anda maka Anda dapat menggunakan aplikasi XAMPP yang dapat membantu Anda membuat web service dengan mudah. Bacalah panduan https://www.niagahoster.co.id/blog/cara-instal-xampp/ jika membutuhkan.

API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim. (Lihat skema aplikasi pada bagian awal)

**Instalasi Codeigniter**
Framework PHP yang akan kita gunakan untuk membuat API adalah Codeigniter. Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Ikuti langkah berikut untuk membuat API menggunakan Codeigniter.

Saya sarankan Anda menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.

Mengatur Koneksi HTTP Angular
Sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.

Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:

![a1](https://user-images.githubusercontent.com/62317785/80052677-73c8d280-8545-11ea-9ad2-862103617aa0.PNG)