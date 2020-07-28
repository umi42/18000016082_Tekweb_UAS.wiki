kita akan membuat Aplikasi Buku Alamat dimana kita mengunakan Angular, Codeigniter dan NodeJS. Aplikasi Buku Alamat ini tersimpan di localhost yang dapat di buka dengan browser diantara Chrome, Mozila, dan lain-lain. Kita akan membuat aplikasi untuk melakukan CRUD (Create, Read, Update, dan Delete) data di basisdta. 

berikut-berikut langkah-langkahnya :

1. Persyaratan utama-nya yaitu instalasi Angular dan NodeJS.
2. Membuat project baru Angular dilakukan menggunakan command line (cmd) jika menggunakan Windows atau aplikasi Terminal jika menggunakan Linux. 
3. Perintah ng new UAS-TEKWEB akan menghasilkan folder baru bernama buku-alamat. lalu kita masuk ke folder buku-alamat dengan perintah cd buku- 
   alamat, Setelah terminal masuk kedalam folder aplikasi Angular tulislah perintah ng serve seperti pada gambar berikut: 

4. Buka browser Anda dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain 
   localhost dengan port 4200. 

5. Selanjutnya kita akan memasang beberapa komponen UI kedalam aplikasi. Pastikan Xampp kamu menyala.
    * Dialog  admin

    * Dialog dashboard

    * Dialog gallery

    * Dialog image-uploader

    * Dialog forgot

    * Dialog login

    * Dialog register

    * Dialog material-design

    * Mengatur Koneksi HTTP Angular

    * Menyediakan Data pada API

6.  Berikut isi data folder tersebut dengan file-file berikut ini 👍 
     
     admin component html :
     ![admin component html](https://user-images.githubusercontent.com/62323789/88605036-01ffa800-d0a3-11ea-855f-47ede3b81e27.png)

     admin component scss:
     ![admin component scss](https://user-images.githubusercontent.com/62323789/88605048-088e1f80-d0a3-11ea-9089-80fe206f0e25.png)

      admin component spec ts : 
     ![admin component spec ts](https://user-images.githubusercontent.com/62323789/88605254-9538dd80-d0a3-11ea-8aaf-45dd660daedf.png)

      admin component ts : 
     ![admin component ts](https://user-images.githubusercontent.com/62323789/88605267-9cf88200-d0a3-11ea-9b2f-fe8ed36fa733.png)

       admin module ts : 
     ![admin module ts](https://user-images.githubusercontent.com/62323789/88605274-a08c0900-d0a3-11ea-948a-b840fb9e6d9c.png)

       dashboard component spec ts : 
     ![dashboard component spec ts](https://user-images.githubusercontent.com/62323789/88605281-a4b82680-d0a3-11ea-8393- 
       680f9c9fd639.png)

      dashboard component ts : 
     ![dashboard component ts](https://user-images.githubusercontent.com/62323789/88605286-a7b31700-d0a3-11ea-95c2-60cd879a1056.png)

      forgot component html : 
     ![forgot component html](https://user-images.githubusercontent.com/62323789/88605294-aaae0780-d0a3-11ea-9852-36812b652f9a.png)

      forgot component spec ts : 
     ![forgot component spec ts](https://user-images.githubusercontent.com/62323789/88605297-ada8f800-d0a3-11ea-873a- 
      52cb2201c04a.png)

       forgot component ts : 
     ![forgot component ts](https://user-images.githubusercontent.com/62323789/88605302-b1d51580-d0a3-11ea-8194-c49a7131eaea.png)

       gallery component html : 
     ![gallery component html](https://user-images.githubusercontent.com/62323789/88605312-b8fc2380-d0a3-11ea-9714-f5e27e64e697.png)

      gallery component spec ts : 
     ![gallery component spec ts](https://user-images.githubusercontent.com/62323789/88605316-bbf71400-d0a3-11ea-927f- 
      d4bc739bcb18.png)
   
       gallery component ts :    
     ![gallery component ts](https://user-images.githubusercontent.com/62323789/88605322-c0bbc800-d0a3-11ea-8a98-2698d70d2f79.png)

       image-uploader component html : 
     ![image-uploader component html](https://user-images.githubusercontent.com/62323789/88605331-c6b1a900-d0a3-11ea-9c50- 
      89efdbb6c7cb.png)

      image-uploader component spec ts : 
     ![image-uploader component spec ts](https://user-images.githubusercontent.com/62323789/88605333-c9ac9980-d0a3-11ea-9a1e- 
      ded234a9a114.png)

       image-uploader component ts : 
     ![image-uploader component ts](https://user-images.githubusercontent.com/62323789/88605337-cdd8b700-d0a3-11ea-96ef- 
       9e5098955ae1.png)

       login component html : 
     ![login component html](https://user-images.githubusercontent.com/62323789/88605344-d16c3e00-d0a3-11ea-8b50-a06428455d80.png)

       login component spec ts : 
     ![login component spec ts](https://user-images.githubusercontent.com/62323789/88605352-d4ffc500-d0a3-11ea-81af-40325c73bc5d.png)

       login component ts : 
     ![login component ts](https://user-images.githubusercontent.com/62323789/88605358-d8934c00-d0a3-11ea-8abc-4eb1b63a6291.png)

       material ts : 
     ![material ts](https://user-images.githubusercontent.com/62323789/88605363-db8e3c80-d0a3-11ea-8fc2-7b0878c35d84.png)

       material-design component spec ts : 
     ![material-design component spec ts](https://user-images.githubusercontent.com/62323789/88605369-df21c380-d0a3-11ea-8d51- 
      6d1d2b4a9f80.png)

       material-design component ts : 
     ![material-design component ts](https://user-images.githubusercontent.com/62323789/88605371-e21cb400-d0a3-11ea-89bf- 
       558a9e3acc20.png)


7.    maka hasilnya akan terlihat seperti ini :
    
      ![1a](https://user-images.githubusercontent.com/62323789/88604965-d54b9080-d0a2-11ea-82df-59be151fbb35.png)
      ![2b](https://user-images.githubusercontent.com/62323789/88604971-dbda0800-d0a2-11ea-8ba9-fe13a9210035.png)
      ![3c](https://user-images.githubusercontent.com/62323789/88605005-f01e0500-d0a2-11ea-8640-2bec73cae3b7.png)
      ![4d](https://user-images.githubusercontent.com/62323789/88605020-f8764000-d0a2-11ea-8c91-dd1725f0bf8d.png)
