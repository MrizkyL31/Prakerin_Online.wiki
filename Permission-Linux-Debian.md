Buatlah user dengan divisi nya masing - masing dan 5 file laporan disetiap folder nya, dengan permission yang tepat, sesuai user dan group nya masing - masing, dengan chmod, chown dan (user, group, other atau UGO).

Divisi 1 Group : Manager Bisnis Development Folder : Produk User : 5

Divisi 2 Group : Pantry Folder : Driver User : 3



Oke Lgsg Saja Kita Mulai.



Divisi 1

Membuat user terlebih dahulu menggunakan Command/Perintah : "useradd".

![](https://1.bp.blogspot.com/-jiJ5Og8lC-k/X-4NrkN_pPI/AAAAAAAABmo/TOVJi1B3MQYmKO8DRcrOA5uOohsnHLdKQCLcBGAsYHQ/s361/capture_20210101000333.png)

Membuat folder/direktory menggunakan Command/Perintah : "mkdir".

Lalu membuat group dengan Command/Perintah : "groupadd".

Setelah itu, daftarkan folder tersebut sebagai home direktory dari user yang telah dibuat dengan Command/Perintah : "usermod -a nama user -d nama folder -G nama group".

![](https://1.bp.blogspot.com/-OYGz66jMrVE/X-4N58xaB1I/AAAAAAAABms/YyPFdlUYvUEW4-oVJUzjEJ0NFi_fW0SyACLcBGAsYHQ/s734/capture_20210101000630.png)

Selanjutnya melihat daftar group dan user menggunakan Command/Perintah : "cat /etc/group".

![](https://1.bp.blogspot.com/-I5qm6nOW7EQ/X-4OG1AaehI/AAAAAAAABmw/9qeCH_LyANkJpCquGjnPAoiIprfJ3DwaQCLcBGAsYHQ/s363/capture_20210101000721.png)
![](https://1.bp.blogspot.com/-kT69YRi5Qx0/X-4OMnDxdrI/AAAAAAAABm4/cRdmTMLOfVgn82kjwTO1FvRvRd7UdPVjQCLcBGAsYHQ/s483/capture_20210101000734.png)

Setelah itu, membuat 5 file dalam folder tersebut dengan menggunakan Command/Perintah : "touch".

Lalu lihat hasilnya dengan Command/Perintah : "ls".

![](https://1.bp.blogspot.com/-Cje3ldnW__k/X-4OoItwnMI/AAAAAAAABnE/WDX_vQEgP5ItXvjigz6owOEbCHp0JdUHwCLcBGAsYHQ/s517/capture_20210101000940.png)

Lalu ubah permission file sebelumnya menggunakan Command/Perintah "chmod u+w namafile".

Kemudian check dengan menggunakan Command/Perintah : "ls -lah".

![](https://1.bp.blogspot.com/-waS9jO_t7YM/X-4OvxffjEI/AAAAAAAABnI/mY-P1w6EyHUquMYCpAjBleRcPnHOA8_-QCLcBGAsYHQ/s584/capture_20210101001109.png)

Lalu mengubah kepemilikan file/folder ke user lain dengan Command/Perintah : "chown" dan check dengan Command/Perintah : "ls -lah".

![](https://1.bp.blogspot.com/-NeBXOj5YWms/X-4PrmBMTtI/AAAAAAAABnc/WyNqPH3f3TwB5TFrmJ9RH0uV-bSbVc8swCLcBGAsYHQ/s587/capture_20210101005126.png)

Melakukan pengecheckan user

Masukkan Command/Perintah : su nama user.

Lalu masukkan nano namafile (nano : command line text editor).

![](https://1.bp.blogspot.com/-PWopYfs3DCQ/X-4QImKDuVI/AAAAAAAABns/ZXEWaobVkMYmvpa-l09bjAYDhds6F0ciQCLcBGAsYHQ/s597/capture_20210101001232.png)

Jika terdapat kata unwritable, berarti user dua tidak memiliki akses untuk menulis, kecuali user root memberi akses kepada user dua untuk menulis.

![](https://1.bp.blogspot.com/-3IX6giHvnWY/X-4QSbyco0I/AAAAAAAABnw/88zUIltwoGkWFWZeF4U5Hw6Yago061muQCLcBGAsYHQ/s641/capture_20210101001847.png)

Divisi 2

Membuat user terlebih dahulu menggunakan Command/Perintah : "useradd".

![](https://1.bp.blogspot.com/-WboEpekrTWY/X-4QqI06FfI/AAAAAAAABn8/08KPRELWlbs6Svx28SB_XugHnKRTqiYGwCLcBGAsYHQ/s387/capture_20210101002058.png)

Membuat folder/direktory menggunakan Command/Perintah : "mkdir".

Lalu membuat group dengan Command/Perintah : "groupadd".

Setelah itu, daftarkan folder tersebut sebagai home direktory dari user yang telah dibuat dengan Command/Perintah : "usermod -a nama user -d nama folder -G nama group".

![](https://1.bp.blogspot.com/-Ct0MZoYo4mc/X-4QxLaRcUI/AAAAAAAABoA/R8RS59Wx3iIDf00vQsRlRb4OHpYFMNRowCLcBGAsYHQ/s560/capture_20210101002211.png)

Selanjutnya melihat daftar group dan user menggunakan Command/Perintah : "cat /etc/group".

![](https://1.bp.blogspot.com/-FOdirx0sXvw/X-4Q48UHF8I/AAAAAAAABoE/dMb4ABpGFAk8ZkQHHH-xLJ4C-jT-_V0dQCLcBGAsYHQ/s436/capture_20210101002232.png)
![](https://1.bp.blogspot.com/-CW1OEDmBAkI/X-4Q-01y-NI/AAAAAAAABoM/FD0unaXOHXwWLfZKmANfCqLmXzVbxJkeQCLcBGAsYHQ/s302/capture_20210101002251.png)

Setelah itu, membuat 5 file dalam folder tersebut dengan menggunakan Command/Perintah : "touch".

Lalu lihat hasilnya dengan Command/Perintah : "ls".

![](https://1.bp.blogspot.com/-Paf-B7bGR_4/X-4RGICfQ3I/AAAAAAAABoU/R2S8aYmN9VcVy7SsQZLTupnSr2YV2f3twCLcBGAsYHQ/s542/capture_20210101002426.png)

Lalu ubah permission file sebelumnya menggunakan Command/Perintah "chmod ugo+rwx namafile".

Kemudian check dengan menggunakan Command/Perintah : "ls -lah".

![](https://1.bp.blogspot.com/-UtxKKaCu_v0/X-4RPNSG-kI/AAAAAAAABog/ToZTtg2_jVEHYfgB7vUhkgvYOt36HP2igCLcBGAsYHQ/s616/capture_20210101002628.png)

Lalu mengubah kepemilikan file/folder ke user lain dengan Command/Perintah : "chown" dan check dengan Command/Perintah : "ls -lah".

![](https://1.bp.blogspot.com/-Ng0BnGtGJVQ/X-4RXZPVP3I/AAAAAAAABoo/GG_ObkLiC2YEnhD6xC1UiLEM40vl3MGOQCLcBGAsYHQ/s646/capture_20210101002910.png)

Melakukan pengecheckan user

Masukkan Command/Perintah : su nama user.

Lalu masukkan nano namafile (nano : command line text editor).

![](https://1.bp.blogspot.com/-hYXN-Hq0wuo/X-4ReOz7r9I/AAAAAAAABos/JsDWJwKdmy0xLU2XzDwuuO3fFCFGDPB0ACLcBGAsYHQ/s566/capture_20210101003011.png)

Jika terdapat tulisan "directory is not writable", berarti user eki tidak memiliki akses untuk menulis dan hanya user yang telah terdaftar saja yang bisa menulis.

![](https://1.bp.blogspot.com/-95gpNaWqn1Y/X-4RkmNSDUI/AAAAAAAABo0/MyAsku2JzmIABSbD7sfujcCuIAB3DfqZgCLcBGAsYHQ/s642/capture_20210101003039.png)

Masukkan Command/Perintah : "chgrp" namagroup namafile untuk mengubah kepemilikan group terhadap file atau direktory.

![](https://1.bp.blogspot.com/-MEfUbaPQBp4/X-4Rr9dRYaI/AAAAAAAABo8/CTcgn7aWFdAlAaXodWFXU1RpjVVCC027gCLcBGAsYHQ/s608/capture_20210101003901.png)