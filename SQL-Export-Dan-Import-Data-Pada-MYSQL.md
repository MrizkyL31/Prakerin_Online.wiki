![](https://1.bp.blogspot.com/-SXyu9aS_HaA/YEDUrTsxxdI/AAAAAAAACM0/sMaDgTYyAvcXdN77RoM17VwYVk2InfsNwCLcBGAsYHQ/s770/1-4.png)

Assalamualaikum Wr.Wb
Hello Kembali Lagi Dengan Saya MRizkyL, Dipembahasan Kali Ini Saya Akan Membahas Bagaimana Cara Mengexpor Data Pada MYSQL Dan Mengimpor Data Pada MYSQL. Seblum Kita Mulai Kita Bahas Terlebih Dahulu Apa Itu Expor Dan Impor.



MENGEKSPOR TABEL ATAU DATABASE SEBAGAI DATA MENTAH
Program mysqldump digunakan untuk menyalin atau membuat cadangan tabel dan database. Itu dapat menulis output tabel baik sebagai Datafile Mentah atau sebagai sekumpulan pernyataan INSERT yang membuat ulang catatan dalam tabel.



MENYALIN TABEL ATAU DATABASE KE HOST LAIN
Jika Anda ingin menyalin tabel atau database dari satu server MySQL ke server lain, maka gunakan mysqldump dengan nama database dan nama tabel.



Oke Langsung Saja Kita Praktekan:



Ekspor Data

1). Oke Pertama" Kita Coba Lakukan Expor Data Pada Database apotek Dengan Perintah Dibawah.

![](https://1.bp.blogspot.com/-eqZbd5dUuM8/YEDeFmjoXiI/AAAAAAAACM8/5XBrbeS6FTc62iSeKVD0Zz4R9DCzlICvACLcBGAsYHQ/s676/capture_20210301221208.png)

2). Dan Disini Bisa Dilihat Expor Data Pada DATABASE MYSQL Berhasil.

![](https://1.bp.blogspot.com/-HyLitSco0Ig/YEDfOKcyfoI/AAAAAAAACNE/l5i2KrrdkxQebUEUgUdtVbnOvLIIW-t_ACLcBGAsYHQ/s1288/capture_20210301221229.png)

3). Dan Disini Kita Cek Dari Yang Di Expor Tadi,Dan Hasilnya Disini Bisa Dilihat Bahwa Data Pada Database apotek.

![](https://1.bp.blogspot.com/-9Gph3bYmzZk/YEDkyXzpwlI/AAAAAAAACOU/B0c5NvlHzzAqGpCqMxXq3PPAqyrW-NoRgCLcBGAsYHQ/s1348/capture_20210301221322.png)

Impor Database Pada MYSQL

1). Pertama Kita Login Terlebih Dahulu Kedalam User Root,

![](https://1.bp.blogspot.com/-74TKUxWaXqQ/YEDmZgsoKpI/AAAAAAAACOc/-yjdEcFemTsGKzAYJvc2OSb30b4obPukwCLcBGAsYHQ/s582/capture_20210301221429.png)

2). Selanjutnya Kita Buat Database Baru,

![](https://1.bp.blogspot.com/-dqVfgDtDHxs/YEDmZzjwAKI/AAAAAAAACOk/13AFBdp8SIIWNT5dClYCnYflSAoAV80nACLcBGAsYHQ/s635/capture_20210301221502.png)

3). Jika Sudah Buat Database Baru Kita Exit Dari User ROOT, Dan Kita Masuk Kedalam Directory Folder Data Yang Siap Di Impor

![](https://1.bp.blogspot.com/-Zh20oLSe-Nc/YEDmZn0m6mI/AAAAAAAACOg/QM-PnSu9Rr8Karw27nYxfbTkyDhrr7aQgCLcBGAsYHQ/s501/capture_20210301221537.png)

![](https://1.bp.blogspot.com/-PZah3tQ54Cg/YEDmaxJWjkI/AAAAAAAACOs/mNT9kyFMKxU4IL0Cioyzz4CCLnN8C84HgCLcBGAsYHQ/s1284/capture_20210301221657.png)

4). Dan Disini Kita Coba Lakukan Import Dengan Perintah Dibawah.

![](https://1.bp.blogspot.com/-Y4RNDazcg0k/YEDmaqd6hfI/AAAAAAAACOo/JOCHRAin2ecOJVoz0hHLb4cieIWC3dMjQCLcBGAsYHQ/s792/capture_20210301221740.png)

5). Dan Disini Kita Login Kembali Kedalam User ROOT.

![](https://1.bp.blogspot.com/-JpaRq8JBehM/YEDmazDZ-eI/AAAAAAAACOw/tpJPpb5F3e4sMnPQJWVpYrsrHtl5XUiIgCLcBGAsYHQ/s644/capture_20210301221844.png)

6). use apotek Untuk Menggunakan Database Pada Apotek, Dan Kita Cek Table Data Pada Database Apotek.

![](https://1.bp.blogspot.com/-QeBLErydB14/YEDmcEdg_YI/AAAAAAAACO4/0CWSKnQ1QfsuQTSEoCARt7cPPku_hcDtwCLcBGAsYHQ/s960/capture_20210301221933.png)

7). Dan Disini use akademik Untuk Menggunakan Database Akademik, Dan Disini Kita Cek Data Yang Di Impor Tadi Kedalam Database Akademik. Dan Hasilnya Data Berhasil Ter Impor.

![](https://1.bp.blogspot.com/-9YXrsZ38asY/YEDmcQfx6TI/AAAAAAAACO8/dUMKUig_J20RK7HkRBHluoH5xRUNwRCDgCLcBGAsYHQ/s944/capture_20210301221959.png)

SEKIAN TERIMA KASIH
SEMOGA BERMANFAAT