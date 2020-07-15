1. Pertama Persiapan

Pada tutorial ini saya menggunakan Codeigniter

JQuery v3.4.1 dapat menggunakan yang online, sebagai berikut : 

https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.11.2/css/all.min.css

Bootstrap v4.4.x. dapat menggunakan yang online, sebagai berikut :

https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css

untuk Bootstrap dan JQuery nanti akan kita gunakan pada view, jadi tinggal copas link diatas.

**2. Kemarin kita sudah install CI untuk membubat Form Login, sekarang kita menggunakan folder project kemarin, baik databasenya juga, hanya saja sekarang kita hanya perlu menambahkan file "User_login, User_model, & User_View" seperti pada gambar berikut : **

<img width="130" alt="1" src="https://user-images.githubusercontent.com/62317618/87525555-db5d6c80-c6b3-11ea-8dfd-3aa164cf0f49.PNG">

 3. Kemudian kita isi file _User_model.php_ yang telah dibuat dengan sebagai berikut : 

<img width="798" alt="2" src="https://user-images.githubusercontent.com/62317618/87525935-60e11c80-c6b4-11ea-851b-ef7fee38a825.PNG">

yang dimana disana untuk menampilkan fungsi "getUser, saveUser, updateUser, deleteUser"
disini "user" merupakan nama table yang ada pada database.

4. Kemudian kita isi file _User_login.php_ yang telah dibuat kemudian ketikan kode berikut: pada public function index terdapat /user_view itu merupakan file view yang akan di tampilkan.

<img width="799" alt="3" src="https://user-images.githubusercontent.com/62317618/87526611-4196bf00-c6b5-11ea-978b-a47d2f6b6755.PNG">

<img width="798" alt="4" src="https://user-images.githubusercontent.com/62317618/87526696-5c693380-c6b5-11ea-98eb-d8ed761dc148.PNG">

5. Selanjutnya isikan file view bernama _User_view.php_ dengan mengetikan kode berikut:

<img width="797" alt="5" src="https://user-images.githubusercontent.com/62317618/87527166-eaddb500-c6b5-11ea-94a9-2e1a2e2d1cd0.PNG">
<img width="798" alt="6" src="https://user-images.githubusercontent.com/62317618/87527171-edd8a580-c6b5-11ea-8cd0-3219c7ac50b0.PNG">
<img width="799" alt="7" src="https://user-images.githubusercontent.com/62317618/87527173-ee713c00-c6b5-11ea-86e4-f868aeb96e8b.PNG">
<img width="798" alt="8" src="https://user-images.githubusercontent.com/62317618/87527176-efa26900-c6b5-11ea-893e-cea6feca47ac.PNG">
<img width="798" alt="9" src="https://user-images.githubusercontent.com/62317618/87527179-f16c2c80-c6b5-11ea-8e57-e7bfa4c80bf8.PNG">
<img width="798" alt="10" src="https://user-images.githubusercontent.com/62317618/87527183-f335f000-c6b5-11ea-802e-8c4eb48250d8.PNG">
<img width="799" alt="11" src="https://user-images.githubusercontent.com/62317618/87527187-f4671d00-c6b5-11ea-9d38-cb96ca7d134f.PNG">

6. Lalu kita liat tampilan hasilnya dengan mengetikkan
http://localhost/sistem-login/public/user_login/index pada browser.

<img width="960" alt="12" src="https://user-images.githubusercontent.com/62317618/87527356-33956e00-c6b6-11ea-96e9-cf1e801537ee.PNG">

isi dari tabel tersebut merupakan isi dari database yang telah dibuat sebelumnya pada form login.

7. Tampilan jika ingin menambahkan user baru

<img width="960" alt="13" src="https://user-images.githubusercontent.com/62317618/87527501-693a5700-c6b6-11ea-9a2b-edce7ff2cab5.PNG">

8. Tampilan Edit User 

<img width="960" alt="14" src="https://user-images.githubusercontent.com/62317618/87527685-aacb0200-c6b6-11ea-8ec2-fbeca54022ea.PNG">

9. Tampilan jika ingin menghapus data user 

<img width="960" alt="15" src="https://user-images.githubusercontent.com/62317618/87527692-adc5f280-c6b6-11ea-8905-7ac791d78037.PNG">

10. Agar saat kita klik login lalu bisa masuk ke dalam tampilan CRUD maka caranya
Buka bagian view login.php lalu ketikkan 

<img width="799" alt="16" src="https://user-images.githubusercontent.com/62317618/87527843-e8c82600-c6b6-11ea-8711-5a7d998089b5.PNG">

Di bagian user_login/index user_login merupakan nama controller, sedangkan index merupakan nama functionnya. jadi jika kita login dengang email dan password yang sudah terdaftar maka akan otomatis menuju ke halaman CRUD.


11. Sedangkan saat kita klik tombol log out agar menuju ke halaman login adalah dengan mengetikkan kode berikut : 

<img width="798" alt="17" src="https://user-images.githubusercontent.com/62317618/87528048-32b10c00-c6b7-11ea-89ed-981f853c8f88.PNG">

Terima kasih :)