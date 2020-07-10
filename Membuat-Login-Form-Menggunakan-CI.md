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

<img width="798" alt="23" src="https://user-images.githubusercontent.com/62317618/87128612-204f6080-c2ba-11ea-845a-95ab14b0e9cc.PNG">

    4) Kemudian kita buat button login jika diklik maka akan mengakses koneksi yang telah kita bua tadi. Yaitu dengan code "include"../koneksi.php";" , ../ itu maksudnya letak file koneksi.php berada di luar folder Views. Kemudian kita membuat variabel inputan data, dengan code {$email = $_POST['email'];$password = $_POST['password'];} , $email dan $password merupakan variabel. Kemudian [‘email] dan [‘password’] itu merupakan data yang nantinya kita input di login form. Jadi pada proses ini juga dilakukan penyimpanan data yang diPOST melalui kolom email dan password. Untuk contoh kodingannya kurang lebih seperti berikut ini :

<img width="796" alt="24" src="https://user-images.githubusercontent.com/62317618/87128806-70c6be00-c2ba-11ea-9d76-d252c42cafbd.PNG">

    5) Lanjut ke dalam proses pengecekan data yang diinput dengan yang ada didatabase. Codenya {$cek_email = mysqli_query( $conn," Select * FROM user WHERE email ='$email'");} ,pada proses ini terdapat query { select * FROM user Where email =’$email’” } maksudnya query ini mengecek dalam tabel user dimana email yang ada didatabase apakah sama dengan email yang diinputkan pada variabel email.

<img width="791" alt="25" src="https://user-images.githubusercontent.com/62317618/87129000-d31fbe80-c2ba-11ea-9ff7-d43d54812804.PNG">

     Lalu proses menghitung row, dimana dalam proses ini jika email yang diinput sama dengan yang didatabase akan diberi nilai = 1, jika email yang diinputkan tidak ada maka akan diberi nilai = 0. Codenya { $row = mysqli_num_rows($cek_email);} ,contohnya seperti berikut ini :

    6) kemudian lanjut kedalam proses logika pengecekan data didalam row. Jika data dalam row == 1 atau ditemukan maka akan lanjut ke dalam proses seleksi password, dan jika data dalam row != 1 atau data tidak ditemukan maka akan ada alert/pemberitahuan bahwa email yang diinputkan salah atau tidak terdaftar. Codenya { if ( $row === 1 ) {} else { //alert username salah echo"<script> alert('Email salah atau Email tidak terdaftar')</script>"; }} ,seperti contoh berikut ini :

<img width="798" alt="26" src="https://user-images.githubusercontent.com/62317618/87129213-28f46680-c2bb-11ea-949e-3eee63ccf6ab.PNG">

Kemudian buat code untuk prosedur seleksi password, dengan fungsi { $fetch_password = mysqli_fetch_assoc($cek_email); } ,fungsi fetch ini untuk mengambil password dari database.

Kemudian lanjut ke perintah untuk mengecek password yang diinput itu sama atau tidak dengan password yang ada didalam database. Dengan code { $cek_password = $fetch_password['password']; } ,seperti contoh berikut ini :

    7) kelogika pengecekan password yang diinput dengan yang ada didatabase,dengan

code { if ( $cek_password <> $password ) {echo"<script>alert('Kata Sandi Salah')</script>";}

else {echo"<script>document,location.href='home.php'</script>";} }

disini jika $cek_password <> $password maka akan otomatis menampilkan alert/pemberitahuan bahwa Kata Sandi Salah. Sedangakan jika katasandi benar maka akan secara otomatis berpindah ke laman "home.php". Contohnya seperti berikut ini :

<img width="796" alt="27" src="https://user-images.githubusercontent.com/62317618/87129418-8092d200-c2bb-11ea-9388-252777806498.PNG">

16. Jika sudah menyelesaikan logika koneksi kedalam database. Sekarang kita lihat dahulu isi dalam tabel user yang ada di database kita. Dengan query "SELECT * FROM USER;",jika query tersebut dieksekusi maka akan tampil seluruh data yang ada di tabel user. Contohnya seperti berikut ini :

<img width="960" alt="28" src="https://user-images.githubusercontent.com/62317618/87129542-b1730700-c2bb-11ea-8a9d-6f31181f87bb.PNG">

17. Jika kita langsung klik tombol login tanpa mengisi data email dan kata sandi. Maka akan muncul peringatan untuk wajib mengisi email dan kata sandi, seperti contoh berikut ini :

<img width="960" alt="29" src="https://user-images.githubusercontent.com/62317618/87129613-d23b5c80-c2bb-11ea-83ab-5fa21494c83f.PNG">

18. Sekarang kita mencoba mengisi data dengan kata sandi yang salah. Disini kita menggunakan email = rickybahtiar12@gmail.com dan menggunakan katasandi yang salah. Contohnya seperti berikut ini :

<img width="960" alt="30" src="https://user-images.githubusercontent.com/62317618/87129745-06168200-c2bc-11ea-8946-9eb30b780afc.PNG">

(muncul alert yang mengatakan bahwa kata sandi salah)

19. Sekarang kita coba untuk login tapi email yang kita inputkan itu tidak terdaftar dalam database. Disini kita menggunakan katasandi yang benar namun email yang kita inputkan tidak sesuai yang ada didatabase, seperti contoh berikut ini :

<img width="960" alt="31" src="https://user-images.githubusercontent.com/62317618/87129920-47a72d00-c2bc-11ea-9998-6768db9849e3.PNG">

(muncul alert yang mengatakan bahwa email tidak terdaftar atau email salah)

20. Kemudian kita mencoba login dengan data yang benar dan yang ada didalam database. seperti contoh berikut ini :

<img width="960" alt="33" src="https://user-images.githubusercontent.com/62317618/87131155-3101d580-c2be-11ea-900b-1d24b96eb0c2.PNG">
<img width="960" alt="32" src="https://user-images.githubusercontent.com/62317618/87131160-33fcc600-c2be-11ea-9c0d-1d8df83145c0.PNG">

21. Membuat data registrasi tersimpan kedalam database
    1) Pertama buka "app/Models", kemudian bikin new file dengan nama "m_user.php", dan masukkan code seperti berikut ini :

<img width="798" alt="34" src="https://user-images.githubusercontent.com/62317618/87131369-7f16d900-c2be-11ea-815c-1440ee007498.PNG">

    2) Kemudian tambahkan code "use CodeIgniter\Controller; use App\Models\M_user;" pada file "User.php".
    3) Kemudian buat method regis yang berfungsi untuk menyimpan data inputan kedalam database. Codenya seperti berikut ini :

<img width="797" alt="35" src="https://user-images.githubusercontent.com/62317618/87131518-b5ecef00-c2be-11ea-9df3-8668bd0aaf16.PNG">

    4) Kemudian tambahkan code "action="= base_url('User/regis')?>"" ,tujuannya agar method regis di Controllers berfungsi pada menu register.

<img width="801" alt="36" src="https://user-images.githubusercontent.com/62317618/87131608-d87f0800-c2be-11ea-8bf1-e8d41282d66c.PNG">

22. Membuat Flash data
    1) Pertama buka file "User.php" difolder "app/Controllers". Setelah itu tambahkan code"session()-> setFlashdata('message','Registrasi'); ", dibawah $save. Seperti berikut ini :

<img width="798" alt="37" src="https://user-images.githubusercontent.com/62317618/87131734-09f7d380-c2bf-11ea-8972-1e4cca1456ec.PNG">

    2) Kemudian panggil bagian message yang dibuat pada file "User.php" di file "login.php". Code berikut ini akan menampilkan pemberitahuan jika registrasi berhasil. Contoh codenya seperti berikut ini :

<img width="799" alt="38" src="https://user-images.githubusercontent.com/62317618/87131817-2c89ec80-c2bf-11ea-8b6b-4157a288c0ed.PNG">

    3) Lalu kita buka menu register di localhost/sistem-login/public/user/register.php. Akan muncul tampilan register, kemudian isi data seperti berikut ini :

<img width="960" alt="39" src="https://user-images.githubusercontent.com/62317618/87132011-74a90f00-c2bf-11ea-95be-c7b2cd52cd8d.PNG">

    setelah mengisi data klik tombol "Daftar", Jika berhasil akan muncul Flashdata/pemberitahuan seperti berikut ini :


<img width="960" alt="41" src="https://user-images.githubusercontent.com/62317618/87132208-bb970480-c2bf-11ea-8d69-9ba5576654ac.PNG">

lalu refresh database dan data sudah tersimpan.

<img width="748" alt="40" src="https://user-images.githubusercontent.com/62317618/87132017-770b6900-c2bf-11ea-9130-6621edd9c3c6.PNG">


Terimakasih.

*Kendala ERROR pada saat pengerjaan adalah pada saat menghubungkan form login & registrasi dengan database






