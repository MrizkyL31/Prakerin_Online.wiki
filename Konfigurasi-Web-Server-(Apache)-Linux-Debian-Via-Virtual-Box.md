![](https://lh3.googleusercontent.com/-j-dvAoNZp4k/X-2GlaEiWVI/AAAAAAAABhk/B5hayluq-9QomoFQ10RhFeWtp9OX19C4ACLcBGAsYHQ/image.png)

Hai Hoo Sobat Catatan Tugas Kembali Lagi Dengan Saya MRizkyL, Di Pembahasan Kali Ini Kita Akan Menjelaskan Konfigurasi Web Server (Apache) Linux Debian Via Virtual Box.

Sebelum Itu Apa Kalian Tau Apa Itu Web Server? Jika Belum, Baca Penjelasan Dibawah Ini.



Web server 
Server atau Web server adalah sebuah software yang memberikan layanan berbasis data dan berfungsi menerima permintaan dari HTTP atau HTTPS pada klien yang dikenal dan biasanya kita kenal dengan nama web browser (Google Chrome, Mozilla Firefox) dan untuk mengerimkan kembali yang hasilnya dalam bentuk beberapa halaman web dan pada umumnya akan berbentuk dokumen HTML.

Nah Apakah Kalian Sudah Mengerti? Nah Selain Itu Juga Ada Fungsi Fungsi Dari Web Server Itu.

Fungsi Server atau Web server
Fungsi utama Server atau Web server adalah untuk melakukan atau akan mentransfer berkas permintaan pengguna melalui protokol komunikasi yang telah ditentukan sedemikian rupa. halaman web yang diminta terdiri dari teks, video, gambar, file dan banyak lagi. pemanfaatan web server berfungsi  untuk mentransfer seluruh aspek pemberkasan dalam sebuah halaman web termasuk yang di dalam berupa teks, video, gambar dan banyak lagi.

salah satu contoh dari Web Server adalah Apache. Apache (Apache Web Server - The HTTP Web Server) merupakan web server yang paling banyak dipergunakan di Internet.
Program ini pertama kali didesain untuk sistem operasi lingkungan UNIX. Apache mempunyai program pendukung yang cukup banyak. Hal ini memberikan layanan yang cukup lengkap bagi penggunanya.

Nah Setelah Kalian Paham, Siapkan Alat-Alat Ini Terlebih Dahulu:
- Virtual Box
- Wi-Fi/Koneksi internet
-File ISO Debian.


Oke Langsung Saja Kita Praktekan.

1). Pertama Buka Terlebih Dahulu App "Virtual Box"

![](https://1.bp.blogspot.com/-kN0uwsyQ4SI/X-17g578_lI/AAAAAAAABe4/oMZLyfGxZlU_79jMEl1-9I7mixxEe52YQCLcBGAsYHQ/s234/capture_20201231141903.png)

2). -Di sini seperti bisa di liat pada settingan Virtual nya 

    -Network pertama Bridge untuk menyambungkan koneksi internet

    -Network kedua untuk menghubungkan Virtual 

![](https://1.bp.blogspot.com/-BQFSyzl2mjI/X-19mfWx7HI/AAAAAAAABfE/kG73vJ2oxvkEF5xHYVo6W6zfd0xViXXGgCLcBGAsYHQ/s703/capture_20201231142706.png)

3). Seperti Biasa Login Terlebih Dahulu Dengan Su (Super User)

![](https://1.bp.blogspot.com/-xBahAtl46vs/X-1-jBZVheI/AAAAAAAABfU/e8X_C-hdkwIOr_7OEJMq4Fg4Ot5IyiomACLcBGAsYHQ/s640/capture_20201231143207.png)

4). Kita Ping Google Terlebih Dahulu Untuk Mengecek Jaringan Dengan Perintah "ping google.com"

![](https://1.bp.blogspot.com/-fzqhJPKHJvY/X-1_VyNjbEI/AAAAAAAABfk/8SVwP7Xcky4n7ceRiELnnHjrL5F_TgzcQCLcBGAsYHQ/s725/capture_20201231143524.png)

5). Selanjutnya Instalasi Packet Apache Dengan Perintah "apt-get install apache2 -y"

![](https://1.bp.blogspot.com/-F1bzI6aarLo/X-1_ymdtmFI/AAAAAAAABfw/Fm5CLacJvM8dSwA2MXgihuINuYNq4Du_QCLcBGAsYHQ/s716/1.png)

6). Tunggu Installasi Dengan Selesai.

![](https://1.bp.blogspot.com/-2piHWoqn4MU/X-2AMWaMd5I/AAAAAAAABf4/9R2meb_QVhoYlxdeIfcrZEDrTyYairrPQCLcBGAsYHQ/s715/2.png)

7). Setelah proses penginstalan selesai, selanjutnya kita mengecek statusnya sudah berjalan atau belum dengan Command/Perintah : "systemctl status apache2"

![](https://1.bp.blogspot.com/-SDN2ioZh54w/X-2AcreSIgI/AAAAAAAABgA/HO7H21H8baUjQWwjRivO2dBrTmKIejssACLcBGAsYHQ/s714/3.png)

8). Selanjutnya untuk memverifikasi apakah semuanya berfungsi dengan benar, buka browser lalu masukkan IP Server kalian dan jika benar akan ada tampilan "Apache2 Debian Default Page".

![](https://1.bp.blogspot.com/-_g98i7tsI_Y/X-2AvXqGTJI/AAAAAAAABgI/cPsAIJP0L7YQXnCsmb3BwjuFypsKd-CKQCLcBGAsYHQ/s791/4.png)

9). Selanjutnya masuk kedalam folder Apache dengan Command/Perintah : "cd/etc/apache2"

![](https://1.bp.blogspot.com/-IarXrTU-oj4/X-2A8nMJOFI/AAAAAAAABgM/-O8rkljhZXw-jkx7B2wpTWwWT6w2Mu8nwCLcBGAsYHQ/s501/5.png)

10).Masuk kedalam salah satu folder Apache dengan Command/Perintah "cd namafolder", contoh : "cd sites-available"

![](https://1.bp.blogspot.com/-8zO9C6ORhX0/X-2BQPthb2I/AAAAAAAABgY/nsuGPeW28CgpXGJXHh0kT7cgTHUQTteZQCLcBGAsYHQ/s502/6.png)

11).Masukkan Command/Perintah "less 000-default.conf" untuk menampilkan konten file atau output dari sebuah perintah ke halaman.

![](https://1.bp.blogspot.com/-qvI7qL_58P0/X-2DdV2T85I/AAAAAAAABgk/h3NGrpYrIgo_o7eOW69PcSOzpZV32NReACLcBGAsYHQ/s708/7.png)

12). Masukkan Command/Perintah "less default-ssl.conf" untuk menampilkan konten file atau output dari sebuah perintah ke halaman.

![](https://1.bp.blogspot.com/--uYfXzXO29E/X-2E_VJ6G6I/AAAAAAAABg4/1O-xVNP1OOI00zPJdowMCFGvVblebw1vgCLcBGAsYHQ/s542/8.png)
![](https://1.bp.blogspot.com/-sdZt7pyGiKM/X-2FMibtUlI/AAAAAAAABg8/vWd9Dpgglgg1tuUYxiFRqVcw86vFzYoZQCLcBGAsYHQ/s714/9.png)

13). Kemudian keluar dari folder sites-available dengan Command/Perintah "cd ..", lalu masuk kedalam folder sites-enabled.

![](https://1.bp.blogspot.com/-igsUGg0TC7o/X-2FUZobh8I/AAAAAAAABhE/d7cdErHrY7o3rDLC80MIrJtpS1ipuhHNQCLcBGAsYHQ/s503/10.png)
![](https://1.bp.blogspot.com/-pXTCnKHv870/X-2FinM7gRI/AAAAAAAABhM/Y1FRL9wrpkIM8Rbqzv7_v1BkDgUdXexWgCLcBGAsYHQ/s713/11.png)

14). Masukkan Command/Perintah "cat 000-default.conf" untuk melihat isi file.

![](https://1.bp.blogspot.com/-LMdd8veTPPU/X-2FwRIwUkI/AAAAAAAABhU/TyV2WJIG7yoHAtXqay2202wT-flPxw4HwCLcBGAsYHQ/s693/12.png)

SEKIAN TERIMA KASIH
SEMOGA BERMANFAAT
