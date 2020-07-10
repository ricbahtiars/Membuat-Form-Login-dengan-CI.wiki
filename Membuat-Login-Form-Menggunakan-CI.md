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

<img width="927" alt="9" src="https://user-images.githubusercontent.com/62317618/87126092-cea4d700-c2b5-11ea-9e4f-174dc1e81e85.PNG">

    3) kemudian cut headernya dan dipindahkan ke file "header.php".

<img width="926" alt="10" src="https://user-images.githubusercontent.com/62317618/87126348-3b1fd600-c2b6-11ea-9ab6-f2bce0fb3c20.PNG">

    4) cut juga bagian footernya lalu pindahkan ke file "footer.php".

<img width="925" alt="11" src="https://user-images.githubusercontent.com/62317618/87126464-686c8400-c2b6-11ea-9cea-a974b2b6b989.PNG">

    5) Kita tadi telah memisahkan 3 bagian dalam login form yaitu header untuk bagian atas, login untuk body, dan footer untuk bagian bawah. Selanjutnya buka folder "app/Controllers" kemudian buat file "User.php" fungsi file ini yaitu sebagai controllers .

    6) Lalu pada folder "Views/templates/content.php". Isi code seperti berikut ini di dalam file content.php :

<img width="925" alt="12" src="https://user-images.githubusercontent.com/62317618/87126680-d7e27380-c2b6-11ea-91d2-a81a0d3691fe.PNG">

    7) Kemudian pindah ke file "wrapper.php", tambahkanlah code seperti berikut ini :

<img width="925" alt="13" src="https://user-images.githubusercontent.com/62317618/87126816-0eb88980-c2b7-11ea-87b9-5e8677608825.PNG">

    8) Sekarang kembali lagi kedalam folder "app/Controllers/User.php", tambahkanlah code seperti berikut ini :
    "fungsi code disini merupakan untuk mengatur data yang akan ditampilkan"

<img width="926" alt="14" src="https://user-images.githubusercontent.com/62317618/87126955-4c1d1700-c2b7-11ea-8e08-4b9b9bdd13e7.PNG">

    9) Kemudian buka folder Config dan pilih file "Routes.php". Ubah file pada line ke 19 dan 33 (dari Home menjadi User) disini penggantian Controllers dilakukan karena fungsi tampil sudah dibuat didalam file "User.php".

<img width="927" alt="15" src="https://user-images.githubusercontent.com/62317618/87127136-9c947480-c2b7-11ea-88f6-c549719e856c.PNG">

    10) Kemudian buka file "header.php", buat link_url untuk menyesuaikan file yang berada di folder lain seperti pada line 16 dan 17 <link rel="stylesheet" href="<?= base_url('template') ?>/assets/css/style.css">
  <link rel="stylesheet" href="<?= base_url('template') ?>/assets/css/components.css"> 
maksudnya link url buat menyamakan data yang berada di folder template agar sesuai dengan css ataupun js nya.

<img width="926" alt="16" src="https://user-images.githubusercontent.com/62317618/87127364-001ea200-c2b8-11ea-8b4a-afb2e839cad6.PNG">

    11) kemudian di file "footer.php" lakukan hal yang sama pada template js nya.

    12) Setelah selesai, kita mencoba mengakses "localhost/sistem-login/public/" untuk melihat hasil dari codingan login form. Seperti berikut ini tampilannya :

<img width="960" alt="17" src="https://user-images.githubusercontent.com/62317618/87127554-470c9780-c2b8-11ea-9a34-76175e1259ce.PNG">

14.  Membuat tampilan **register**

    1) Kemudian kita akan membuat menu register, pertama pilih file "auth-register.html" yang berada di folder "Public/template/pages". Kemudian salin seluruh code dan paste ke dalam file "register" dalam folder "app/Views"

<img width="926" alt="18" src="https://user-images.githubusercontent.com/62317618/87127738-9c48a900-c2b8-11ea-8733-9571b92094f8.PNG">

Setelah data di copy, kita akan menghapus bagian header dan footer. Karena bagian header dan footer tadi sudah dibuat pada file "header.php" dan "footer.php"

    2) Buka folder Controllers kemudian tambahkan code berikut pada file User.php. Penambahan method ini berfungsi agar dapat menampilkan menu register.

<img width="801" alt="19" src="https://user-images.githubusercontent.com/62317618/87127820-ce5a0b00-c2b8-11ea-9139-7dc998745fbb.PNG">

    3) Setelah selesai kita coba mengaksenya dengan "localhost/sistem-login/public/user/register", nanti akan muncul tampilan seperti berikut ini. Jika tampilannya tidak sesuai bisa diatur sesuai dengan keinginan kita di folder "app/config/Views/register.php".

<img width="960" alt="20" src="https://user-images.githubusercontent.com/62317618/87128017-1da03b80-c2b9-11ea-8abf-c8892c0cf255.PNG">

    4) Kemudian kita membuat link url untuk pindah dari login form ke menu register(jadi ketika kita di dalam menu login kita cukup menekan buat akun untuk secara otomatis pindah ke laman register).
Caranya dengan menambahkan sedikit code { } pada Registrasi akun. Tujuan dari menambahkan code tersebut agar ketika kita mengklik "Registrasi" maka akan secara otomatis berpindah ke laman register.

<img width="798" alt="21" src="https://user-images.githubusercontent.com/62317618/87128227-78399780-c2b9-11ea-914e-cfad7d105f44.PNG">

15. Membuat login form terhubung ke database

    1) Pertama karena pada template tidak ada "name" pada tombol button, maka kita beri name terlebih dahulu. Untuk code nya cukup "name=”login”" , seperti berikut ini :

<img width="799" alt="22" src="https://user-images.githubusercontent.com/62317618/87128376-b5058e80-c2b9-11ea-9b0f-4be409aaf8f6.PNG">

    2) Kemudian kita mengecek apakah tombol button berfungsi jika kita klik tombol Login . Yaitu dengan memberi code logika "if (isset($_POST[‘login’])) "echo”Tombol berhasil”; ?>".

    3) Setelah itu kita membuat file koneksi terlebih dahulu. Untuk codenya { } , disini perintah mysqli_connect itu menghubung kan ke sql atau database. Kemudian (“localhost”,”root”,””,”praktikum”) itu maksudnya localhost karena kita berada di dalam folder htdoc xampp, root itu user dari database, yang kosong itu merupakan katasandi database (jika ada diisi, dan jika tidak ada bisa dikosongkan", dan prak itu adalah nama database yang kita buat tadi. Contohnya kurang lebih seperti berikut ini :








