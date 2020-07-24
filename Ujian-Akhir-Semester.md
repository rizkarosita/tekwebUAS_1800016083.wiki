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

   ![image](https://user-images.githubusercontent.com/62317649/88409227-dbb9de00-cdfe-11ea-8fab-44c383f3d8a7.png)
   
3. Lalu tambahkan coding CSS pada *app.component.css* untuk membuat tampilan card yang memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan di bawah. Seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/88409352-09068c00-cdff-11ea-8e95-a0a939bc89c2.png)

4. Maka tampilan akan menjadi seperti di bawah ini



### Membuat List Menu

1. Jika sudah kemudian tambahkan code menu pada *app.module.ts*

   ![image](https://user-images.githubusercontent.com/62317649/88412089-35bca280-ce03-11ea-9018-88c82ad14220.png)

2. Kemudian tambahkan code menu pada *app.component.html*. Perhatikan baik-baik dalam penempatan tambahan code karena dapat mempengaruhi hasil.

   ![image](https://user-images.githubusercontent.com/62317649/88412391-b2e81780-ce03-11ea-863c-d5d4f8ff3bbf.png)

3. Maka tampilan localhost akan menjadi seperti ini 