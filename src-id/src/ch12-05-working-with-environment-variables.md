## Bekerja dengan Environment Variable

Kita akan menyempurnakan `minigrep` dengan menambahkan fitur tambahan: opsi
pencarian tidak peka huruf besar/kecil (_case-insensitive_) yang dapat
diaktifkan oleh pengguna melalui _environment variable_. Kita bisa saja
menjadikan fitur ini opsi baris perintah dan mengharuskan pengguna
memasukkannya setiap kali ingin menerapkannya, tetapi dengan menjadikannya
_environment variable_, kita memungkinkan pengguna menyetel _environment
variable_ satu kali saja sehingga semua pencarian mereka menjadi tidak peka
huruf besar/kecil selama sesi terminal tersebut.

### Menulis Tes yang Gagal untuk Fungsi `search` Tidak Peka Huruf Besar/Kecil

Pertama-tama kita tambahkan fungsi `search_case_insensitive` baru yang akan
dipanggil ketika _environment variable_ memiliki nilai. Kita akan terus
mengikuti proses TDD, sehingga langkah pertamanya kembali adalah menulis tes
yang gagal. Kita akan menambahkan tes baru untuk fungsi
`search_case_insensitive` yang baru dan mengganti nama tes lama kita dari
`one_result` menjadi `case_sensitive` untuk memperjelas perbedaan di antara
kedua tes tersebut, seperti yang ditunjukkan pada Daftar 12-20.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-20/src/lib.rs:here}}
```

<span class="caption">Daftar 12-20: Menambahkan tes baru yang gagal untuk fungsi
tidak peka huruf besar/kecil yang akan segera kita tambahkan</span>

Perhatikan bahwa kita juga telah menyunting `contents` pada tes lama. Kita
menambahkan baris baru dengan teks `"Duct tape."` menggunakan huruf D kapital
yang seharusnya tidak cocok dengan kueri `"duct"` saat kita melakukan pencarian
secara peka huruf besar/kecil (_case-sensitive_). Mengubah tes lama dengan cara
ini membantu memastikan bahwa kita tidak secara tidak sengaja merusak
fungsionalitas pencarian peka huruf besar/kecil yang telah kita implementasikan.
Tes ini seharusnya lulus sekarang dan harus terus lulus saat kita mengerjakan
pencarian tidak peka huruf besar/kecil.

Tes baru untuk pencarian _tidak peka huruf besar/kecil_ menggunakan `"rUsT"`
sebagai kuerinya. Pada fungsi `search_case_insensitive` yang akan kita
tambahkan, kueri `"rUsT"` seharusnya cocok dengan baris yang berisi `"Rust:"`
dengan huruf R kapital dan cocok dengan baris `"Trust me."` meskipun keduanya
memiliki huruf besar/kecil yang berbeda dari kueri. Ini adalah tes kita yang
gagal, dan tes ini akan gagal dikompilasi karena kita belum mendefinisikan
fungsi `search_case_insensitive`. Silakan tambahkan kerangka implementasi yang
selalu mengembalikan vector kosong, mirip dengan cara kita melakukannya untuk
fungsi `search` di Daftar 12-16 agar dapat melihat tes terkompilasi dan gagal.

### Mengimplementasikan Fungsi `search_case_insensitive`

Fungsi `search_case_insensitive`, yang ditunjukkan pada Daftar 12-21, hampir
sama dengan fungsi `search`. Satu-satunya perbedaan adalah kita akan mengubah
`query` dan setiap `line` menjadi huruf kecil sehingga apa pun huruf besar/kecil
dari argumen inputnya, keduanya akan memiliki kapitalisasi yang sama saat kita
memeriksa apakah baris tersebut berisi kueri.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-21/src/lib.rs:here}}
```

<span class="caption">Daftar 12-21: Mendefinisikan fungsi
`search_case_insensitive` untuk mengubah kueri dan baris menjadi huruf kecil
sebelum membandingkannya</span>

Pertama, kita mengubah string `query` menjadi huruf kecil dan menyimpannya dalam
variabel ter-shadow dengan nama yang sama. Memanggil `to_lowercase` pada kueri
diperlukan agar tidak peduli apakah kueri pengguna berupa `"rust"`, `"RUST"`,
`"Rust"`, atau `"rUsT"`, kita akan memperlakukan kueri tersebut seolah-olah
berupa `"rust"` dan menjadi tidak peka terhadap huruf besar/kecil. Meskipun
`to_lowercase` menangani Unicode dasar, hasilnya tidak akan 100% akurat. Jika
kita menulis aplikasi nyata, kita perlu melakukan sedikit pekerjaan ekstra di
sini, tetapi bagian ini membahas _environment variable_, bukan Unicode, jadi kita
cukupkan sampai di sini.

Perhatikan bahwa `query` kini bertipe `String` dan bukan lagi string slice,
karena pemanggilan `to_lowercase` menciptakan data baru alih-alih mereferensikan
data yang sudah ada. Katakanlah kuerinya `"rUsT"`, sebagai contoh: string slice
tersebut tidak mengandung huruf kecil `u` atau `t` untuk kita gunakan, sehingga
kita harus mengalokasikan `String` baru yang berisi `"rust"`. Ketika kita
meneruskan `query` sebagai argumen ke method `contains` sekarang, kita perlu
menambahkan tanda ampersand karena tanda tangan `contains` didefinisikan untuk
menerima string slice.

Selanjutnya, kita menambahkan pemanggilan `to_lowercase` pada setiap `line`
untuk mengubah semua karakter menjadi huruf kecil. Sekarang setelah kita
mengonversi `line` dan `query` ke huruf kecil, kita akan menemukan kecocokan apa
pun huruf besar/kecil pada kuerinya.

Mari kita lihat apakah implementasi ini meluluskan tes:

```console
{{#include ../../listings/ch12-an-io-project/listing-12-21/output.txt}}
```

Bagus! Tesnya lulus. Sekarang, mari kita panggil fungsi `search_case_insensitive`
yang baru dari fungsi `run`. Pertama, kita akan menambahkan opsi konfigurasi ke
struct `Config` untuk beralih antara pencarian peka huruf besar/kecil dan tidak
peka huruf besar/kecil. Menambahkan field ini akan menyebabkan kesalahan
kompilasi karena kita belum menginisialisasi field ini di mana pun:

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-22/src/lib.rs:here}}
```

Kita menambahkan field `ignore_case` yang menampung nilai Boolean. Selanjutnya,
kita memerlukan fungsi `run` untuk memeriksa nilai field `ignore_case` dan
menggunakannya untuk memutuskan apakah akan memanggil fungsi `search` atau
fungsi `search_case_insensitive`, seperti yang ditunjukkan pada Daftar 12-22.
Kode ini masih belum dapat dikompilasi.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-22/src/lib.rs:there}}
```

<span class="caption">Daftar 12-22: Memanggil `search` atau
`search_case_insensitive` berdasarkan nilai pada `config.ignore_case`</span>

Terakhir, kita perlu memeriksa _environment variable_. Fungsi-fungsi untuk
bekerja dengan _environment variable_ berada di modul `env` pada pustaka
standar, jadi kita bawa modul tersebut ke dalam cakupan di bagian atas
_src/lib.rs_. Kemudian kita akan menggunakan fungsi `var` dari modul `env`
untuk memeriksa apakah ada nilai yang telah disetel untuk _environment variable_
bernama `IGNORE_CASE`, seperti yang ditunjukkan pada Daftar 12-23.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-23/src/lib.rs:here}}
```

<span class="caption">Daftar 12-23: Memeriksa adanya nilai apa pun dalam
_environment variable_ bernama `IGNORE_CASE`</span>

Di sini, kita membuat variabel baru `ignore_case`. Untuk menetapkan nilainya,
kita memanggil fungsi `env::var` dan meneruskan nama _environment variable_
`IGNORE_CASE`. Fungsi `env::var` mengembalikan `Result` yang akan berupa varian
berhasil `Ok` berisi nilai _environment variable_ tersebut jika _environment
variable_ disetel ke nilai apa pun. Fungsi ini akan mengembalikan varian `Err`
jika _environment variable_ tersebut tidak disetel.

Kita menggunakan method `is_ok` pada `Result` untuk memeriksa apakah _environment
variable_ disetel, yang berarti program harus melakukan pencarian tidak peka
huruf besar/kecil. Jika _environment variable_ `IGNORE_CASE` tidak disetel ke
apa pun, `is_ok` akan mengembalikan false dan program akan melakukan pencarian
peka huruf besar/kecil. Kita tidak peduli dengan _nilai_ dari _environment
variable_ tersebut, hanya apakah ia disetel atau tidak, jadi kita memeriksa
`is_ok` alih-alih menggunakan `unwrap`, `expect`, atau method lain yang pernah
kita lihat pada `Result`.

Kita meneruskan nilai di dalam variabel `ignore_case` ke instance `Config`
sehingga fungsi `run` dapat membaca nilai tersebut dan memutuskan apakah akan
memanggil `search_case_insensitive` atau `search`, seperti yang kita
implementasikan pada Daftar 12-22.

Mari kita coba! Pertama, kita akan menjalankan program kita tanpa menyetel
_environment variable_ dan dengan kueri `to`, yang seharusnya cocok dengan baris
mana pun yang mengandung kata “to” dalam huruf kecil semua:

```console
{{#include ../../listings/ch12-an-io-project/listing-12-23/output.txt}}
```

Tampaknya masih berfungsi! Sekarang, mari kita jalankan program dengan
`IGNORE_CASE` disetel ke `1` tetapi dengan kueri `to` yang sama.

```console
$ IGNORE_CASE=1 cargo run -- to poem.txt
```

Jika Anda menggunakan PowerShell, Anda perlu menyetel _environment variable_ dan
menjalankan program sebagai dua perintah terpisah:

```console
PS> $Env:IGNORE_CASE=1; cargo run -- to poem.txt
```

Hal ini akan membuat `IGNORE_CASE` tetap ada selama sisa sesi shell Anda.
Variabel tersebut dapat dihapus penyetelannya dengan cmdlet `Remove-Item`:

```console
PS> Remove-Item Env:IGNORE_CASE
```

Kita seharusnya mendapatkan baris-baris yang mengandung “to” yang mungkin
memiliki huruf kapital:

<!-- manual-regeneration
cd listings/ch12-an-io-project/listing-12-23
IGNORE_CASE=1 cargo run -- to poem.txt
can't extract because of the environment variable
-->

```console
Are you nobody, too?
How dreary to be somebody!
To tell your name the livelong day
To an admiring bog!
```

Luar biasa, kita juga mendapatkan baris yang mengandung “To”! Program
`minigrep` kita kini dapat melakukan pencarian tidak peka huruf besar/kecil yang
dikendalikan oleh _environment variable_. Sekarang Anda tahu cara mengelola opsi
yang disetel menggunakan argumen baris perintah ataupun _environment variable_.

Beberapa program mengizinkan argumen _dan_ _environment variable_ untuk
konfigurasi yang sama. Dalam kasus tersebut, program memutuskan bahwa salah
satunya lebih diprioritaskan. Sebagai latihan tambahan secara mandiri, cobalah
mengendalikan kepekaan huruf besar/kecil melalui argumen baris perintah ataupun
_environment variable_. Putuskan apakah argumen baris perintah atau _environment
variable_ yang harus diprioritaskan jika program dijalankan dengan satu opsi
disetel menjadi peka huruf besar/kecil dan satu lagi disetel menjadi abaikan
huruf besar/kecil.

Modul `std::env` berisi banyak fitur lain yang berguna untuk menangani
_environment variable_: periksa dokumentasinya untuk melihat apa saja yang
tersedia.
