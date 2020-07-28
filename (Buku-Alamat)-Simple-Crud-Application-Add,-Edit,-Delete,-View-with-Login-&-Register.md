## (Buku Alamat) Simple Crud Application Add, Edit, Delete, View with Login & Register 

## Buat Database dan Tabel

Pertama-tama, saya membuat database dan tabel. Untuk contoh artikel ini, saya akan membuat database bernama test. saya akan membuat tabel bernama newsdi dalam database test.

![1a](https://user-images.githubusercontent.com/62317785/88665078-41acab00-d108-11ea-94ca-67725fc8ef54.PNG)
![1c](https://user-images.githubusercontent.com/62317785/88665333-a7009c00-d108-11ea-9b8d-71292056a9b1.PNG)

Pengaturan Konfigurasi Database
Setelah membuat basis data, kita perlu menentukan host basis data, nama basis data, nama pengguna basis data & kata sandi basis data dalam file konfigurasi basis data dalam codeigniter. File ini terletak di application/config/database.php.

Host database saya adalah localhost, nama database adalah test(seperti yang dibuat oleh query sql di atas), nama pengguna rootdatabase dan kata sandi database root.

Berikut adalah pengaturan konfigurasi untuk contoh ini:

Mengajukan: application/config/database.php

![2a](https://user-images.githubusercontent.com/62317785/88665577-08c10600-d109-11ea-8970-2541c9fe4982.PNG)

Berikut kode lengkap dari pengontrol, model, dan file tampilan. Dalam contoh ini, kita akan memiliki dua kelas kontroler. Satu untuk Pengguna dan yang lainnya untuk Berita. Demikian pula, akan ada dua kelas model (User_model dan News_model).

Pertama-tama mari kita buat pengontrol Pengguna dan kelas model untuk login dan registrasi pengguna.

### Pengontrol Pengguna
(aplikasi / pengontrol / User.php)

Kontroler memproses permintaan input dari pengguna, berkomunikasi dengan Model dan kemudian memuat file Views yang sesuai.

Di kelas Controller di bawah ini, kami memiliki fungsi (tindakan) yang berbeda untuk tugas yang berbeda. Seperti, fungsi login () digunakan untuk mencatat pengguna, fungsi register () digunakan untuk mendaftarkan pengguna dalam aplikasi.

![3a](https://user-images.githubusercontent.com/62317785/88666601-820d2880-d10a-11ea-9e4f-2096ca26eca9.PNG)

![3b](https://user-images.githubusercontent.com/62317785/88666390-35295200-d10a-11ea-901c-71b681b1f1ac.PNG)

![3c](https://user-images.githubusercontent.com/62317785/88666406-3a869c80-d10a-11ea-9578-7dbce315c2c6.PNG)

![3d](https://user-images.githubusercontent.com/62317785/88666434-42ded780-d10a-11ea-8aa1-80341bd04064.PNG)

### Model Pengguna
(aplikasi / model / User_model.php)

Kelas model berkomunikasi dengan database. Logika basis data utama ditulis di sini. Kelas ini bertanggung jawab untuk berinteraksi dengan database untuk memilih, menyisipkan, memperbarui, dan menghapus tujuan data.

Di kelas Model di bawah ini, fungsi get_user () mengambil / memilih pengguna dengan $ id . fungsi get_user_login () menjemput pengguna dengan memeriksa nama pengguna dan kata sandi. fungsi set_user () mengedit atau menambah pengguna. fungsi delete_user () menghapus pengguna tertentu.

![4a](https://user-images.githubusercontent.com/62317785/88667452-97cf1d80-d10b-11ea-9a04-58fd4a5f4033.PNG)

![4b](https://user-images.githubusercontent.com/62317785/88667470-9d2c6800-d10b-11ea-886a-d3bc307b2e7a.PNG)


### Tampilan Pendaftaran Pengguna
(aplikasi / tampilan / pengguna / register.php)

![5a](https://user-images.githubusercontent.com/62317785/88668345-aff36c80-d10c-11ea-86e0-6f0cb1284c03.PNG)


### Login Login Pengguna
(aplikasi / tampilan / pengguna / login.php)

![6a](https://user-images.githubusercontent.com/62317785/88668188-7e7aa100-d10c-11ea-950a-16528db212b5.PNG)

### Pengontrol Berita
(aplikasi / pengendali / News.php)

Di kelas Controller di bawah ini, fungsi index () digunakan untuk membuat daftar semua item berita, fungsi create () digunakan untuk menambahkan item berita baru, fungsi edit () digunakan untuk mengedit item berita, dan fungsi delete () digunakan untuk menghapus item berita.

Saat membuat dan mengedit item berita, pertama-tama, kita memeriksa apakah pengguna masuk atau tidak. Jika tidak masuk, pengguna diarahkan ke halaman login.

![7a](https://user-images.githubusercontent.com/62317785/88668619-1082a980-d10d-11ea-9620-fdf321720ab2.PNG)

Demikian pula, saya juga memeriksa apakah pengguna yang masuk benar-benar mencoba mengedit / menghapus artikelnya sendiri (artikel yang ditambahkan olehnya) atau mencoba mengedit / menghapus artikel orang lain. Jika mencoba mengedit artikel orang lain maka pengguna diarahkan ke halaman indeks berita.

![8a](https://user-images.githubusercontent.com/62317785/88669483-23e24480-d10e-11ea-8415-c4794df62a7b.PNG)

Berikut kode sumber lengkap untuk Pengontrol Berita.

![9a](https://user-images.githubusercontent.com/62317785/88669992-c00c4b80-d10e-11ea-8a08-6a11c648be25.PNG)

![9b](https://user-images.githubusercontent.com/62317785/88670020-c69ac300-d10e-11ea-8381-8e87b6878324.PNG)

![9c](https://user-images.githubusercontent.com/62317785/88670036-cbf80d80-d10e-11ea-96be-e8540a887f6b.PNG)

### Model Berita
(aplikasi / model / News_model.php)

Di kelas Model di bawah ini, fungsi get_news () mengambil / memilih item berita dengan $ slug name dan id pengguna. fungsi get_news_by_id () mengambil berita dengan ID itu . set_news () berfungsi mengedit atau menambah item berita. fungsi delete_news () menghapus item berita tertentu.

![10a](https://user-images.githubusercontent.com/62317785/88670402-3610b280-d10f-11ea-99f3-ac759add2ff3.PNG)

![10b](https://user-images.githubusercontent.com/62317785/88670421-3c9f2a00-d10f-11ea-9a5d-67f36362aa6d.PNG)

### Header Template
(aplikasi / tampilan / templat / header.php)

Ini adalah file templat yang umum untuk semua halaman. saya memanggil tajuk di semua halaman. Email pengguna ditampilkan jika pengguna masuk.

![11a](https://user-images.githubusercontent.com/62317785/88670664-8851d380-d10f-11ea-8ca2-6daeef17e028.PNG)

### Footer Templat
(aplikasi / tampilan / templat / footer.php)

Ini adalah file templat yang umum untuk semua halaman. saya menyebut footer di semua halaman.

![12a](https://user-images.githubusercontent.com/62317785/88670814-bafbcc00-d10f-11ea-880f-165468c63bc8.PNG)

### Tampilan Indeks
(aplikasi / tampilan / berita / index.php)

File tampilan ini disebut dengan fungsi index () dari kelas Controller kami. Ini mencantumkan semua item berita. Tautan Edit dan Hapus hanya ditampilkan untuk pengguna yang masuk.

![13a](https://user-images.githubusercontent.com/62317785/88670989-f26a7880-d10f-11ea-855a-40512a8c31fa.PNG)

### Tampilan Detail
(aplikasi / tampilan / berita / view.php)

File tampilan ini disebut dengan fungsi view () dari kelas Controller kami. Mencetak item berita tertentu.

![14a](https://user-images.githubusercontent.com/62317785/88671125-1fb72680-d110-11ea-82ec-ab3385a00657.PNG)

### Tambahkan View
(aplikasi / tampilan / berita / create.php)

File tampilan ini disebut dengan fungsi create () dari kelas Controller kami. Mencetak formulir untuk menambahkan item berita.

![15a](https://user-images.githubusercontent.com/62317785/88671262-4bd2a780-d110-11ea-86ad-c3d924f7286c.PNG)

### Edit Tampilan
(aplikasi / tampilan / berita / edit.php)

File tampilan ini disebut dengan fungsi edit () dari kelas Kontroler kami. Itu mencetak formulir untuk mengedit item berita.

![16a](https://user-images.githubusercontent.com/62317785/88671436-80466380-d110-11ea-8815-c84e6dccac00.PNG)

### Tambahkan Tampilan Sukses
(aplikasi / tampilan / berita / sukses.php)

File tampilan ini dipanggil setelah item berita baru ditambahkan ke database. File ini disebut dalam fungsi create () dari kelas Controller kami.

![17a](https://user-images.githubusercontent.com/62317785/88671579-ab30b780-d110-11ea-86ab-321e0fe7c11a.PNG)

### Rute Konfigurasi
(aplikasi / config / routes.php)

Aturan perutean didefinisikan di sini. Rute dapat ditentukan menggunakan wildcard atau Ekspresi Reguler.

![18a](https://user-images.githubusercontent.com/62317785/88671748-dfa47380-d110-11ea-83d9-cff54ba42413.PNG)

Berikut adalah contoh halaman pengguna yang masuk dengan beberapa berita ditambahkan:


![fin](https://user-images.githubusercontent.com/62317785/88677013-fcdc4080-d116-11ea-99a8-37437a9c9219.PNG)
