Dokumentasi pengembangan web app Angular 9 + CodeIgniter 3. Halaman yang akan dibuat adalah login dan data user, jadi user akan login terlebih dahulu dengan username dan password yang sudah ditentukan kemudian baru bisa masuk dan mengakses crud data user.

## Bagian 1: front-end Angular
Pembuatan front end dimulai mulai dari membuat beberapa halaman/component pada angular kemudian membuat tampilan atau UI desainnya.
1. Membuat Aplikasi Angular <br>
Tahap pertama mambuat aplikasi angular melalui terminal dengan menjalankan perintah `ng new <nama proyek>`, seperti gambar berikut <br>
![1](https://user-images.githubusercontent.com/62321779/88587384-12eaf200-d080-11ea-98cf-4375cb012ec6.PNG) <br> Kemudian membuat komponen login dan data user dengan perintah berikut `ng g c login` dan `ng g c user`, maka akan tercipta 2 buah folder login dan user <br> ![image](https://user-images.githubusercontent.com/62321779/88588027-159a1700-d081-11ea-954a-1bcdbc9b748d.png) <br> ![image](https://user-images.githubusercontent.com/62321779/88588077-2a76aa80-d081-11ea-8fdd-91a8d7ba6a12.png)

2. Memasang Material Design <br>
Membuat tammpilan dari aplikasi dengan menggunakan material desain dari google. Jalankan perintah berikut untuk memasang Material Design `ng add @angular/material` <br> ![2](https://user-images.githubusercontent.com/62321779/88588476-d15b4680-d081-11ea-8a78-7bd7c5e39779.png) <br> Karena kita menggunakan beberapa modul dalam aplikasi ini, maka kita perlu membuat file khusus untuk memasang material desain yang nantinya dapat di masukkan kedalam modul-modul yang kita buat. Tujuannya adalah agar kita tidak menyusipkan perintah import yang terlalu banyak dan berulang-ulang. <br> Buatlah folder baru dengan nama `material-design` yang didalamnya terdapat file `material.ts` <br> ![image](https://user-images.githubusercontent.com/62321779/88588880-70803e00-d082-11ea-9125-a2d8f4b75885.png) <br> file `material.ts` tersebut akan memuat seluruh import modul kemudian mengeksportnya sebagai constanta material design. Kode pada `material.ts` akan seperti gambar berikut <br> ![3](https://user-images.githubusercontent.com/62321779/88589193-f308fd80-d082-11ea-8798-abc6e2cf5c69.png) <br> Kemudian import modul material design yang telah dibuat kedalam `app.module.ts` <br> ![4](https://user-images.githubusercontent.com/62321779/88589918-14b6b480-d084-11ea-96b4-1d583146e04b.PNG)

3. Mengatur Routing <br> 
Untuk memudahkan navigasi antar halaman maka kita perlu untuk mengatur routingnya. Buka `app-routing.module.ts` secara otomatis `LoginComponent ` dan `UserComponent` akan diimport, kemudian tambahkan objek route di dalam Routes sehingga menjadi seperti ini. <br> ![6](https://user-images.githubusercontent.com/62321779/88590402-db327900-d084-11ea-97b9-c38426c803ca.PNG) <br>
> Ketika path nya kosong misal localhost, maka akan otomatis redirect ke localhost/login.

4. Membuat UI Untuk Halaman Login <br>
Pertama buka `app.component.html` kemudian ubah kodenya seperti gambar berikut <br> ![7](https://user-images.githubusercontent.com/62321779/88590884-a70b8800-d085-11ea-8646-0d80f2aea866.PNG) <br> `<router-outlet>` digunakan gunakan untuk menampung atau menampilkan halaman yang sudah kita routing. <br> Kemudian buka `app.module.ts` kemudian import `FormsModule` seperti gambar berikut <br> ![8](https://user-images.githubusercontent.com/62321779/88591350-6bbd8900-d086-11ea-8990-5327628127a7.PNG)<br> 
Lanjut ke file `login.component.html` dan masukan kode seperti gambar berikut <br> ![10](https://user-images.githubusercontent.com/62321779/88591628-d1aa1080-d086-11ea-86ce-19c66ac8f63f.PNG)<br> Tambahkan css pada `login.component.css` dengan kode sebagai berikut <br> ![9](https://user-images.githubusercontent.com/62321779/88591748-04ec9f80-d087-11ea-8e77-ed22069b5317.PNG) <br>
Untuk mengarahkan ke halaman data user setelah login berhasil buka `login.component.ts` kemudian masukan kode seperti gambar berikut <br> ![11](https://user-images.githubusercontent.com/62321779/88592184-c86d7380-d087-11ea-8b29-1a112ef973ab.PNG) <br>
> login berhasil ketika input username & password adalah "admin" <br> Tampilan login akan seperti gambar berikut <br> ![image](https://user-images.githubusercontent.com/62321779/88592445-3c0f8080-d088-11ea-8643-29dc798ffd80.png)

## Bagian 2:  back-end CodeIgniter 3
API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database.
5. Instalasi CodeIgniter <br>
Framework PHP yang akan kita gunakan untuk membuat API adalah Codeigniter. Codeigniter yang digunakan adalag codeIgniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstrak file aplikasi kedalam folder `htdocs` pada XAMPP kemudian ubah nama folder menjadi `rest-api` <br> ![image](https://user-images.githubusercontent.com/62321779/88603346-d8dd1880-d09e-11ea-90aa-639951298d17.png)

6. Menghubungkan PHP dengan Database <br>
Sebelumnya buat database terlebih dahulu, kali ini database yang digunakan adalah database dengan nama `ci_restapi` dengan tabel bernama `user` dengan kolom id[auto increment], nama, email, alamat, kota, provinsi, kodepos <br> ![image](https://user-images.githubusercontent.com/62321779/88603672-c9aa9a80-d09f-11ea-9736-0dd930600ada.png) <br> Dengan isi tabel sebagai berikut <br> ![image](https://user-images.githubusercontent.com/62321779/88603726-ee067700-d09f-11ea-96d1-b8a06d54569a.png) <br>
Kemudian buka file `database.php` yang berada didalam `application/config/` dan sesuaikan atribut database <br> ![image](https://user-images.githubusercontent.com/62321779/88603949-800e7f80-d0a0-11ea-87d7-600c687ce526.png) <br> Kemudian buka controller `Api.php` kemudian tambahkan kode seperti gambar berikut <br> ![image](https://user-images.githubusercontent.com/62321779/88604077-db407200-d0a0-11ea-8d62-29c4ffbb9295.png)

## Bagian 3: integrasi Angular dan Codeigniter <br>
Setelah sebelumnya kita sudah membuat front end angular untuk tampilan dan backend codeigniter untuk rest apinya. Sekarang kita akan melakukan integrasi atau menggabungkan keduanya sehingga menghasilkan aplikasi data user yang memuat operasi CRUD dengan data yang disimpan pada database. <br>
7. Koneksi ke rest-api <br>
Pastikan bahwa local server telah berjalan, local server yang digunakan kali ini adalah XAMPP. Setelah local server berjalan kemudian buka `app.module.ts` kemudian tambahkan kode seperti gambar berikut <br> ![12](https://user-images.githubusercontent.com/62321779/88604521-c9130380-d0a1-11ea-92a9-660bde598aa4.PNG) <br>
Kemudian buat api service pada angular dengan perintah berikut `ng g service api` <br> ![13](https://user-images.githubusercontent.com/62321779/88604630-08d9eb00-d0a2-11ea-8625-39256c0626c9.PNG)<br> Perintah tersebut akan membuat 2 buah file `api.service.spec.ts` & `api.service.ts`. <br> Buka file `api.service.ts` kemudian modeifikasi kode seperti gambar dibawah ini <br> ![14](https://user-images.githubusercontent.com/62321779/88604777-5d7d6600-d0a2-11ea-8d55-c09bc34dc482.PNG) <br>
> apiUrl merupakan base url dari rest api yang sudah kita buat yang di dalamnya bisa mengakses fungsi CRUD <br>
Kemudian buka `user.component.ts` dan sesuaikan kodenya sebagai berikut <br> ![15](https://user-images.githubusercontent.com/62321779/88605041-04fa9880-d0a3-11ea-86c4-aafbbcb6c9bb.PNG)

8. Menguji Koneksi
Untuk menguji koneksi angular dengan rest api, kita dapat menjalankan peprintah `ng s --o` kemudian masuk kedalam dashboard user dan jalankan inspect dan pada menu `network` kemudian `status` dan seharusnya data sudah berhasil ditampilkan seperti berikut ini. <br> ![16](https://user-images.githubusercontent.com/62321779/88605287-a84bad80-d0a3-11ea-9ff6-89f09c9383c8.PNG)

9. Menampilkan data<br>
Modifikasi `user.component.ts` menjadi seperti gambar dibawah ini <br> ![19](https://user-images.githubusercontent.com/62321779/88627299-4ce6e300-d0d6-11ea-966d-c4764da5e2ef.PNG) <br> Kemudian periksa kembali menu `network` kemudian `data`, jika berhasil maka akan muncul preview sebagai berikut <br> ![20](https://user-images.githubusercontent.com/62321779/88627331-5a9c6880-d0d6-11ea-9bed-acc370a5695c.PNG)

10. Membuat komponen untuk menampilkan data <br>
Untuk membuat user interface data user kita memerlukan componen tambah user, detail user, dan konfirmasi hapus, untuk membuat componen tersebut melalui terminal masukan perintah seperti gabar dibawah ini <br> ![23](https://user-images.githubusercontent.com/62321779/88627804-1bbae280-d0d7-11ea-965c-935176070ac4.PNG) <br>
Langkah selanjutnya mamasukan komponen-komponen tambahan pada `app.module.ts` dengan menambahkan kode `entryComponents:[]` yang didalamnya berisi komponen yang baru saja dibuat. <br> ![image](https://user-images.githubusercontent.com/62321779/88628189-badfda00-d0d7-11ea-8f0e-50725bc2467d.png) <br>
Modifikasi masing-masing komponen menjadi seperti berikut ini <br> `detail-user.component.ts` <br> ![image](https://user-images.githubusercontent.com/62321779/88628449-304baa80-d0d8-11ea-8d0c-c8faf8a2ab4e.png) <br> `tambah-user.component.ts` menjadi seperti berikut <br> ![image](https://user-images.githubusercontent.com/62321779/88628548-5709e100-d0d8-11ea-9b4e-77f0e32174c0.png) <br> `dialog-konfirmasi.component.ts` menjadi <br> ![image](https://user-images.githubusercontent.com/62321779/88628737-946e6e80-d0d8-11ea-9b82-bb00ab8409c0.png)<br>
Tambahkan kode berikut ini pada `user.component.ts` yang akan memanggil komponen-komponen tambahan tersebut.<br> ![24](https://user-images.githubusercontent.com/62321779/88629697-cd5b1300-d0d9-11ea-909f-e42ff095f502.png) <br> Langkah selanjutnya adalah menghubungkannya dengan rest-api dengan memodifikasi `api.service.ts` sebagai berikut <br> ![image](https://user-images.githubusercontent.com/62321779/88629997-2e82e680-d0da-11ea-8a30-ed7ba2e95bf3.png)

11. Membuat UI
Untuk menampilkan komponen-komponen yang telah dibuat sebelumna, kita perlu membuat tampilan utama suer terlebih dahulu. Buka `user.component.html` kemudian masukan kode sebagai berikut <br> ![image](https://user-images.githubusercontent.com/62321779/88630384-b79a1d80-d0da-11ea-81c5-a87642ac9c15.png) <br> untuk memposisikan tampilan halaman utama tambahkan kode berikut pada `user.component.css` <br> ![image](https://user-images.githubusercontent.com/62321779/88630608-0f388900-d0db-11ea-8875-710c7aac7084.png) <br> Setelah halam utama siap tambahkan halaman-halaman pendukung antara lain dialog tambah user, dialog detail user, dialog konfirmasi hapus. untuk menambahkan dialog-dialog tersebut buka masing masing file html pada tiap komponen kemudian tambahkan kode pada masing masing komponen seperti gambar dibawah ini. <br> `tambah-user.component.html` <br> ![image](https://user-images.githubusercontent.com/62321779/88630876-7d7d4b80-d0db-11ea-970f-32aa490ec5db.png) <br> `detail-user.component.html` <br> ![image](https://user-images.githubusercontent.com/62321779/88630980-a30a5500-d0db-11ea-9e71-a07070d5f2df.png) <br> `dialog-konfirmasi.component.html` <br> ![image](https://user-images.githubusercontent.com/62321779/88631449-5e32ee00-d0dc-11ea-9428-5efa0a571a8f.png)

12. Tampilan antarmuka aplikasi data user <br>
Login form <br>
![image](https://user-images.githubusercontent.com/62321779/88631748-db5e6300-d0dc-11ea-8bfc-2b6079ebcca3.png) <br>
CRUD data user <br>
![image](https://user-images.githubusercontent.com/62321779/88631933-25474900-d0dd-11ea-8592-acb569c70212.png) <br>
Dialog tambah user <br>
![image](https://user-images.githubusercontent.com/62321779/88631812-f6c96e00-d0dc-11ea-8ea4-5858561ddbba.png) <br>
Detail user <br>
![image](https://user-images.githubusercontent.com/62321779/88632080-532c8d80-d0dd-11ea-8298-10bb1bcfa3c6.png) <br>
Edit user data <br>
![image](https://user-images.githubusercontent.com/62321779/88632325-a272be00-d0dd-11ea-8e93-071d7368bea8.png) <br>
Dialog konfirmasi <br>
![image](https://user-images.githubusercontent.com/62321779/88632423-bf0ef600-d0dd-11ea-9401-c3b996e286d8.png)

