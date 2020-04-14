Pada praktikum kali ini akan membuat aplikasi buku alamat yang memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data. Adapun yang kita butuhkan adalah Angular dan NodeJS.

Adapun langkah - langkah pembuatan antara lain sebagai berikut : 
1. Pertama Install NodeJS dan Angular terlebih dahulu.
2. Membuat project baru pada Angular , hal ini dapat dilakukan melalui cmd(command line). yaitu dengan memasukkan perintah 
   ng new buku-alamat, kemudian akan muncul output dialog would you like to add Angular Routing ? (y/N). kemudian ketikkan 
   Y  untuk membuat Angular routing yang berfungsi untuk mengatur navigasi halaman. jika project berhasil dibuat akan 
   muncul seperti contoh dibawah ini : 
   ![buat folder](https://user-images.githubusercontent.com/62318181/79000172-57f12400-7b76-11ea-8573-1e2c23ee333b.JPG)

3. Kemudian kita masuk ke folder /project yang kita buat dengan perintah cd buku-alamat, lalu setelah berhasil masuk kita 
   masukkan perintah ng serve seperti gambar di bawah ini: 
   ![ng serve buku alamat](https://user-images.githubusercontent.com/62318181/79000894-ad7a0080-7b77-11ea-9401-ec322978cd1a.JPG)
  jika perintah berhasil dibuat seperti gambar diatas,kemudian kita buka browser dan arahkan ke alamat localhost:4200. 
  yang Artinya dimana sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.

4. Setelah itu sebelum kita melanjutkan llebih jauh dalam pembuatan aplikasi alangkah lebih baik kita memahami struktur 
   file pada Angular. seperti gambar dibawah ini : 
   ![1a](https://user-images.githubusercontent.com/62318181/79001215-46108080-7b78-11ea-975a-bdb9a6c2d4c9.JPG)

5. Pada Project kali ini kita akan menggunakan Material Desain sebagai Framework UI, Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:
   ![install material](https://user-images.githubusercontent.com/62318181/79002072-e3b87f80-7b79-11ea-8471-284f90c1c17b.JPG)

6. Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:
      * Memasukkan modul komponen Material Desain kedalam modul app.module.ts Buka file app.module.ts dan import modul 
material desain seperti pada kode program berikut:
        ![1](https://user-images.githubusercontent.com/62318181/79002331-6e00e380-7b7a-11ea-8768-d4b74c8956f1.JPG)

      * Modul Toolbar sudah dimasukkan pada tahap pertama. Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:
        ![2](https://user-images.githubusercontent.com/62318181/79002454-bb7d5080-7b7a-11ea-89a7-0590b09ec7cb.JPG)

7. Tambahkan CSS pada file app.component.css dengan kode seperti gambar dibawah ini : 
   ![3](https://user-images.githubusercontent.com/62318181/79002660-2038ab00-7b7b-11ea-8fa7-7f1f00353786.JPG)

8. Tambahkan modul komponen Button pada app.module.ts
   ![4](https://user-images.githubusercontent.com/62318181/79002743-4fe7b300-7b7b-11ea-96e5-a17f36b61184.JPG)

9. Tambahkan button pada app.component.html didalam Toolbar
   ![6 (2)](https://user-images.githubusercontent.com/62318181/79002895-a654f180-7b7b-11ea-8423-7223642c903b.JPG)

10. Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
    ![5](https://user-images.githubusercontent.com/62318181/79003031-eddb7d80-7b7b-11ea-8e0f-845f4e413633.JPG)

11. Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu kita perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat. Contohnya seperti gambar dibawah ini : 
    ![6](https://user-images.githubusercontent.com/62318181/79037356-4ea99b00-7bfa-11ea-88e4-b6fbcf4fe46c.JPG)

12. Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
    ![7](https://user-images.githubusercontent.com/62318181/79037378-8f091900-7bfa-11ea-8c8e-24c59137f8c7.JPG)

13. Membuat List menu
    List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. Untuk lebih detail, lihat referensi pada https://material.angular.io/components/menu/examples. Pada tahap sebelumnya sudah memasukkan MatListModule kedalam app.module.ts. Maka untuk menambahkan menu pada list, kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. 
    Aadapun cara menambahkan matmenu adalah sebagai berikut : 
     * Tambahkan kode import matmenu pada app.module.ts seperti gambar dibawah ini : 
       ![8b](https://user-images.githubusercontent.com/62318181/79037525-160ac100-7bfc-11ea-8fb0-78d9d26d783d.JPG)

     * Kemudian tambahkan Kode yang saya tandai pada gambar dibawah ini , pada app.component.html.
       ![9](https://user-images.githubusercontent.com/62318181/79037561-7994ee80-7bfc-11ea-81a1-85b8b8a42a37.JPG)

14. Membuat Dialog Penambahan Alamat, Untuk menambahkan dialog dapat dilakukan dengan cara berikut ini :
 
     * Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts, adapun contohnya seperti gambar dibawah 
       ini : 
       ![10](https://user-images.githubusercontent.com/62318181/79037660-50c12900-7bfd-11ea-8dba-a8f3dd48787f.JPG)

     * Kemudian , untuk membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah seperti 
       gambar berikut.
       ![ng generate tambah alamat](https://user-images.githubusercontent.com/62318181/79037703-b01f3900-7bfd-11ea-905b-75b540ba1fc5.JPG)

       Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode 
       baru tersebut sepert kode yang saya tendai pada gambar berikut:
      ![11b](https://user-images.githubusercontent.com/62318181/79037755-10ae7600-7bfe-11ea-80b7-1ff5408c7c17.JPG)

     * Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah 
       kode HTML berikut:
       ![11c](https://user-images.githubusercontent.com/62318181/79037869-f45f0900-7bfe-11ea-8103-6f5f019dafc1.JPG)

     * Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts. Seperti 
       gambar berikut : 
       ![11d](https://user-images.githubusercontent.com/62318181/79037891-3be59500-7bff-11ea-869d-4979ce3c6b65.JPG)
        
     * Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.
       ![11e](https://user-images.githubusercontent.com/62318181/79037921-75b69b80-7bff-11ea-97fc-2ec6ffe1523b.JPG)

15. Membuat Dialog Detail Alamat , untuk membuat dialog detail alamat dapat dibuat dengan cara berikut : 
     * Pertama masuk ke terminal lalu memasukkan perintah**__ ng generate component detail-alamat__**, seperti gambar dibawah ini: 
    ![ng generate detail alamat](https://user-images.githubusercontent.com/62318181/79065603-efbc5280-7cdb-11ea-8302-70a304053c5a.JPG)

     * Kemudian tambahkan kode HTML berikut ini pada detail-alamat.component.html seperti pada gambar berikut :
       ![12](https://user-images.githubusercontent.com/62318181/79065627-14182f00-7cdc-11ea-85e1-125f4857bd8c.JPG)

     * Setelah itu tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts seperti gambar berikuut : 
       ![14 (2)](https://user-images.githubusercontent.com/62318181/79065754-d7006c80-7cdc-11ea-8378-7ab7a91da75d.JPG)

     * Lalu tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog, seperti gambar berikut : 
       ![12b](https://user-images.githubusercontent.com/62318181/79065796-424a3e80-7cdd-11ea-9a3a-5157d3844ff0.JPG)

     * Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu yang ada pada app.component.html , seperti gambar berikut : 
       ![12c](https://user-images.githubusercontent.com/62318181/79065836-905f4200-7cdd-11ea-8451-df47749f359f.JPG)

16. Membuat Dialog Konfirmasi Hapus Data, membuat dialog ini dapat dilakukan dengan cara berikut ini : 
     * Pertama, membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.
        ![ng dialog konfirmasi](https://user-images.githubusercontent.com/62318181/79065921-1d0a0000-7cde-11ea-856c-ea56ee00e017.JPG)

     * Setelah itu, Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts seperti gambar berikut : 
       ![14](https://user-images.githubusercontent.com/62318181/79065989-93a6fd80-7cde-11ea-98f4-20fd8ed6b86d.JPG)

     * Lalu, import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog. Seperti gambar berikut : 
       ![13](https://user-images.githubusercontent.com/62318181/79066050-04e6b080-7cdf-11ea-84f4-b4bcc526b122.JPG)

     * Kemudian, tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html seperti gambar berikut : 
       ![13b](https://user-images.githubusercontent.com/62318181/79066103-57c06800-7cdf-11ea-87e4-34be0da7f9f3.JPG)

     * Lanjut dengan menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!. Seperti gambar berikut : 
       ![13c](https://user-images.githubusercontent.com/62318181/79066165-e6cd8000-7cdf-11ea-9105-b84b4de1c97a.JPG) 

17. Membuat API menggunakan Codeigniter, untuk membuat API menggunakan Condeigniter dapat dilakukan dengan beberapa cara berikut ini : 
     * Pertama, seperti yang ada modul Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3 .
     * Kemudian, Ekstraks file aplikasi dan pindahkan pada folder htdocs pada XAMPP. lalu ubah nama folder menjadi rest-api. Seperti gambar berikut : 
      ![htdocs](https://user-images.githubusercontent.com/62318181/79117889-88bf9c00-7db6-11ea-8479-23787a114149.JPG)
      lalu pastikan isi file seperti dibawah ini : 
      ![rest-api](https://user-images.githubusercontent.com/62318181/79117894-8eb57d00-7db6-11ea-9bc7-4631d0894993.JPG)

18. Mengatur Koneksi HTTP Angular, dapat dilakukan dengan cara berikut ini : 
     * Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts seperti  pada gambar berikut:
       ![14](https://user-images.githubusercontent.com/62318181/79118427-1e0f6000-7db8-11ea-86a4-6dd71637dbf2.JPG)

     * Berikutnya adalah membuat api.service.ts dengan menjalankan perintah ng g service api pada terminal.Perintah akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Adapun dapat dilihat pada gambar berikut : 
       ![ng service api](https://user-images.githubusercontent.com/62318181/79118655-ad1c7800-7db8-11ea-94a1-6e9a10ff1251.JPG)

     * Kemudian update kode pada file api.service.ts seperti gambar berikut : 
       ![15](https://user-images.githubusercontent.com/62318181/79118942-5d8a7c00-7db9-11ea-8cd7-7dfd2a418c10.JPG)

     * Selanjutnya adalah membuat fungsi pada api.service.ts seperti gambar berikut :
       ![15b](https://user-images.githubusercontent.com/62318181/79118799-097f9780-7db9-11ea-8c1a-ea44db2525ce.JPG)

     * Setelah itu, memanggil data pada server melalui komponen app.component.ts seperti gambar berikut : 
       ![15c](https://user-images.githubusercontent.com/62318181/79119084-b1956080-7db9-11ea-84ea-d122f74aadb3.JPG)

     * Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:
       ![tampilan stts oke](https://user-images.githubusercontent.com/62318181/79119199-f7522900-7db9-11ea-9d25-ae3b37cf7f6b.JPG)

19. Menampilkan Data Server, Kali ini kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular. Namun sebelum itu kita harus meyediakan data pada API, hal itu dapat dilakukan dengan mengikuti langkah berikut :
     * Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Lalu buatlah database baru dengan nama buku_alamat. Seperti gambar berikut ini : 
       ![struktur tabel](https://user-images.githubusercontent.com/62318181/79119760-52d0e680-7dbb-11ea-9e24-ec1aa6a33a5d.JPG)

     * Buatlah data sample dengan mengeksekusi kode sql berikut ini: INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');
       ![insertbd](https://user-images.githubusercontent.com/62318181/79119864-90357400-7dbb-11ea-9327-2469a45009e8.JPG)

     * Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama. seperti gambar berikut : 
        ![16](https://user-images.githubusercontent.com/62318181/79120001-ee625700-7dbb-11ea-8210-3522da86b906.JPG)

     * Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
       ![16b](https://user-images.githubusercontent.com/62318181/79120095-33868900-7dbc-11ea-9a2b-170f2dfebda6.JPG)

20. Menampilkan Data pada Aplikasi Angular, kali ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Ikuti langkah berikut:
     * Pertama, update file api.service.ts sehingga menjadi seperti gambar berikut:
       ![18](https://user-images.githubusercontent.com/62318181/79120515-46e62400-7dbd-11ea-9dcd-c9c7b0b623b4.JPG)
 
     * kedua, Update file app.component.ts lalu jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.seperti gambar berikut : 
       ![15c](https://user-images.githubusercontent.com/62318181/79120617-84e34800-7dbd-11ea-9667-40606cc1467d.JPG)

     * Ketiga, update file app.component.html sehingga seperti pada gambar berikut:
       ![17](https://user-images.githubusercontent.com/62318181/79120782-ee635680-7dbd-11ea-953d-c81d86f916c3.JPG)

     * hasilnya :
       ![tampilan17](https://user-images.githubusercontent.com/62318181/79120842-1652ba00-7dbe-11ea-9659-6e41125fd4b0.JPG)
 
21. Menambahkan Data Baru, hal in dapat dilakukan dengan langkah berikut :
     * Pertama, buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:  
       ![18](https://user-images.githubusercontent.com/62318181/79121078-a8f35900-7dbe-11ea-9189-be62ef6980fa.JPG)
     
     * Kedua, buka file tambah-alamat.component.ts. Sesuaikan kode terhadap seperti gambar berikut:
       ![18b](https://user-images.githubusercontent.com/62318181/79121142-cde7cc00-7dbe-11ea-9413-44529dbbae76.JPG)
  
     * Ketiga, buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:   
       ![18c](https://user-images.githubusercontent.com/62318181/79121264-1901df00-7dbf-11ea-92bf-8c72dd752524.JPG)

     * Keempat, tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan gambar berikut:
       ![18c](https://user-images.githubusercontent.com/62318181/79121264-1901df00-7dbf-11ea-92bf-8c72dd752524.JPG)

22. Membuat List Daftar Alamat Otomatis Diperbarui, Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti gambar dibawah ini:
    ![18e](https://user-images.githubusercontent.com/62318181/79121607-e1dffd80-7dbf-11ea-94ef-25893f0aa6db.JPG)
  
23. Menampilkan Data, Kita akan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya. Ikuti langkah berikut:
     * Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.
       ![a](https://user-images.githubusercontent.com/62318181/79121782-55820a80-7dc0-11ea-8c39-eec4170695c8.JPG)
     * Kedua, buka file app.component.ts dan sesuaikan kode dengan kode berikut:
       ![c](https://user-images.githubusercontent.com/62318181/79229114-b545e780-7e8c-11ea-8e27-e7df16f6c7f4.JPG)   
     * Ketiga, buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:
       ![c1](https://user-images.githubusercontent.com/62318181/79229582-76fcf800-7e8d-11ea-9974-0a4525cb3b60.JPG)
     * Keempat, buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:
       ![c2](https://user-images.githubusercontent.com/62318181/79229720-b3c8ef00-7e8d-11ea-9ecd-e6a6fb8e9729.JPG)

24. Memperbarui Data, Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut:
    * Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
      ![c3](https://user-images.githubusercontent.com/62318181/79230258-803a9480-7e8e-11ea-90b1-8c2dcf617213.JPG)
    * Kedua, sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:
      ![c4](https://user-images.githubusercontent.com/62318181/79230421-c2fc6c80-7e8e-11ea-8251-7f13a09a1bae.JPG)
    * Ketiga, sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:
      ![c5](https://user-images.githubusercontent.com/62318181/79230610-11aa0680-7e8f-11ea-8aa7-6ff3abee35a6.JPG)

25. Menghapus Data, Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:
    ![c6](https://user-images.githubusercontent.com/62318181/79230864-6f3e5300-7e8f-11ea-9371-1bda7357eef8.JPG)
    Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
    ![c7](https://user-images.githubusercontent.com/62318181/79231074-b88ea280-7e8f-11ea-8134-920abcc3fe73.JPG)

26. Mendistribusikan Aplikasi ke Website
Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah ng build --base-href ./, seperti pada gambar berikut ini:
   ![ng build](https://user-images.githubusercontent.com/62318181/79231396-2e930980-7e90-11ea-8f0a-91ffab6f0ed5.JPG)
   Perintah tersebut akan menciptakan folder dist pada proyek Angular.
   ![c8](https://user-images.githubusercontent.com/62318181/79231599-86317500-7e90-11ea-9c99-687645307e66.JPG)

Hasil :
  ![hasil](https://user-images.githubusercontent.com/62318181/79231958-12439c80-7e91-11ea-86ba-82c55e3d424d.JPG)
![hasil (2)](https://user-images.githubusercontent.com/62318181/79231965-140d6000-7e91-11ea-8c43-dcbae4d20aea.JPG)


        
