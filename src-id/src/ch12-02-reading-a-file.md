## Membaca File

Sekarang kita akan menambahkan fungsionalitas untuk membaca file yang ditentukan
dalam argumen `file_path`. Pertama, kita memerlukan file sampel untuk
mengujinya: kita akan menggunakan file dengan sedikit teks yang terdiri atas
beberapa baris dengan beberapa kata yang berulang. Daftar 12-3 berisi puisi
Emily Dickinson yang sangat cocok! Buat file bernama _poem.txt_ di tingkat root
proyek Anda, dan masukkan puisi “I’m Nobody! Who are you?”

<span class="filename">Nama file: poem.txt</span>

```text
{{#include ../../listings/ch12-an-io-project/listing-12-03/poem.txt}}
```

<span class="caption">Daftar 12-3: Puisi karya Emily Dickinson menjadi kasus
uji yang bagus</span>

Setelah teks siap, edit _src/main.rs_ dan tambahkan kode untuk membaca file,
seperti yang ditunjukkan pada Daftar 12-4.

<span class="filename">Nama file: src/main.rs</span>

```rust,should_panic,noplayground
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-04/src/main.rs:here}}
```

<span class="caption">Daftar 12-4: Membaca isi file yang ditentukan oleh argumen
kedua</span>

Pertama, kita membawa bagian yang relevan dari pustaka standar dengan
pernyataan `use`: kita memerlukan `std::fs` untuk menangani file.

Di dalam `main`, pernyataan baru `fs::read_to_string` mengambil `file_path`,
membuka file tersebut, dan mengembalikan `std::io::Result<String>` yang berisi
isi file tersebut.

Setelah itu, kita kembali menambahkan pernyataan `println!` sementara yang
mencetak nilai `contents` setelah file dibaca, sehingga kita dapat memeriksa
apakah program sudah berfungsi sejauh ini.

Mari kita jalankan kode ini dengan string apa saja sebagai argumen baris
perintah pertama (karena kita belum mengimplementasikan bagian pencarian) dan
file _poem.txt_ sebagai argumen kedua:

```console
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-04/output.txt}}
```

Bagus! Kode berhasil membaca dan kemudian mencetak isi file. Namun kode
tersebut memiliki beberapa kekurangan. Saat ini, fungsi `main` memiliki banyak
tanggung jawab: umumnya, fungsi akan lebih jelas dan lebih mudah dipelihara
jika setiap fungsi hanya bertanggung jawab atas satu gagasan. Masalah lainnya
adalah kita belum menangani kesalahan sebaik yang kita bisa. Program ini masih
kecil, sehingga kekurangan tersebut belum menjadi masalah besar, tetapi seiring
bertambahnya ukuran program, akan makin sulit memperbaikinya secara rapi.
Praktik yang baik adalah mulai melakukan refactoring sejak awal saat
mengembangkan program, karena jauh lebih mudah melakukan refactoring pada kode
yang jumlahnya masih sedikit. Kita akan melakukannya selanjutnya.
