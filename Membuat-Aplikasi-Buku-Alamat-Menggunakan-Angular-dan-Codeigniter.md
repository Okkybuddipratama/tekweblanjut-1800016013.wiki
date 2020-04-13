* Memulai dengan membaca bismillahirrahmanirrahim

1.Pastikan anda telah menginstal angular dan npm pada komputer anda

2.Memulai dengan membuka CMD lalu mengetikan “ng new buku-alamat” untuk prosesnya silahkan Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.

<img width="680" alt="1" src="https://user-images.githubusercontent.com/62320636/79102849-c65ffd00-7d95-11ea-8998-ff85a687140a.PNG">

3.Lalu akan membentuk sebuah folder baru ,kemudian kita membuka CMD baru masuk lagi kedalam folder tersebut melalui CMD dengan perintah :cd buku_alamat dan ng serve 

<img width="878" alt="2" src="https://user-images.githubusercontent.com/62320636/79102881-d546af80-7d95-11ea-88b3-725738052996.PNG">

4.Tampilan awal angular yang telah kita buat sebelum membangun aplikasinya

![lupa](https://user-images.githubusercontent.com/62320636/79102898-e0014480-7d95-11ea-8ec9-1f2ff792a50b.png)

5.Hasil file yang dihasilkan dari angular:
app-routing-module.ts untuk mengatur navigasi.
app.component.css untuk membuat style desain user interface
app.component.html untuk membuat desain user interface.
app.component.spec.ts
app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
app.module.ts file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.

![image](https://user-images.githubusercontent.com/62320636/79102925-eb547000-7d95-11ea-962f-8b2576a510f8.png)

6.Kita akan mengubah template pada sebelumnya tapi  Secara default Angular tidak menyedikan template yang memungkinkan bagi pengembang untuk membuat desain user interface dengan mudah. Angular hanya menyediakan arsitektur utama. Namun pengembang dapat menggabungkan sistem Angular dengan beberapa framework user interface seperti Material Desain, Bootstrap, Uikit, maupun Onsen.Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular perintahnya adalah :ng add @angular/material

<img width="680" alt="3" src="https://user-images.githubusercontent.com/62320636/79102963-f8715f00-7d95-11ea-9cd9-8eef595cd9c4.PNG">

7.Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:
import {MatToolbarModule} from '@angular/material/toolbar'; // tambahan baru
MatToolbarModule // tambahan baru

<img width="958" alt="4" src="https://user-images.githubusercontent.com/62320636/79103012-0a530200-7d96-11ea-84ca-72cb22c9839b.PNG">

8.Lalu masuk kedalam file komponen desain pada app.component.html,isikan perintah berikut :

![image](https://user-images.githubusercontent.com/62320636/79103045-19d24b00-7d96-11ea-98e1-c4bf5eacdabc.png)

9.Lalu akan menghasilakn tampilan seperti ini:

<img width="960" alt="5" src="https://user-images.githubusercontent.com/62320636/79103054-1dfe6880-7d96-11ea-94bf-91b682d86b7b.PNG">

10.Lalu kita akan membuat desain UI pada tampilan tersebut dengan contoh tampilan seperti ini:

![asd](https://user-images.githubusercontent.com/62320636/79103086-29ea2a80-7d96-11ea-88df-957b1cc91df4.png)

Pembuatan desain UI seperti tampilan diatas ini adalah menggunakan komponen-komponen pada Material Desain ikuti terus langkah-langkahnya

11.kita akan membuat satu per satu terlebih dahulu dengan  menmbahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut:
a.Tambahkan CSS pada file app.component.css dengan kode berikut ini:

<img width="960" alt="6" src="https://user-images.githubusercontent.com/62320636/79103121-38d0dd00-7d96-11ea-8a80-4e2e38547561.PNG">

b.Tambahkan modul komponen Button pada app.module.ts dengan perintah berikut:
import {MatToolbarModule} from '@angular/material/toolbar';
import {MatButtonModule} from '@angular/material/button';
 
![image](https://user-images.githubusercontent.com/62320636/79103130-41291800-7d96-11ea-8d2f-82ecd611d2d5.png)

c.Tambahkan button pada app.component.html didalam Toolbar:

<img width="960" alt="7" src="https://user-images.githubusercontent.com/62320636/79103170-52722480-7d96-11ea-947c-75358f1d01fc.PNG">

 
12.Kemudian kita akan membuat Card Daftar Alamat
Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button dengan perintah berikut ini:
a.Memasukkan komponen Card, List, dan Icon kedalam app.module.ts

<img width="474" alt="q" src="https://user-images.githubusercontent.com/62320636/79103258-7170b680-7d96-11ea-8b1a-daf877091b5f.PNG">
<img width="385" alt="w" src="https://user-images.githubusercontent.com/62320636/79103315-86e5e080-7d96-11ea-897b-0ea067882b8f.PNG">
 
 
b.Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat dengan perintah berikut:

<img width="957" alt="8" src="https://user-images.githubusercontent.com/62320636/79103384-a54bdc00-7d96-11ea-9d3b-cfcba3d5bad5.PNG">


 
c.Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah dengan perintah berikut ini:

<img width="960" alt="10" src="https://user-images.githubusercontent.com/62320636/79103428-bc8ac980-7d96-11ea-9dd0-b64a097f2bee.PNG">

13.Selanjutnya kita membuat List Menu
List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE 

![image](https://user-images.githubusercontent.com/62320636/79103446-c7455e80-7d96-11ea-9da0-9cb863307bcf.png)

Perhatikan langkah-langkah berikut:

a.Tahap sebelumnya sudah memasukkan MatListModule kedalam app.module.ts. Maka untuk menambahkan menu pada list, kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian berikut ini di app.module.ts
import {MatMenuModule} from '@angular/material/menu';

<img width="520" alt="r" src="https://user-images.githubusercontent.com/62320636/79105310-9bc47300-7d9a-11ea-8b7b-d1febb75c62a.PNG">

![image](https://user-images.githubusercontent.com/62320636/79105292-949d6500-7d9a-11ea-8cf7-76f956d54c94.png)

 
b.dan pada app.component.html ditambahkan seperti ini:
 
<img width="957" alt="8" src="https://user-images.githubusercontent.com/62320636/79105053-1771f000-7d9a-11ea-9735-c43e368e46f1.PNG">


14.Step berikutnya Dialog Penambahan Alamat
Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Tampilan dialog yang akan kita buat adalah seperti pada gambar berikut:

<img width="960" alt="13" src="https://user-images.githubusercontent.com/62320636/79105094-2658a280-7d9a-11ea-9f38-dccbde328cb4.PNG">


Perhatikan langkah-langkah berikut ini:

a.Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts

![image](https://user-images.githubusercontent.com/62320636/79105333-a5e67180-7d9a-11ea-89d3-75a3f2e0ecab.png)
![image](https://user-images.githubusercontent.com/62320636/79105364-b4cd2400-7d9a-11ea-816a-679e5fb5fe87.png)

b.Membuat Component baru untuk membuat desain dialog. Melalui CMD,tuliskan perintah berikut.

<img width="663" alt="12" src="https://user-images.githubusercontent.com/62320636/79105440-daf2c400-7d9a-11ea-978f-69422d087fc0.PNG">

 
c.Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:

<img width="572" alt="T" src="https://user-images.githubusercontent.com/62320636/79105459-e514c280-7d9a-11ea-908e-f390bd3b25b6.PNG">

 
d.Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:

![image](https://user-images.githubusercontent.com/62320636/79105475-ec3bd080-7d9a-11ea-9905-72889fbff2e7.png)

 
e.Menambahkan perintah untuk menampilkan dialog  dengan cara menambahkan kode pada file app.component.ts.
 
![image](https://user-images.githubusercontent.com/62320636/79105513-02499100-7d9b-11ea-8dc0-6889b81cb293.png)

f.Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.
Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.

![image](https://user-images.githubusercontent.com/62320636/79105526-08d80880-7d9b-11ea-938c-4881517499a1.png)

 
15.Membuat dialog detail alamat seperti dibawah ini : 

<img width="960" alt="15" src="https://user-images.githubusercontent.com/62320636/79105548-168d8e00-7d9b-11ea-94c8-4706eb45e892.PNG">

Perhatikan langkah-langkahnya :

a.Buatlah komponen baru dengan menuliskan perintah berikut ini pada CMD.

<img width="622" alt="14" src="https://user-images.githubusercontent.com/62320636/79105568-23aa7d00-7d9b-11ea-83aa-21d4630d1498.PNG">

 
b.Tambahkan kode HTML berikut ini pada detail-alamat.component.html:

![image](https://user-images.githubusercontent.com/62320636/79105580-286f3100-7d9b-11ea-9801-7ea4caa4f10f.png)

c.Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.

![image](https://user-images.githubusercontent.com/62320636/79105602-2dcc7b80-7d9b-11ea-88ef-63243f922fa6.png)

d.Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

![image](https://user-images.githubusercontent.com/62320636/79105620-33c25c80-7d9b-11ea-88c6-48041c945323.png)

16.Membuat Dialog Konfirmasi Hapus Data
<img width="960" alt="16" src="https://user-images.githubusercontent.com/62320636/79105636-3cb32e00-7d9b-11ea-8327-519379169f49.PNG">

Perhatikan langkah-langkah berikut ini:

a.Membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.

![image](https://user-images.githubusercontent.com/62320636/79105648-43da3c00-7d9b-11ea-84c3-a569e54f0845.png)

b.Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.

![image](https://user-images.githubusercontent.com/62320636/79105653-49378680-7d9b-11ea-9144-bf2a6fec9cb2.png)

c.tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.

![image](https://user-images.githubusercontent.com/62320636/79105674-52285800-7d9b-11ea-84f2-f1dfb2bf75d0.png)

d.menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

![image](https://user-images.githubusercontent.com/62320636/79105684-58b6cf80-7d9b-11ea-86d7-52051d1fdd57.png)

Kondisional if(result == 'true') pada tahap 4 adalah untuk mengeksekusi jika pengguna menyetujui konfirmasi penghapusan. Jika variabel result bernilai true maka hal itu berarti pengguna menyetujui penghapusan data. Buka console (Ctrl+Shift+i) pada browser untuk memastikan bahwa semua berjalan benar. Jika terdapat output Menghapus data saat tombol YA, Hapus! maka semua benar-benar sudah benar.

17.Membuat API menggunakan Codeigniter

Pada tahap ini saya asumsikan Anda sudah memiliki Apache web service. Jika aplikasi tersebut belum terpasang pada perangkat Anda maka Anda dapat menggunakan aplikasi XAMPP yang dapat membantu Anda membuat web service dengan mudah. Bacalah panduan https://www.niagahoster.co.id/blog/cara-instal-xampp/ jika membutuhkan.
API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim.

Perhatikan Langkah-langkah berikut ini:

a.Instalasi Codeigniter

Framework PHP yang akan kita gunakan untuk membuat API adalah Codeigniter. Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Ikuti langkah berikut untuk membuat API menggunakan Codeigniter.

Saya sarankan Anda menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.

 <img width="960" alt="17" src="https://user-images.githubusercontent.com/62320636/79105736-708e5380-7d9b-11ea-9a32-64e9bafa3120.PNG">
<img width="960" alt="18" src="https://user-images.githubusercontent.com/62320636/79105732-6ec49000-7d9b-11ea-9fd8-e9cb6893b44a.PNG">


b.Pastikan isi folder rest-api adalah seperti berikut ini:

![image](https://user-images.githubusercontent.com/62320636/79105780-869c1400-7d9b-11ea-9320-73f2820b0978.png)

18.Mengatur Koneksi HTTP Angular

Sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.
Perhatikan Langkah-langkah berikut ini:

a. kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:

![image](https://user-images.githubusercontent.com/62320636/79105794-8d2a8b80-7d9b-11ea-9ede-6cea15414d87.png)

b.Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.

 <img width="676" alt="19" src="https://user-images.githubusercontent.com/62320636/79105853-aa5f5a00-7d9b-11ea-8bb6-78f713486764.PNG">

c.Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts. dan Selanjutnya adalah membuat fungsi pada api.service.ts

![image](https://user-images.githubusercontent.com/62320636/79105883-b77c4900-7d9b-11ea-93a3-779a1969e3ca.png)

d.Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.

![image](https://user-images.githubusercontent.com/62320636/79105900-be0ac080-7d9b-11ea-80ba-90d5fa9ce2f5.png)

 
e.Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData().Gambar dibawah ini menunukkan bahwa permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan yang diharapkan.
 
<img width="960" alt="20" src="https://user-images.githubusercontent.com/62320636/79105926-c531ce80-7d9b-11ea-982f-796b40ec7ea1.PNG">

19.Menampilkan Data Server

<img width="960" alt="21" src="https://user-images.githubusercontent.com/62320636/79105946-ccf17300-7d9b-11ea-8699-01be2e667c33.PNG">

Pada tahap ini kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular. Ikuti langkah berikut.

a.Menyediakan Data pada API

Kita kembali pada aplikasi API Codeigniter. Skenario pada penyediaan data ini adalah sebagai berikut:
Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.

<img width="957" alt="22" src="https://user-images.githubusercontent.com/62320636/79105966-d4188100-7d9b-11ea-88a6-2c33c2009532.PNG">

 
b.Buatlah data sample dengan mengeksekusi kode sql berikut ini:

<img width="960" alt="23" src="https://user-images.githubusercontent.com/62320636/79105988-dbd82580-7d9b-11ea-85ec-ecc5a038e2a8.PNG">

c.Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
 
<img width="960" alt="24" src="https://user-images.githubusercontent.com/62320636/79106139-1d68d080-7d9c-11ea-8302-34231c5673e1.PNG">

d.Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

<img width="960" alt="25" src="https://user-images.githubusercontent.com/62320636/79106167-28bbfc00-7d9c-11ea-813d-a6c91fc9d385.PNG">
 
Kode diatas merupakan contoh API yang siap kita gunakan. Nama fungsi setelah tanda underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/rest-api/index.php/api/data dengan metode GET. Segmen api merupakan nama file pada controller (Api.php) dan segmen data adalah nama fungsi pada class Api.

20.Menampilkan Data pada Aplikasi Angular
Pada tahap ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Ikuti langkah berikut:

a.update file api.service.ts sehingga menjadi seperti kode berikut:

![image](https://user-images.githubusercontent.com/62320636/79106042-f1e5e600-7d9b-11ea-8e5e-700476dfc551.png)

b.Update file app.component.ts.

![image](https://user-images.githubusercontent.com/62320636/79106056-f7dbc700-7d9b-11ea-925d-b6efa2e1c798.png)

 
c.jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.

<img width="960" alt="27" src="https://user-images.githubusercontent.com/62320636/79106080-01fdc580-7d9c-11ea-8c20-105463077933.PNG">

d.update file app.component.html sehingga seperti pada kode berikut:

![image](https://user-images.githubusercontent.com/62320636/79106211-40938000-7d9c-11ea-83e7-a1758a9112fe.png)

Kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server.

e.hasil dari  contoh tampilan data yang berhasil diambil dari server. 

<img width="959" alt="28" src="https://user-images.githubusercontent.com/62320636/79106278-64ef5c80-7d9c-11ea-8165-c83afce41377.PNG">


21.Menambahkan Data Baru
Sekarang kita akan memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database. 

![image](https://user-images.githubusercontent.com/62320636/79106299-6de02e00-7d9c-11ea-91e2-6e76fc7ecce5.png)

Perhatikan langkah-langkah berikut:

a. buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:
![image](https://user-images.githubusercontent.com/62320636/79106316-759fd280-7d9c-11ea-85fa-9ff87600bb36.png)

 
b.buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:

![image](https://user-images.githubusercontent.com/62320636/79106327-7b95b380-7d9c-11ea-9123-a4a63f1e25f7.png)

c.buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:
 
![image](https://user-images.githubusercontent.com/62320636/79106342-83555800-7d9c-11ea-9795-d017ab81d97c.png)

d.tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:

![image](https://user-images.githubusercontent.com/62320636/79106355-881a0c00-7d9c-11ea-90bd-e587a8e2dfd0.png)

22.Membuat List Daftar Alamat Otomatis Diperbarui

Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(trueUntuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:

![image](https://user-images.githubusercontent.com/62320636/79106372-90724700-7d9c-11ea-8b7e-4d7d875ed93e.png)

23.Menampilkan Data

Tahap ini kita akan menampilkan detail data yang tersimpan. Pada tahap sebelumnya kita sudah membuat dialog untuk menampilkan data. Kita akan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya. 
Ikuti langkah berikut:

a.sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.
 
![image](https://user-images.githubusercontent.com/62320636/79106385-99631880-7d9c-11ea-9f92-b3b9c552a5ff.png)

b.buka file app.component.ts dan sesuaikan kode dengan kode berikut:

![image](https://user-images.githubusercontent.com/62320636/79106396-9f58f980-7d9c-11ea-80fd-8616f971cf7a.png)

 
c.buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:

![image](https://user-images.githubusercontent.com/62320636/79106405-a3851700-7d9c-11ea-95ac-017efebf0957.png)

 
d.buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:

![image](https://user-images.githubusercontent.com/62320636/79106421-ab44bb80-7d9c-11ea-935e-ca75e9c8bfc8.png)

24.Memperbarui Data

Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. 
Lakukan langkah berikut:

a. buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).

![image](https://user-images.githubusercontent.com/62320636/79106430-b0a20600-7d9c-11ea-9b44-73fbc95c13f7.png)

 
b.sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:

![image](https://user-images.githubusercontent.com/62320636/79106440-b5ff5080-7d9c-11ea-8bd3-b99e74ab4148.png)

 
c.sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:

![image](https://user-images.githubusercontent.com/62320636/79106446-ba2b6e00-7d9c-11ea-9bb5-6f5d02cc5e03.png)

 
d.Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:

![image](https://user-images.githubusercontent.com/62320636/79106452-bef02200-7d9c-11ea-98c5-35325bf88abc.png)

 
25.Menghapus Data

Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:

a.Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi

![image](https://user-images.githubusercontent.com/62320636/79106464-c44d6c80-7d9c-11ea-9b18-11ec77ba8900.png)

 
b.Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.

![image](https://user-images.githubusercontent.com/62320636/79106474-c9aab700-7d9c-11ea-9263-b4b08d9cfe82.png)

 
26.Mendistribusikan Aplikasi ke Website

Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:

a.Perintah tersebut akan menciptakan folder dist pada proyek Angular. 

<img width="676" alt="finish" src="https://user-images.githubusercontent.com/62320636/79106518-e21ad180-7d9c-11ea-9829-834fc312eccc.PNG">

b.File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat.  

![image](https://user-images.githubusercontent.com/62320636/79106536-ea730c80-7d9c-11ea-98b1-3546ca2a488b.png)

c.Akses melalui browser dengan alamat localhost/buku-alamat.

![image](https://user-images.githubusercontent.com/62320636/79106546-f19a1a80-7d9c-11ea-8f10-2f77c1999553.png)

 
Catatan:

1.Harus sangat teliti
 
2.Error yang sering terjadi adalah typo dan lupa memberi ; 

3.Error kurang , dan 2 fungsi tidak bisa dijadikan 1 

<img width="960" alt="error" src="https://user-images.githubusercontent.com/62320636/79106582-fa8aec00-7d9c-11ea-9144-34ab50dfd6f6.PNG">

4.Error ini karna variabel data belum dibuat 

<img width="855" alt="wee error" src="https://user-images.githubusercontent.com/62320636/79106601-024a9080-7d9d-11ea-9759-c60688037420.PNG">

5.Jangan lupa untuk save dan ng serve ulang 

6.Hidupin juga XAMPP nya.


