![](https://1.bp.blogspot.com/-azTzFYm8hp0/YBVGmxpDZDI/AAAAAAAAB98/8TLhVsHVrosoRyY_fDQOHMDNYqHO_MlegCLcBGAsYHQ/s555/debian-9-555x347.jpg)

Assalamualaikum Wr.Wb, Kembali Lagi Dengan Saya MRizkyL, Di Pertemuan Kali Ini Saya Akan Membahas Mengenai SFTP, Apa Itu SFTP? Oke Mari Kita Bahas Sama", sFTP adalah protokol transfer file SSH atau yang saat ini disebut sebagai protokol Secure File Transfer Protocol. Protokol transmisi data ini memungkinkan melakukan transfer file yang aman antar host karena sFTP merupakan kombinasi dari FTP dan SCP.

Berbeda dengan SCP (Secure Copy Protocol) berfungsi untuk proses transfer data dengan menggunakan protokol SSH, sFTP sudah mendukung lanjutan otomatis jadi jika ada file yang sedang di transfer kemudian ada masalah dengan koneksi internet maka bisa melakukan resume pengiriman file tanpa perlu mengulang dari awal. Sehingga, proses upload dan download file website antara FTP server dan FTP client menjadi lebih aman karena koneksi yang terenkripsi.

Agar dapat menggunakan sFTP pada beberapa penyedia layanan FTP, Anda dapat menggunakan layanan yang telah mendukung sFTP seperti FileZilla dan Cyberduck.

Catatan sFTP juga menggunakan enkripsi SSH2 yang melakukan authentication dan membangun saluran aman antar jaringan host. Meski secara fungsional sFTP kelihatannya sama dengan FTP, namun sFTP menggunakan protokol dan port yang berbeda. Akibatnya, tidak bisa menggunakan client FTP standar untuk melakukan koneksi dengan sFTP.

Apa Sih Perbedaan FTP Sama sFTP?

FTP menggunakan port 21 dan tidak melalui protokol SSH dalam proses transfer datanya. Sedangkan SFTP menggabungkan FTP dengan SCP. Sehingga lebih aman karena proses transfer datanya melalui koneksi yang terenkripsi. Biasanya SFTP menggunakan port 22. Namun untuk SFTP nya menggunakan port 64000 sama seperti SSH. Mengapa? Hal ini dilakukan agar proses pemindahan data menjadi lebih aman.

Beberapa Fitur Atau Kelebihan sFTP:

Berikut ini merupakan beberapa fitur atau kelebihan dari sFTP, yaitu :

Pertukaran Data.
Data yang lewat dikemas khusus, dirubah formatnya melalui saluran khusus.
Keamanan.
SFTP meng-enkripsi setiap data yang lewat. Agar data tidak mudah terbaca oleh hacker atau orang lain yang kepo kenapa kita mengakses FTP Server.
Salah satu kelebihan dari SFTP adalah sebagian besar aplikasi SFTP mampu memberikan info data yang lebih rinci seperti tanggal file, perizinan file, waktu, tanggal, ukuran, dan informasi lainnya yang jarang tersedia di FTP.

   Oke Langsung Saja Kita Ke Konfigurasi Nya:

1. Pastikan Kalian Sudah Konfigurasi FTP Terlebih Dahulu Ya. Kalo Belum Klik Link Disini Untuk Melakukan Konfigurasi FTP

2. Oke Pertama Kalian Buat Group Terlebih Dahulu Dengan Ketik Command: addgroup namegrup

![](https://1.bp.blogspot.com/-5PaCe_aCSdg/YBU-gFrBHdI/AAAAAAAAB8Q/5PaJPwRzN9QbZZ_THwBaVDhRzSHEZY8WQCLcBGAsYHQ/s348/capture_20210130172047.png)

3. Buat User Terlebih Dahulu Dengan Ketik Command "adduser nameuser", Jika Sudah Buat Kita Masukan User Yang Dibuat Tadi Kedalan Group Dengan Ketik Command: "adduser nameuser namegrup"

![](https://1.bp.blogspot.com/-42LR84M2iEk/YBU_cVqTtZI/AAAAAAAAB8Y/-q9Clap0w0cr7LEnhUkztl2Box30eHR6QCLcBGAsYHQ/s396/capture_20210130172140.png)

4. Selanjutnya Kita Masuk Ke Directory Yang Kita Buat Terlebih Dahulu.

![](https://1.bp.blogspot.com/-461cAvQ7dcA/YBVAClahXEI/AAAAAAAAB8g/feezXAy0pRYmXQENWvU7Jy5gzcKIxksrwCLcBGAsYHQ/s355/capture_20210130172202.png)

5. Buat Directory Baru Dengan Ketik Command "mkdir namefolder", Lalu Ketik "ls -lah" Untuk Mengecek Directory Yang Sudah Dibuat Tadi.

![](https://1.bp.blogspot.com/-uVsUCloSn9Q/YBVCH5b1N3I/AAAAAAAAB8s/XxZOJjfpynMBjdi5NB7_i7KUBsxEPDVlQCLcBGAsYHQ/s471/capture_20210130172232.png)

6. Ubah kepemilikan owner dan group pada direktori yang tadi dibuat. Dengan Ketik Commad "chown nameuser.namegrup name directory"

![](https://1.bp.blogspot.com/-_dY1iRyogsw/YBVC07uynBI/AAAAAAAAB80/xaFUugrVcBMxPMi8EALL96BhMU1hjgBxACLcBGAsYHQ/s512/capture_20210130172333.png)

7. Seblum Copy Kita chmod Terlebih Dahulu Pada File Directory. Jika Sudah Kita Copy  lah file sshd_config menjadi sshd_config.backup dengan perintah cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup

![](https://1.bp.blogspot.com/-z4VsccSAAn8/YBVDTph4rsI/AAAAAAAAB9A/rxjk1RHTe5sBc_SjzM-PNncn6Nvfb46SQCLcBGAsYHQ/s551/capture_20210130172548.png)

8. Lalu Kita Buka File sshd_config Dengan Ketik Command nano /etc/ssh/sshd_config, Lalu Tambahkan Seperti Dibawah Ini.

![](https://1.bp.blogspot.com/-C2hqqzxbaC8/YBVEGzY-H7I/AAAAAAAAB9I/ePfuDmm9wwE7G7nEnqdB9FpLD_IPaAYhgCLcBGAsYHQ/s644/capture_20210130172727.png)

9. Jika Sudah Kita Restart Terlebih Dahulu Dengan Ketik Command " systemctl restart sshd"

![](https://1.bp.blogspot.com/-ik00ITMRkNM/YBVEfkr3gHI/AAAAAAAAB9U/RPg492ATvFEJc1pb-ETnEsToPuIzpwLNQCLcBGAsYHQ/s381/capture_20210130172811.png)

10. Jika Sudah Di Konfigurasi Kita Pengujian Dengan WinSCP, Lalu Kita Login Terlebih Dahulu.

![](https://1.bp.blogspot.com/-tTrtEFy_hIc/YBVExsb0ZbI/AAAAAAAAB9c/ZFo-u-wPc48hpKpuyYiW49a7Z4fTHp9SgCLcBGAsYHQ/s623/capture_20210130173033.png)

11. Oke Selanjutnya Kita Coba Masuk Ke Directory Yang Sudah Dibuat Dan Kita Coba Lakukan Transfer File Dan Makanya Hasilnaya Berhasil Ke Transfer File Nya.

![](https://1.bp.blogspot.com/-lp6EzOwTmmo/YBVFInbAM-I/AAAAAAAAB9k/30qfDSXXtuMeQp55z6bYWBTIWAYrTZ7IQCLcBGAsYHQ/s1075/capture_20210130172943.png)

12. Selanjutnya Kita Coba Transfer File Ke Beda User Kedalam Directory Yang Sama Dan Hasilnya Tidak bisa Dikarenakan Tidak Terdaftar Kedalam Grup Yg Dibuat.

![](https://1.bp.blogspot.com/-eteFtAkVlM0/YBVFwVGnlVI/AAAAAAAAB9w/LGaGOyBtDXMOIJdv6msmaA7MUj9zwrTjwCLcBGAsYHQ/s1071/capture_20210130173154.png)

SEKIAN TERIMA KASIH

SEMOGA BERMANFAAT