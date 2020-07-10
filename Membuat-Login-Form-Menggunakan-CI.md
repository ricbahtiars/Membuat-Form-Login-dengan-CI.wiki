Ricky Bahtiar (1800016085)
Kelas Teori : B
Kelas Praktikum : C

Assalamu'alaikum wr wb
Materi kali ini adalah tentang membuat login form dengan CI

1. Pertama download terlebih dahulu Framework CI4. Setelah selesai download Framework CI4, kemudian dicek versi PHP yang ada pada laptop. Karena untuk Framework CI4 itu memerlukan minimal versi php 7.2 keatas. untuk mengecek versi php dapat dilakukan pada CMD dengan mengetikkan perintah _php -v_

2. Kemudian buka cmd di dalam folder sistem-login, setelah muncul tampilan Cmd, ketik perintah _php spark serve_ untuk menjalankan hasil instalasi framework CI4. Seperti berikut ini :

<img width="881" alt="1" src="https://user-images.githubusercontent.com/62317618/87124315-c4cda480-c2b2-11ea-9a60-26618b35925f.PNG">

dan untuk menjalankan di browser tuliskan "http://localhost/sistem-login/"

3. Kita akan mengakses data dalam database MySQL dengan CI. Kita buat database bernama "praktikum" dan buat tabel dengan nama "user" dengan variabel 'firtsname, lastname, email (primary key), password, data_created, data_update', seperti berikut ini.

<img width="750" alt="2" src="https://user-images.githubusercontent.com/62317618/87124593-43c2dd00-c2b3-11ea-98cb-84a8a39c0396.PNG">

4. Buka teks editor, disini saya menggunakan Visual Studio Code. Kemudian buka folder sistem-login.

5. Klik folder "sistem-login" kemudian pilih folder "app", pilih lagi folder "Config". Lalu buka "App.php" hingga muncul seperti berikut ini. Jika sudah pilih line 24, kemudian ubah yang ada di '' menjadi seperti yang ada di gambar berikut ini :

<img width="797" alt="3" src="https://user-images.githubusercontent.com/62317618/87125028-ff840c80-c2b3-11ea-89a8-597d211678f8.PNG">

Scroll kebawah kemudian di line 36 hapus index.html . Jadi nanti isinya kosong.

<img width="799" alt="4" src="https://user-images.githubusercontent.com/62317618/87125115-26dad980-c2b4-11ea-99f5-f371efe774f3.PNG">

6. Setelah itu masih di folder "Config", pilih "database.php", Lalu akan muncul tampilan seperti berikut ini, nah disini kita isi beberapa data "username = ‘root’ , database=’praktikum’". Data yang kita isi yaitu username yang kita pakai "root" dan nama database yang telah kita buat tadi "praktikum". Seperti berikut ini :

<img width="796" alt="5" src="https://user-images.githubusercontent.com/62317618/87125288-6e616580-c2b4-11ea-8254-a0db6868b852.PNG">

7. Kemudian pilih file yang bernama "env." Lalu rename file tersebut menjadi ".env"

8. Pada line 17 kita mengubah data menjadi "CI_ENVIRONMENT = development". Seperti berikut ini :

<img width="801" alt="6" src="https://user-images.githubusercontent.com/62317618/87125450-c13b1d00-c2b4-11ea-8048-e63c90e35ddc.PNG">

9. Kita buat folder baru didalam folder public. Folder baru tersebut diberi nama "template" dimana difolder ini nantinya akan berisi template login form yang kita dapat daris **Stisla**.

10. Setelah selesai membuat folder template, download template login form bebas ( disini saya menggunakan Stisla ). Kemudian pindahkan seluruh file ke dalam folder "template", seperti berikut ini :

<img width="883" alt="7" src="https://user-images.githubusercontent.com/62317618/87125674-17a85b80-c2b5-11ea-85b2-7bcedd4e8c22.PNG">

11. Kemudian pilih folder "app/config/Views", setelah di dalam folder Views buatlah folder dengan nama "templates" yang dimana disini akan berisi beberapa file. Setelah itu kita buat file didalam folder tersebut "content.php, footer.php, header.php, wrapper.php". Jadi didalam folder "templates" terdapat 4 file php yaitu "header, content, footer, dan wrapper". Seperti berikut : 

<img width="131" alt="8" src="https://user-images.githubusercontent.com/62317618/87125817-5211f880-c2b5-11ea-9851-1fbdb0c3f5af.PNG">

12. Kemudian masih di dalam folder Views, kita membuat 2 file baru yaitu login.php dan register.php . Dimana code dalam file ini nantinya akan kita panggil menjadi tampilan awal login form dan register.

13. Lalu sekarang kita akan membuat Login formnya.
    1) Buka folder public/template/pages kemudian pilih "auth-login.html", isi code ini adalah untuk tampilan login form.
    2) Copy semua data yang ada di "auth-login.html", kemudian paste di "app/Config/Views login.php" . Seperti berikut ini.

