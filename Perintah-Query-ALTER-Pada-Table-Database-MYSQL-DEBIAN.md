![](https://1.bp.blogspot.com/-RM8rHOH7SXU/YDqEQblArXI/AAAAAAAACG4/PQkIBjUU9pQpmEvQQSgJa5n9bIK0tDbZwCLcBGAsYHQ/s770/1-4.png)

Assalamualaikum Wr.Wb

Kembali Lagi Dengan Saya MRizkyL, Dipembahasan Hari Ini Saya Akan Membahas Cara Menggunakan Query ALTER Pada Table Database. Sebelum Itu Kalian Tau Apa Itu ALTER Table?.Kalo Belum Tau Mari Kita Bahas.



Apa Itu Alter Table?
ALTER TABLE adalah salah satu perintah di database MySQL untuk merubah struktur table baik itu merubah nama table, merubah nama kolom, merubah tipe data, dan lain-lain.


Oke Mari Kita Bahas Saja.

1). Oke Pertama Kita Login Terlebih Dahulu Kedalam User MYSQL

![](https://1.bp.blogspot.com/-m5KBrhLuKaI/YDqFs-kq1UI/AAAAAAAACHA/XY-WuQA48KQL6yK6wbhZ8NNEzfUxMv-3QCLcBGAsYHQ/s1108/capture_20210228002117.png)

2). Oke Selanjutnya Kita Cek Terlebih Dahulu Database Yang Akan Digunakan Dengan Ketik "show databases;" .

![](https://1.bp.blogspot.com/-94dPV4pGVGM/YDqGAHfP9bI/AAAAAAAACHI/NkBiNoY7k-k34y8oHPsstfudKKHVXwpQwCLcBGAsYHQ/s478/capture_20210228002142.png)

3). Oke Selanjutnya Kita Gunakan Database Yang Kita Inginkan Dengan Cara Ketik "use apotek;".

![](https://1.bp.blogspot.com/-_pp5oqOtRsM/YDqGWVJ7izI/AAAAAAAACHQ/5kz5jo1oWAcbqEiB9ObbZxzAbFqNUK8ngCLcBGAsYHQ/s967/capture_20210228002156.png)

4). Oke Kita Cek Terlebih Dahulu Table Yang Dipunya Pada Database.

![](https://1.bp.blogspot.com/-8UlWGQo_Q9s/YDqG7uutgdI/AAAAAAAACHc/9Qz2OvdvdqsBhlRaK-4IC5F54Iw0znZVgCLcBGAsYHQ/s443/capture_20210228002206.png)

5). Oke Kita Buat Terlebih Dahulu Table Baru Yang Akan Kita Coba Pada QUERY ALTER.

![](https://1.bp.blogspot.com/-J0wOTovAWJ4/YDqHkPcGgNI/AAAAAAAACHw/lzKpxnK1sjUvetnZu64oga34Uv-ysgFSACLcBGAsYHQ/s592/capture_20210228002214.png)

6). Oke Selanjutnya Kita Coba Query ALTER Nya, Dan Ternyata Belum Bisa, Kenapa Ya?Karena Pada Postingan Sebelumnya Saya Belum Melakukan GRANT Pada Query ALTER Atau Bahasa Manusia Nya Belum Mendapatkan Izin Akses Menggunakan Query ALTER.

![](https://1.bp.blogspot.com/-PSCRXiZLBH4/YDqH9Yv71BI/AAAAAAAACH4/rLmnd09VznQlLqRvo74RdHwlro9R4qqAwCLcBGAsYHQ/s1217/capture_20210228002420.png)

7). Oke Selanjutnya Kita EXIT Dari User Terlebih Dahulu.

![](https://1.bp.blogspot.com/-FU4ik9NagTg/YDqI4yZDb6I/AAAAAAAACIA/Z_jEavbl5Z4qOZZRehllQq2Ws58z7_hMgCLcBGAsYHQ/s485/capture_20210228002434.png)

8). Oke Selanjutnya Kita Login Terlebih Dahulu Menggunakan User ROOT.

![](https://1.bp.blogspot.com/-WaLzABfHduw/YDqJE_nVYgI/AAAAAAAACIE/5kS_ZIYuzFA5hvdrrgqXAEKIAJjbfWV1QCLcBGAsYHQ/s1095/capture_20210228002456.png)

9). Cek Terlebih Dahulu Database Yang Dipunya.

![](https://1.bp.blogspot.com/-at0XWa_7FQs/YDqJU0-WInI/AAAAAAAACIQ/J7itSJGhaTUpk72uR72po8YJtV7YJtgUQCLcBGAsYHQ/s482/capture_20210228002517.png)

10). Oke Disini Kita Gunakan Database MYSQL.

![](https://1.bp.blogspot.com/-sP8sD0OxtpM/YDqJhS-KetI/AAAAAAAACIU/Naj8jbf7iowr9faB99SEnH_htI8MEBohgCLcBGAsYHQ/s932/capture_20210228002536.png)

11). Oke Disini Kita GRANT Terlebih Dahulu Pada Query ALTER.Atau Meminta Izin Akses Pada Query ALTER. 

![](https://1.bp.blogspot.com/-HnWF019xpsg/YDqJuJlQZ-I/AAAAAAAACIc/_VB4XVa5tc8oG-k-GtFa6vzAclrFqL7LQCLcBGAsYHQ/s1263/capture_20210228002846.png)

12). Oke Disini Kita EXIT Dari User Root, Dan Kita Login Kembali Kedalam User Yang Sudah Dibuat.

![](https://1.bp.blogspot.com/-K1mRguRi33I/YDqKLOgrkCI/AAAAAAAACIo/Hyb5nJljgqgvp9gS-9wGlzSrJGlGDl1TgCLcBGAsYHQ/s572/capture_20210228002919.png)


* Menambah KOLOM Atau FIELD

13). Oke Disini Kita Tambah KOLOM Dengan Menggunakan Query ALTER.

![](https://1.bp.blogspot.com/-NYc46jnsF38/YDqKbWkzKDI/AAAAAAAACIw/LxoCxtqBOXQwgxo3LD9jbKpiIjJ6WXgbQCLcBGAsYHQ/s552/capture_20210228003004.png)

14). Oke Disini Kita Cek Table Nya Dengan Cara Ketik Command "desc testing;", Oke Disini Bisa Dilihat Bahwa Kolom Yang Kita Tambahkan Sudah Bertambah Kedalam Table Yang Kita Buat.

![](https://1.bp.blogspot.com/-nXSITuZP0QI/YDqLLofWAZI/AAAAAAAACI4/KDFOozEba80wu6xpCdynjg8OPoCWEsjMQCLcBGAsYHQ/s814/capture_20210228003045.png)


* Menghapus KOLOM atau FIELD

15). Oke Disini Kita Coba Hapus KOLOM Yang Di Inginkan.

![](https://1.bp.blogspot.com/-F-qFgc4mqSU/YDqLnE1LCmI/AAAAAAAACJA/4NYlfXBRq4MIHtHeCSCKfDHkn616blmFQCLcBGAsYHQ/s573/capture_20210228003242.png)

16). Oke Kita Cek Hasil Nya, Dan KOLOM Yang Ingin Kita Hapus Sudah Terhapus.

![](https://1.bp.blogspot.com/-jZSoZoiIFzY/YDqMkliD_6I/AAAAAAAACJI/SyjCw8WYcr4pr179ysw8hpKm2L-6rjqtwCLcBGAsYHQ/s806/capture_20210228003301.png)


* Merubah Type DATA Pada KOLOM Atau FIELD

17). Oke Disini Kita Coba Rubah Type Data Pada Table.

![](https://1.bp.blogspot.com/-Ml0rAITanaA/YDqMzQMxCSI/AAAAAAAACJM/kpY-5socVfwKalmlZScTfbpZrfkCb1TLQCLcBGAsYHQ/s563/capture_20210228003420.png)

18). Oke Kita Cek Terlebih Daulu, Dan Hasil Nya Type Data Yang Kita Ingin Kita Rubah Sudah Berubah.

![](https://1.bp.blogspot.com/-XaPqSS54H3s/YDqNSh7dkgI/AAAAAAAACJY/K6KjZJy9X2IpzLV0TZdTYiGrGJ88HR-jQCLcBGAsYHQ/s795/capture_20210228003444.png)


* Merubah Atau Mengganti Nama Table 

19). Oke Disini Kita Coba Melakukan Mengganti Nama Table.

![](https://1.bp.blogspot.com/-1hxSJLbTrZY/YDqNs8eoBcI/AAAAAAAACJg/mJfhn9_yiRYtriyFhHU4csbDts-WSzNkwCLcBGAsYHQ/s536/capture_20210228003615.png)

20). Dan Kita Lihat Hasilnya, Dan Ternyata Nama Table Yang Kita Ingin Terubah.

![](https://1.bp.blogspot.com/-0fjOsti9mUk/YDqOEBaLQgI/AAAAAAAACJo/O8uu0DsoBbMetZvJ_6TxtGoxwyUoKRRbQCLcBGAsYHQ/s439/capture_20210228003631.png)

SEKIAN TERIMA KASIH

SEMOGA BERMANFAAT