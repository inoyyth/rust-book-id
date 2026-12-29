## Menerima Argumen Baris Perintah

Mari kita buat proyek baru dengan, seperti biasa, `cargo new`. Kita akan
menamai proyek kita `minigrep` untuk membedakannya dari alat `grep` yang
mungkin sudah ada di sistem Anda.

```console
$ cargo new minigrep
     Created binary (application) `minigrep` project
$ cd minigrep
```

Tugas pertama adalah membuat `minigrep` menerima dua argumen baris perintahnya:
jalur file dan string yang ingin dicari. Artinya, kita ingin dapat menjalankan
program kita dengan `cargo run`, dua tanda hubung untuk menandakan bahwa
argumen berikutnya ditujukan untuk program kita dan bukan untuk `cargo`, sebuah
string yang ingin dicari, dan jalur ke file tempat pencarian dilakukan, seperti
berikut:

```console
$ cargo run -- searchstring example-filename.txt
```

Saat ini, program yang dihasilkan oleh `cargo new` belum dapat memproses argumen
yang kita berikan. Beberapa pustaka yang sudah ada di
[crates.io](https://crates.io/) dapat membantu menulis program yang menerima
argumen baris perintah, namun karena Anda baru mempelajari konsep ini, mari
kita implementasikan kemampuan ini sendiri.

### Membaca Nilai Argumen

Agar `minigrep` dapat membaca nilai argumen baris perintah yang kita kirimkan
kepadanya, kita memerlukan fungsi `std::env::args` yang disediakan dalam
pustaka standar Rust. Fungsi ini mengembalikan iterator dari argumen baris
perintah yang diberikan ke `minigrep`. Kita akan membahas iterator secara penuh
di [Bab 13][ch13]<!-- ignore -->. Untuk saat ini, Anda hanya perlu mengetahui
dua detail tentang iterator: iterator menghasilkan serangkaian nilai, dan kita
dapat memanggil method `collect` pada iterator untuk mengubahnya menjadi sebuah
koleksi, seperti vector, yang berisi semua elemen yang dihasilkan iterator.

Kode pada Daftar 12-1 memungkinkan program `minigrep` Anda membaca argumen
baris perintah apa pun yang diberikan kepadanya lalu mengumpulkan nilainya ke
dalam sebuah vector.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-01/src/main.rs}}
```

<span class="caption">Daftar 12-1: Mengumpulkan argumen baris perintah ke dalam
vector dan mencetaknya</span>

Pertama, kita membawa modul `std::env` ke dalam cakupan dengan pernyataan `use`
agar kita dapat menggunakan fungsi `args`-nya. Perhatikan bahwa fungsi
`std::env::args` bersarang dalam dua tingkat modul. Sebagaimana telah kita
bahas di [Bab 7][ch7-idiomatic-use]<!-- ignore -->, dalam kasus ketika fungsi
yang diinginkan bersarang di lebih dari satu modul, kita memilih untuk membawa
modul induknya ke dalam cakupan alih-alih fungsinya. Dengan melakukan itu, kita
dapat dengan mudah menggunakan fungsi lain dari `std::env`. Cara ini juga lebih
tidak ambigu dibandingkan menambahkan `use std::env::args` lalu memanggil
fungsinya hanya dengan `args`, karena `args` bisa dengan mudah disalahartikan
sebagai fungsi yang didefinisikan di modul saat ini.

> ### Fungsi `args` dan Unicode Tidak Valid
>
> Perhatikan bahwa `std::env::args` akan panik jika ada argumen yang mengandung
> Unicode tidak valid. Jika program Anda perlu menerima argumen yang mengandung
> Unicode tidak valid, gunakan `std::env::args_os` sebagai gantinya. Fungsi
> tersebut mengembalikan iterator yang menghasilkan nilai `OsString` alih-alih
> nilai `String`. Kami memilih menggunakan `std::env::args` di sini demi
> kesederhanaan, karena nilai `OsString` berbeda untuk setiap platform dan
> lebih kompleks untuk ditangani dibandingkan nilai `String`.

Pada baris pertama `main`, kita memanggil `env::args`, dan langsung menggunakan
`collect` untuk mengubah iterator menjadi sebuah vector yang berisi semua nilai
yang dihasilkan oleh iterator tersebut. Kita dapat menggunakan fungsi `collect`
untuk membuat berbagai jenis koleksi, sehingga kita menganotasi tipe `args`
secara eksplisit untuk menentukan bahwa kita menginginkan vector berisi string.
Meskipun kita sangat jarang perlu menganotasi tipe di Rust, `collect` adalah
salah satu fungsi yang sering kali perlu Anda anotasi karena Rust tidak dapat
menyimpulkan jenis koleksi yang Anda inginkan.

Terakhir, kita mencetak vector menggunakan makro debug. Mari kita coba
menjalankan kode ini terlebih dahulu tanpa argumen, lalu dengan dua argumen:

```console
{{#include ../../listings/ch12-an-io-project/listing-12-01/output.txt}}
```

```console
{{#include ../../listings/ch12-an-io-project/output-only-01-with-args/output.txt}}
```

Perhatikan bahwa nilai pertama dalam vector adalah `"target/debug/minigrep"`,
yang merupakan nama biner kita. Hal ini sesuai dengan perilaku daftar argumen
di C, yang memungkinkan program menggunakan nama yang dipakai untuk memanggilnya
saat dieksekusi. Sering kali sangat berguna memiliki akses ke nama program jika
Anda ingin mencetaknya dalam pesan atau mengubah perilaku program berdasarkan
alias baris perintah apa yang digunakan untuk memanggil program tersebut. Namun
untuk tujuan bab ini, kita akan mengabaikannya dan hanya menyimpan dua argumen
yang kita perlukan.

### Menyimpan Nilai Argumen dalam Variabel

Program saat ini sudah mampu mengakses nilai yang ditentukan sebagai argumen
baris perintah. Sekarang kita perlu menyimpan nilai dari kedua argumen tersebut
dalam variabel agar kita dapat menggunakan nilainya di seluruh sisa program.
Kita melakukannya di Daftar 12-2.

<span class="filename">Nama file: src/main.rs</span>

```rust,should_panic,noplayground
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-02/src/main.rs}}
```

<span class="caption">Daftar 12-2: Membuat variabel untuk menampung argumen
kueri dan argumen jalur file</span>

Seperti yang kita lihat saat mencetak vector, nama program menempati nilai
pertama di dalam vector pada `args[0]`, sehingga kita memulai argumen pada
indeks `1`. Argumen pertama yang diterima `minigrep` adalah string yang kita
cari, jadi kita menaruh reference ke argumen pertama dalam variabel `query`.
Argumen kedua adalah jalur file, jadi kita menaruh reference ke argumen kedua
dalam variabel `file_path`.

Kita mencetak nilai variabel-variabel ini untuk sementara waktu guna
membuktikan bahwa kode berjalan sesuai keinginan kita. Mari kita jalankan
program ini lagi dengan argumen `test` dan `sample.txt`:

```console
{{#include ../../listings/ch12-an-io-project/listing-12-02/output.txt}}
```

Bagus, programnya berjalan! Nilai argumen yang kita butuhkan telah tersimpan ke
dalam variabel yang tepat. Nantinya kita akan menambahkan beberapa penanganan
kesalahan untuk menangani situasi keliru tertentu yang mungkin terjadi, seperti
ketika pengguna tidak memberikan argumen sama sekali; untuk saat ini, kita akan
mengabaikan situasi tersebut dan fokus menambahkan kemampuan membaca file.

[ch13]: ch13-00-functional-features.html
[ch7-idiomatic-use]: ch07-04-bringing-paths-into-scope-with-the-use-keyword.html#membuat-jalur-use-yang-idiomatik
