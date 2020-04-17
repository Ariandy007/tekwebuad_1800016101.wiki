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