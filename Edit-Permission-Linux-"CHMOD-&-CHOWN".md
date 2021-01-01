 "CHMOD"

Apa itu "CHMOD"? CHMOD merupakan singkatan dari Change Mode (mengubah mode) perintah ini digunakan untuk mengubah file dan folder, ada tiga jenis hak akses yang biasanya dipakai pada chmod beserta simbol yaitu: r = read/membaca w = write/menulis x = execute/mengeksekusi.

Dan RWX memiliki nilai loh! yaitu 7 (R+W+X = 7), r-- = 4, -w- = 2, --x = 1, Untuk list number permissionnya adalah :

0 = ---

1 = --x

2 = -w-

3 = -wx

4 = r--

5 = r-x

6 = rw-

7 = rwx

Sekarang kita akan melakukan edit permission dengan "CHMOD"

Ingat! buatlah beberapa file terlebih dahulu di folder yang sudah dibuat.

Contoh saya akan membuat permission untuk beberapa file dengan format -rw-r-xr-x (655) lalu masukkan Command/Perintah : "chmod 655 namefile.txt"

Untuk mengecek sudah berubah atau belum, gunakan Command/Perintah "ls -lah" setelah chmod

![](https://1.bp.blogspot.com/-7BctgHoNWtI/X-6mzdaA9NI/AAAAAAAABpM/3JWhe10OlmA8Tn2ginLuikol8P5On6oKQCLcBGAsYHQ/s594/capture_20210101111429.png)

Selanjutnya saya akan membuat permission untuk beberapa file lagi dengan format -r-xr---wx (543) lalu masukkan Command/Perintah : "chmod 543 namefile.txt"

Untuk mengecek sudah berubah atau belum, gunakan Command/Perintah "ls -lah" setelah chmod

![](https://1.bp.blogspot.com/-4kpLz613SXQ/X-6nJ34UlDI/AAAAAAAABpU/z52nSy_73sE5-NJGBUykGBBntfbuLh_FACLcBGAsYHQ/s593/capture_20210101111900.png)

"CHOWN"

Apa itu "CHOWN"? CHOWN Adalah perintah di linux yang bisa mengubah kepemilikan suatu file atau folder ke user lain. Saat kita memiliki file (contoh : laporan_siomay.txt, laporan_siomayy.txt, laporan_siomayyy.txt) dan kita ingin membuat owner dan grup file ini menjadi sesuai dengan yang kalian inginkan, lalu untuk memisahkan nya dengan menggunakan simbol titik dua ( : ).

Sebagai contoh silahkan masuk ke folder yang sudah dibuatkan file sebelumnya lalu masukan Command/Perintah : "cd name folder"

Untuk "CHOWN" masukkan Command/Perintah : "chown -R kyy26:kyy26 /home/kyy26/Produk"

Untuk mengecek sudah berubah atau belum masukkan juga Command/Perintah "ls -lah" setelah chown

![](https://1.bp.blogspot.com/-usb86XYVwZM/X-6naBlsduI/AAAAAAAABpc/i45mWKbeC5ACxwjU6vY9Fn5raJISMVSRACLcBGAsYHQ/s549/capture_20210101112152.png)

Kemudian masukkan Command/Perintah : "su kyy26"

Setelah "su" kita masuk ke GNU nano dengan Command/Perintah : "nano namefile.txt"

Saat masuk GNU nano tulislah kata-kata bebas terserah kalian

![](https://1.bp.blogspot.com/-xIKb7o_qHc8/X-6o6KU2aBI/AAAAAAAABpw/AcEHNtZJu7Q77dnp1Yq3JwM3-gkCpjunwCLcBGAsYHQ/s402/capture_20210101112517.png)
![](https://1.bp.blogspot.com/-geQC71hd6zo/X-6p_kBRvEI/AAAAAAAABqE/86dtvufPrXQqiH2jNWy2VbKQ0i1zzcjlwCLcBGAsYHQ/s644/capture_20210101112637.png)

Setelah dilihat-lihat kok "Error Writing Permission Denied" ya? mengapa bisa terjadi? Hal itu dikarenakan format -rw-r-xr-x (655) yang artinya pemilik bisa membaca dan menulis, tetapi kelompok dan orang lain hanya bisa membaca dan mengeksekusi tapi tidak bisa menulis.

Contoh kedua : Untuk langkah-langkahnya sama seperti contoh sebelumnya tetapi kita hanya mengubah user, folder, dan filenya.

Sebagai contoh silahkan masuk ke folder yang sudah dibuatkan file sebelumnya lalu masukan Command/Perintah : "cd name folder"

Untuk "CHOWN" masukkan Command/Perintah : "chown -R kyy26:kyy26 /home/kyy26/Produk/Driver"

Untuk mengecek sudah berubah atau belum masukkan juga Command/Perintah "ls -lah" setelah chown

![](https://1.bp.blogspot.com/-whuj9t2Ml9Q/X-6p8PjbMlI/AAAAAAAABqA/b3uYcGco9kkdAE-D4KmeJ96lUtuKbB9KQCLcBGAsYHQ/s642/capture_20210101112918.png)

Kemudian masukkan Command/Perintah : "su name user lain"

Setelah "su" kita masuk ke GNU nano dengan Command/Perintah : 

![](https://1.bp.blogspot.com/-YOMhVySqXXA/X-6qdV0nMNI/AAAAAAAABqQ/tqVxxfNioIUUQLT-pAXkpFuc2do7g2rQgCLcBGAsYHQ/s399/capture_20210101113007.png)
![](https://1.bp.blogspot.com/-0l6igA_GEjw/X-6q67ivgEI/AAAAAAAABqc/Ssi3r5f_EZkMrLk_w8oHt0Sp7570SRMXwCLcBGAsYHQ/s641/capture_20210101113253.png)

Setelah dilihat-lihat kok "Error Reading Permission Denied" ya? mengapa bisa terjadi? Hal itu dikarenakan format -rw-r-x--x (651) yang artinya pemilik bisa membaca dan menulis, kelompok bisa membaca dan mengeksekusi, tetapi orang lain hanya bisa mengeksekusi, tentu orang lain tidak bisa membaca dan menulis.

Ingat! untuk pengecekkan file yang tadi digunakan saat masuk GNU nano bisa dengan Command/Perintah : "cat name folder.txt"

Dan ternyata tetap "Permission Denied"

![](https://1.bp.blogspot.com/-GGESxyVX62s/X-6rI18LoNI/AAAAAAAABqk/1Bzoq1xxiiIkeU878NBPSk9yiXkgQH0agCLcBGAsYHQ/s376/capture_20210101113339.png)

SEKIAN TERIMA KASIH

SEMOGA BERMANFAAT

