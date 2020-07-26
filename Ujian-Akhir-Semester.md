Bismillahirrahmanirrahim

**Membuat buku tamu**

#### Memulai angular
1. Membuka cmd terlebih dahulu pada direktori D dengan menuliskan perintah ng new buku-tamu --skip-install. Karena di laptop saya tidak bisa menggunakan perintah ng new buku-tamu, sama seperti dahulu ketika membuat buku-alamat.

   ![image](https://user-images.githubusercontent.com/62317649/88399678-714e7100-cdf1-11ea-8596-79173ab852ff.png)
 
   ![image](https://user-images.githubusercontent.com/62317649/88399742-8b884f00-cdf1-11ea-97ba-164516c9b834.png)

2. Jika sudah tuliskan perintah cd buku-tamu

   ![image](https://user-images.githubusercontent.com/62317649/88399939-cbe7cd00-cdf1-11ea-8748-2a099b8ce50b.png)

3. Kemudian jika sudah masuk dalam folder buku-tamu tuliskan perintah ng serve atau ng s. Jika masih error seperti di bawah ini tandanya ketika penginstallan masih ada file yang belum ke install

   ![image](https://user-images.githubusercontent.com/62317649/88400283-529caa00-cdf2-11ea-8980-ba139a6fd5e3.png)

   Maka yang dilakukan adalah mengcopy file seperti di bawah ini pada project sebelumnya

   ![image](https://user-images.githubusercontent.com/62317649/88402174-f5562800-cdf4-11ea-97bc-fbbac9e15ffb.png)

   Kemudian dicoba kembali untuk menuliskan perintah ng s

   ![image](https://user-images.githubusercontent.com/62317649/88402987-13705800-cdf6-11ea-946d-dbf39c8e002a.png)

4. Jika sudah berhasil, dilanjutkan keluar dengan ctrl+c agar bisa menuliskan perintah selanjutnya.

   ![image](https://user-images.githubusercontent.com/62317649/88403259-84b00b00-cdf6-11ea-8022-0998f8ef9162.png)

### Memasang template
1. Tuliskan perintah ng add @angular/material seperti di bawah ini

   ![a](https://user-images.githubusercontent.com/62317649/88404576-46b3e680-cdf8-11ea-97eb-456da3fed9e0.PNG)

2. Jika sudah berhasil, buka file *app.module.ts* tambahkan code seperti di bawah ini dalam file tersebut

   ![image](https://user-images.githubusercontent.com/62317649/88405696-d27a4280-cdf9-11ea-8461-4614171a0c90.png)

3. Lalu buka file *app.component.html* dan menghapus semua coding yang di bawakan angular diganti dengan code di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88405379-5f70cc00-cdf9-11ea-8c07-87406538bb9c.png)

4. Kemudian kita cek dengan alamat localhost:4200

   ![image](https://user-images.githubusercontent.com/62317649/88406640-276a8880-cdfb-11ea-9177-4a3f5d933212.png)

### Membuat Toolbar
1. Tambahkan css pada file *app.component.css* seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88406845-6dbfe780-cdfb-11ea-9df2-d6ee8712c6db.png)

2. Kemudian tambahkan komponen Button pada *app.module.ts* seperti di bawah ini:

   ![image](https://user-images.githubusercontent.com/62317649/88407274-179f7400-cdfc-11ea-8d65-78d7ac050f44.png)

3. Tambahkan juga button pada *app.component.html* di dalam toolbar seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88407555-76fd8400-cdfc-11ea-98c4-79e041686d51.png)

4. Jika berhasil maka tampilan akan menjadi seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88407672-a57b5f00-cdfc-11ea-851d-3fba995068cc.png)

### Membuat Card Daftar Tamu
1. Selanjutnya masukkan komponen Card, List dan Icon kedalam *app.module.ts*

   ![image](https://user-images.githubusercontent.com/62317649/88408157-5bdf4400-cdfd-11ea-9cae-d9f44a521efe.png)

2. Kemudian tambahkan coding sesuai dengan materi yang sudah diberikan pada *app.component.html* untuk menampilkan gambar dengan nama seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88457828-c2bf3480-ceb3-11ea-8292-efa42550fa1b.png)
   
3. Lalu tambahkan coding CSS pada *app.component.css* untuk membuat tampilan card yang memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan di bawah. Seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88457470-f2b90880-ceb0-11ea-978d-57327d7a36fd.png)

4. Maka tampilan akan menjadi seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88457848-d9fe2200-ceb3-11ea-9663-933a71d51813.png)

### Membuat List Menu

1. Jika sudah kemudian tambahkan code menu pada *app.module.ts*

   ![image](https://user-images.githubusercontent.com/62317649/88412089-35bca280-ce03-11ea-9018-88c82ad14220.png)

2. Kemudian tambahkan code menu pada *app.component.html*. Perhatikan baik-baik dalam penempatan tambahan code karena dapat mempengaruhi hasil.

   ![image](https://user-images.githubusercontent.com/62317649/88412391-b2e81780-ce03-11ea-863c-d5d4f8ff3bbf.png)

3. Maka tampilan localhost akan menjadi seperti ini

   ![image](https://user-images.githubusercontent.com/62317649/88458513-c5705880-ceb8-11ea-86b2-1a94cda66441.png)

### Dialog Penambahan Tamu

1. Lalu membuat modul dialog, form, dan input tambahkan pada *app.module.ts*, seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88458036-3ca3ed80-ceb5-11ea-9181-bf9c98885450.png)

2. Selanjutnya tambahkan component baru untuk dialog melalui terminal **ng generate component tambah-tamu**, maka akan menjadi seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88458114-c0f67080-ceb5-11ea-806d-c6f0ec2e5ab8.png)

3. Komponen baru yang sudah ditambahkan secara otomatis menambahkan kode baru pada *app.module.ts*

   ![image](https://user-images.githubusercontent.com/62317649/88458175-627dc200-ceb6-11ea-8af5-40f40caed10a.png)

4. Karena komponen tersebut akan ditampilkan sebagai Dialog, maka kita perlu menambahkan pada atribut seperti di bawah ini pada *app.module.ts*

   ![image](https://user-images.githubusercontent.com/62317649/88458225-c0120e80-ceb6-11ea-9262-f042cb688a6f.png)

5. Untuk mendesain HTML maka tambahkan tamu baru pada file *tambah-tamu.component.html*.

   ![image](https://user-images.githubusercontent.com/62317649/88458756-80e5bc80-ceba-11ea-8e89-f59bcbaf8105.png)

6. Kemudian tambahkan perintah untuk menampilkan dialog dengan menambahkan code pada *app.component.ts*

   ![image](https://user-images.githubusercontent.com/62317649/88458437-43802f80-ceb8-11ea-9749-b36232240f7c.png)

7. Menambahkan trigger pada tomol **tambah daftar tamu**, dengan menggunakan perintah (click)="buatTamu()" pada file *app.component.html*

   ![image](https://user-images.githubusercontent.com/62317649/88458493-8e9a4280-ceb8-11ea-887f-7fd2955c5b75.png)

8. Maka tampilan sementara akan seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88458836-fd789b00-ceba-11ea-8ac2-517411f00020.png)


### Dialog Detail Alamat
1. Selanjutnya menambahkan detail-alamat dengan melakukan perintah pada cmd **ng generate component detail-alamat**

   ![image](https://user-images.githubusercontent.com/62317649/88458958-bc34bb00-cebb-11ea-8005-9efe37501edb.png)

2. Kemudian tambahkan code pada *detail-alamat.component.html* seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88459040-5268e100-cebc-11ea-9fbb-21cd7fca98b9.png)

3. Tambahkan komponen detail-alamat yang sudah ada ke dalam entrycomponent pada *app.module.ts*

   ![image](https://user-images.githubusercontent.com/62317649/88459064-90fe9b80-cebc-11ea-9e32-23c6ad38d385.png)

4. Jika sudah kemudian tambahkan komponen detailalamatcomponent dan fungsi membuka dialog pada *app.component.ts*

   ![image](https://user-images.githubusercontent.com/62317649/88459129-1f731d00-cebd-11ea-985e-714270673eef.png)

5. Lalu panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu di *app.component.html*

   ![image](https://user-images.githubusercontent.com/62317649/88459157-5d704100-cebd-11ea-8d18-0c0f6476178f.png)

6. Maka tampilan akan menjadi seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88459422-aaedad80-cebf-11ea-9b91-5a20ee0f5d0b.png)

### Membuat Dialog Konfirmasi Hapus Data
1. Selanjutnya membuat komponen dialog-konfirmasi menggunakan perintah **ng g c dialog-konfirmasi**

   ![image](https://user-images.githubusercontent.com/62317649/88459592-c73e1a00-cec0-11ea-9869-e21783906801.png)

2. Kemudian menambahkan dialogkonfirmasicomponent pada atribut entrycomponent pada *app.module.ts*

   ![image](https://user-images.githubusercontent.com/62317649/88459620-ef2d7d80-cec0-11ea-8c85-34a9bc64e9c1.png)

3. Lalu import komponen DialogKonfirmasiComponent pada *app.component.ts* dan tambahkan fungsi untuk menampilkan dialog.

   ![image](https://user-images.githubusercontent.com/62317649/88459702-8d214800-cec1-11ea-8ec6-5d1ba1d60ace.png)

4. Kemudian tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html

   ![image](https://user-images.githubusercontent.com/62317649/88459723-bb9f2300-cec1-11ea-9596-615de4c77fe0.png)

5. Selanjutnya tambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.component.ts

   ![image](https://user-images.githubusercontent.com/62317649/88460818-49cad780-cec9-11ea-9eee-d5f1c857a4de.png)

### Membuat rest-api dengan menggunakan CodeIgniter 4
1. Kita siapkan terlebih dahulu databasenya. Namai database *tamu* dan membuat tabel dengan nama *user* dan isikan seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88470921-add2b780-cf2c-11ea-8bcc-cf131907573f.png)

2. Jika sudah kita isi tabel tersebut seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88470990-70225e80-cf2d-11ea-9cdc-ea6f3e3e6385.png)

3. Karena saya sudah download CodeIgniter, maka saya ekstrak dan namai folder tersebut dengan nama restapi

   ![image](https://user-images.githubusercontent.com/62317649/88471017-c1cae900-cf2d-11ea-969e-47e0dfacef0e.png)

4. Lalu kita atur terlebih dahulu koneksi ke databasenya, pada file app/config/database.php. Pada database sesuaikan dengan nama database yang kalian uat masing-masing

   ![image](https://user-images.githubusercontent.com/62317649/88471036-1f5f3580-cf2e-11ea-86df-27e51d58c742.png)

5. Kemudian rename file env menjadi .env dan ubah pada bagian *production* menjadi *development* agar mengetahui error di bagian mana

   ![image](https://user-images.githubusercontent.com/62317649/88471056-71a05680-cf2e-11ea-8ea9-c9b7e15369f1.png)

6. Kemudian kita membuat file model dengan nama *tamuModel.php* pada folder app/Models seperti di bawah ini sesuaikan dengan isi tabel masing-masing ya teman-teman

   ![image](https://user-images.githubusercontent.com/62317649/88471077-b926e280-cf2e-11ea-9b3b-aebe02fef63c.png)

7. Lalu kita membuat file Controller dengan nama file *tamu.php*

   ![image](https://user-images.githubusercontent.com/62317649/88471892-386ce400-cf38-11ea-84b6-bd24dee971ce.png)

   ![image](https://user-images.githubusercontent.com/62317649/88471902-55a1b280-cf38-11ea-9069-628a38d10b3f.png)

   ![image](https://user-images.githubusercontent.com/62317649/88471911-766a0800-cf38-11ea-845c-0dce0c9a57c7.png)

8. Jika sudah kita mengkonfigurasi Routes.php menjadi seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88471165-fb045880-cf2f-11ea-907f-845f8bae1c24.png)

   menjadi

   ![image](https://user-images.githubusercontent.com/62317649/88471178-0fe0ec00-cf30-11ea-9c89-1205b966d5cb.png)

9. Pada restful api ini memuat fungsi get/tamu, get/tamu/{id}, post/tamu, put/tamu/{id}, dan delete/tamu/{id}.
10. Kemudian setelah selesai semua kita testing melalui POSTMAN dengan menghidupan CodeIgniter terlebih dahulu seperti biasa php spark serve

   ![image](https://user-images.githubusercontent.com/62317649/88471355-c219b300-cf32-11ea-8281-d077733e57b9.png)

11. Lalu buka POSTMAN untuk mengecek apakah sudah berhasil

    a) Bawah ini bagian untuk get seluruh data dalam database

       ![image](https://user-images.githubusercontent.com/62317649/88471495-82ec6180-cf34-11ea-9b35-ea8697198b68.png)

       ![image](https://user-images.githubusercontent.com/62317649/88471546-d65eaf80-cf34-11ea-9c9d-7551d0625a0c.png)

    b) Bawah ini bagian untuk get single

       ![image](https://user-images.githubusercontent.com/62317649/88471607-7288b680-cf35-11ea-9851-ffe595b4cd87.png)

    c) Bawah ini bagian untuk create new tamu (post), jika dapat notif status 201 maka data berhasil tersimpan dalam database

       ![image](https://user-images.githubusercontent.com/62317649/88471754-d65faf00-cf36-11ea-9691-ddfb1761be0e.png)

       Kemudian cek dalam database

       

       





### Mengatur Koneksi HTTP Angular
1. Yang kita lakukan adalah memasang modul HTTP pada *app.module.ts*, seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88459967-28ff8380-cec3-11ea-9bfc-3a2d88be42fe.png)

2. Setelah itu membuat *api.servise.ts* dengan perintah **ng g services api**

   ![image](https://user-images.githubusercontent.com/62317649/88460061-af1bca00-cec3-11ea-9138-e9612417b1d2.png)

3. Jika sudah kemudian, tuliskan code sesuai dengan module pada *api.service.ts*

   ![image](https://user-images.githubusercontent.com/62317649/88460134-310bf300-cec4-11ea-8764-6699a0da8381.png)

4. Selanjutnya membuat fungsi pada *api.service.ts*

   ![image](https://user-images.githubusercontent.com/62317649/88460503-dde76f80-cec6-11ea-9a5d-cfdbb0692906.png)

5. Kemudian tambahkan code sesuai pada modul di *app.component.ts*

   ![image](https://user-images.githubusercontent.com/62317649/88460711-5d297300-cec8-11ea-88e9-bd165e06b7d0.png)

6. Jika sudah semua, kemudian buka aplikasi xampp untuk mengaktifkan apache dan mysql. Baru pada localhost:4200 tekan ctrl+shift+i kemudian klik status, jika masih merah pada status tandanya belum aktif, jika sudah aktif maka tandanya akan seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88461149-420c3280-cecb-11ea-8637-c6593484b1cf.png)

   