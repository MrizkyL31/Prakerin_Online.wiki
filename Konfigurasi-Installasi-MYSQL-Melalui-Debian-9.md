![](https://1.bp.blogspot.com/-MMl2uWV6yNs/YDkECwFijJI/AAAAAAAACEQ/llbEOLHajLYoBDr8cUy6z80Dwiw-XIwOgCLcBGAsYHQ/s770/1-4.png)

Assalamualaikum Wr.Wb

Kembali Lagi Dengan Saya MRizkyL, Dipembahasan Hari Ini Saya Akan Membahas Bagimana Caranya Konfigurasi Installation MYSQL, Sebelum Itu Kalian Tahu Apa Itu MYSQL? Oke Kita Bahas.

MySQL adalah DBMS yang open source dengan dua bentuk lisensi, yaitu Free Software (perangkat lunak bebas) dan Shareware (perangkat lunak berpemilik yang penggunaannya terbatas). Jadi MySQL adalah database server yang gratis dengan lisensi GNU General Public License (GPL) sehingga dapat Anda pakai untuk keperluan pribadi atau komersil tanpa harus membayar lisensi yang ada.

Seperti yang sudah disinggung di atas, MySQL masuk ke dalam jenis RDBMS (Relational Database Management System). Maka dari itu, istilah semacam baris, kolom, tabel, dipakai pada MySQL. Contohnya di dalam MySQL sebuah database terdapat satu atau beberapa tabel.

SQL sendiri merupakan suatu bahasa yang dipakai di dalam pengambilan data pada relational database atau database yang terstruktur. Jadi MySQL adalah database management system yang menggunakan bahasa SQL sebagai bahasa penghubung antara perangkat lunak aplikasi dengan


Inti Materi:

* Installation MYSQL Melalui Debian
* Create Database MYSQL
* Create User MYSQL
* Premission GRANT
* Create Table Database MYSQL
* INSERT, UPDATE Database Pada MYSQL

Oke Langsung Saja Kita Mulai Konfigurasi Nya;

* Installation MYSQL Melalui Debian

Buka VM Kalian Pada Virtual Box Kalian, Kemudian Ketik Command "apt-get install mysql-server" Sebelum Install Diharapkan Ganti Terlebih Dahulu Reposity Kalian Kemudian Ketik Command "apt-get update".

![](https://1.bp.blogspot.com/-QrJShut8V6o/YDkIXwl4PtI/AAAAAAAACEY/y6VIvudjL-8cew5dcMbKm5KEM_OjU4oJQCLcBGAsYHQ/s946/capture_20210226205902.png)

Kemudian Disini Kalian Setting Terlebih Dahulu Dengan Ketik Command "mysql_secure_installation".

![](https://1.bp.blogspot.com/-k4sK8WqwUiE/YDkJUEiOngI/AAAAAAAACEg/UJvpqtuTKkcw4PHmXXV_auW5m_HCKckaQCLcBGAsYHQ/s710/capture_20210226205915.png)

Kemudian Kalian Masuk Kedalam Directory MYSQL Tersebut, Kalian Login Sebagai User Root Dengan Cara Ketik Command "mysql -u root -p" .

![](https://1.bp.blogspot.com/-lyhUlKkUxlM/YDkJoU2144I/AAAAAAAACEo/pWlylS9Xle8A4GOrHS-LKD_eqWInFtx5QCLcBGAsYHQ/s1167/capture_20210226205932.png)

* Create Database Pada MYSQL

Oke Selanjutnya Kita Buat Database Terlebih Dahulu Pada MYSQL,

![](https://1.bp.blogspot.com/-wtuGNYTmOR4/YDkJ-7EEJhI/AAAAAAAACEw/LbgJ9e8H0Bg3OZzDFry6t1ExSj58O2eDwCLcBGAsYHQ/s624/capture_20210226210004.png)

* Create User MYSQL

Oke Selanjutnya Kita Buat User Terlebih Dahulu Pada MYSQL, Sebelum Itu Kita Masuk Ke Dalam MYSQL Dengan Cara ketik Command "use mysql".

![](https://1.bp.blogspot.com/-PqgW1DVApes/YDkKmo4Z3yI/AAAAAAAACE4/GLKNqiWmIXMA_TLi4WCOHQNXaSaF3EtFACLcBGAsYHQ/s987/capture_20210226210255.png)

Oke Selanjutnya Kita Buat User Baru Dengan Cara Seperti Dibawah.
Note:"123" Itu Sebagai Password.

![](https://1.bp.blogspot.com/-Dzhca8evZNU/YDkLYF3dwII/AAAAAAAACFA/AeQJrzQ2eIM03UwS-IYfpxQP9NIq1TqMwCLcBGAsYHQ/s984/capture_20210226210250.png)

* Premission GRANT

Oke Selanjutnya Kita Premission Grant, Dengan Cara Seperti Dibawah,

Note:Disini Kalian Pilih Apa Saja Yang Akan Dipakai/Di izinkan Menggunakan Query Tersebut, Jika Kalian Lakukan Update Data Tetapi Di Grant Kalian Belum Izinkan Maka Tidak Bisa Dipakai Query Tersebut, Itulah Mengapa Kalian Melakukan Grant Yang Akan Di gunakan Nanti Di User Kalian Buat Tadi.

Note: Pada Grant Dibawah bagian "apotek.*" Disitu Diartikan Kalian Di izinkan Memakai Query Tersebut Kepada Semua Table Yang Dibuat. Bisa Dibilang Unlimited.

![](https://1.bp.blogspot.com/-AVW-JjOjph8/YDkMlmgGrXI/AAAAAAAACFQ/zDK2r-47kpAnKt9wpyCQoaV3UdacszJGwCLcBGAsYHQ/s1306/capture_20210226210934.png)

Oke Selanjutnya Kita Ketik Command "flush privileges",Flush Privileges berfungsi untuk memerintahkan flush kepada sistem untuk membaca ulang tanpa harus merestart server mysql

![](https://1.bp.blogspot.com/-LqJrqAy5riI/YDkPCMG9ClI/AAAAAAAACFY/3IRk3NiD-XMn5arcXWYg-TPaTCGnNvJMACLcBGAsYHQ/s568/capture_20210226220358.png)

Oke Selanjutnya Kita Exit Daru User Root Kita Ganti Ke User Yang Sudah Dibuat Sebelumnya.

![](https://1.bp.blogspot.com/-KToiw0K5O5A/YDkPi03aSkI/AAAAAAAACFg/WQlclpi646gMP-90K1i5Wjjkavr1BawggCLcBGAsYHQ/s509/capture_20210226210953.png)

Kita Login Terlebih Dahulu Kedalam User Yang Sudah Dibuat Tadi Dengan Command "mysql -u kyy -p"

![](https://1.bp.blogspot.com/-HV8IthtanhM/YDkROBGuzeI/AAAAAAAACFo/5rK25hFU87gOWFqpjSZ3s-lmS0jE0G_gwCLcBGAsYHQ/s1112/capture_20210226211017.png)

Selanjutnya Kita Lihat Terlebih Dahulu Database Yang Sudah Kita Buat Sebelumnya Dengan Command "show databases;"

![](https://1.bp.blogspot.com/-IVdhLKb-2xM/YDkRgTeG6KI/AAAAAAAACFw/dvyJoQiNiCsYzxeBVH0M9ANbAZM3ngKMgCLcBGAsYHQ/s486/capture_20210226211042.png)

Ketik "use apotek;" Untuk Menggunakan Database Yang Kita Buat Seblumnya.

![](https://1.bp.blogspot.com/-WtABKJZNwFo/YDkR9DCTLCI/AAAAAAAACF4/N7kZ1JjfVzUWue9EPNc1gidXNV8lr0jBgCLcBGAsYHQ/s435/capture_20210226211059.png)

* Create Table Database Pada MYSQL

Oke Disini Kita Buat Table" Pada Database, Dengan Cara Seperti Dibawah.

![](https://1.bp.blogspot.com/-hMurF-41EEw/YDkSQ_SS4II/AAAAAAAACGA/hj-05TghYzYQYVrTbSFi75aYbBlQN7-AQCLcBGAsYHQ/s616/capture_20210226211444.png)

Penjelasan:

ID_Obat varchar (10) Yang Artinya ID_Obat Yang Berisi Data Huruf Dan Angka Sebanyak 10 Karakter.

Nama_Obat varchar (30) Yang Artinya Nama Obat Yang Berisi Data Huruf Dan Angka Sebanyak 30 Karakter.

Stok int (20) Yang ArtinyaStok Yang Beri Data Angka Sebanyak 3 Karakter.

Oke Langkah Selanjutnya Kita Lihat Hasilnya Dengan Ketik Command "desc obat"

![](https://1.bp.blogspot.com/-QH6Pbc61Qhc/YDkT--WGDjI/AAAAAAAACGI/PixT6V0TLs0Bx_nEBgjUVfUeckSe2ZjxACLcBGAsYHQ/s838/capture_20210226211504.png)

* INSERT. UPDATE Pada Database MYSQL.

Oke Selanjutnya Kita Lakukan Insert Data Pada Database Dengan Cara Seperti Dibawah.

![](https://1.bp.blogspot.com/-29o4iPJBTKM/YDkUR-zbqDI/AAAAAAAACGQ/gU1yBJxpvNkltKa659rQnUvw8UHhN9cZACLcBGAsYHQ/s861/capture_20210226211641.png)

Oke Selanjutnya Kita Cek Hasilnya Database Yang Sudah Kita Insert Data Sebelumnya Dengan ketik Command "select * from obat;"

![](https://1.bp.blogspot.com/-8ORARf8hf6I/YDkVnKUry-I/AAAAAAAACGg/HGG33jH5ZEgIQaag7w_8lu16CqOiCuc3ACLcBGAsYHQ/s593/capture_20210226211701.png)

Oke Selanjutnya Kita Lakukan Update Data Pada MYSQL. Dengan Cara Seperti Dibawah.

![](https://1.bp.blogspot.com/-fuNnls8e_QQ/YDkVuGlmtJI/AAAAAAAACGk/ic-KvrZaqucuqUZWAZMSn9jaAbUJb4MSgCLcBGAsYHQ/s918/capture_20210226211821.png)

Oke Selanjutnya Kita Cek Data Yang Kita Update Sebelumnya Dengan Ketik Command "select * from obat;"

![](https://1.bp.blogspot.com/-grff318Vzbw/YDkWXBcNHrI/AAAAAAAACGw/Eklwb-MgpIwSkvCyi6Aveatr-hNYPAyPwCLcBGAsYHQ/s543/capture_20210226211841.png)

Pada tabel database di atas sudah berubah data yang kita inginkan.

SEKIAN TERIMA KASIH

SEMOGA BERMANFAAT