Halo Sobat !! Kembali Lagi Dengan Saya MRizkyL  Pada pertemuan kita kali ini kita akan belajar konfigurasi DNS Server Di Debian 9,
Domain Name System atau biasa disingkat dengan DNS Server merupakan sebuah sistem yang berfungsi menterjemahkan alama IP ke nama domain atau sebaliknya, dari nama domain ke alamat IP. DNS Server bertujuan agar alamat IP mudah diingat dengan nama saja ketimbang no IP nya oleh para pengguna Internet. 

Oke Langsung Saja Kita Mulai Konfigurasi Nya.

1.  Pertama install paket DNS Server terlebih dahulu dengan perintah 

`apt-get install bind9`

![](https://1.bp.blogspot.com/-7qybxZGbxS4/X_hbTLT2V0I/AAAAAAAABzc/CZMh7bhNi68nykQCgHzZVoC_EzaqP0v2gCLcBGAsYHQ/s541/capture_20210108192713.png)

2. Lalu masuk ke direktorinya Dengan Ketik Perintah/Command

`cd/etc/bind/`

![](https://1.bp.blogspot.com/-MOe5JeLjRc4/X_hbbQ-yGjI/AAAAAAAABzg/bwdD8uoA4Qg-ndDI4uHN2ChPmbvamTgIQCLcBGAsYHQ/s324/capture_20210108192740.png)

3. Lalu lakukan backup file terlebih dahulu dengan cara mencopy file db.local & db.255. Copy dengan masukkan perintah cp db.local local.db & cp db.255 rev.db. Copy file dengan nama bebas, disini saya menggunakan nama local.db & rev.db. Setelah itu masuk ke perintah nano named.conf.local

`cp db.local local.db`

`cp db.255 rev.db`

`named.conf.local`


![](https://1.bp.blogspot.com/--unNkbPTzkY/X_hbiFLbA5I/AAAAAAAABzk/GOpWpV169roIZc9Xd3Q0OQt7475FX2LaACLcBGAsYHQ/s596/capture_20210108192933.png)

4. Tambahkan tulisan seperti dibawah. Keterangan rizky.com itu adalah nama domainnya, 29.168.192 itu adalah IP Address yang diurutkan dari belakang, lokasi file sesuai dengan lokasi file yang tadi kita copy kan.

`nano named.conf.local`

![](https://1.bp.blogspot.com/-k_fhDtX826U/X_hbqLgtCwI/AAAAAAAABzs/52KmwXkyE7kVSsQJTsABj9kSaAr3yr0zACLcBGAsYHQ/s643/capture_20210108193015.png)

5. Lalu masuk ke file local.db dengan perintah nano local.db. Disana kita atur loopback nya ubah kata localhost menjadi nama domainnya. Ubah IP menjadi IP Address yang sudah dibuat. Jangan lupa tambahkan line dibagian bawah. Kalau sudah kita save file tersebut.

`nano local.db`

![](https://1.bp.blogspot.com/-GeT51402Aq8/X_hb4982XvI/AAAAAAAABz4/VqcjUMXVvf4nW6I3eTZ1jDTsxiKNkexCgCLcBGAsYHQ/s584/capture_20210108193042.png)

![](https://1.bp.blogspot.com/-MgFQbl32uEk/X_hb_Nt9xYI/AAAAAAAABz8/7mp8LEmofjkPzYi0zf8VLhhw4roXhINwwCLcBGAsYHQ/s641/capture_20210108193108.png)

6. Setelah pengaturan sebelumnya, masuk ke perintah nano rev.db. Disini kita akan mengatur broadcast zone. Sama seperti sebelumnya ubah kata localhost menjadi nama domainnya, Ubah juga IP menjadi domain yang dibuat. Jangan lupa tambahkan line di barisan akhir seperti di gambar. Kalau sudah save file tersebut.

`nano rev.db`

![](https://1.bp.blogspot.com/-uQTrIpohn5M/X_hcHL_5mgI/AAAAAAAAB0A/WkcC57guFfQ9-aNRvcCz_u6G_C5Mt6XVwCLcBGAsYHQ/s590/capture_20210108193131.png)

![](https://1.bp.blogspot.com/-tZNGFfqDHko/X_hcX4B3twI/AAAAAAAAB0Q/ZWt3DpXzafIwszs_KN1Y0kI2lC-_4HXbACLcBGAsYHQ/s643/capture_20210108193250.png)

7. Selanjutnya masuk ke pengaturan host di server kita dengan perintah nano /etc/hosts. Lalu ubah seperti dibawah. Hosts disini berfungsi sebagai tanda pengenal IP dan Domain ketika melakukan transfer. Kalau sudah save file tersebut.

`nano /etc/hosts`

![](https://1.bp.blogspot.com/-w-0q91F4PBI/X_hcjw4qaKI/AAAAAAAAB0U/5o2_fZULPRQGX8yXN3LLHkx-npZ8q7LawCLcBGAsYHQ/s487/capture_20210108193320.png)

8. Lanjut masuk kedalam perintah nano /etc/resolv.conf. Tambahkan seperti gambar dibawah. search dengan nama domain, nameserver dengan ip server. Kalau sudah save file tersebut.

`nano /etc/resolv.conf`

![](https://1.bp.blogspot.com/-NRLBQM7S9Vw/X_hcq-87u-I/AAAAAAAAB0c/N2-gGPpM034MxczmNoJkv0EV6EdkxrMeACLcBGAsYHQ/s451/capture_20210108193350.png)

9. Setelah selesai tahap pengeditan, lanjut untuk merestart paket bind9 dengan cara /etc/init.d/bind9 restart jika status ok berarti tidak ada yang salah.

`/etc/init.d/bind9`

![](https://1.bp.blogspot.com/-jo3wMyrb3m4/X_hcxioDL8I/AAAAAAAAB0g/o-cSRjhbeR0Q9aa7aTiOL__W1XAf_PIIACLcBGAsYHQ/s449/capture_20210108193420.png)

10. Lalu coba ping nama domain tersebut, jika reply maka berhasil.

`ping domain`

![](https://1.bp.blogspot.com/-ItLlCCO0xOw/X_hc36DBZyI/AAAAAAAAB0o/K2lfFIIXbBczF2JIk29Y2Ni6i_2eRrxvgCLcBGAsYHQ/s596/capture_20210108193443.png)

11. Cek dns tersebut dengan melakukan nslookup, sebelumnya install terlebih dahulu paketnya dengan perintah apt-get install dnsutils. Setelah install cek dengan perintah nslookup 192.168.29.1 & nslookup rizky.com. nslookup alamat IP & Domain.

`apt-get install dnsutils`

`nslookup 192.168.29.1`

`nslookup rizky.com`

![](https://1.bp.blogspot.com/-9WEdK0ZykZg/X_hdA6s_QzI/AAAAAAAAB0s/AnyCVdE15GUm9fz3ls3tLQgINut1ohAbACLcBGAsYHQ/s563/capture_20210108193510.png)

![](https://1.bp.blogspot.com/-tQTNTgBrHRw/X_hdHSD6QXI/AAAAAAAAB04/RliddRXn5rUoxwlm1JPafqxc0qa4MjrXQCLcBGAsYHQ/s590/capture_20210108193539.png)

12. Kita bisa cek juga di client.

`nslookup 192.168.29.1`

`nslookup rizky.com`

![](https://1.bp.blogspot.com/-tQTNTgBrHRw/X_hdHSD6QXI/AAAAAAAAB04/RliddRXn5rUoxwlm1JPafqxc0qa4MjrXQCLcBGAsYHQ/s590/capture_20210108193539.png)

TROUBLESHOOT Setting IP DNS Client

1. Buka Windows Setting Pada PC/Windwos Client, Lalu Pilih Network & Internet

![](https://1.bp.blogspot.com/-DSqPiaK_0Ek/X_he3pIfy7I/AAAAAAAAB1Q/cHpit8OdlnAK-IS1rDk9qPhC233gR80lQCLcBGAsYHQ/s821/capture_20210108202903.png)

2. Disini Kita Pilih Change Adapter Option

![](https://1.bp.blogspot.com/-OPdqyQviLOA/X_hgU3FCwjI/AAAAAAAAB1c/MEcr6iAxtqk_l4N9TNbyYMvk9h-RS5IHACLcBGAsYHQ/s824/capture_20210108202932.png)

3. Klik Kana Pada Wifi Yang Terhubung Ke Internet Lalu Pilih Status

![](https://1.bp.blogspot.com/-fTLQs2AmWqg/X_hggX4_0jI/AAAAAAAAB1g/icIKRGd9jWAMMoFdA8iGO1wIjT2s_ibvwCLcBGAsYHQ/s907/capture_20210108202951.png)

4. Pilih Properties Untuk Men Setting IP

![](https://1.bp.blogspot.com/-69opEl4mcuY/X_hgxPysEuI/AAAAAAAAB1s/0c5auKGqNVs7erufA5HuZ3rdPYTB_HRLQCLcBGAsYHQ/s446/capture_20210108203005.png)

5. Pilih Internet Protocol Version 4

![](https://1.bp.blogspot.com/-GmKrdnfyWa4/X_hg-rZS9lI/AAAAAAAAB1w/EBRjZQh8qr4xSd-HTIhSMMoZSSAiGfEMwCLcBGAsYHQ/s464/capture_20210108203031.png)

6. Oke Disini Kita Setting IP DNS Secara Manual.

![](https://1.bp.blogspot.com/-09XB5jIQtdI/X_hhV9npDEI/AAAAAAAAB14/srKCy4I34MU435nmOlA-4iox5IC6Ye4UwCLcBGAsYHQ/s455/capture_20210108203128.png)

SEKIAN TERIMA KASIH
SEMOGA BERMANFAAT