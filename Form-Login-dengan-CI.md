# Membuat Login Dengan Codeigniter


## Persiapan Membuat Login Dengan Codeigniter 

1. Rename hasil extract CodeIgniter tadi dengan nama "ci-login".

Setelah itu buatlah sebuah database baru di http://localhost/phpmyadmin, dengan nama "ci-login", kemudian buka database tersebut dan masukkan kode berikut ini kedalam menu SQL

![1a](https://user-images.githubusercontent.com/62317785/86937409-6a74fc80-c169-11ea-8ffd-ffabe7f18bbf.PNG)
![1b](https://user-images.githubusercontent.com/62317785/86937681-bfb10e00-c169-11ea-830d-c251e95dd3c6.PNG)

Selanjutnya ada beberapa konfigurasi didalam CodeIgniter yang perlu kita perhatikan sebelumnya.

Pertama, buka file config.php di folder application/config, kemudia rubah kode berikut ini:

![1c](https://user-images.githubusercontent.com/62317785/86938067-31895780-c16a-11ea-80cc-0d0e8ba71bec.PNG)

Menjadi seperti berikut ini:

![1d](https://user-images.githubusercontent.com/62317785/86938228-65647d00-c16a-11ea-8d4a-79c450c6c13b.PNG)

Selanjutnya buka file autoload.php di folder application/config, kemudian rubah kode berikut ini:

![1e](https://user-images.githubusercontent.com/62317785/86938374-917ffe00-c16a-11ea-8aa1-9624f219dda9.PNG)

kemudian bagian kode berikut ini:

![1f](https://user-images.githubusercontent.com/62317785/86938633-d7d55d00-c16a-11ea-8e30-4915967d91e0.PNG)

Menjadi seperti berikut ini:

![1g](https://user-images.githubusercontent.com/62317785/86938813-094e2880-c16b-11ea-81a9-b19c215dfa20.PNG)

Selanjutnya buka file database.php di folder application/config, ubah kode berikut ini:

![1h](https://user-images.githubusercontent.com/62317785/86939064-50d4b480-c16b-11ea-8295-849104946a91.PNG)

Menjadi seperti berikit ini:

![1i](https://user-images.githubusercontent.com/62317785/86939339-a6a95c80-c16b-11ea-95bc-dcd9dac078f1.PNG)

Setelah konfigurasi diatas selesai, sekarang kita akan coba membuat sebuah controller baru di folder application/controllers, dan beri nama dengan Login.php, berikut kodenya:

![2a](https://user-images.githubusercontent.com/62317785/86939619-0142b880-c16c-11ea-8d8a-5076e53cc731.PNG)
![2b](https://user-images.githubusercontent.com/62317785/86939828-40710980-c16c-11ea-842b-06503d697dc8.PNG)
![2c](https://user-images.githubusercontent.com/62317785/86940056-86c66880-c16c-11ea-8481-bb35745e090d.PNG)

Selanjutnya buatlah sebuah model baru di folder application/models, dengan nama Admin.php, dan masukkan kodenya seperti berikut ini:

![2d](https://user-images.githubusercontent.com/62317785/86940237-c1c89c00-c16c-11ea-925b-673246abe16b.PNG)

Selanjutnya buat sebuah file baru di folder application/views, dan beri nama login.php dan masukkan kode berikut ini:

![2e](https://user-images.githubusercontent.com/62317785/86940441-07856480-c16d-11ea-9ed5-fc5dc174dfa2.PNG)
![2f](https://user-images.githubusercontent.com/62317785/86940612-3ac7f380-c16d-11ea-847e-3f6fe5e9d558.PNG)
![2g](https://user-images.githubusercontent.com/62317785/86940835-74006380-c16d-11ea-8c34-126dac3e5f9c.PNG)
![2h](https://user-images.githubusercontent.com/62317785/86940999-9b573080-c16d-11ea-9a2b-0f8fc873e36d.PNG)
![2i](https://user-images.githubusercontent.com/62317785/86941130-c93c7500-c16d-11ea-95bc-321a3526b89a.PNG)

Selanjutnya buat file baru di dalam folder application/controllers, dan beri nama file tersebut dengan "Dashboard.php", kemudian masukkan kode berikut ini:

![3a](https://user-images.githubusercontent.com/62317785/86941351-0b65b680-c16e-11ea-89d1-fe6f513d0fa9.PNG)

Selanjutnya buat file baru di folder application/views, dan beri nama dengan "dashboard.php", dan masukkan kode berikut ini:

![3b](https://user-images.githubusercontent.com/62317785/86941590-5089e880-c16e-11ea-84ee-c77cd692e28d.PNG)
![3c](https://user-images.githubusercontent.com/62317785/86941753-7fa05a00-c16e-11ea-8d28-76dd7e646646.PNG)
![3d](https://user-images.githubusercontent.com/62317785/86941862-a8285400-c16e-11ea-9a44-5225a508ba7e.PNG)

Terakhir buka file routes.php di folder application/config, ubahkan kode berikut ini:

![3e](https://user-images.githubusercontent.com/62317785/86942020-dad24c80-c16e-11ea-9258-72c4b731144d.PNG)

Menjadi seperti berikut ini:

![3f](https://user-images.githubusercontent.com/62317785/86942171-0bb28180-c16f-11ea-8897-1304ad7c2798.PNG)

Oke, sekarang coba jalankan projectnya dengan mengetikan di adress bar browser, http://localhost/ci-login, maka jika berhasil tampilannya kurang lebih seperti berikut ini:

[gambar form Cl 2]  (https://user-images.githubusercontent.com/62317785/86942497-63e98380-c16f-11ea-9080-e489275a83d7.png)

Silahkan coba masukkan dengan username dan password menggunakan "admin", maka kurang lebih tampilan dashboardnya akan seperti berikut ini:

![gambar form login2] (https://user-images.githubusercontent.com/62317785/86942914-f7bb4f80-c16f-11ea-91ec-09ac55263a94.png)


Sekian Dari Tugas Saya, Kurang Lebihnya Saya Mohon Maaf, Karna Masih Banyak Yang Saya Belum Paham 


