Semua penambahan atau perubahan pada script PHP pada OpenSID harus mengikuti aturan yang diuraikan berikut ini

Ikuti aturan seperti dijelaskan di daftar tautan berikut. Di mana ada perbedaan gunakan aturan sesuai urutan tautan, kecuali ditentukan di bagian Contoh dan Penjelasan. Yaitu, aturan di bagian Contoh dan Penjelasan selalu diutamakan.
1. [Laravel and PHP Style](https://zaengle.dev/technology/php.html#about-laravel)
2. [PSR-1](https://www.php-fig.org/psr/psr-1/)
3. [PSR-2](https://www.php-fig.org/psr/psr-2/)

## Contoh dan Penjelasan
### Identasi
indentasi gunakan spasi 2 mengikuti config phpcsfixer atau blade formater yang digunakan.
Pada script editor, selalu gunakan setting untuk menghapus spasi setelah akhir statement (trailing spaces), pada waktu menyimpan berkas. 

### Penamaan Method
Nama method harus seluruhnya terdiri dari huruf saja dengan gaya **camelCase** dan menunjukkan fungsinya secara jelas, sebaiknya menggunakan kata kerja.

Jangan gunakan prefix underscore(_), termasuk jangan membubuhi underscore sebelum nama method yang bersifat private. Melainkan selalu gunakan deklarasi private atau public pada setiap method untuk menunjukkan status visibility-nya.

Contoh:
`public function getDataKelas()`

### Penamaan Variabel
Nama variabel harus terdiri dari huruf dan menunjukkan fungsinya secara jelas. Gunakan **camelCase** jangan pernah gunakan underscore (_).

Contoh:
`tanggalLahir`

### Penggunaan Kurung Kurawal
Mengikuti Laravel PHP Style Guide yang kita modifikasi sedikit baik itu untuk kurung kurawal untuk fungsi dan struktur kontrol tidak diletakkan di baris tersendiri, seperti contoh berikut:

```
function foo($bar) {
   // ...
}

foreach ($arr as $key => $val) {
   // ...
}

if ($foo == $bar) {
  // ...
} else {
  // ...
}
```

### Komentar script
Pada script yang rumit atau ada kekhususan, tuliskan komentar untuk membantu maintenance nantinya. Jenis komentar yang daat diberikan seperti contoh berikut dan menggunakan extension visual studio code :

### Khusus untuk view gunakan aturan ini:
1. Gunakan blade templates
2. Buat folder untuk menampung view
Conntoh:
```
resources/
  views/
    users/
      show.blade.php
      index.blade.php
``` 
3. xxxxxxx