Langkah-langkah membuat CRUD Angular dengan RestApi adalah sebagai berikut :
1.  Buka cmd kemudian masukkan perintah ****ng new namaproject**** yang diinginkan. Disini saya memberi nama project saya ****tekweblanjutuass****

    ![1 buat projedt baru](https://user-images.githubusercontent.com/62320918/88688754-a7169100-d134-11ea-843c-09bf6b53e35f.JPG)

2.  Setelah itu masukkan perintah ****cd tekweblanjutuass**** untuk masuk ke project tersebut. Dan masukkan perintah ****ng g c tambah-data****.

    ![2 cd project lalu ng g c tmbah data](https://user-images.githubusercontent.com/62320918/88688760-a847be00-d134-11ea-9a19-b663cad7554c.JPG)

3.  Kemudian masukkan perintah ****ng g c login****.

    ![3 ng g c login](https://user-images.githubusercontent.com/62320918/88688761-a8e05480-d134-11ea-9465-6b1a6c91776a.JPG)

4.  Masukkan perintah ****ng g c todo****.
    
    ![4 ng g c todo](https://user-images.githubusercontent.com/62320918/88688764-a978eb00-d134-11ea-9599-28ef845cc287.JPG)

5.  Drag/buka project tersebut ke text editor.

    ![5 drag project ke text editor maka ada folder todo dan login](https://user-images.githubusercontent.com/62320918/88688768-a978eb00-d134-11ea-9a6e-0d25a45329ef.JPG)

6.  Masukkan perintah ****ng add @angular/material**** dan tunggu sampai installing package nya selesai.

    ![6  add angular material dan tunggu sampe instal pack slese](https://user-images.githubusercontent.com/62320918/88688771-aa118180-d134-11ea-9eba-649195ee5a03.JPG)

7.  Pada folder ****App**** buat folder baru dan beri nama ****material**** kemudian pada folder ****material**** buat file baru dengan nama ****material.ts****

    ![7 pd folder app buat folder material kemudian buat file material ts pada folder material](https://user-images.githubusercontent.com/62320918/88688773-ab42ae80-d134-11ea-8a66-49709dfd49bb.JPG)

8.  Masukkan kode berikut pada file ****login.component.html****

    ![8 pd login comp html pd folder login asukkan kode sbb](https://user-images.githubusercontent.com/62320918/88688776-abdb4500-d134-11ea-948f-45fb74d4a31f.JPG)

9.  Pada ****login.commponent.ts****

    ![harusnya habisnya login comp html no 8](https://user-images.githubusercontent.com/62320918/88688798-b0076280-d134-11ea-9f4f-3d4dea937f96.JPG)

10. Pada ****login.component.css****

    ![9 pada login comp css masukkan kode sbb](https://user-images.githubusercontent.com/62320918/88688780-ac73db80-d134-11ea-924f-306c82667935.JPG)

11. Masukkan kode berikut pada ****app.component.html****

    ![11 pada app comp html](https://user-images.githubusercontent.com/62320918/88688785-ad0c7200-d134-11ea-8a71-cf8b367e8bd0.JPG)

12. Masukkan kode berikut pada ****app.routing.module.ts****

    ![10 tambahkan pada app routing modul ts](https://user-images.githubusercontent.com/62320918/88688781-ad0c7200-d134-11ea-99e8-2d48124a3f3a.JPG)

13. Pada ****app.component.css****

    ![12 pada app comp css](https://user-images.githubusercontent.com/62320918/88688790-ae3d9f00-d134-11ea-9195-9f9c096665ce.JPG)

14. Setelah itu buat database baru sesuai dengan nama yang diinginkan, kemudian buat tabel dan isi kolom sesuai keinginan.

    ![13 buat db baru dan tabel dan kolom sbb](https://user-images.githubusercontent.com/62320918/88688791-aed63580-d134-11ea-8a93-235c7a201346.JPG)

    
15. Setelah itu download CodeIgniter https://codeigniter.com/download

    ![Uploading 14 download cia.JPG…]()

    
16. Extract filenya dan ganti namanya menjadi ****ci4_restApi**** atau sesuai dengan nama yang diinginkan. Kemudian drag/buka folder tersebut pada text editor. Buka file ****Database.php**** pada folder ****Config**** lalu sesuaikan nama databasenya.

    ![15 extract folder ganti nama dan buka di text editor](https://user-images.githubusercontent.com/62320918/88688796-af6ecc00-d134-11ea-83ed-598c6b3aba5d.JPG)