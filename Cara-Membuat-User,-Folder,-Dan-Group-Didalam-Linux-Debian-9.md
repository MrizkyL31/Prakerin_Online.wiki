![](https://lh3.googleusercontent.com/-B6cTJcIU-zE/X_Q3cHHg09I/AAAAAAAABxM/wGMf4Cuby1kB0JVY7G44adRwAAp5fh_igCLcBGAsYHQ/image.png)

Pada dasarnya sistem operasi Linux memang dirancang untuk bekerja dengan banyak user, artinya dengan Linux kita bisa melakukan login dengan berbagai nama user, dan tentu saja dengan hak yang berbeda-beda dan hak akses yang berbeda pula untuk file dan direktori.
Tidak hanya membuat user saja, tapi semua user yang ada dapat dikelompokkan. Contoh penerapannya, kita membuat banyak user berdasarkan department pada suatu instansi Perguruan Tinggi. Misalkan terdapat beberapa user diantaranya, Prodi, Jurusan, Management yang dikelompokkan pada group PolinesJaya. Berikut langkah-langkah untuk membuat User dan Group pada Linux

1.   Cara Membuat User

Step 1 ( Buka Linux)

Step 2 ( menambahkan user)

Untuk menambahkan User baru, ikuti langkah berikut ini

1.    Masuk/ login sebagai root, dengan mengetikkan command “su”

2.    Masukkan password

![](https://1.bp.blogspot.com/-eR-C0Z1XqSk/X_Q4Mxr6s2I/AAAAAAAABxU/mUD93KX5taw4qqcvtToKpjd7kewjT2fjACLcBGAsYHQ/s599/capture_20210105164038.png)

3.    ketikkan adduser (spasi) nama user, kemudian enter

4.    is the information correct? [Y/N] à ketikkan Y

5.    Lakukan penamabahan User sesuai yang ada butuhkan

![](https://1.bp.blogspot.com/-Uvm3vm3UoEA/X_Q4YFHly9I/AAAAAAAABxY/Ofm2KLJpuJQ5ccOZsUacatZjWYuNZrS1QCLcBGAsYHQ/s532/capture_20210105164155.png)

6.    Untuk melihat apakah user yang sudah dibuat sudah masuk atau belum, ketikkan command “ cat /etc/passwd “

![](https://1.bp.blogspot.com/-35dAY0S6Mys/X_Q4x_2zYSI/AAAAAAAABxk/dV1JSicx0t4NUo0_LvL8jREvvWb3sDE7QCLcBGAsYHQ/s691/capture_20210105164310.png)

2.   Cara Membuat Folder

1.    Ketik Command/Perintah "mkdir" Untuk Membuat Folder.

2.    Ketik Command/Perintah "ls -l" Untuk Mengecek Isi Folder Yang Sudah Ada Ataupun Belum.

![](https://1.bp.blogspot.com/-1sp2oRELRKw/X_Q5cm2UpWI/AAAAAAAABxs/e7XiL9jGCfMstm6bb2JMxNsHZ7WGrwQ2QCLcBGAsYHQ/s481/capture_20210105164412.png)

3.   Cara Membuat Group

1. Ketikkan command groupadd <spasi> nama group

![](https://1.bp.blogspot.com/-VwMa-KegBsA/X_Q6Lfv1-QI/AAAAAAAABx0/l-7U5q7Er_oCFWQwjmNuvonfCg1XlRtFQCLcBGAsYHQ/s336/capture_20210105164652.png)

2.  Untuk mengecek apakah group yang dibuat sudah masuk atau belum, maka ketikkan command “ cat /etc/group “

![](https://1.bp.blogspot.com/-YhfCIjbx5fY/X_Q7BD5Sz1I/AAAAAAAAByQ/rij8Dc_5VcADzbjl9a_P-q3F1aRu_ZH5QCLcBGAsYHQ/s336/capture_20210105165056.png)

4.   Cara mengelompokkan User ke dalam Suatu Group

1.    Ketikkan command “ usermod -a (name user) -d (name folder) -G(name group) nama group

![](https://1.bp.blogspot.com/-fYz2rQvT7gk/X_Q7X1YSckI/AAAAAAAAByY/0Fs87olva4I2b8COYxJaVy_Ew-pZj2EmgCLcBGAsYHQ/s578/capture_20210105165012.png)

2.    Untuk melihat 3 user yang sudah di kelompokkan dalam satu group, maka ketikkan command “ cat /etc/group “

![](https://1.bp.blogspot.com/-rFTyyCwLDLE/X_Q77qvpyDI/AAAAAAAAByk/ZuFP8wXk0SE--6_3aBz3H8f0E-_-87cYACLcBGAsYHQ/s344/capture_20210105165036.png)

![](https://1.bp.blogspot.com/-OAYg-p7PTYQ/X_Q7_25hnjI/AAAAAAAAByo/vpN7Tb85ZEM0FSSub-4Us8G0KxuOE4K5ACLcBGAsYHQ/s336/capture_20210105165056.png)

SEKIAN TERIMA KASIH

SEMOGA BERMANFAAT
