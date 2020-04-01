Membuat project pada Angular

**1. Siapkan Tools yang dibutuhkan**
Ada beberapa tools yang di perlukan sebelum memulai untuk membuat project baru Angular, disini saya anggap sudah pada membuat API untuk beck end nya ya, karna disini tidak akan dibahas lagi.
Beberapa tools yang dibutuhkan untuk membuat project Angular yaitu:
1. Telah menginstall Node.js dan NPM
2. Telah membuat REST API
3. Text Editor (Visual Studio Code) atau yang lain boleh

**2. Langkah-langkah Membuat Project Baru**
Langkah-langkahnya yaitu:
1. Buka Visual Studio Code dan Buatlah 1 folder baru yang akan digunakan untuk menyimpak project Angular kita. Kemudian untuk membuat new project buka terminal pada Visual Studio Code dan jalankan command berikut :

_ng new angularnodejs_

<img width="368" alt="1" src="https://user-images.githubusercontent.com/62317785/78162746-86ce1280-7471-11ea-9e91-41bbffdb6696.PNG">

Kemudian Enter, tunggu beberapa menit karna proses penginstallan mungkin membutuhkan waktu beberapa menit. Disini saya menyiman project ini dalam direktory /Documents dan dengan nama AngularNodejs. Ketika ada message "would you like to add angular routing ? pilih yes , dan ketika ada pilihan stysheet format pilih saja css yang sudah familar.
Setelah selesai maka akan muncul tampilan success pada terminal.

<img width="480" alt="2" src="https://user-images.githubusercontent.com/62317785/78162924-ca288100-7471-11ea-8dc9-14719ffb631b.PNG">

2. Selanjutnya coba jalankan project baru kita, pertama pindah ke dir angular node js dan jalankan dengan command ng serve

<img width="385" alt="3" src="https://user-images.githubusercontent.com/62317785/78163088-11167680-7472-11ea-807f-3959b398147b.PNG">

an localhost:4200 untuk mengetahui apakah project kita berhasil dibuat dengan benar, apabila telah sesuai maka akan muncul tampilan project sebagai berikut :

<img width="466" alt="5" src="https://user-images.githubusercontent.com/62317785/78163510-b03b6e00-7472-11ea-9304-4c58c0a62b74.PNG">


3. Tambahkan element CSS untuk kita siapkan dalam mempercantik tampilan web kita, letakkan link css berikut pada src/index.html :



**<link href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous">**


<img width="481" alt="6" src="https://user-images.githubusercontent.com/62317785/78163887-28a22f00-7473-11ea-9f11-89aafbdc7f76.PNG">