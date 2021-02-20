![](https://1.bp.blogspot.com/-heKIt6ZXocU/YDDHTMSNQqI/AAAAAAAACB8/sh2ulEIKdPUPXx5BTHURIB5D34eLWi7nACLcBGAsYHQ/s748/updatedatamysql.png)

Assalamualaikum Wr.Wb

Kembali Lagi Dengan Saya MRizkyL, Di Pembahasan Kali Ini Saya Akan Membahas Bagaimana Cara Update Data Dengan Query UPDATE.

Ketika ingin melakukan update data harus data PRIMARY KEY pada tabel MySQL. Jadi, Primary Key atau yang biasa di singkat PK sebagai acuan perubahan.

Alasan kenapa Primary Key menjadi suatu kunci adalah primary key tidak ada data yang isinya sama / duplikat. Coba kita bayangkan ketika ingin melakukan UPDATE database MySQL tidak mempunyai kunci sebagai acuan. Hal ini tidak dapat dilakukan karena tidak ada field yang dijadikan acuan.

Sebelum kita melakukan edit data pada MySQL sebaik harus mempersiapkan skema tabel terlebih dahaulu. Skema tabel pada MySQL berisi field dan record yang sudah terisi.

Skema Tabel Database MySQL
Kali ini saya menggunakan tabel pada tutorial cara insert data MySQL dengan skema dan record seperti pada tabel di bawah ini.

![](https://1.bp.blogspot.com/-UhgMO1xHbds/YDDImwJ5YlI/AAAAAAAACCI/XyOhTS1AOIYxX2HoSOYyn00t3m-Davm-gCLcBGAsYHQ/s426/capture_20210220151234.png)

Terdapat 3 Field tabel database dan 3 record yang memiliki data beraneka ragam. Acuan untuk melakukan Update data pada tabel database di atas yaitu field Id_Obat

Update Data MySQL menggunakan query UPDATE
Seperti yang telah saya singgung di ataas unutk melakukan perubahan data menggunakan query UPDATE.

Format penulisan Query UPDATE data pada MySQL sebagai berikut.

"update table set kolom = data where acuan"

Pada format query di atas pada sintaks tabel digunakan untuk memberikan nama tabel database yang ingin di rubah dan kolom merupakan kolom apa yang ingin anda rubah yang berisi data baru.

Selain itu sintaks WHERE merupakan acuan primary key yang ingin anda lakukan perubahan.


Cara UPDATE data MySQL pada semua Kolom
Ada saatnya kita menemukan dimana kondisi tersebut harus merubah semua kolom dengan nilai yang sama. Hal ini dapat dilakukan pada database MySQL.

Untuk melakukan perubahan pada seluruh data bisa di lakukan dengan cara melakukan update tanpa menggunakan suatu kondisi.

Sebagai contoh saya akan merubah semua Jumlah Stok obat menjadi 100.

![](https://1.bp.blogspot.com/-nVAgUcqYuNs/YDDKUOsaysI/AAAAAAAACCU/lso-qAW0yZ8GmRXXc_H_mFOZarhauP4ygCLcBGAsYHQ/s432/capture_20210220151815.png)

Setelah Itu Kita Lihat Hasilnya;

![](https://1.bp.blogspot.com/-y7REO3FLI0A/YDDKtTJeFtI/AAAAAAAACCc/scIX2aZ_kyg4quL3QNeRwYgX-65QHovHgCLcBGAsYHQ/s455/capture_20210220151826.png)

Jadi data sudah berhasil kita update secara keseluruhan.

Cara UPDATE data MySQL pada Field Tertentu.
Sebagai contoh saya akan melakukan update database MySQL pada tabel di atas, dimana saya akan melakukan perubahan pada Id_Obat 1. Perubahan yang saya lakukan yaitu mengganti jumlah 100 menjadi 50.

![](https://1.bp.blogspot.com/-s2D9kzs5qTs/YDDLdJmu3zI/AAAAAAAACCo/IiinP5-18wsVGcVZTWqhAmSEjz8xvq11ACLcBGAsYHQ/s596/capture_20210220152222.png)

Kemudian silahkan periksa isi data menggunakan query SELECT untuk menampilkan database MySQL.

![](https://1.bp.blogspot.com/-unGQG5kR8as/YDDL1LhpZjI/AAAAAAAACCw/tp7kf2k4azgDH36DS4S9hWKECzkE3lRPwCLcBGAsYHQ/s409/capture_20210220152238.png)

Pada tabel database di atas sudah berubah data yang kita inginkan.


Kesimpulan
Untuk melakukan UPDATE data pada MySQL menggunakan perintah Query UPDATE. Bukan hanya satu data aja yang di UPDATE, melainkan MySQL memiliki dukungan untuk melakukan update pada beberpa kolom pada tabel MySQL.

SEKIAN TERIMA KASIH

SEMOGA BERMANFAAT