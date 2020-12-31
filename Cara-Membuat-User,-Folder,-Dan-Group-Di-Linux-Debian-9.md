1. Menambahkan User Terlebih Dahulu Dengan Menggunakan Perintah “useradd”.

Contoh: useradd MRizkyL

![](https://1.bp.blogspot.com/-2kmgvHRI_Ss/X-39reBbGbI/AAAAAAAABlg/yxepMEIEyVcl7vVgr97QhFoOx4fQwslIQCLcBGAsYHQ/s363/capture_20201231232129.png)

2.Membuat Folder Dengan Menggunakan Perintah “mkdir”.

Contoh: mkdir catatan_tugas

![](https://1.bp.blogspot.com/-rcBK7JEWzPo/X-3-MHXO5kI/AAAAAAAABlo/CxYGT8T0-n8ZQXe79IZ4CjJFbln2ySxAQCLcBGAsYHQ/s374/capture_20201231232220.png)

3.Untuk Mengecek Folder Tersebut Sudah Ada Atau Belum Cek Menggunakan Perintah

 “ls -l”

![](https://1.bp.blogspot.com/-05bx3S1Ksuw/X-3-saxP3fI/AAAAAAAABl0/1lG6WKNiIsoWNcSpI6wihWMevcmHyEJYQCLcBGAsYHQ/s288/capture_20201231232307.png)

4.Membuat Group Dengan Perintah “groupadd”.

![](https://1.bp.blogspot.com/-ia4kTVexqDs/X-3_AWEQ_mI/AAAAAAAABl8/_b0wh6ZGBsIHIwi3b7mIhHFQhXwvn0vGQCLcBGAsYHQ/s331/capture_20201231232607.png)

5.Sekarang Kita Akan Menggabungkannya Dengan Perintah

 “usermod -a namauser -d namafolder -G namagroup”.

![](https://1.bp.blogspot.com/-ucBkcR5CDms/X-3_PoCuSaI/AAAAAAAABmA/4LxWG1c8inU-mUWhgBRG2_BRxYQyzzDEACLcBGAsYHQ/s561/capture_20201231232708.png)

6.Jika Sudah Kita Akan Mengeceknya Dengan Perintah “cat /etc/group”.

![](https://1.bp.blogspot.com/-bYn2_9ZP6J0/X-3_lmq3eeI/AAAAAAAABmM/xFIkvYhEkm4GxhHEE1ZGDZqISjcNbVBsgCLcBGAsYHQ/s561/capture_20201231232708.png)

7.Dan Inilah Hasilnya :

![](https://1.bp.blogspot.com/-8GWuT2myd6E/X-3_uXwxMkI/AAAAAAAABmQ/s7Xmlt2tlb8FOnR-KOwuHsC5RR1W_8VQACLcBGAsYHQ/s353/capture_20201231232836.png)