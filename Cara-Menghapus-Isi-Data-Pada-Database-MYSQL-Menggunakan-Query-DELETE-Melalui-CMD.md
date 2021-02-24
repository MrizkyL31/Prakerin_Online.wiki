![](https://1.bp.blogspot.com/-09NsY60qAKU/YDFKo-X4rfI/AAAAAAAACDE/XhvrEgsw6KU3bj1TaRPgbnBLgkpZRWsSwCLcBGAsYHQ/s748/deletemysqlpng.png)

Assalamualaikum Wr.Wb,

Kembali Lagi Dengan Saya MRizkyL, Dipembahasan Kali Ini Saya Akan Membahas Bagaimana Cara Hapus Data Pada Database MYSQL.



Lalu bagaimana cara menghapus data pada kolom tabel database MySQL ?

Untuk menghapus isi data MySQL dapat menggunakan perintah QUERY yaitu DELETE. 

Saya rasa Query DELETE mudah di ingat oleh seseorang karena artinya sudah jelas yaitu hapus. Hapus yang di maksud disini yaituu Hapus Data pada Database MySQL.



CARA HAPUS DATA PADA TABEL DATABASE MYSQL

Untuk melakukan hapus data MySQL dapat menggunakan suatu kondisi tertentu.

Lagi lagi PRIMARY KEY sebagai salah satu kunci untuk acuan hapus data di karenakan pada kolom yang di atur sebagai PRIMARY KEY tidak terdapat data yang duplikat.

Tutorial Hapus Data MySQL kali ini saya menggunakan tabel yang sudah ada yaitu tabel dengan nama tabel mahasiswa


Berikut Adalah Konsep Table Saya Pada Database MYSQL Pada Table Mahasiswa

![](https://1.bp.blogspot.com/-udpGmW122cU/YDFLyNtJ2EI/AAAAAAAACDQ/wYRnV8trwjcsHsw_u3aOV2TFyf_YjxjcwCLcBGAsYHQ/s850/capture_20210221003938.png)

Hapus Data MySQL menggunakan Query DELETE
Seperti yang saya singgung sebeluumnya bahwa perintah untuk menghapus data MySQL menggunakan perintah Query DELETE.

Sebelum melakukan hapus data, mari kita lihat data sebelumnya.

![](https://1.bp.blogspot.com/-udpGmW122cU/YDFLyNtJ2EI/AAAAAAAACDQ/wYRnV8trwjcsHsw_u3aOV2TFyf_YjxjcwCLcBGAsYHQ/s850/capture_20210221003938.png)

Contoh hapus data pada database MySQL yaitu menghapus data dengan jk="P".

Perintah hapus data pada tabel mahasiswa di atas yaitu

![](https://1.bp.blogspot.com/-Z7af-LWc_dY/YDFMewjqWgI/AAAAAAAACDY/0gQI2rS7hlYfsHm_PN01cXKx8zHfDSSfwCLcBGAsYHQ/s579/capture_20210221004212.png)

Hapus data menampilkan keterangan berhasil. Kita periksa hasilnya.

Pada Tabel di atas menampilkan data MySQL pada tabel pegawai, menandakan bahwa jk="P" telah hilang. Artinya penghapusan data berhasil di lakukan.
Cara menghapus seluruh data pada MySQL
Nah, terkadang ada kalanya ada kebutuhan dimana harus menghapus isi data dengan tujuan tertentu.

Perintah Query tetap menggunakan query DELETE.

Sebagai contoh saya akan menghapus semua isi tabel pada tabel database mahasiswa

![](https://1.bp.blogspot.com/-6sYcF14NqKI/YDFNX4BDO7I/AAAAAAAACDs/x5EjwIdbqs83PO-pdqemSwQ0DtGHIshsQCLcBGAsYHQ/s388/capture_20210221004334.png)

Sekarang mari kita tampilkan datanya.

![](https://1.bp.blogspot.com/-ioXrFhBPWnc/YDFNhcUAAGI/AAAAAAAACDw/WbeAw1vuN8EbQMUtiG9T0erTcYGZskWCgCLcBGAsYHQ/s404/capture_20210221004340.png)

Data pada tabel pegawai telah hilang, artinya kita berhasil menghapus seluruh data.

Kesimpulan

Kesimpulan cara hapus data MySQL yaitu perintah yang digunakan untuk menghapus isi data MySQL dengan perintah DELETE dan TRUNCATE. Perintah Query 

TRUNCATE untuk keperluan membersihkan isi data MySQL. Sedangkan Query DELETE dapat dilakukan dengan kondisi tertentu sebagai acuan penghapusan data MySQL.

Sekian Cara Hapus Isi Data pada Tabel Database MySQL.

Sekian Terima Kasih.

Semoga Bermanfaat.