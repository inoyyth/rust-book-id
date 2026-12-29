## Kesalahan yang Dapat Dipulihkan dengan `Result`

Sebagian besar kesalahan tidak cukup serius untuk mengharuskan program berhenti
sepenuhnya. Terkadang, ketika sebuah fungsi gagal, penyebabnya adalah sesuatu
yang dapat Anda interpretasikan dan tanggapi dengan mudah. Misalnya, jika Anda
mencoba membuka file dan operasi itu gagal karena filenya tidak ada, Anda
mungkin ingin membuat file tersebut alih-alih menghentikan proses.

Ingat kembali dari [“Menangani Potensi Kegagalan dengan
`Result`”][handle_failure]<!-- ignore --> di Bab 2 bahwa enum `Result`
didefinisikan memiliki dua varian, `Ok` dan `Err`, sebagai berikut:

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

`T` dan `E` adalah parameter tipe generik: kita akan membahas generik secara
lebih rinci di Bab 10. Yang perlu Anda ketahui saat ini adalah bahwa `T`
mewakili tipe nilai yang akan dikembalikan dalam kasus berhasil di dalam varian
`Ok`, dan `E` mewakili tipe kesalahan yang akan dikembalikan dalam kasus gagal
di dalam varian `Err`. Karena `Result` memiliki parameter tipe generik ini, kita
dapat menggunakan tipe `Result` dan fungsi-fungsi yang didefinisikan padanya
dalam berbagai situasi di mana nilai keberhasilan dan nilai kesalahan yang ingin
kita kembalikan dapat berbeda-beda.

Mari kita panggil sebuah fungsi yang mengembalikan nilai `Result` karena fungsi
tersebut dapat gagal. Pada Daftar 9-3 kita mencoba membuka sebuah file.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch09-error-handling/listing-09-03/src/main.rs}}
```

<span class="caption">Daftar 9-3: Membuka sebuah file</span>

Tipe kembalian dari `File::open` adalah `Result<T, E>`. Parameter generik `T`
telah diisi oleh implementasi `File::open` dengan tipe nilai keberhasilan,
`std::fs::File`, yang merupakan sebuah *file handle*. Tipe `E` yang digunakan
dalam nilai kesalahan adalah `std::io::Error`. Tipe kembalian ini berarti
pemanggilan ke `File::open` dapat berhasil dan mengembalikan sebuah *file
handle* yang dapat kita baca atau tulis. Pemanggilan fungsi ini juga dapat
gagal: misalnya, filenya mungkin tidak ada, atau kita mungkin tidak memiliki
izin untuk mengakses file tersebut. Fungsi `File::open` perlu memiliki cara
untuk memberi tahu kita apakah ia berhasil atau gagal dan pada saat yang sama
memberi kita *file handle* atau informasi kesalahan. Informasi inilah yang
disampaikan oleh enum `Result`.

Dalam kasus ketika `File::open` berhasil, nilai pada variabel
`greeting_file_result` akan berupa instans `Ok` yang berisi sebuah *file
handle*. Dalam kasus ketika ia gagal, nilai pada `greeting_file_result` akan
berupa instans `Err` yang berisi informasi lebih lanjut mengenai jenis
kesalahan yang terjadi.

Kita perlu menambahkan kode pada Daftar 9-3 untuk mengambil tindakan yang
berbeda tergantung pada nilai yang dikembalikan `File::open`. Daftar 9-4
menunjukkan salah satu cara untuk menangani `Result` menggunakan alat dasar,
yaitu ekspresi `match` yang kita bahas di Bab 6.

<span class="filename">Nama file: src/main.rs</span>

```rust,should_panic
{{#rustdoc_include ../../listings/ch09-error-handling/listing-09-04/src/main.rs}}
```

<span class="caption">Daftar 9-4: Menggunakan ekspresi `match` untuk menangani
varian `Result` yang mungkin dikembalikan</span>

Perhatikan bahwa, seperti enum `Option`, enum `Result` beserta varian-variannya
telah dibawa ke dalam cakupan oleh *prelude*, sehingga kita tidak perlu
menuliskan `Result::` sebelum varian `Ok` dan `Err` di cabang-cabang `match`.

Ketika hasilnya adalah `Ok`, kode ini akan mengembalikan nilai `file` di dalam
varian `Ok`, dan kita kemudian menetapkan nilai *file handle* tersebut ke
variabel `greeting_file`. Setelah `match`, kita dapat menggunakan *file handle*
tersebut untuk membaca atau menulis.

Cabang lain dari `match` menangani kasus ketika kita mendapatkan nilai `Err`
dari `File::open`. Dalam contoh ini, kita memilih untuk memanggil makro
`panic!`. Jika tidak ada file bernama _hello.txt_ di direktori kita saat ini
dan kita menjalankan kode ini, kita akan melihat keluaran berikut dari makro
`panic!`:

```console
{{#include ../../listings/ch09-error-handling/listing-09-04/output.txt}}
```

Seperti biasa, keluaran ini memberi tahu kita dengan tepat apa yang salah.

### Mencocokkan Kesalahan yang Berbeda

Kode pada Daftar 9-4 akan memanggil `panic!` apa pun alasan `File::open` gagal.
Namun, kita ingin mengambil tindakan yang berbeda untuk alasan kegagalan yang
berbeda: jika `File::open` gagal karena file tidak ada, kita ingin membuat file
tersebut dan mengembalikan *handle* ke file baru itu. Jika `File::open` gagal
karena alasan lain—misalnya, karena kita tidak memiliki izin untuk membuka
file—kita tetap ingin kode melakukan `panic!` dengan cara yang sama seperti pada
Daftar 9-4. Untuk ini kita menambahkan ekspresi `match` di bagian dalam, seperti
yang ditunjukkan pada Daftar 9-5.

<span class="filename">Nama file: src/main.rs</span>

<!-- ignore this test because otherwise it creates hello.txt which causes other
tests to fail lol -->

```rust,ignore
{{#rustdoc_include ../../listings/ch09-error-handling/listing-09-05/src/main.rs}}
```

<span class="caption">Daftar 9-5: Menangani berbagai jenis kesalahan dengan cara
yang berbeda</span>

Tipe nilai yang dikembalikan `File::open` di dalam varian `Err` adalah
`io::Error`, yang merupakan struct yang disediakan oleh pustaka standar. Struct
ini memiliki method `kind` yang dapat kita panggil untuk mendapatkan nilai
`io::ErrorKind`. Enum `io::ErrorKind` disediakan oleh pustaka standar dan
memiliki varian-varian yang mewakili berbagai jenis kesalahan yang mungkin
terjadi akibat operasi `io`. Varian yang ingin kita gunakan adalah
`ErrorKind::NotFound`, yang menandakan bahwa file yang sedang kita coba buka
belum ada. Jadi kita melakukan pencocokan pada `greeting_file_result`, tetapi
kita juga memiliki pencocokan di bagian dalam pada `error.kind()`.

Kondisi yang ingin kita periksa pada `match` di bagian dalam adalah apakah nilai
yang dikembalikan oleh `error.kind()` merupakan varian `NotFound` dari enum
`ErrorKind`. Jika ya, kita mencoba membuat file dengan `File::create`. Namun,
karena `File::create` juga dapat gagal, kita memerlukan cabang kedua pada
ekspresi `match` di bagian dalam. Ketika file tidak dapat dibuat, pesan
kesalahan yang berbeda dicetak. Cabang kedua dari `match` di bagian luar tetap
sama, sehingga program akan panik pada kesalahan apa pun selain kesalahan file
tidak ditemukan.

> ### Alternatif Penggunaan `match` dengan `Result<T, E>`
>
> Banyak sekali `match`! Ekspresi `match` sangat berguna tetapi juga sangat
> primitif. Di Bab 13, Anda akan mempelajari tentang closure, yang digunakan
> bersama banyak method yang didefinisikan pada `Result<T, E>`. Method-method
> ini bisa lebih ringkas daripada menggunakan `match` saat menangani nilai
> `Result<T, E>` dalam kode Anda.
>
> Sebagai contoh, berikut adalah cara lain untuk menulis logika yang sama
> seperti yang ditunjukkan pada Daftar 9-5, kali ini menggunakan closure dan
> method `unwrap_or_else`:
>
> <!-- CAN'T EXTRACT SEE https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust,ignore
> use std::fs::File;
> use std::io::ErrorKind;
>
> fn main() {
>     let greeting_file = File::open("hello.txt").unwrap_or_else(|error| {
>         if error.kind() == ErrorKind::NotFound {
>             File::create("hello.txt").unwrap_or_else(|error| {
>                 panic!("Problem creating the file: {:?}", error);
>             })
>         } else {
>             panic!("Problem opening the file: {:?}", error);
>         }
>     });
> }
> ```
>
> Meskipun kode ini memiliki perilaku yang sama dengan Daftar 9-5, kode ini
> tidak mengandung ekspresi `match` sama sekali dan lebih bersih untuk dibaca.
> Kembalilah ke contoh ini setelah Anda membaca Bab 13, dan cari method
> `unwrap_or_else` di dokumentasi pustaka standar. Masih banyak lagi method
> seperti ini yang dapat merapikan ekspresi `match` bersarang yang besar saat
> Anda berurusan dengan kesalahan.

### Jalan Pintas untuk Panik saat Terjadi Kesalahan: `unwrap` dan `expect`

Menggunakan `match` bekerja dengan cukup baik, tetapi bisa agak bertele-tele dan
tidak selalu mengomunikasikan maksud dengan baik. Tipe `Result<T, E>` memiliki
banyak method pembantu (*helper*) yang didefinisikan padanya untuk melakukan
berbagai tugas yang lebih spesifik. Method `unwrap` adalah method jalan pintas
yang diimplementasikan persis seperti ekspresi `match` yang kita tulis pada
Daftar 9-4. Jika nilai `Result` adalah varian `Ok`, `unwrap` akan mengembalikan
nilai di dalam `Ok`. Jika `Result` adalah varian `Err`, `unwrap` akan memanggil
makro `panic!` untuk kita. Berikut adalah contoh `unwrap` yang sedang beraksi:

<span class="filename">Nama file: src/main.rs</span>

```rust,should_panic
{{#rustdoc_include ../../listings/ch09-error-handling/no-listing-04-unwrap/src/main.rs}}
```

Jika kita menjalankan kode ini tanpa file _hello.txt_, kita akan melihat pesan
kesalahan dari pemanggilan `panic!` yang dibuat oleh method `unwrap`:

<!-- manual-regeneration
cd listings/ch09-error-handling/no-listing-04-unwrap
cargo run
copy and paste relevant text
-->

```text
thread 'main' panicked at 'called `Result::unwrap()` on an `Err` value: Os {
code: 2, kind: NotFound, message: "No such file or directory" }',
src/main.rs:4:49
```

Demikian pula, method `expect` juga memungkinkan kita memilih pesan kesalahan
`panic!`. Menggunakan `expect` alih-alih `unwrap` serta memberikan pesan
kesalahan yang baik dapat menyampaikan maksud Anda dan membuat pelacakan sumber
kepanikan menjadi lebih mudah. Sintaks `expect` terlihat seperti ini:

<span class="filename">Nama file: src/main.rs</span>

```rust,should_panic
{{#rustdoc_include ../../listings/ch09-error-handling/no-listing-05-expect/src/main.rs}}
```

Kita menggunakan `expect` dengan cara yang sama seperti `unwrap`: untuk
mengembalikan *file handle* atau memanggil makro `panic!`. Pesan kesalahan yang
digunakan oleh `expect` dalam pemanggilan ke `panic!` akan berupa parameter
yang kita berikan ke `expect`, alih-alih pesan `panic!` default yang digunakan
`unwrap`. Beginilah tampilannya:

<!-- manual-regeneration
cd listings/ch09-error-handling/no-listing-05-expect
cargo run
copy and paste relevant text
-->

```text
thread 'main' panicked at 'hello.txt should be included in this project: Os {
code: 2, kind: NotFound, message: "No such file or directory" }',
src/main.rs:5:10
```

Dalam kode berkualitas produksi, sebagian besar Rustacean memilih `expect`
daripada `unwrap` dan memberikan lebih banyak konteks mengenai mengapa operasi
tersebut diharapkan selalu berhasil. Dengan begitu, jika asumsi Anda suatu saat
terbukti salah, Anda memiliki lebih banyak informasi untuk digunakan dalam
melakukan *debugging*.

### Menyebarkan Kesalahan (*Propagating Errors*)

Ketika implementasi sebuah fungsi memanggil sesuatu yang mungkin gagal,
alih-alih menangani kesalahan di dalam fungsi itu sendiri, Anda dapat
mengembalikan kesalahan tersebut ke kode pemanggil agar kode pemanggil dapat
memutuskan apa yang harus dilakukan. Ini dikenal sebagai _menyebarkan_
(*propagating*) kesalahan dan memberikan kendali lebih besar kepada kode
pemanggil, di mana mungkin terdapat lebih banyak informasi atau logika yang
menentukan bagaimana kesalahan tersebut harus ditangani daripada apa yang Anda
miliki dalam konteks kode Anda.

Sebagai contoh, Daftar 9-6 menampilkan sebuah fungsi yang membaca nama pengguna
(*username*) dari sebuah file. Jika file tersebut tidak ada atau tidak dapat
dibaca, fungsi ini akan mengembalikan kesalahan tersebut ke kode yang memanggil
fungsi ini.

<span class="filename">Nama file: src/main.rs</span>

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../../listings/ch09-error-handling/listing-09-06/src/main.rs:here}}
```

<span class="caption">Daftar 9-6: Sebuah fungsi yang mengembalikan kesalahan ke
kode pemanggil menggunakan `match`</span>

Fungsi ini sebenarnya dapat ditulis dengan cara yang jauh lebih singkat, tetapi
kita akan mulai dengan melakukan sebagian besar langkahnya secara manual untuk
mengeksplorasi penanganan kesalahan; di akhir, kita akan menunjukkan cara yang
lebih singkat. Mari kita lihat tipe kembalian fungsi ini terlebih dahulu:
`Result<String, io::Error>`. Ini berarti fungsi tersebut mengembalikan nilai
bertipe `Result<T, E>` di mana parameter generik `T` telah diisi dengan tipe
konkret `String`, dan tipe generik `E` telah diisi dengan tipe konkret
`io::Error`.

Jika fungsi ini berhasil tanpa masalah apa pun, kode yang memanggil fungsi ini
akan menerima nilai `Ok` yang menyimpan sebuah `String`—nama pengguna yang
dibaca fungsi ini dari file. Jika fungsi ini menemui masalah apa pun, kode
pemanggil akan menerima nilai `Err` yang menyimpan instans `io::Error` yang
berisi informasi lebih lanjut tentang apa masalahnya. Kita memilih `io::Error`
sebagai tipe kembalian fungsi ini karena kebetulan itulah tipe nilai kesalahan
yang dikembalikan dari kedua operasi yang kita panggil di dalam badan fungsi ini
yang mungkin gagal: fungsi `File::open` dan method `read_to_string`.

Badan fungsi dimulai dengan memanggil fungsi `File::open`. Kemudian kita
menangani nilai `Result` dengan `match` yang serupa dengan `match` pada Daftar
9-4. Jika `File::open` berhasil, *file handle* dalam variabel pola `file`
menjadi nilai pada variabel yang dapat diubah (*mutable*) `username_file` dan
fungsi berlanjut. Pada kasus `Err`, alih-alih memanggil `panic!`, kita
menggunakan kata kunci `return` untuk keluar lebih awal dari fungsi sepenuhnya
dan meneruskan nilai kesalahan dari `File::open`, yang sekarang berada di
variabel pola `e`, kembali ke kode pemanggil sebagai nilai kesalahan fungsi ini.

Jadi, jika kita memiliki *file handle* di `username_file`, fungsi tersebut
kemudian membuat `String` baru di variabel `username` dan memanggil method
`read_to_string` pada *file handle* di `username_file` untuk membaca isi file
ke dalam `username`. Method `read_to_string` juga mengembalikan `Result` karena
bisa gagal, meskipun `File::open` berhasil. Jadi kita memerlukan `match` lain
untuk menangani `Result` tersebut: jika `read_to_string` berhasil, maka fungsi
kita berhasil, dan kita mengembalikan nama pengguna dari file yang kini berada
di `username` yang dibungkus dalam `Ok`. Jika `read_to_string` gagal, kita
mengembalikan nilai kesalahan dengan cara yang sama seperti saat kita
mengembalikan nilai kesalahan pada `match` yang menangani nilai kembalian
`File::open`. Namun, kita tidak perlu menuliskan `return` secara eksplisit,
karena ini adalah ekspresi terakhir dalam fungsi tersebut.

Kode yang memanggil kode ini kemudian akan menangani penerimaan nilai `Ok` yang
berisi nama pengguna atau nilai `Err` yang berisi `io::Error`. Terserah kode
pemanggil untuk memutuskan apa yang harus dilakukan dengan nilai-nilai tersebut.
Jika kode pemanggil mendapatkan nilai `Err`, ia dapat memanggil `panic!` dan
menghentikan program, menggunakan nama pengguna default, atau mencari nama
pengguna dari tempat lain selain file, misalnya. Kita tidak memiliki informasi
yang cukup tentang apa yang sebenarnya coba dilakukan oleh kode pemanggil, jadi
kita menyebarkan semua informasi keberhasilan atau kesalahan ke atas agar dapat
ditangani dengan tepat.

Pola penyebaran kesalahan ini sangat umum di Rust sehingga Rust menyediakan
operator tanda tanya `?` untuk mempermudahnya.

#### Jalan Pintas untuk Menyebarkan Kesalahan: Operator `?`

Daftar 9-7 menunjukkan implementasi `read_username_from_file` yang memiliki
fungsionalitas yang sama seperti pada Daftar 9-6, tetapi implementasi ini
menggunakan operator `?`.

<span class="filename">Nama file: src/main.rs</span>

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../../listings/ch09-error-handling/listing-09-07/src/main.rs:here}}
```

<span class="caption">Daftar 9-7: Sebuah fungsi yang mengembalikan kesalahan ke
kode pemanggil menggunakan operator `?`</span>

Tanda `?` yang ditempatkan setelah nilai `Result` didefinisikan untuk bekerja
dengan cara yang hampir sama seperti ekspresi `match` yang kita definisikan
untuk menangani nilai `Result` pada Daftar 9-6. Jika nilai `Result` adalah
`Ok`, nilai di dalam `Ok` akan dikembalikan dari ekspresi ini, dan program akan
berlanjut. Jika nilainya adalah `Err`, `Err` akan dikembalikan dari keseluruhan
fungsi seolah-olah kita menggunakan kata kunci `return` sehingga nilai
kesalahan tersebut disebarkan ke kode pemanggil.

Ada perbedaan antara apa yang dilakukan ekspresi `match` dari Daftar 9-6 dan
apa yang dilakukan operator `?`: nilai kesalahan yang dipanggilkan operator `?`
akan melewati fungsi `from`, yang didefinisikan dalam trait `From` di pustaka
standar, yang digunakan untuk mengonversi nilai dari satu tipe ke tipe lainnya.
Ketika operator `?` memanggil fungsi `from`, tipe kesalahan yang diterima
dikonversi menjadi tipe kesalahan yang didefinisikan dalam tipe kembalian
fungsi saat ini. Ini berguna ketika sebuah fungsi mengembalikan satu tipe
kesalahan untuk mewakili semua kemungkinan cara sebuah fungsi bisa gagal,
meskipun bagian-bagiannya mungkin gagal karena banyak alasan yang berbeda.

Sebagai contoh, kita dapat mengubah fungsi `read_username_from_file` pada Daftar
9-7 untuk mengembalikan tipe kesalahan kustom bernama `OurError` yang kita
definisikan sendiri. Jika kita juga mendefinisikan `impl From<io::Error> for
OurError` untuk membangun instans `OurError` dari sebuah `io::Error`, maka
pemanggilan operator `?` di dalam badan `read_username_from_file` akan
memanggil `from` dan mengonversi tipe kesalahan tersebut tanpa perlu
menambahkan kode apa pun lagi ke fungsi tersebut.

Dalam konteks Daftar 9-7, tanda `?` di akhir pemanggilan `File::open` akan
mengembalikan nilai di dalam `Ok` ke variabel `username_file`. Jika terjadi
kesalahan, operator `?` akan keluar lebih awal dari keseluruhan fungsi dan
memberikan nilai `Err` apa pun kepada kode pemanggil. Hal yang sama berlaku
untuk tanda `?` di akhir pemanggilan `read_to_string`.

Operator `?` menghilangkan banyak *boilerplate* dan membuat implementasi fungsi
ini lebih sederhana. Kita bahkan dapat mempersingkat kode ini lebih jauh dengan
merangkai pemanggilan method langsung setelah `?`, seperti yang ditunjukkan pada
Daftar 9-8.

<span class="filename">Nama file: src/main.rs</span>

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../../listings/ch09-error-handling/listing-09-08/src/main.rs:here}}
```

<span class="caption">Daftar 9-8: Merangkai pemanggilan method setelah operator
`?`</span>

Kita telah memindahkan pembuatan `String` baru di `username` ke awal fungsi;
bagian itu tidak berubah. Alih-alih membuat variabel `username_file`, kita telah
merangkai pemanggilan ke `read_to_string` secara langsung pada hasil
`File::open("hello.txt")?`. Kita masih memiliki `?` di akhir pemanggilan
`read_to_string`, dan kita masih mengembalikan nilai `Ok` yang berisi
`username` ketika `File::open` dan `read_to_string` keduanya berhasil alih-alih
mengembalikan kesalahan. Fungsionalitasnya kembali sama seperti pada Daftar 9-6
dan Daftar 9-7; ini hanyalah cara penulisan yang berbeda dan lebih ergonomis.

Daftar 9-9 menunjukkan cara untuk membuatnya lebih singkat lagi menggunakan
`fs::read_to_string`.

<span class="filename">Nama file: src/main.rs</span>

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../../listings/ch09-error-handling/listing-09-09/src/main.rs:here}}
```

<span class="caption">Daftar 9-9: Menggunakan `fs::read_to_string` alih-alih
membuka lalu membaca file</span>

Membaca file ke dalam sebuah string adalah operasi yang cukup umum, sehingga
pustaka standar menyediakan fungsi `fs::read_to_string` yang praktis, yang
membuka file, membuat `String` baru, membaca isi file, memasukkan isinya ke
dalam `String` tersebut, dan mengembalikannya. Tentu saja, menggunakan
`fs::read_to_string` tidak memberi kita kesempatan untuk menjelaskan seluruh
penanganan kesalahan, jadi kita melakukannya dengan cara yang lebih panjang
terlebih dahulu.

#### Di Mana Operator `?` Dapat Digunakan

Operator `?` hanya dapat digunakan dalam fungsi yang tipe kembaliannya kompatibel
dengan nilai tempat `?` digunakan. Hal ini karena operator `?` didefinisikan
untuk melakukan pengembalian nilai lebih awal (*early return*) keluar dari
fungsi, dengan cara yang sama seperti ekspresi `match` yang kita definisikan
pada Daftar 9-6. Pada Daftar 9-6, `match` menggunakan nilai `Result`, dan cabang
pengembalian awal mengembalikan nilai `Err(e)`. Tipe kembalian fungsi harus
berupa `Result` agar kompatibel dengan `return` ini.

Pada Daftar 9-10, mari kita lihat kesalahan yang akan kita dapatkan jika kita
menggunakan operator `?` dalam fungsi `main` dengan tipe kembalian yang tidak
kompatibel dengan tipe nilai tempat kita menggunakan `?`:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch09-error-handling/listing-09-10/src/main.rs}}
```

<span class="caption">Daftar 9-10: Mencoba menggunakan `?` dalam fungsi `main`
yang mengembalikan `()` tidak akan berhasil dikompilasi</span>

Kode ini membuka sebuah file, yang mungkin gagal. Operator `?` mengikuti nilai
`Result` yang dikembalikan oleh `File::open`, tetapi fungsi `main` ini memiliki
tipe kembalian `()`, bukan `Result`. Saat kita mengompilasi kode ini, kita
mendapatkan pesan kesalahan berikut:

```console
{{#include ../../listings/ch09-error-handling/listing-09-10/output.txt}}
```

Kesalahan ini menunjukkan bahwa kita hanya diperbolehkan menggunakan operator
`?` dalam fungsi yang mengembalikan `Result`, `Option`, atau tipe lain yang
mengimplementasikan `FromResidual`.

Untuk memperbaiki kesalahan tersebut, Anda memiliki dua pilihan. Satu pilihan
adalah mengubah tipe kembalian fungsi Anda agar kompatibel dengan nilai tempat
Anda menggunakan operator `?`, selama Anda tidak memiliki batasan yang
menghalangi hal itu. Teknik lainnya adalah menggunakan `match` atau salah satu
method `Result<T, E>` untuk menangani `Result<T, E>` dengan cara apa pun yang
sesuai.

Pesan kesalahan tersebut juga menyebutkan bahwa `?` dapat digunakan dengan nilai
`Option<T>` juga. Sama seperti menggunakan `?` pada `Result`, Anda hanya dapat
menggunakan `?` pada `Option` dalam fungsi yang mengembalikan `Option`.
Perilaku operator `?` ketika dipanggil pada `Option<T>` serupa dengan
perilakunya ketika dipanggil pada `Result<T, E>`: jika nilainya adalah `None`,
`None` akan dikembalikan lebih awal dari fungsi pada titik tersebut. Jika
nilainya adalah `Some`, nilai di dalam `Some` menjadi nilai hasil ekspresi dan
fungsi berlanjut. Daftar 9-11 memiliki contoh fungsi yang menemukan karakter
terakhir dari baris pertama dalam teks yang diberikan:

```rust
{{#rustdoc_include ../../listings/ch09-error-handling/listing-09-11/src/main.rs:here}}
```

<span class="caption">Daftar 9-11: Menggunakan operator `?` pada nilai
`Option<T>`</span>

Fungsi ini mengembalikan `Option<char>` karena ada kemungkinan terdapat sebuah
karakter di sana, tetapi ada kemungkinan juga tidak ada. Kode ini mengambil
argumen string slice `text` dan memanggil method `lines` padanya, yang
mengembalikan sebuah iterator atas baris-baris dalam string tersebut. Karena
fungsi ini ingin memeriksa baris pertama, ia memanggil `next` pada iterator
untuk mendapatkan nilai pertama dari iterator. Jika `text` adalah string kosong,
pemanggilan `next` ini akan mengembalikan `None`, yang dalam hal ini kita
menggunakan `?` untuk berhenti dan mengembalikan `None` dari
`last_char_of_first_line`. Jika `text` bukan string kosong, `next` akan
mengembalikan nilai `Some` yang berisi string slice dari baris pertama dalam
`text`.

Tanda `?` mengekstrak string slice tersebut, dan kita dapat memanggil `chars`
pada string slice itu untuk mendapatkan iterator dari karakter-karakternya.
Kita tertarik pada karakter terakhir di baris pertama ini, jadi kita memanggil
`last` untuk mengembalikan item terakhir dalam iterator. Ini berupa `Option`
karena ada kemungkinan baris pertama adalah string kosong, misalnya jika `text`
dimulai dengan baris kosong tetapi memiliki karakter di baris lain, seperti pada
`"\nhi"`. Namun, jika ada karakter terakhir di baris pertama, karakter tersebut
akan dikembalikan dalam varian `Some`. Operator `?` di bagian tengah memberi
kita cara ringkas untuk mengekspresikan logika ini, memungkinkan kita
mengimplementasikan fungsi tersebut dalam satu baris. Jika kita tidak dapat
menggunakan operator `?` pada `Option`, kita harus mengimplementasikan logika
ini menggunakan lebih banyak pemanggilan method atau ekspresi `match`.

Perhatikan bahwa Anda dapat menggunakan operator `?` pada `Result` dalam fungsi
yang mengembalikan `Result`, dan Anda dapat menggunakan operator `?` pada
`Option` dalam fungsi yang mengembalikan `Option`, tetapi Anda tidak dapat
mencampuradukkan keduanya. Operator `?` tidak akan secara otomatis mengonversi
`Result` menjadi `Option` atau sebaliknya; dalam kasus tersebut, Anda dapat
menggunakan method seperti method `ok` pada `Result` atau method `ok_or` pada
`Option` untuk melakukan konversi secara eksplisit.

Sejauh ini, semua fungsi `main` yang kita gunakan mengembalikan `()`. Fungsi
`main` bersifat khusus karena merupakan titik masuk dan keluar dari program
yang dapat dieksekusi (*executable*), dan ada batasan mengenai apa saja yang
bisa menjadi tipe kembaliannya agar program berperilaku sesuai harapan.

Untungnya, `main` juga dapat mengembalikan `Result<(), E>`. Daftar 9-12
memiliki kode dari Daftar 9-10 tetapi kita telah mengubah tipe kembalian `main`
menjadi `Result<(), Box<dyn Error>>` dan menambahkan nilai kembalian `Ok(())` di
bagian akhir. Kode ini sekarang akan berhasil dikompilasi:

```rust,ignore
{{#rustdoc_include ../../listings/ch09-error-handling/listing-09-12/src/main.rs}}
```

<span class="caption">Daftar 9-12: Mengubah `main` agar mengembalikan
`Result<(), E>` memungkinkan penggunaan operator `?` pada nilai `Result`</span>

Tipe `Box<dyn Error>` adalah sebuah _objek trait_ (*trait object*), yang akan
kita bahas di bagian [“Menggunakan Objek Trait yang Memungkinkan Nilai dari
Berbagai Tipe”][trait-objects]<!-- ignore --> di Bab 17. Untuk saat ini, Anda
dapat membaca `Box<dyn Error>` sebagai “segala jenis kesalahan”. Menggunakan `?`
pada nilai `Result` di dalam fungsi `main` dengan tipe kesalahan `Box<dyn
Error>` diperbolehkan, karena tipe ini memungkinkan nilai `Err` apa pun untuk
dikembalikan lebih awal. Meskipun badan fungsi `main` ini hanya akan
mengembalikan kesalahan bertipe `std::io::Error`, dengan menentukan `Box<dyn
Error>`, tanda tangan (*signature*) ini akan tetap benar meskipun lebih banyak
kode yang mengembalikan kesalahan lain ditambahkan ke badan `main`.

Ketika fungsi `main` mengembalikan `Result<(), E>`, *executable* akan keluar
dengan nilai `0` jika `main` mengembalikan `Ok(())` dan akan keluar dengan nilai
bukan nol jika `main` mengembalikan nilai `Err`. *Executable* yang ditulis dalam
bahasa C mengembalikan bilangan bulat saat keluar: program yang keluar dengan
sukses mengembalikan bilangan bulat `0`, dan program yang mengalami kesalahan
mengembalikan bilangan bulat selain `0`. Rust juga mengembalikan bilangan bulat
dari *executable* agar kompatibel dengan konvensi ini.

Fungsi `main` dapat mengembalikan tipe apa pun yang mengimplementasikan [trait
`std::process::Termination`][termination]<!-- ignore -->, yang berisi sebuah
fungsi `report` yang mengembalikan `ExitCode`. Lihat dokumentasi pustaka
standar untuk informasi lebih lanjut mengenai pengimplementasian trait
`Termination` untuk tipe Anda sendiri.

Sekarang setelah kita membahas rincian pemanggilan `panic!` atau pengembalian
`Result`, mari kita kembali ke topik bagaimana memutuskan mana yang tepat
digunakan pada kasus tertentu.

[handle_failure]: ch02-00-guessing-game-tutorial.html#menangani-potensi-kegagalan-dengan-result
[trait-objects]: ch17-02-trait-objects.html#menggunakan-objek-trait-yang-memungkinkan-nilai-dari-berbagai-tipe
[termination]: ../std/process/trait.Termination.html
