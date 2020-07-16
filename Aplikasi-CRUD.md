# Aplikasi CRUD

### # Apa itu CRUD?
CRUD adalah akronim untuk Buat, Baca, Perbarui, dan Hapus. Operasi CRUD adalah manipulasi data dasar untuk basis data. Kami telah mempelajari cara melakukan create (mis. Insert), baca (mis. Select), perbarui dan hapus operasi di bab-bab sebelumnya. Dalam tutorial ini kita akan membuat aplikasi PHP sederhana untuk melakukan semua operasi ini pada tabel database MySQL di satu tempat.

Membuat Tabel Database
Jalankan query SQL berikut untuk membuat tabel bernama di dalam database MySQL. 

## Step #1 Database
Tahap pertama adalah membuat database dahulu di phpMyAdmin.

## Step #2 Koneksi ke Database
Tahap selanjutnya adalah melakukan koneksi ke database, file untuk koneksi ke database adalah koneksi.php.

Silahkan buat file baru dan beri nama koneksi.php kemudian isi dari file ini seperti di bawah ini:
![1](https://user-images.githubusercontent.com/62317785/87616678-d5ad6880-c73f-11ea-85d3-a835be9f04a8.PNG)

## Step #3 Menampilkan Data (READ/SELECT)
Tahap ketiga adalah menampilkan data dari database atau jika dalam singkatan CRUD maka kali ini adalah R -> Read.

Untuk menampilkan data, kita akan membuat file dengan nama index.php. Dan isi dari file index.php adalah script di bawah ini:
![2 rev](https://user-images.githubusercontent.com/62317785/87624286-97b94000-c751-11ea-8b53-2c1d582aec0f.PNG)
![3 rev](https://user-images.githubusercontent.com/62317785/87618805-f0cea700-c744-11ea-81ae-f89d3c561a5a.PNG)

## Step #4 Memasukkan Data (Create/Insert)
Tahap ke empat adalah meng-insertkan data ke database dengan perintan INSERT INTO.
Pertama tertu saja kita buat Form utuk memasukkan datanya.
Form ini akan kita simpan dalam file tambah.php dengan script seperti di bawah ini:

![4](https://user-images.githubusercontent.com/62317785/87618489-3179f080-c744-11ea-8ab2-465f484512eb.PNG)

Nah ketika form tersebut di isi, dan tombol Tambah di klik, maka akan menjalankan file tambah-proses.php.

Jadi selanjutnya buat file baru dengan nama tambah-proses.php dan isinya adalah script di bawah ini:

![5 rev](https://user-images.githubusercontent.com/62317785/87624885-fe8b2900-c752-11ea-91d8-ccc5c53eee77.PNG)

## Step #5 Update Data (Update/Edit)
Tahap ini adalah untuk melakukan edit data pada database. File yang akan kita buat adalah file edit.php.

Link untuk menuju halaman edit adalah pada file index.php dimana disana pada tabel kolom Opsi ada Link edit dan hapus. Dimana untuk Link edit yang di klik Anda akan mendapatkan Link seperti <a href=”edit.php?id=12″>Edit</a> dimana id ini adalah data dari user_id. J

Oke, dibuat file edit.php dan paste script di bawah ini

![7](https://user-images.githubusercontent.com/62317785/87621954-3773cf80-c74c-11ea-9e8e-ae75e61241fc.PNG)

Nah, form edit diatas jika di klik tombol Simpan, maka akan menjalankan file edit-proses.php, dimana file ini adalah proses untuk melakukan update data ke database.

Buat file edit-proses.php dan paste script di bawah ini:  

![7 rev](https://user-images.githubusercontent.com/62317785/87625319-0bf4e300-c754-11ea-8eb1-7dc582b3ea19.PNG)


## Step #6 Hapus data (Delete/Hapus)
Tahap ke enam ini adalah yang terakhir, yaitu melakukan perintah Delete untuk menghapus data dari database.

file yang akan kita buat adalah hapus.php, dan isi scriptnya seperti di bawah ini:

![9](https://user-images.githubusercontent.com/62317785/87622807-18763d00-c74e-11ea-9eeb-74fcb93a0157.PNG)

Step #7 Tampilan Crud

Tampilan Awal
![end1](https://user-images.githubusercontent.com/62317785/87623350-663f7500-c74f-11ea-8eaa-35e27f4f28af.PNG)


Sekian Tugas Dari Saya, Jika Ada Yang Kurang Itu Karna Saya Belum Paham.

Terimakasih
