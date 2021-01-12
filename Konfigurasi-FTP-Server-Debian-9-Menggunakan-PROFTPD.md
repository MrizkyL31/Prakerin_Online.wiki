![](https://1.bp.blogspot.com/-UthR1q_vOq4/X_1VpRO7_OI/AAAAAAAAB2U/f8QBT3GRlDchmVYo9GTmTB9GSEJkWlgvgCLcBGAsYHQ/s555/debian-9-555x347.jpg)

Hello Kembali Lagi Dengan Saya MRizkyL Pembahasan kali ini saya akan menjabarkan bagaimana cara dan langkah-langkah yang harus dilakukan untuk mengkonfigurasikan ftp server pada Debian 9.Sebelumnya apa itu FTP? FTP adalah sebuah protokol internet yang berjalan di dalam lapisan aplikasi sebagai standar untuk pengiriman file komputer antar mesin-mesin dalam sebuah jaringan. Ada pula fungsi FTP adalah untuk melakukan pengunduhan (download) dan pengunggahan (upload) berkas-berkas komputer antara klien FTP dan server FTP.Langsung saja dibaca penjelasannya dibawah ini selamat membaca semoga bermanfaat.
Tujuan   : 

- Dapat mengkonfigurasikan  FTP pada Debian 9.
- Dapat mengupload file dari client di Debian 9.
- Dapat memverifikasi ftp lewat cmd diDebian 9.
- Dapat Mengupload File Dari Winscp Ke Debian 9.

Manfaat :

 - Memperdalam ilmu tentang Debian.
 - Mengerti cara mengkonfigurasi FTP pada Debian9.
 
Oke Langsung Saja Kita Mulai.


1. Pertama kita install terlebih dahulu paket ftp nya dengan perintah apt-get install proftpd

`apt-get install proftpd`

![](https://1.bp.blogspot.com/-2Gfsbr1-WRI/X_1XVO2rCkI/AAAAAAAAB2k/6IVo3wFnTSAEHnxJFp_UeTUKEt35BXZQgCLcBGAsYHQ/s595/capture_20210111001949.png)

2. Selanjutnya Kita Install apt-get install ftp 

`apt-get install ftp`

![](https://1.bp.blogspot.com/-LpjwMHPq1go/X_1XayOqNMI/AAAAAAAAB2o/1GI5Dj4iVq84pf0B0RXNanRSL7-9d1A9ACLcBGAsYHQ/s519/capture_20210111002014.png)

3. Selanjutnya Kita Masuk Kedalam Direktory Proftpd Dengan Masukan Command/Perintah cd /etc/proftpd

`cd /etc/proftpd`

![](https://1.bp.blogspot.com/-YeXyrPi9CGU/X_1XwvlSK5I/AAAAAAAAB20/09QS95zMtacJWFEdp49OMT439J4s1AIYACLcBGAsYHQ/s329/capture_20210111002048.png)

4. Selanjutnya kita backup filenya, dengan mengetikkan perintah:

    cp proftpd.conf proftpd.conf.back.

    ls. (untuk melihat file yang sudah kita backup).

`cp proftpd.conf proftpd.conf.back`

`ls`

![](https://1.bp.blogspot.com/-tzedLWOfEa4/X_1YKcvgVvI/AAAAAAAAB28/tkJ5nnrP_-EG_wfVQDK2zYZTYrPM1c8AwCLcBGAsYHQ/s610/capture_20210111002121.png)

5. Jika sudah setelah itu kita konfigurasikan file proftpd, dengan mengetikka perintah: nano proftpd.conf.   

    Kita scrool sampai pada tulisan " Use this to jail all users in their homes" pada bagian DeafultRoot kita hapus tanda pagarnya ( # ). Jika sudah exit dan save.

`nano proftpd`

![](https://1.bp.blogspot.com/-hKFgXfxzLUM/X_1YkC12aTI/AAAAAAAAB3I/cmSajZb0QxUQ7-TsikozMXSA6-7dX4vLwCLcBGAsYHQ/s642/capture_20210111002215.png)

6. Selanjutnya kita restart proftpdnya terlebih dahulu, dengan mengetikkan perintah:
    /etc/init.d/proftpd restart.

`/etc/init.d/proftpd restart`

![](https://1.bp.blogspot.com/-dh-3Rh6GsOA/X_1ZLew5nKI/AAAAAAAAB3Q/7ZXhquq5ug8z9kvSiVjooNjD6xfpn9jPgCLcBGAsYHQ/s491/capture_20210111002302.png)

7. Setelah itu kita coba test ftp pada server, dengan mengetikkan perintah: ftp localhost.

    Selanjutnya kita login sama dengan kita login debian.
    
`ftp localhost`

![](https://1.bp.blogspot.com/-qom-bvUPLZo/X_1Zdrm4TjI/AAAAAAAAB3Y/n5wtZhbpBokVmkRPGqXuAX43_lImn4GTACLcBGAsYHQ/s580/capture_20210111002553.png)

8. setelah itu kita buka cmd untuk uji ftp, dengan mengetikkan perintah:
    ftp 192.168.43.26

`ftp 192.168.43.26`

![](https://1.bp.blogspot.com/-scmEMQkbhHg/X_1Z7hKDtYI/AAAAAAAAB3g/KMjAX1LQqUwSS0xWvIdAMXgBo9wuh8axQCLcBGAsYHQ/s558/capture_20210111002834.png)

9. Selanjutnya akan muncul pop up padalayar anda, pilih allow access.

![](https://1.bp.blogspot.com/-ZZvR5zWfUos/X_1ad-1hZTI/AAAAAAAAB3o/919hKUOczeEPu1l2BLrlRUk4-CI3lSQ1ACLcBGAsYHQ/s526/capture_20210111002920.png)

10. Selanjutnya kita ketikkan perintah ls, maka folder yang sebelumnya kita buat akan muncul.

`ls`

![](https://1.bp.blogspot.com/-k2T-Y8Ld8iM/X_1ay39w6DI/AAAAAAAAB3w/7iqa6nGxDgME6tCHJKW8uxeY_W7ZntP9gCLcBGAsYHQ/s514/capture_20210111002956.png)

11. Jika sudah kita uji pada browser, dengan mengetikkan perintah: ftp://192.168.43.26

     Selanjutnya akan muncul pop up untuk login, kita masukkan sama seperti kita login pada Debian kita, lalu pilih sign in.

`ftp://192.168.43.26`

![](https://1.bp.blogspot.com/-MGen1KvHbmg/X_1b33OOFRI/AAAAAAAAB4E/vkWNuaMPRo4Enkgo0x_7DAN3TiXcj9u9wCLcBGAsYHQ/s879/capture_20210112152026.png)

12. Jika tampilannya seperti dibawah ini maka kita sudah berhasil masuk.

![](https://1.bp.blogspot.com/-FdY9y72NrIA/X_1dJLNghrI/AAAAAAAAB4Q/D7wfhm2h750pRaGy9w1uGab3zFSo8JLBgCLcBGAsYHQ/s1106/capture_20210112152036.png)

13. Kita kembali lagi ke debian kita, Dan Kita Buat User Baru. Dengan Command/Perintah: adduser iky26

`adduser iky26`

![](https://1.bp.blogspot.com/-e929kqocijo/X_1eZgERMgI/AAAAAAAAB4s/9d3ADUd-Ax0BUYc-RNzuDjOY5u51jVMWACLcBGAsYHQ/s458/capture_20210111225725.png)

14. Setelah itu kita ubah konfigurasinya, dengan mengetikkan perrintah: nano proftpd.conf.

     Kita scrool sampai pada tulisan "Use this to jail all users in their homes" pada bagian DeafultRoot nya kita tambahkan kembali tanda pagarnya ( # ). 

Jika sudah kita scrool sampai bawah, dan tambahkan perintah sebagai berikut:

`<anonymous /home/iky26/>.`

`user iky`

`</anonymous>`

Jika sudah exit dan save.

`nano proftpd.conf`

![](https://1.bp.blogspot.com/-RNfdQE2Z2CU/X_1e4mXdbFI/AAAAAAAAB40/-6y8BsVu9aAL-eEp6jylWBTiIY96FjsHQCLcBGAsYHQ/s642/capture_20210111225913.png)

15. Lalu Kita Buat Folder Terlebih Dahulu, Lalu Kita Men CHMOD Juga. Kemudian Ls Untuk Melihat Hasil Folder Yg Sudah Dibuat.

`mkdir namafolder`

`chmod **** namafolder`

`ls`

![](https://1.bp.blogspot.com/-cVu5CEy_pmw/X_1fwmiH2lI/AAAAAAAAB5A/yffwe0oiRI4fg_uCMYvZ_QKgmkbmIGOBwCLcBGAsYHQ/s506/capture_20210111230458.png)

16. Selanjutnya Kita Buat Group Terlebih Dahulu, Lalu Kita Masukan Menjadi Satu User Sama Group Nya Dengan Perintanh: adduser iky26 ftpgroup

`addgroup namagrup`

`adduser (user) (namagrup)`

![](https://1.bp.blogspot.com/-y6Rh0dKFo_0/X_1gaQtmtlI/AAAAAAAAB5I/aVl3k6mKs0EldVxPJjTyWjHXAk5n6scPgCLcBGAsYHQ/s573/capture_20210112141552.png)

17. Selanjutnya kita restart terlebih dahulu proftpdnya, dengan mengetikkan perintah:

`/etc/init.d/proftpd restart` 

![](https://1.bp.blogspot.com/-yf0JkGxaEEw/X_1g7QH4d4I/AAAAAAAAB5U/MqegqgOc5E8reHiAfiE794PQbBzisGX4gCLcBGAsYHQ/s487/capture_20210112141813.png)

18. Jika sudah kita uji pada cmd, engan mengetikkan perintah:

`ftp 192.168.43.26.`

![](https://1.bp.blogspot.com/-pQxIkYhoSSI/X_1jZEYH7YI/AAAAAAAAB54/7k2UJwlncm0ZBtfVV9gFqsmIPV0zp9DzACLcBGAsYHQ/s472/capture_20210112155218.png)

19. Lalu Kita Login Kedalam Winscp Dengan User Yg Sudah Dibuat Tadi.

![](https://1.bp.blogspot.com/-hzFLMduFq_I/X_1hmVM0ZaI/AAAAAAAAB5c/O3mbiKHkALAVRzEDAV_Udhi5q1SjXHXdACLcBGAsYHQ/s623/capture_20210112144550.png)

20. Oke Langkah Selanjutnya, Kita Coba Pindahkan/Transfer File Kedalam Folder Yg Sudah Dibuat.
Dengan Cara Kita Drag And Drop Saja.

![](https://1.bp.blogspot.com/-1wLY-liqWxo/X_1hmVIcOHI/AAAAAAAAB5g/zAnG9gFe9rkLP0GfFD6H7APkE37xeuo9QCLcBGAsYHQ/s1069/capture_20210112144639.png)

21. Dan Hasilnya File Berhasil Dipindahkan Kedalan Folder Yg Sudah Dibuat.

![](https://1.bp.blogspot.com/-LEUa9vlhsr8/X_1iABFpQKI/AAAAAAAAB5s/TcdULjlinBEicfQMxH6rcW_rFZcs5IABQCLcBGAsYHQ/s1074/capture_20210112144709.png)

22. Jika sudah kita uji pada browser, dengan mengetikkan perintah:

`ftp://192.168.43.26.`

![](https://1.bp.blogspot.com/-D1GO-O0ev84/X_1kRI3H8PI/AAAAAAAAB6A/cf9jDLGFQWwlKVHEZIJfp23_M3H66dW0gCLcBGAsYHQ/s882/capture_20210112145038.png)

22. Kemudian Kita Buka Folder Yang Sudah Dibuat Tadi.

![](https://1.bp.blogspot.com/-tZS4FaRW6oE/X_1kgOnmu9I/AAAAAAAAB6E/AoUd2nnwUdkX5AIJ3PZLGiABy5Vh3cghwCLcBGAsYHQ/s1111/capture_20210112145058.png)

23. Dan File Yang Sudah Ditambahkan Sudah Masuk

![](https://1.bp.blogspot.com/-4QuD5Hl7qP4/X_1kyGrygGI/AAAAAAAAB6Q/9E3miPv5BlAog0Toqchvu1Bf_RIP6UZNQCLcBGAsYHQ/s1110/capture_20210112145129.png)

24. Lalu Kita Download File Nya,

![](https://1.bp.blogspot.com/-GSjbzA-EOIs/X_1kyF1DO3I/AAAAAAAAB6Y/WP8GN5Yhxd01pFzJ-hcxjKlS5Hx7UcqagCLcBGAsYHQ/s1111/capture_20210112145159.png)

25. Dan File Nya Sudah Berhasil Di Download.

![](https://1.bp.blogspot.com/-HdcodrelvRo/X_1kyBEcHHI/AAAAAAAAB6U/hngPTSBRv8Q--uxGVj8Wr2Y1Dr-d4ulFgCLcBGAsYHQ/s1365/capture_20210112145230.png)

SEKIAN TERIMA KASIH

SEMOGA BERMANFAAT