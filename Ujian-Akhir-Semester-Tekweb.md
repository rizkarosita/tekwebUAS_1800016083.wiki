## Membuat Front End (Angular)

1. Membuat project terlebih dahulu dan diberi nama **uas**

   ![image](https://user-images.githubusercontent.com/62317649/88506588-75061180-d004-11ea-8356-0fe6869ffc91.png)

   a) Kemudian buat compononent login dan aplikasi dengan menggunakan perintah **ng g c login** dan **ng g c aplikasi**

      ![1](https://user-images.githubusercontent.com/62317649/88506722-c6ae9c00-d004-11ea-8d57-4faea7b8ecc8.PNG)

      ![2](https://user-images.githubusercontent.com/62317649/88506776-eb0a7880-d004-11ea-88b0-bbd35b06a2e3.PNG)

2. Lalu kita menginstall material design dengan 

   a) Menggunakan perintah **ng add @angular/material**

     ![3](https://user-images.githubusercontent.com/62317649/88506850-1f7e3480-d005-11ea-8ea0-391baf18b2cc.PNG)

   b) Lalu buat folder dengan nama Material di app, dan namai file tersebut dengan material.ts isikan code seperti di bawah ini

      ![image](https://user-images.githubusercontent.com/62317649/88506914-4f2d3c80-d005-11ea-9726-8ce46a427415.png)

      ![image](https://user-images.githubusercontent.com/62317649/88506941-5c4a2b80-d005-11ea-9a34-d1e54096ab86.png)

   c) Buka file *app.module.ts* dan tambahkan module design seperti di bawah ini

     ![image](https://user-images.githubusercontent.com/62317649/88507591-f1015900-d006-11ea-9fcb-0cc6bb6c4c47.png)

3. Jika sudah kita mengatur routing uka file **app-routing.module.ts** dan import component login dan aplikasi seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88507101-d7abdd00-d005-11ea-87e8-fafd20dc1831.png)

4. Selanjutnya memuat halaman UI

Bagian Login

   a) Buka file app.component.html dan isikan code seperti di bawah ini

      ![image](https://user-images.githubusercontent.com/62317649/88507387-805a3c80-d006-11ea-9ba5-b84372b8d3a8.png)


   b) Lalu buka file login.component.html dan isikan code seperti di bawah ini

      ![image](https://user-images.githubusercontent.com/62317649/88507465-ab449080-d006-11ea-90f8-1885e3cebeb3.png)

   c) Buka file login.component.css dan isikan code seperti di bawah ini

      ![image](https://user-images.githubusercontent.com/62317649/88507541-d929d500-d006-11ea-916d-16819a48bb68.png)

   d) Lanjut kita buka file login.component.ts dan isikan code seperti di bawah ini

      ![image](https://user-images.githubusercontent.com/62317649/88507702-3160d700-d007-11ea-8376-cc4d56c273b0.png)

   Tampilan akan menjadi seperti dibawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88507839-86045200-d007-11ea-9feb-d753766a2c27.png)

Bagian Aplikasi

   a) Buka file aplikasi.component.html dan isikan code seperti di bawah ini

      ![image](https://user-images.githubusercontent.com/62317649/88507987-dda2bd80-d007-11ea-9655-1025b2d943fd.png)

   b) Tambahkan css pada file aplikasi.component.css

      ![image](https://user-images.githubusercontent.com/62317649/88508055-104cb600-d008-11ea-8144-32f23726b7a2.png)

   Maka tampilan akan menjadi seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88508267-923cdf00-d008-11ea-80e9-cd39bb71d737.png)

5. Memuat dialog untuk menambahkan data

   a) Membuat component baru di cmd dengan menuliskan perintah **ng g c tambah-pengunjung**

      ![4](https://user-images.githubusercontent.com/62317649/88508534-34f55d80-d009-11ea-8e6f-9c43c326e3c8.PNG)

   b) Buka file tambah-pengunjung.component.html dan isikan code seperti di bawah ini

      ![image](https://user-images.githubusercontent.com/62317649/88508662-974e5e00-d009-11ea-9c74-bfba792d7fe4.png)

   c) Lalu buka app.module.ts dan tambahkan entryComponents seperti di bawah ini

      ![image](https://user-images.githubusercontent.com/62317649/88508791-d54b8200-d009-11ea-999b-80e47542560b.png)

   d) Buka file aplikasi.component.ts dan tambahkan beberapa code seperti berikut

      ![image](https://user-images.githubusercontent.com/62317649/88509210-c913f480-d00a-11ea-937a-03f8b45fdbfc.png)

   Maka tampilan akan menjadi seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88509800-0927a700-d00c-11ea-9fd3-a395b6d7f9ed.png)

## Membuat Back End

1. Kita siapkan terlebih dahulu databasenya. Namai database *tamu* dan membuat tabel dengan nama *aplikasi* dan isikan seperti di bawah ini

  ![image](https://user-images.githubusercontent.com/62317649/88511225-b13e6f80-d00e-11ea-9ccb-647cd13ed2a3.png)

2. Karena saya sudah download CodeIgniter, maka saya ekstrak dan namai folder tersebut dengan nama restapi

   ![image](https://user-images.githubusercontent.com/62317649/88471017-c1cae900-cf2d-11ea-969e-47e0dfacef0e.png)

3. Lalu kita atur terlebih dahulu koneksi ke databasenya, pada file app/config/database.php. Pada database sesuaikan dengan nama database yang kalian buat masing-masing

   ![image](https://user-images.githubusercontent.com/62317649/88471036-1f5f3580-cf2e-11ea-86df-27e51d58c742.png)

4. Kemudian rename file env menjadi .env dan ubah pada bagian *production* menjadi *development* agar mengetahui error di bagian mana

   ![image](https://user-images.githubusercontent.com/62317649/88471056-71a05680-cf2e-11ea-8ea9-c9b7e15369f1.png)

5. Kemudian kita membuat file model dengan nama *aplikasiModel.php* pada folder app/Models seperti di bawah ini sesuaikan dengan isi tabel masing-masing ya teman-teman

   ![image](https://user-images.githubusercontent.com/62317649/88511951-f1522200-d00f-11ea-8a1c-c6f4443e10bc.png)

6. Lalu kita membuat file Controller dengan nama file *aplikasi.php*

   ![image](https://user-images.githubusercontent.com/62317649/88512179-4d1cab00-d010-11ea-91ed-4d82634f311a.png)

   ![image](https://user-images.githubusercontent.com/62317649/88514474-5dcf2000-d014-11ea-8bf7-79782896fe89.png)

   ![image](https://user-images.githubusercontent.com/62317649/88512239-73424b00-d010-11ea-9d57-f9c5ffe80960.png)
7. Jika sudah kita mengkonfigurasi Routes.php menjadi seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88471165-fb045880-cf2f-11ea-907f-845f8bae1c24.png)

   Menjadi

   ![image](https://user-images.githubusercontent.com/62317649/88512349-a1c02600-d010-11ea-863f-c2c0afbae739.png)

8. Jika sudah kita lakukan testing melalui POSTMAN

    a) Bagian ini menampilkan seluruh isi database dengan menggunakan GET

      ![image](https://user-images.githubusercontent.com/62317649/88513846-4479a400-d013-11ea-89b2-8b2ba58e82a7.png)

    b) Bagian ini menampilkan data dari database sesuai id yang dipilih dengan method GET menunjuk pada id

       ![image](https://user-images.githubusercontent.com/62317649/88514064-a1755a00-d013-11ea-89ec-1929929928f5.png)

    c) Bagian ini menampilkan data setelah di tambah dengan method POST

       ![image](https://user-images.githubusercontent.com/62317649/88514278-fb761f80-d013-11ea-872d-42a78d051efc.png)

       Kemudian di cek dalam database

       ![image](https://user-images.githubusercontent.com/62317649/88514326-13e63a00-d014-11ea-9aa4-88453e2385e2.png)

    d) Bagian ini menampilkan data setelah di update dengan method PUT

       ![image](https://user-images.githubusercontent.com/62317649/88514552-7fc8a280-d014-11ea-916c-170b4e3ba11a.png)

       Kemudian di cek dalam database

      ![image](https://user-images.githubusercontent.com/62317649/88514594-92db7280-d014-11ea-8818-a4ae5afec67c.png)

    e) Bagian ini menampilkan data setelah di hapus dengan method DELETE

       ![image](https://user-images.githubusercontent.com/62317649/88514657-aedf1400-d014-11ea-9e29-e249cfe58cc7.png)

       Kemudian di cek dalam database

       ![image](https://user-images.githubusercontent.com/62317649/88514709-c0282080-d014-11ea-9ea3-2adea68a0fba.png)

## Menghubungkan angular dan CodeIgniter

1. Pastikan folder restapi di dalam xampp/htdcos

   ![image](https://user-images.githubusercontent.com/62317649/88514912-1006e780-d015-11ea-818a-0e9d1402e881.png)

2. Buka app.module.ts dan tambahkan beberapa code seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88515302-b3f09300-d015-11ea-883a-bce800f159b4.png)

3. Lalu buat api service di angular dengan perintah **ng g service api**

   ![1](https://user-images.githubusercontent.com/62317649/88517248-c4eed380-d018-11ea-8457-56385d06c31b.PNG)

4. Jika sudah maka isikan code seperti di bawah ini pada file api.service.ts

   ![image](https://user-images.githubusercontent.com/62317649/88517809-a0472b80-d019-11ea-82bf-268366941fb6.png)

5. Selanjutnya buka aplikasi.component.ts dan tambahkan beberapa code

   ![image](https://user-images.githubusercontent.com/62317649/88518343-84905500-d01a-11ea-803a-1bb1cca23ed9.png)
