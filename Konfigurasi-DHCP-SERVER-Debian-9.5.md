![](https://1.bp.blogspot.com/-FGVqkwztv80/X2wQjGGa2xI/AAAAAAAABDc/PY6b8YClcXMvqJPOL6ax0ymvoiji2bp5gCLcBGAsYHQ/s1600/debian%2BLiux.gif)

Halo Sobat !! Kembali Lagi Dengan Saya MRizkyL  Pada pertemuan kita kali ini kita akan belajar konfigurasi DHCP Server pada debian 9.5 server. Sebelumnya kita pasti bertanya-tanya apa itu DHCP?? Nah... Dynamic Host Configuration Protocol atau DHCP, adalah suatu protokol client atau server yang memiliki fungsi untuk membuat dan menyewakan alamat IP secara otomatis kepada komputer client atau host client baik itu secara massal atau per unit. Selain pembuatan alamat IP, DHCP ini juga mampu memberikan default gateway, DNS, hostname, dan domain name secara otomatis. Ada 2 arsitektur dalam menjalankan cara kerja DHCP ini, yakni DHCP server dan DHCP client. Itu lah pengertian singkat mengenai DHCP. Kalo mau pelajari lebih dalam mengenai DHCP sever, DHCP client , fungsi DHCP, cara kerja DHCP, dll kalian bisa searching aja di google karna di blog ini lebih menjelaskan Konfigurasi nya ya sobat.

Oke Tanpa Basa Basi Langsung Saja Kita Ke Langkah LangkahNya.

Pertama Kita Buat Terlebih Dahulu TopologiNya

![](https://lh5.googleusercontent.com/YN3EjEfiujRfofpor8oqFM02miaChvumQvzLFmCE4QpipNvqAkmN-npLw-1ZUOHV8VBuwyK7QE-CpmWnusfp5xaowyM8fkBpcSmrNbMqXf-QSuOZLDxCWpJcd5m_yWSs-noO70JPGCs=w632-h165)

1. Oke Disini Kita Login Terlebih Dahulu Di Debian Maupun DI Putty

![](https://1.bp.blogspot.com/-ycIJpyfoCdo/X_F7nl1Y3kI/AAAAAAAABtQ/ZCVZp2OFRTobcUT4V0kPpDjqEuKZKko9wCLcBGAsYHQ/s592/capture_20210103132140.png)

2. Oke Langkah Selanjutnya Kita Ketikan Perintah "ifconfig" Untuk Mengecek IP Address Tersebut.

![](https://1.bp.blogspot.com/-ycOnio9194w/X_F7vUiansI/AAAAAAAABtU/n0nnE-bW4Q0Aij34mwMxtIFjgK8L3NAhACLcBGAsYHQ/s615/capture_20210103132210.png)

3. Oke Disini Kita Masukan Reposity Nya Terlebih Dahulu, Link Reposity: https://www.linuxsec.org/2019/01/repo-lokal-debian-stretch.html ,Dan Jika Sudah Reposity Nya Jangan Lupa Lakukan Ketikan Perintah apt-get update atau apt-get upgrade

![](https://1.bp.blogspot.com/-8qHKN5lhx1U/X_F747CvlnI/AAAAAAAABtc/wkM0ZQBQ_cwr1M6uhLy_T2yjGe2T3LlaQCLcBGAsYHQ/s642/capture_20210103132333.png)

4. Oke Dsini Kita Setting Adapter 1 Nya Dengan Bridge Karena Kita Ingin UP Date Paket, Dan Adapter 2 Nya Untuk PC Client.

![](https://1.bp.blogspot.com/-6GNXAEtcQ74/X_F8Ik9QyhI/AAAAAAAABtk/eTPkJ8_k60E3LzOiw-AWfiOfcBp4mPJ2ACLcBGAsYHQ/s701/capture_20210103132605.png)

5. Oke Kita Install isc-dhcp-server
Isc-dhcp-server adalah aplikasi yang dibutuhkan untuk membuat dan mengkonfigurasi DHCP Server pada debian.

![](https://1.bp.blogspot.com/-YsfoEY8jqV4/X_F8PcK008I/AAAAAAAABto/LKTBVYyYlWwys7k1lqSMtPJPGmL7zVQMwCLcBGAsYHQ/s605/capture_20210103132651.png)

6. Oke Dsini Back Up Terlebih Dahulu File dhcp.conf ,Dengan Perintah Seperti Di Gambar

![](https://1.bp.blogspot.com/-5FdPtuMexdo/X_F8WlEByGI/AAAAAAAABts/a_9SRSzuxg0srKLBQLxVl56DDJYO1KtEwCLcBGAsYHQ/s580/capture_20210103132811.png)

7. Oke Dsini Kita Edit File dhcpd.conf Yang Dijadikan Range DHCP Server

![](https://1.bp.blogspot.com/-Rk9lih-lj50/X_F8dTumquI/AAAAAAAABt0/JXdmJX3Uup0j3gyK-HPNvV5nT7VEgFl_ACLcBGAsYHQ/s348/capture_20210103132841.png)

![](https://1.bp.blogspot.com/-Cphv3hKQYLg/X_F83L_XInI/AAAAAAAABuM/pE1ETM7UnPEvma61EB5gg4Upg7fNciYfQCLcBGAsYHQ/s642/capture_20210103134408.png)

8. Dsini Kita Masukan Nama Interfaces Yang Ingin Dijadikan DHCP Server Contoh: enp0s3

![](https://1.bp.blogspot.com/-pbw6VR0Zb6A/X_F9EVq_kxI/AAAAAAAABuY/uc_cqKFoMv8xmiNWcth5frdRMJeWVAnzwCLcBGAsYHQ/s459/capture_20210103134441.png)

![](https://1.bp.blogspot.com/-Pgmerd-n_GI/X_F9APTsq6I/AAAAAAAABuU/EhDwbh8h_uc6r5IqvAViUBiK9167VuLGACLcBGAsYHQ/s642/capture_20210103134458.png)

9. Oke Disini Ketik "ifconfig" Untuk Mengecek IP Address Dan Enp0s3 yg Ingin Dijadikan Sebagai DHCP Server.

![](https://1.bp.blogspot.com/-xFCf1TOf5HA/X_F9MvOP1rI/AAAAAAAABuc/Fy72BfVJbVYMv7-GpnMEh9rv0EASn1yxwCLcBGAsYHQ/s615/capture_20210103134522.png)

10. Dsini Kita Merubah IP Address Sesuai Dengan IP Server Yang Di Inginkan ,Perintahnya Seperti Gambar Dibawah

![](https://1.bp.blogspot.com/-vQ400k3tdwM/X_F9THPBkvI/AAAAAAAABug/S2i0rIjebAkKttq7E9zTAOkED38EO3OrwCLcBGAsYHQ/s642/capture_20210103134559.png)

11. Oke Dsini Kita Restart Networking Nya Dengan Perintah Seperti Gambar Dibawah
Note:Lakukan Di Debian Karena Ini Ingin Me Restart IP Yang Sudah Di Setting Sebelumnya.

![](https://1.bp.blogspot.com/-H2Lzg4rHvKs/X_F9b4mkJDI/AAAAAAAABuo/8TZtonuipkoR610Y6lhKJ9mEW7KW6VRkwCLcBGAsYHQ/s527/capture_20210103134651.png)

12. Setelah Itu Lakukan Reboot Terlebih Dahulu

![](https://1.bp.blogspot.com/-AvC4FcDzowg/X_F9qcF7LSI/AAAAAAAABu0/0uGcwAoaJMQhQZJYyELal2yjnNeodmLxgCLcBGAsYHQ/s276/capture_20210103151729.png)

13. Oke Jika Selesai Di Reboot Kita Edit Juga Pada File Resolv.conf

![](https://1.bp.blogspot.com/-wSgFoV3UpK8/X_F91KSAbkI/AAAAAAAABu8/zYA9aKGFtSor4XaGMbe8rDVTpGeLdUkTACLcBGAsYHQ/s643/capture_20210103135012.png)

14. Dan Dsini Kita Restart DHCP Server Nya.

![](https://1.bp.blogspot.com/-o-D_wGdcY_I/X_F98Z2oxVI/AAAAAAAABvA/Dc0KYrDT9wohKb5NTFwYAmZUbiPwVjiEACLcBGAsYHQ/s454/capture_20210103135039.png)

Oke Langkah Selanjutnya Kita Setting Terlebih Dahulu Adapter 1 Nya Menjadi Bridge Dan Adapter 2 Nya Menjadi Internal Network.

Debian 9.5

![](https://1.bp.blogspot.com/-ENtme-nG56c/X_F-d6TLmMI/AAAAAAAABvM/z2hfWNHeRvE-wn8_J6tsFCg9tjiKE-_2QCLcBGAsYHQ/s699/capture_20210103143508.png)

Windows10

![](https://1.bp.blogspot.com/-p0oDx673AWc/X_F-nnVC4MI/AAAAAAAABvQ/OQnMcxy9mRMBW6ecAkbOhtTik_3A0_oFQCLcBGAsYHQ/s702/capture_20210103145601.png)

****Menggunakan Nomer ABSEN****

Oke Disini Saya Akan Membuat IP Client Dengan Menggunakan Nomer Absen, Oke Langsung Saja Lets Go...

15. Oke Dsini Kita Ketik "ifconfig" Untuk Mengecek IP Address/IP Server Yang Ingin Digunakan

![](https://1.bp.blogspot.com/-asQVfbfTMwY/X_F-7hcjYMI/AAAAAAAABvc/q0p0udu_lGYYK8NlXkCQKIeNNzx5J_A1ACLcBGAsYHQ/s648/capture_20210103145719.png)

16. Oke Dsini Kita Isi Reposity Nya Terlebih Dahulu,Jika Sudah Ada Langsung NEXT Saja.

![](https://1.bp.blogspot.com/-kIRRE2bjMMg/X_F_ISyryPI/AAAAAAAABvg/zuHexSCNWBYB0aeWEEkqIuikhnDm30fFACLcBGAsYHQ/s642/capture_20210103145751.png)

17. Oke Dsini Kita Edit File dhcpd.conf Sesuai Dengan Nomer Absen,Karena Dsini Saya Pakai Absen 26 Maka Seperti Dibawah Yang Dilakukan.

![](https://1.bp.blogspot.com/-SflVB4jgAqU/X_F_bVs0ocI/AAAAAAAABvs/w7AQH43t7M0aXCfmSK22wLyEvdbYSuLawCLcBGAsYHQ/s643/capture_20210103145834.png)

18. Oke Dsini Kita Gunakan Interfaces Nya "enp0s8" Karena Kalo Menggunakan "enp0s3 Akan Tabrakan

![](https://1.bp.blogspot.com/-O2S6MKy4loU/X_GASrXC3bI/AAAAAAAABv8/V4fzLP9ZMsUuRU11TztABJpTGJ5w03KnwCLcBGAsYHQ/s642/capture_20210103145916.png)

19. Dan Dsini Ketik "ifconfig" Untuk Mengecek IP Addess Nya.

![](https://1.bp.blogspot.com/-V18xXwWod6o/X_GAX530rcI/AAAAAAAABwA/03uV-Y1gXcoyQfJnSj9m7owU97pNfP6BgCLcBGAsYHQ/s604/capture_20210103145956.png)

20. Oke Dsini Kita Rubah IP Server Yang Di Inginkan.

![](https://1.bp.blogspot.com/-2-iGDWfcJvI/X_GAhQ8ZevI/AAAAAAAABwE/puODUGUESYoL1-8RlSeMrNdp0mC53OSOACLcBGAsYHQ/s643/capture_20210103150045.png)

21. Oke Dsini Kita Edit File Resolv.conf Nya Terlebih Dahulu.

![](https://1.bp.blogspot.com/-E2H7hMvYq3k/X_GA5eNHdBI/AAAAAAAABwY/MPR0MmVVpGMtzZK8FMz_uGml8KvKioPIwCLcBGAsYHQ/s442/capture_20210103150212.png)

22. Dan Dsini Kita Restart DHCP Server Nya.

![](https://1.bp.blogspot.com/-sb4iWTAVQpE/X_GBKJYgLKI/AAAAAAAABwk/TXRy86R35kE6ZLdNb0I5rmSOotobQD6bQCLcBGAsYHQ/s452/capture_20210103150514.png)

PENGUJIAN WINDOWS 10 NO.ABSEN

Oke Dsini Kita Setting Adepter 1 Dengan Internal Network, Karena Untuk PC Client.

![](https://1.bp.blogspot.com/-2w5ooK6TRgo/X_GBlvtucoI/AAAAAAAABws/DmFHO9bDN0wmU-7JzdIbFb2Mf1xXfS5twCLcBGAsYHQ/s701/capture_20210103150547.png)

Dan Hasilnya Akan Seperti Ini,

![](https://1.bp.blogspot.com/-W6a02jmdLtY/X_GBsqFdGII/AAAAAAAABww/DKI2wghrfQ4b1CtfgtPrLwivgTUdyx9vgCLcBGAsYHQ/s1023/capture_20210103150741.png)

SEKIAN TERIMA KASIH

SEMOGA BERMANFAAT