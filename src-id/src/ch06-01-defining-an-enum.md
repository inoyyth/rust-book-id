## Mendefinisikan Enum

Jika struct memberi Anda cara untuk mengelompokkan field dan data yang saling
terkait, seperti `Rectangle` dengan `width` dan `height`-nya, enum memberi Anda
cara untuk menyatakan bahwa suatu nilai merupakan salah satu dari sekumpulan
nilai yang mungkin. Misalnya, kita mungkin ingin menyatakan bahwa `Rectangle`
adalah salah satu dari sekumpulan bentuk yang mungkin, yang juga mencakup
`Circle` dan `Triangle`. Untuk melakukan ini, Rust memungkinkan kita
menyandikan kemungkinan-kemungkinan tersebut sebagai enum.

Mari kita lihat suatu situasi yang mungkin ingin kita nyatakan dalam kode dan
lihat mengapa enum berguna serta lebih tepat daripada struct dalam kasus ini.
Misalkan kita perlu bekerja dengan alamat IP. Saat ini, ada dua standar utama
yang digunakan untuk alamat IP: versi empat dan versi enam. Karena hanya kedua
kemungkinan inilah yang akan ditemui program kita untuk sebuah alamat IP, kita
dapat _mengenumerasi_ semua varian yang mungkin—dari sinilah istilah enumerasi
berasal.

Setiap alamat IP dapat berupa alamat versi empat atau versi enam, tetapi tidak
keduanya pada saat yang bersamaan. Sifat alamat IP tersebut membuat struktur
data enum menjadi tepat karena nilai enum hanya dapat berupa salah satu dari
variannya. Baik alamat versi empat maupun versi enam secara mendasar tetaplah
alamat IP, sehingga keduanya harus diperlakukan sebagai tipe yang sama saat
kode menangani situasi yang berlaku untuk semua jenis alamat IP.

Kita dapat menyatakan konsep ini dalam kode dengan mendefinisikan enumerasi
`IpAddrKind` dan mencantumkan jenis alamat IP yang mungkin ada, yaitu `V4` dan
`V6`. Keduanya adalah varian dari enum tersebut:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:def}}
```

`IpAddrKind` kini menjadi tipe data kustom yang dapat kita gunakan di bagian
lain kode kita.

### Nilai Enum

Kita dapat membuat instance dari masing-masing kedua varian `IpAddrKind`
seperti ini:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:instance}}
```

Perhatikan bahwa varian-varian enum berada di bawah namespace pengidentifikasinya,
dan kita menggunakan titik dua ganda untuk memisahkan keduanya. Hal ini berguna
karena sekarang kedua nilai `IpAddrKind::V4` dan `IpAddrKind::V6` memiliki tipe
yang sama: `IpAddrKind`. Selanjutnya kita dapat, misalnya, mendefinisikan
fungsi yang menerima `IpAddrKind` apa pun:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:fn}}
```

Dan kita dapat memanggil fungsi ini dengan salah satu varian:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:fn_call}}
```

Menggunakan enum memiliki lebih banyak keuntungan lagi. Jika kita memikirkan
lebih lanjut tentang tipe alamat IP kita, saat ini kita belum memiliki cara
untuk menyimpan _data_ alamat IP yang sebenarnya; kita hanya tahu _jenis_ apa
alamat itu. Mengingat Anda baru saja mempelajari struct di Bab 5, Anda
mungkin tergoda untuk menyelesaikan masalah ini dengan struct seperti yang
ditunjukkan pada Daftar 6-1.

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/listing-06-01/src/main.rs:here}}
```

<span class="caption">Daftar 6-1: Menyimpan data dan varian `IpAddrKind` dari
sebuah alamat IP menggunakan `struct`</span>

Di sini, kita telah mendefinisikan struct `IpAddr` yang memiliki dua field:
field `kind` bertipe `IpAddrKind` (enum yang kita definisikan sebelumnya) dan
field `address` bertipe `String`. Kita memiliki dua instance dari struct ini.
Yang pertama adalah `home`, yang memiliki nilai `IpAddrKind::V4` sebagai
`kind`-nya dengan data alamat terkait `127.0.0.1`. Instance kedua adalah
`loopback`. Instance ini memiliki varian lain dari `IpAddrKind` sebagai nilai
`kind`-nya, yaitu `V6`, dan memiliki alamat `::1` yang terkait dengannya. Kita
telah menggunakan struct untuk membundel nilai `kind` dan `address` bersama-sama,
sehingga kini varian tersebut terhubung dengan nilainya.

Namun, merepresentasikan konsep yang sama hanya dengan menggunakan enum jauh
lebih ringkas: alih-alih menaruh enum di dalam struct, kita dapat memasukkan
data langsung ke dalam masing-masing varian enum. Definisi baru dari enum
`IpAddr` ini menyatakan bahwa baik varian `V4` maupun `V6` akan memiliki nilai
`String` yang terkait:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-02-enum-with-data/src/main.rs:here}}
```

Kita melampirkan data langsung ke masing-masing varian enum, sehingga tidak
perlu struct tambahan. Di sini, lebih mudah juga melihat detail lain tentang
cara kerja enum: nama setiap varian enum yang kita definisikan juga menjadi
sebuah fungsi yang membangun instance enum tersebut. Artinya, `IpAddr::V4()`
adalah pemanggilan fungsi yang menerima argumen `String` dan mengembalikan
instance bertipe `IpAddr`. Kita secara otomatis mendapatkan fungsi konstruktor
ini sebagai hasil dari mendefinisikan enum.

Ada keuntungan lain menggunakan enum dibandingkan struct: setiap varian dapat
memiliki tipe dan jumlah data terkait yang berbeda. Alamat IP versi empat akan
selalu memiliki empat komponen numerik yang bernilai antara 0 dan 255. Jika
kita ingin menyimpan alamat `V4` sebagai empat nilai `u8` tetapi tetap
menyatakan alamat `V6` sebagai satu nilai `String`, kita tidak akan bisa
melakukannya dengan struct. Enum menangani kasus ini dengan mudah:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-03-variants-with-different-data/src/main.rs:here}}
```

Kita telah menunjukkan beberapa cara berbeda untuk mendefinisikan struktur data
guna menyimpan alamat IP versi empat dan versi enam. Namun, ternyata keinginan
untuk menyimpan alamat IP dan menyandikan jenisnya sangatlah umum sehingga
[pustaka standar sudah memiliki definisi yang dapat kita gunakan!][IpAddr]<!-- ignore -->
Mari kita lihat bagaimana pustaka standar mendefinisikan `IpAddr`: pustaka
standar memiliki enum dan varian yang sama persis dengan yang telah kita
definisikan dan gunakan, tetapi menyematkan data alamat di dalam variannya
dalam bentuk dua struct yang berbeda, yang didefinisikan secara berbeda untuk
masing-masing varian:

```rust
struct Ipv4Addr {
    // --snip--
}

struct Ipv6Addr {
    // --snip--
}

enum IpAddr {
    V4(Ipv4Addr),
    V6(Ipv6Addr),
}
```

Kode ini menggambarkan bahwa Anda dapat memasukkan jenis data apa pun ke dalam
varian enum: string, tipe numerik, atau struct, misalnya. Anda bahkan dapat
menyertakan enum lain! Selain itu, tipe-tipe di pustaka standar sering kali
tidak jauh lebih rumit daripada apa yang mungkin Anda buat sendiri.

Perhatikan bahwa meskipun pustaka standar berisi definisi untuk `IpAddr`, kita
tetap dapat membuat dan menggunakan definisi kita sendiri tanpa konflik karena
kita belum membawa definisi pustaka standar tersebut ke dalam cakupan kita.
Kita akan membahas lebih lanjut tentang membawa tipe ke dalam cakupan di Bab 7.

Mari kita lihat contoh enum lain pada Daftar 6-2: yang satu ini memiliki
beragam tipe yang disematkan di dalam varian-variannya.

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/listing-06-02/src/main.rs:here}}
```

<span class="caption">Daftar 6-2: Enum `Message` yang masing-masing variannya
menyimpan jumlah dan tipe nilai yang berbeda</span>

Enum ini memiliki empat varian dengan tipe yang berbeda-beda:

- `Quit` tidak memiliki data apa pun yang terkait dengannya.
- `Move` memiliki field bernama, seperti halnya struct.
- `Write` menyertakan satu `String`.
- `ChangeColor` menyertakan tiga nilai `i32`.

Mendefinisikan enum dengan varian seperti yang ada di Daftar 6-2 mirip dengan
mendefinisikan beberapa jenis definisi struct yang berbeda, kecuali enum tidak
menggunakan kata kunci `struct` dan semua variannya dikelompokkan bersama di
bawah tipe `Message`. Struct-struct berikut dapat menyimpan data yang sama
dengan yang disimpan oleh varian-varian enum di atas:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-04-structs-similar-to-message-enum/src/main.rs:here}}
```

Namun jika kita menggunakan struct-struct yang berbeda tersebut, yang
masing-masing memiliki tipenya sendiri, kita tidak dapat dengan mudah
mendefinisikan satu fungsi yang menerima sembarang jenis pesan ini seperti
yang dapat kita lakukan dengan enum `Message` di Daftar 6-2, yang merupakan
satu tipe tunggal.

Ada satu kesamaan lagi antara enum dan struct: sama seperti kita dapat
mendefinisikan method pada struct menggunakan `impl`, kita juga dapat
mendefinisikan method pada enum. Berikut adalah method bernama `call` yang
dapat kita definisikan pada enum `Message` kita:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-05-methods-on-enums/src/main.rs:here}}
```

Badan method tersebut akan menggunakan `self` untuk mendapatkan nilai tempat
kita memanggil method tersebut. Dalam contoh ini, kita telah membuat variabel
`m` yang memiliki nilai `Message::Write(String::from("hello"))`, dan itulah yang
akan menjadi `self` di dalam badan method `call` saat `m.call()` dijalankan.

Mari kita lihat enum lain di pustaka standar yang sangat umum dan berguna:
`Option`.

### Enum `Option` dan Keunggulannya Dibandingkan Nilai Null

Bagian ini membahas studi kasus tentang `Option`, yang merupakan enum lain yang
didefinisikan oleh pustaka standar. Tipe `Option` menyandikan skenario yang
sangat umum di mana sebuah nilai dapat berupa sesuatu atau tidak ada apa-apa.

Sebagai contoh, jika Anda meminta item pertama dari sebuah daftar yang tidak
kosong, Anda akan mendapatkan sebuah nilai. Jika Anda meminta item pertama
dari sebuah daftar yang kosong, Anda tidak akan mendapatkan apa-apa.
Menyatakan konsep ini dalam sistem tipe berarti kompiler dapat memeriksa apakah
Anda telah menangani semua kasus yang seharusnya Anda tangani; fungsionalitas
ini dapat mencegah bug yang sangat umum terjadi di bahasa pemrograman lain.

Desain bahasa pemrograman sering dipikirkan dari segi fitur apa yang
disertakan, tetapi fitur yang tidak disertakan juga sama pentingnya. Rust tidak
memiliki fitur null yang dimiliki banyak bahasa lain. _Null_ adalah nilai yang
berarti tidak ada nilai di sana. Dalam bahasa yang memiliki null, variabel
selalu dapat berada dalam salah satu dari dua kondisi: null atau bukan null.

Dalam presentasinya tahun 2009 berjudul “Null References: The Billion Dollar
Mistake,” Tony Hoare, penemu null, mengatakan hal ini:

> Saya menyebutnya kesalahan bernilai satu miliar dolar. Saat itu, saya sedang
> merancang sistem tipe komprehensif pertama untuk reference dalam bahasa
> berorientasi objek. Tujuan saya adalah memastikan bahwa semua penggunaan
> reference harus benar-benar aman, dengan pemeriksaan yang dilakukan secara
> otomatis oleh kompiler. Tetapi saya tidak dapat menahan godaan untuk
> memasukkan null reference, semata-mata karena hal itu sangat mudah
> diimplementasikan. Hal ini telah menyebabkan kesalahan, kerentanan, dan
> crash sistem yang tak terhitung jumlahnya, yang mungkin telah menimbulkan
> kerugian dan kerusakan senilai satu miliar dolar dalam empat puluh tahun
> terakhir.

Masalah dengan nilai null adalah jika Anda mencoba menggunakan nilai null
sebagai nilai bukan null, Anda akan mendapatkan semacam kesalahan. Karena
sifat null atau bukan null ini ada di mana-mana, sangat mudah untuk membuat
kesalahan semacam ini.

Namun, konsep yang coba dinyatakan oleh null tetaplah berguna: null adalah
nilai yang saat ini tidak valid atau tidak ada karena suatu alasan.

Masalahnya sebenarnya bukan pada konsepnya, melainkan pada implementasi
tertentu tersebut. Oleh karena itu, Rust tidak memiliki null, tetapi memiliki
enum yang dapat menyandikan konsep tentang ada atau tidak adanya suatu nilai.
Enum ini adalah `Option<T>`, dan ia [didefinisikan oleh pustaka
standar][option]<!-- ignore --> sebagai berikut:

```rust
enum Option<T> {
    None,
    Some(T),
}
```

Enum `Option<T>` sangat berguna sehingga ia bahkan disertakan dalam prelude;
Anda tidak perlu membawanya ke dalam cakupan secara eksplisit. Varian-variannya
juga disertakan dalam prelude: Anda dapat menggunakan `Some` dan `None` secara
langsung tanpa awalan `Option::`. Enum `Option<T>` tetap merupakan enum biasa,
dan `Some(T)` serta `None` tetap merupakan varian bertipe `Option<T>`.

Sintaks `<T>` adalah fitur Rust yang belum kita bahas. Ini adalah parameter
tipe generik, dan kita akan membahas generik secara lebih rinci di Bab 10.
Untuk saat ini, yang perlu Anda ketahui hanyalah bahwa `<T>` berarti varian
`Some` dari enum `Option` dapat menampung satu data dengan tipe apa pun, dan
setiap tipe konkret yang digunakan menggantikan `T` membuat tipe `Option<T>`
secara keseluruhan menjadi tipe yang berbeda. Berikut beberapa contoh
penggunaan nilai `Option` untuk menampung tipe angka dan tipe string:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-06-option-examples/src/main.rs:here}}
```

Tipe dari `some_number` adalah `Option<i32>`. Tipe dari `some_char` adalah
`Option<char>`, yang merupakan tipe yang berbeda. Rust dapat menyimpulkan
tipe-tipe ini karena kita telah menentukan suatu nilai di dalam varian `Some`.
Untuk `absent_number`, Rust mengharuskan kita menganotasi tipe `Option` secara
keseluruhan: kompiler tidak dapat menyimpulkan tipe yang akan ditampung oleh
varian `Some` yang bersangkutan hanya dengan melihat nilai `None`. Di sini,
kita memberi tahu Rust bahwa kita bermaksud menjadikan `absent_number` bertipe
`Option<i32>`.

Ketika kita memiliki nilai `Some`, kita tahu bahwa ada sebuah nilai dan nilai
tersebut disimpan di dalam `Some`. Ketika kita memiliki nilai `None`, dalam
arti tertentu hal itu berarti sama dengan null: kita tidak memiliki nilai yang
valid. Jadi mengapa memiliki `Option<T>` lebih baik daripada memiliki null?

Singkatnya, karena `Option<T>` dan `T` (di mana `T` bisa berupa tipe apa saja)
adalah tipe yang berbeda, kompiler tidak akan membiarkan kita menggunakan nilai
`Option<T>` seolah-olah nilai tersebut pasti merupakan nilai yang valid.
Misalnya, kode ini tidak akan terkompilasi karena mencoba menambahkan `i8`
dengan `Option<i8>`:

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-07-cant-use-option-directly/src/main.rs:here}}
```

Jika kita menjalankan kode ini, kita mendapatkan pesan kesalahan seperti ini:

```console
{{#include ../../listings/ch06-enums-and-pattern-matching/no-listing-07-cant-use-option-directly/output.txt}}
```

Tajam sekali! Pada dasarnya, pesan kesalahan ini berarti bahwa Rust tidak
mengerti cara menjumlahkan `i8` dan `Option<i8>`, karena keduanya adalah tipe
yang berbeda. Ketika kita memiliki nilai dengan tipe seperti `i8` di Rust,
kompiler akan memastikan bahwa kita selalu memiliki nilai yang valid. Kita
dapat melanjutkan dengan yakin tanpa harus memeriksa null sebelum menggunakan
nilai tersebut. Hanya ketika kita memiliki `Option<i8>` (atau tipe nilai apa
pun yang sedang kita gunakan), barulah kita perlu khawatir akan kemungkinan
tidak memiliki nilai, dan kompiler akan memastikan kita menangani kasus
tersebut sebelum menggunakan nilainya.

Dengan kata lain, Anda harus mengonversi `Option<T>` menjadi `T` sebelum Anda
dapat melakukan operasi `T` dengannya. Secara umum, ini membantu menangkap salah
satu masalah paling umum pada null: berasumsi bahwa sesuatu tidak null padahal
sebenarnya null.

Menghilangkan risiko keliru berasumsi suatu nilai bukan null membantu Anda lebih
yakin dengan kode Anda. Agar dapat memiliki nilai yang mungkin null, Anda harus
memilihnya secara eksplisit dengan menjadikan tipe nilai tersebut `Option<T>`.
Kemudian, saat menggunakan nilai tersebut, Anda diwajibkan untuk menangani
kasus saat nilai itu null secara eksplisit. Di mana pun suatu nilai memiliki
tipe yang bukan `Option<T>`, Anda _dapat_ berasumsi dengan aman bahwa nilai
tersebut tidak null. Ini adalah keputusan desain yang disengaja di Rust untuk
membatasi penyebaran null dan meningkatkan keamanan kode Rust.

Jadi bagaimana cara mengeluarkan nilai `T` dari varian `Some` ketika Anda
memiliki nilai bertipe `Option<T>` sehingga Anda dapat menggunakan nilai
tersebut? Enum `Option<T>` memiliki banyak sekali method yang berguna dalam
berbagai situasi; Anda dapat memeriksanya di [dokumentasinya][docs]<!-- ignore -->.
Membiasakan diri dengan method-method pada `Option<T>` akan sangat berguna
dalam perjalanan Anda bersama Rust.

Secara umum, untuk menggunakan nilai `Option<T>`, Anda perlu memiliki kode
yang akan menangani setiap varian. Anda menginginkan kode yang hanya berjalan
ketika Anda memiliki nilai `Some(T)`, dan kode ini diizinkan untuk menggunakan
`T` di dalamnya. Anda menginginkan kode lain yang hanya berjalan jika Anda
memiliki nilai `None`, dan kode tersebut tidak memiliki nilai `T` yang
tersedia. Ekspresi `match` adalah konstruk aliran kontrol yang melakukan hal
ini persis saat digunakan dengan enum: ia akan menjalankan kode yang berbeda
tergantung pada varian enum yang dimilikinya, dan kode tersebut dapat
menggunakan data di dalam nilai yang cocok.

[IpAddr]: ../std/net/enum.IpAddr.html
[option]: ../std/option/enum.Option.html
[docs]: ../std/option/enum.Option.html
