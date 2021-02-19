![](https://1.bp.blogspot.com/-MIQeNL9yQ9I/YC6kN5_rPbI/AAAAAAAAB-k/PjDIWLLZGDMl9YqrgwfTQpV31Gq6A7T7QCLcBGAsYHQ/s781/bd2baru.png)

Halo Kembali Lagi Dengan Saya MRizkyL, Di Postingan Kali Ini Saya Akan Membahas Bagaimana Cara Membuat Create Table Database Melalui CMD, Disini Saya Akan Membuat Seperti Konsep Yang Ada Diatas,


Untuk membuat tabel dengan menggunakan mysql bisa dilakukan dengan dua cara; cara yang pertama adalah dengan menggunakan perintah query lewat cmd dan yang kedua menggunakan tools GUI (Graphical User Interface) PHPMyadmin.

Bila menggunakan perintah sql maka perlu ketelitian agar tidak ada yang salah. Bila dibandingkan dengan menggunakan tools PHPMydmin tentu saja akan lebih sulit dan lama jika menggunakan perintah query. Namun bagi saya tidak jadi masalah bila anda ingin melatih kemampuan untuk membuat tabel dengan perintah sql maka hal itu bagus. Bila Anda ingin efektifitas dan kemudahan tentu memilih phpmyadmin.



1. Pada tutorial kali ini saya akan berfokus dulu membuat tabel dengan perintah query melalui cmd (Command Prompt). Untuk itu pertama kita perlu menginstall aplikasi xampp untuk memfasilitasi database mysql. Jika kalian belum mempunyai aplikasi tersebut silahkan install terlebih dahulu. Jika kalian sudah mempunyai aplikasi xampp langsung saja buka aplikasinya kemudian aktifkan module Apache dan MySQL dengan cara klik Start pada bagian actions.

![](https://1.bp.blogspot.com/-BlHntqvtx5g/YC6l4FfUziI/AAAAAAAAB-w/ifvC4kmdA_kMzpsM0qx0SjHtb_61mp37gCLcBGAsYHQ/s664/capture_20210216171740.png)

2. Lalu Selanjutnya Kita Masuk Kedalam Directory mysql dulu, Dengan Ketik Perintah Seperti Dibawah,

![](https://1.bp.blogspot.com/-nkeDKeqQOrM/YC6pCXadQCI/AAAAAAAAB-8/c7cOTnEZDGMsfVpcRw4gzU6k_EEOhKIAACLcBGAsYHQ/s558/capture_20210216171759.png)

3. Selanjutnya Kita Buat Database Terlebih Dahulu Dengan Ketik "create database (nama database),Nb:"Can't Create Database  'apotek'; database exists" Disini Saya Sudah Buat Database Maka Keterangan Seperti Itu, Ketik Show databases untuk mengecek databases yang sudah dibuat,

![](https://1.bp.blogspot.com/-okSsErrDdEc/YC6pXkmVpYI/AAAAAAAAB_E/JIlxGFPi5M0DZoEc9f5c4lnf4qDihW1VgCLcBGAsYHQ/s638/capture_20210219005040.png)

4. Untuk Menggunakan Database Yang Sudah Dibuat Ketik Perintah use(nama database)

![](https://1.bp.blogspot.com/-_0WpL6YLeRI/YC6qRxx9s5I/AAAAAAAAB_Q/h0rmAyXd_lonBY3J-q9vhUxDQnTpo70lACLcBGAsYHQ/s295/capture_20210219005612.png)

5. Oke Langkah Selanjutnya Kita Buat Table" Yang Ada Didalam Database

![](https://1.bp.blogspot.com/-0fUihqNz3Xk/YC6qrJ0kBHI/AAAAAAAAB_Y/CGjUimE7IiU7HApcTclIODE3A74h1oxewCLcBGAsYHQ/s492/capture_20210217221258.png)

![](https://1.bp.blogspot.com/-9U1cAJKwfuQ/YC6t9Zrb5QI/AAAAAAAAB_4/cE-7imGrTLkUC13OLi4zsIEPn3PzJcoJgCLcBGAsYHQ/s477/capture_20210218014738.png)

![](https://1.bp.blogspot.com/-E1_Q4-_zMTg/YC6t9WMFvYI/AAAAAAAAB_8/VEov4avT2xwDCt48Nq5gGSOy3RBlufL9gCLcBGAsYHQ/s562/capture_20210218021145.png)

![](https://1.bp.blogspot.com/-S3-smvoPBFs/YC6tw3A8eyI/AAAAAAAAB_w/icYfG9Ij17scNDRvOEmNSi1nb7WsJF83ACLcBGAsYHQ/s409/capture_20210217222245.png)

Penjelasan:

Pada syntak diatas saya membuat tabel dengan nama mahasiswa pada database akademik. Struktur dari tabel mahasiswa yaitu terdapat 5 fields:

Id_Pelanggan

Filed Id_Pelanggan menggunakan tipe data varchar dengan panjang 10 karakter, dengan default keterisian data tidak boleh kosong. Field Id_Pelanggan saya 
jadikan primary key.

Nama_Pelanggan

Nama_Pelanggan memakai tipe data varchar dengan panjang 50 karakter.

Umur

Umur saya membuat dengan tipe data int dengan panjang 3 karakter.

Alamat

Alamat menggunakan tipe data varchar dengan 50 karakter.

jk

jk menggunakan tipe data enum dengan merekomdasikan jenis kelamin tersebut.


6. Lalu Langkah Selanjutnya Untuk Mengecek Hasil Nya Dengan Ketik desc (nama tabel).

![](https://1.bp.blogspot.com/-XN0sODfNMw8/YC6tQc_jcfI/AAAAAAAAB_k/0A9GodAZw5oPqmXQqJ56txWp6x2k66YkACLcBGAsYHQ/s700/capture_20210217221311.png)

![](https://1.bp.blogspot.com/-6IBNs6SQTDU/YC6uxyUZkMI/AAAAAAAACAY/Zy3ROkdSgnQxKNgHLHjvBNpiDvuIQ9iiwCLcBGAsYHQ/s574/capture_20210217222252.png)

![](https://1.bp.blogspot.com/-D9LlpKyB-6c/YC6uxxvpDqI/AAAAAAAACAQ/MI1cAFI9qQsB4rnZ-A-e7qA8srJNOAqjgCLcBGAsYHQ/s608/capture_20210218014743.png)

![](https://1.bp.blogspot.com/-tHs7MEmPGps/YC6ux6qV8FI/AAAAAAAACAU/RCRi9RnkZaIBYaVZiivzUJV-jjqe5WW3QCLcBGAsYHQ/s686/capture_20210218021151.png)

7. Oke Lanhkah Selanjutnya Kita Tambahkan Data Kedalam Table Database Dengan Cara "insert"

![](https://1.bp.blogspot.com/-oQNrxrDQz9o/YC6viGTjZXI/AAAAAAAACA4/BdJWeSKbgSQAz-HXxmXJc6J4xZJo0BLPwCLcBGAsYHQ/s700/capture_20210217221358.png)

![](https://1.bp.blogspot.com/-LfVNng3HkqA/YC6viKPVYTI/AAAAAAAACA0/E72ynBdYUI0aZ3_cvGGqePwY8hWjDExlACLcBGAsYHQ/s583/capture_20210217222300.png)

![](https://1.bp.blogspot.com/--cydJawX9cA/YC6vibzeIQI/AAAAAAAACA8/U1gA9eJ0srIT973WX8Pq2pPMelbkDLhfwCLcBGAsYHQ/s1154/capture_20210218014750.png)

![](https://1.bp.blogspot.com/-AihssjiQYlw/YC6viwV9FUI/AAAAAAAACBA/bglj3s1jiNQFq4zRqBDYjdrgVZcashv9gCLcBGAsYHQ/s1219/capture_20210218021158.png)


8. Untuk menampilkan data yang telah kita tambahkan. Bisa gunakan perintah select

Keterangan:

Susah Dijelasin Dengan Kata-Kata Coba Lihat Gambar Dibawah Saja:v,Pasti Mudah Dipahamin.

![](https://1.bp.blogspot.com/-JC5qbu7VUio/YC6w7RpNkwI/AAAAAAAACBg/osnKDaHwVQgLxCTAu-I7oKkCeO6TRuzcgCLcBGAsYHQ/s665/capture_20210217221433.png)

![](https://1.bp.blogspot.com/-tyVOH2pTaHw/YC6w7LOPe4I/AAAAAAAACBY/6bIHP99E884G74l-l19sEwOqAe8hJXwAwCLcBGAsYHQ/s411/capture_20210217222311.png)

![](https://1.bp.blogspot.com/--LxxXa2C84M/YC6w7JiH46I/AAAAAAAACBc/a2I76Wlk130duPMaOCNNiG4Cq0rKseUwQCLcBGAsYHQ/s902/capture_20210218014757.png)

![](https://1.bp.blogspot.com/-dOYogycESMk/YC6w77__taI/AAAAAAAACBk/o0aE1qHUtzoYMCcoH2cMogjosP_OSX8HgCLcBGAsYHQ/s953/capture_20210218021203.png)

SEKIAN TERIMA KASIH

SEMOGA BERMANFAAT