![](https://lh3.googleusercontent.com/-uPHK1U-rlvM/X-2M12aeyuI/AAAAAAAABhw/_aoGoSDlfoI2ouYeRKOjNDnIusfGaiPxwCLcBGAsYHQ/image.png)

Hai Sobat Kembali Lagi Dengan Saya MRizkyL, Dipembahasan Kali Ini Saya Akan Menjelaskan Bagaimana Cara Men Setting Configure Virtual Host Debian 9.5



Oke Langsung Saja Kita Mulai Praktek Nya.



1). Oke Disini Kita Setting Adapter Nya, Kalo Saya Adapter 1 Dan 2 Saya Menggunakan Bridge.

![](https://1.bp.blogspot.com/-B1nw5Ju2098/X-2NoqFnkiI/AAAAAAAABh4/fPzyoyLzIj8lL-UkbPXaHPXlZ_XyDpumQCLcBGAsYHQ/s946/capture_20201231152933.png)

2). Oke Langkah Selanjutnya Kita Login Lalu Kita Install lynx Dengan Command/Perintah

apt install lynx

![](https://1.bp.blogspot.com/-sicy_merGDc/X-2OFe5O35I/AAAAAAAABiE/7gprR68aZbMNIV-hhyOTe6RxNNDDEHMrACLcBGAsYHQ/s570/1.png)

3). Selanjutnya membuat folder dengan Command/Perintah

mkdir -p /var/www/namafolder/public_htm

![](https://1.bp.blogspot.com/-lSssku844nY/X-2Oa7sPOWI/AAAAAAAABiM/A7KwZSIKbvw_qgPDxfBJQIrRolTrvcEcwCLcBGAsYHQ/s569/2.png)

4).Lalu ubah hak akses /var/www/ menjadi "chmod -R 755" 

![](https://1.bp.blogspot.com/-7DEZhEbC3rA/X-2O45s03QI/AAAAAAAABiU/xjvN9W7jzXUBBCX7ATXlpo9-sLSG8xxLQCLcBGAsYHQ/s424/3.png)

5).Selanjutnya masuk ke folder yang sudah kita buat tadi dengan Command/Perintah

cd /var/www/namafolder/html_public

![](https://1.bp.blogspot.com/-2wgduOUv90o/X-2PGzqnuII/AAAAAAAABiY/fCEt7WokAzQgeYSJZu4G4A1TfAscACS0gCLcBGAsYHQ/s511/4.png)

6).Selanjutnya membuat file di folder tersebut dengan Command/Perintah

touch index.html

![](https://1.bp.blogspot.com/-DPVB6jsURHM/X-2PSwH-ZSI/AAAAAAAABig/CIh2DmNg3mIc4jxbOsk38b4erlnmNI2EgCLcBGAsYHQ/s534/5.png)

7).Setelah membuat filenya masuklah kedalam file tersebut dengan Command/Perintah 

nano index.html

![](https://1.bp.blogspot.com/-Nwb5_75XeFY/X-2PeaOGNzI/AAAAAAAABio/L5hrhefiDtENVoAxgOgiEvVs_8Y_YuNEQCLcBGAsYHQ/s526/6.png)

8).Setelah masuk, gunakan tag html untuk membuat teks dengan "(<)h1(>) teks (<)/h1(>)" dan meng-savenya, 

contoh : <h1> Hayyuukk </h1>

![](https://1.bp.blogspot.com/-uXkz9UyadZw/X-2PuWd-2LI/AAAAAAAABi0/dgHPqddZ0CYbBts9h-RoyZvADher2nqIQCLcBGAsYHQ/s643/7.png)

9).Selanjutnya berganti folder, pertama tama kita keluar dengan Command/Perintah 

"cd .."

![](https://1.bp.blogspot.com/-8RKW2V6ksgo/X-2QA11AT7I/AAAAAAAABi8/2K6IOveWdaM4kyCM4g5XsWByOdl-LSzzwCLcBGAsYHQ/s464/8.png)

10).Setelah keluar kita masuk ke folder lain yang sudah dibuat tadi dengan "cd"

![](https://1.bp.blogspot.com/-8RKW2V6ksgo/X-2QA11AT7I/AAAAAAAABi8/2K6IOveWdaM4kyCM4g5XsWByOdl-LSzzwCLcBGAsYHQ/s464/8.png)

11).Lalu masuk kedalam file yang sudah dibuat sebelumnya dengan Command/Perintah :

nano index.html

![](https://1.bp.blogspot.com/-NqtE1eSnPmg/X-2QkAO9DDI/AAAAAAAABjM/MF2DEx1hmKIA3y3q1ZF143GfduZ6UnJ-wCLcBGAsYHQ/s520/10.png)

12).Setelah masuk, gunakan tag html untuk membuat teks dengan "(<)h1(>) teks (<)/h1(>)" dan meng-savenya,

![](https://1.bp.blogspot.com/-8aLZlQv3FV0/X-2Qxb7HL3I/AAAAAAAABjQ/Dw2gAFbc95oBS6T8ydFN86nz6vk0hn2jACLcBGAsYHQ/s643/11.png)

13).Selanjutnya masuk kedalam folder dengan Command/Perintah "cd" :

"cd /etc/apache2", "cd sites-available"

![](https://1.bp.blogspot.com/-bz0mnlRmXTs/X-2Q94StFKI/AAAAAAAABjY/9SPOV8saYFYPGeADy-f32FmmD1IKkDw2wCLcBGAsYHQ/s639/12.png)

14).Setelah itu menyalin file 000-default.conf ke file kita dengan Command/Perintah

cp 000-default.conf namafile

![](https://1.bp.blogspot.com/-AyRAT0oySRk/X-2RcEqwI4I/AAAAAAAABjk/7DyryDA7wIMii3dzA9djgwq-mwb-cHV1ACLcBGAsYHQ/s637/13.png)

15).Sebelum masuk ke "nano namafile" saya melakukan "ifconfig" terlebih dahulu untuk mengecek ip addressnya.

![](https://1.bp.blogspot.com/-hjGPgPTF6rY/X-2RmXFXBBI/AAAAAAAABjo/Ez2vFTucGYQhO_s_cWPvZ1U0ZMcq4wlrwCLcBGAsYHQ/s616/14.png)

16).Setelah mengecek ip address barulah kita masuk ke file yang di copy tadi dengan Command/Perintah "nano namafile".

Ok kita sudah masuk dan melakukan apa yang seperti saya buat dan meng-savenya, untuk sebelah kiri port 80 masukkan yang didapat dari "ifconfig" tadi enp0s3.

![](https://1.bp.blogspot.com/-9s5TFneXP_A/X-2R075d5FI/AAAAAAAABjw/9v4gws3eTtIAPZcyagvG5WVWXmccgRzIgCLcBGAsYHQ/s644/15.png)

17).Sebelum "a2ensite" saya ingin melihat terlebih dahulu apakah port 80 sudah berjalan atau belum dengan Command/Perintah ;

netstat -tlpn

![](https://1.bp.blogspot.com/-2r_kjA090Gc/X-2SWkT8MeI/AAAAAAAABj8/nXnP0VadHf0GTJbiULGiwBWEq7gKlQ3QgCLcBGAsYHQ/s643/16.png)

18).Ok, selanjutnya masukkan Command/Perintah

a2ensite namafile.conf

![](https://1.bp.blogspot.com/-aZWHQhSCZas/X-2TjkLiGZI/AAAAAAAABkY/5LRTtq7wAOAHkshq_CvwvZAjo1pqvQS5ACLcBGAsYHQ/s568/17.png)

19).Selanjutnya memasukkan ip address dan nama domainnya seperti yang saya buat dengan Command/Perintah

nano /etc/hosts

![](https://1.bp.blogspot.com/-5owCYUm3qD4/X-2TteOtxTI/AAAAAAAABkc/WwcvHGXRmgcm7MbV9sqlP6DtoMNe_-1cgCLcBGAsYHQ/s646/18.png)

20).Lalu muat ulang apache2 dengan Command/Perintah : "systemctl reload apache2"
(maaf tidak ter screenshoot)

PENGETESAN DENGAN LINUX

1).Masuklah kedalam lynx kalian dengan Command/Perintah 

lynx namadomain

![](https://1.bp.blogspot.com/-LAMvhYV9ciU/X-2UZ2n-YJI/AAAAAAAABkw/-rGQVvFiBdoDjDBQLRG5ZsziGE1LU84vQCLcBGAsYHQ/s486/19.png)

Untuk keluar tekan "q" lalu "y"

![](https://1.bp.blogspot.com/-fBplFOlA13U/X-2XM62tKPI/AAAAAAAABlA/wodOqURqvzIFRDggCMXY4iOVp3Afx96oACLcBGAsYHQ/s643/20.png)

PENGETESAN DENGAN IP Address

1). Ke Browser dan masukkan ip address yang digunakan untuk domain name tadi :

![](https://1.bp.blogspot.com/-R3QYYC4qz4s/X-2XkIOCgrI/AAAAAAAABlI/2--gjdp_pE0eOE8cA5wIO5a4L8ZwOyylwCLcBGAsYHQ/s790/21.png)