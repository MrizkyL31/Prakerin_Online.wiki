Welcome to the Prakerin_Online wiki!

Pengetahuan Umum Subnetting

Apa Itu IP Address?IP Merupakan Singkatan Dari Internet Protocol(Protocol Internet),Dan Address Merupakan Bahasa Inggris Dari Alamat.
Jika Digabungkan, Kita Akan Mendapatkan Alamat Protokol Internet.

IP Address Berfungsi Sebagai Alamat Dari Alat Kalian Di Jaringan Tersebut, Jika Kalian Membuat Suatu Jaringan Yang Terhubung Antara Banyak Alat-Alat,
Setiap Saat Alat Tersebut Harus Memiliki Alamat Yang Ditujunya Sendiri Sehingga Alat-Alat Kalian Dapat Terhubung Dengan Internet. Tanpa IP Address,
Jaringan Tersebut Tidak Akan Bisa Mengidentifikasi Alat Kalian Dan Alat Kalian Akan Dianggap Mati Oleh Jaringan Tersebut.

Subnet Mask, Sebenernya,IP Address Dan Subnet Mask Memiliki Peran Yang Tidak Begitu Berbeda. Keduanya Berperan Untuk Membantu Komputer Kalian Dikenal Oleh Jaringan.
Yang Membuat Keduanya Berbeda Adlah presesi-nya. Jika IP Address Akan Menunjukan Dengan Persis Alamat Komputer Kalian, Subnet Mask Akan Menunjukan Lokasi Umum Dimana 
IP Address Kalian "Bertengger".


SOAL:
* 192.168.3.5/25
* 192.168.5.2/26
* 192.168.50.2/27
* 192.168.4.1/25
* 192.168.6.2/30
* 192.168.10.1/26
* 192.168.20.1/28
* 192.168.10.1/29
* 192.168.4.1/25
* 192.168.15.1/29

Ditanya:
* Host Total:
* Network:
* Broadcast:
* Host Min:
* Host Max:
* Host Terpakai:
* Subnet Mask:

Jawab & Cara:
1. 192.168.3.5/25
* Host Total:128
* Host Terpakai:126
* Network:192.168.3.0
* Broadcast:192.168.3.127
* Host Min:192.168.3.1
* Host Max:192.168.3.126
* Subnet Mask:255.255.255.128

Cara:
 1). Metode Jari( Maaf Gak Pake Gambar)

	Jari Kiri		Jari Kanan
      9  12  11  12	      13  14  15  16
      17 18  19  20	      21  22  23  24
      25 26  27  28	      29  30  31  32

     128 64  32  16	      8   4   2   1

Tentukan Subnet Mask:
192.168.3.5/25 (Dan Disitu Bisa Dilihat /25 Brp Dimana?,Di 128 Host Jadi..)
Subnetnya Ialah 255.255.255.128, Dan Total Host Nya Ialah 128, Dan Broadcast Nya ialah:192.168.3.127(Knp 127?Karena Dikurang 1 Kalo Menurut Saya)
Host Min?Sudah Jelas Ya Kalo Host Min Selalu Di 1(192.168.3.1)
Host Max?ialah 192.168.3.126,(Knp 126?Klo Menurut Saya Dikurang 1 Dari Host Brodcast.)

Cara Cepat
Subnet Mask: 
* 192.168.3.5/25 (32-25=7 Jadi 2^7=128 Host).

2. 192.168.5.2/26
* Host Total:64
* Host Terpakai:62
* Netwrok:192.168.5.0
* Broadcast:192.168.5.63
* Host Min:192.168.5.1
* Host Max:192.168.5.62
* Subnet Mask:255.255.255.192

Cara:
 1). Metode Jari( Maaf Gak Pake Gambar)

	Jari Kiri		Jari Kanan
      9  12  11  12	      13  14  15  16
      17 18  19  20	      21  22  23  24
      25 26  27  28	      29  30  31  32

     128 64  32  16	      8   4   2   1

Tentukan SubnetMask:
192.168.5.2/26 (Dan Disitu Bisa Dilihat /26 Brp Di 2 Jari Dari Jari Kiri,Jadi Hostnya Ialah 64 Dari /26)
Dan Subnetnya Ialah 255.255.255.192(128+64=192), Dan Host Nya Ialah 64 Dan Broadcast Nya Ialah 192.168.5.63(Knp 63?Krn Dikurang 1 Dari Host.)
Host Min?Sudah Jelas Selalu 1 (192.168.5.1)
Host Maxt?Ialah 192.168.5.62(Knp 62?Karena Dikurang 1 Dari Host Broadcast).

3. 192.168.50.2/27
* Host Total:32
* Host Terpakai:30
* Network:192.168.50.0
* Broadcast:192.168.50.31
* Host Min:192.168.50.1
* Host Max:192.168.50.30
* SubnetMask:255.255.255.224

Cara:
 1). Metode Jari( Maaf Gak Pake Gambar)

	Jari Kiri		Jari Kanan
      9  12  11  12	      13  14  15  16
      17 18  19  20	      21  22  23  24
      25 26  27  28	      29  30  31  32

     128 64  32  16	      8   4   2   1

Tentukan SubnetMask:
192.168.50.2/27 (Dan Disitu Bisa Dilihat /27 dI 3 Jari Dari Kiri, Jadi Host Nya Ialah 32 Dari /27)
Dan Subnetnya Ialah 255.255.255.224(128+64+32=224), Dan Host Nya Ialah 31 Dna Brodacast Nya Ialah 192.168.50.31
Dan Host Min? Selalu 1 Yaitu 192.168.50.1
Host Max?Ialah 192.168.50.30.

4. 192.168.4.1/25
* Host Total:128
* Network:192.168.4.0
* Broadcast:192.168.4.127
* Host Min:192.168.4.1
* Host Max:192.168.4.126
* Host Terpakai:126
* Subnet Mask:255.255.255.128

Cara:
192.168.4.1/25(32-25=7 Jadi 2^7=128)

5. 192.168.6.2/30
* Host Total:4
* Network:192.168.6.0
* Broadcast:192.168.6.3
* Host Min:192.168.6.1
* Host Max:192.168.6.2
* Host Terpakai:2
* Subnet Mask:255.255.255.252

Cara:
Mencari Host: 192.168.6.2/30 (32-30=2 Jadi 2^2=4 Jadi Host Total 4).

Metode Jari( Maaf Gak Pake Gambar)

	Jari Kiri		Jari Kanan
      9  12  11  12	      13  14  15  16
      17 18  19  20	      21  22  23  24
      25 26  27  28	      29  30  31  32

     128 64  32  16	      8   4   2   1

Mencari Subnet Mask: 192.168.6.2/30 (Bisa Dilihat /30 Berada Di 2 Jari Dari Kiri Jari Kanan, Jadi Subnetnya Ialah Dihitung Dari Kiri Yaitu 128+64+32+16+8+4=252).

6. 192.168.10.1/26
* Host Total:64
* Network:192.168.10.0
* Broadcast:192.168.10.63
* Host Min:192.168.10.1
* Host Max:192.168.10.62
* Host Terpakai:62
* Subnet Mask:255.255.255.192

Cara:
Mencari Host: 192.168.10.1/26 (32-26=6 Jadi 2^6=64 Jadi Host Total 64).

Metode Jari( Maaf Gak Pake Gambar)

	Jari Kiri		Jari Kanan
      9  12  11  12	      13  14  15  16
      17 18  19  20	      21  22  23  24
      25 26  27  28	      29  30  31  32

     128 64  32  16	      8   4   2   1

Mencari Subnetmask: 192.168.10.1/26 (Bisa Dilihat /26 Berada Di 2 Jari Dari Kiri Jari Kiri, Jadi Subnet Nya Ialah Dihitung Dari Kiri Yaitu 128+64=192)

7. 192.168.20.1/28
* Host Total:16
* Network:192.168.20.0
* Broadcast:192.168.20.15
* Host Min:192.168.20.1
* Host Max:192.168.20.14
* Host Terpakai:14
* Subnet Mask:255.255.255.240

Cara:
Mencari Host: 192.168.20.1/28 (32-28=4 Jadi 2^4=16 Jadi Host Total 16).

Metode Jari( Maaf Gak Pake Gambar)

	Jari Kiri		Jari Kanan
      9  12  11  12	      13  14  15  16
      17 18  19  20	      21  22  23  24
      25 26  27  28	      29  30  31  32

     128 64  32  16	      8   4   2   1

Mencari Subnetmask: 192.168.20.1/28 (Bisa Dilihat /28 Berada Di 1 Jari Dari Kanan Jari Kiri, jadi Dihitung Dari Kiri Yaitu:128+64+32+16=240)

8. 192.168.10.1/29
* Host Total:8
* Network:192.168.10.0
* Broadcast:192.168.10.7
* Host Min:192.168.10.1
* Host Max:192.168.10.6
* Host Terpakai:6
* Subnet Mask:255.255.255.248

Cara:
Mencari Host:192.168.10.1/29 (32-29=3 Jadi 2^3=8 Jadi Host Total 8).

Metode Jari( Maaf Gak Pake Gambar)

	Jari Kiri		Jari Kanan
      9  12  11  12	      13  14  15  16
      17 18  19  20	      21  22  23  24
      25 26  27  28	      29  30  31  32

     128 64  32  16	      8   4   2   1

Mencari Subnetmask:192.168.10.1/29 (Bisa Dilihat /29 Berada Di 1 Jari Dari Kiri Jari Kanan, Jadi Dihitng Dari Kiri Yaitu: 128+64+32+16+8=248)

9. 192.168.4.1/25
* Host Total:128
* Network:192.168.4.0
* Broadcast:192.168.4.127
* Host Min:192.168.4.1
* Host Max:192.168.4.126
* Host Terpakai:126
* Subnet Mask:255.255.255.128

Cara:
Mencari Host:192.168.4.1/25 (32-25=7 Jadi 2^7=128 Jadi Host Total 128).

Metode Jari( Maaf Gak Pake Gambar)

	Jari Kiri		Jari Kanan
      9  12  11  12	      13  14  15  16
      17 18  19  20	      21  22  23  24
      25 26  27  28	      29  30  31  32

     128 64  32  16	      8   4   2   1

Mencari Subnetmask:192.168.4.1/25 (Bisa Dilihat /25 Berada 1 jari dari kiri dari kiri, Jadi Subnet Nya 128).

10. 192.168.15.1/29
* Host Total:8
* Network:192.168.15.0
* Broadcast:192.168.15.7
* Host Min:192.168.15.1
* Host Max:192.168.15.6
* Host Terpakai:6
* Subnet Mask:255.255.255.248

Cara
Mencari Host:192.168.15.1/29 (32-29=3 Jadi 2^3=8 Jadi Host Total 8).

Metode Jari( Maaf Gak Pake Gambar)

	Jari Kiri		Jari Kanan
      9  12  11  12	      13  14  15  16
      17 18  19  20	      21  22  23  24
      25 26  27  28	      29  30  31  32

     128 64  32  16	      8   4   2   1

Mencari Subnetmask:192.168.15.1/29 (Bisa Dilihat /29 Berada Di 1 Jari Dari Kiri Jari Kanan, Jadi Dihitng Dari Kiri Yaitu: 128+64+32+16+8=248)