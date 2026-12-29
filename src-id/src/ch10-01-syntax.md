## Tipe Data Generik

Kita menggunakan generik untuk membuat definisi bagi item seperti signature
fungsi atau struct, yang kemudian dapat kita gunakan dengan banyak tipe data
konkret yang berbeda. Pertama, mari kita lihat cara mendefinisikan fungsi,
struct, enum, dan method menggunakan generik. Kemudian kita akan membahas
bagaimana generik memengaruhi performa kode.

### Dalam Definisi Fungsi

Saat mendefinisikan fungsi yang menggunakan generik, kita menempatkan generik
di dalam signature fungsi di tempat kita biasanya menentukan tipe data parameter
dan nilai kembalian. Melakukan hal ini membuat kode kita lebih fleksibel dan
memberikan lebih banyak fungsionalitas kepada pemanggil fungsi kita sambil
mencegah duplikasi kode.

Melanjutkan fungsi `largest` kita, Daftar 10-4 menunjukkan dua fungsi yang
sama-sama mencari nilai terbesar dalam sebuah slice. Kita kemudian akan
menggabungkan keduanya menjadi satu fungsi yang menggunakan generik.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-04/src/main.rs:here}}
```

<span class="caption">Daftar 10-4: Dua fungsi yang hanya berbeda pada nama dan
tipe di dalam signature-nya</span>

Fungsi `largest_i32` adalah fungsi yang kita ekstrak di Daftar 10-3 untuk
mencari `i32` terbesar dalam sebuah slice. Fungsi `largest_char` mencari `char`
terbesar dalam sebuah slice. Badan kedua fungsi tersebut memiliki kode yang
sama, jadi mari kita hilangkan duplikasi dengan memperkenalkan parameter tipe
generik dalam satu fungsi tunggal.

Untuk memparameterisasi tipe dalam satu fungsi baru, kita perlu memberi nama
parameter tipe tersebut, sama seperti yang kita lakukan untuk parameter nilai
pada sebuah fungsi. Anda dapat menggunakan pengenal (_identifier_) apa pun
sebagai nama parameter tipe. Namun kita akan menggunakan `T` karena, menurut
konvensi, nama parameter tipe di Rust itu singkat, sering kali hanya satu huruf,
dan konvensi penamaan tipe Rust adalah UpperCamelCase. Sebagai kependekan dari
“type,” `T` adalah pilihan default sebagian besar programmer Rust.

Saat kita menggunakan parameter di dalam badan fungsi, kita harus
mendeklarasikan nama parameter tersebut di dalam signature agar kompiler tahu
apa arti nama itu. Demikian pula, saat kita menggunakan nama parameter tipe di
dalam signature fungsi, kita harus mendeklarasikan nama parameter tipe tersebut
sebelum menggunakannya. Untuk mendefinisikan fungsi `largest` yang generik,
tempatkan deklarasi nama tipe di dalam tanda kurung siku, `<>`, di antara nama
fungsi dan daftar parameter, seperti ini:

```rust,ignore
fn largest<T>(list: &[T]) -> &T {
```

Kita membaca definisi ini sebagai: fungsi `largest` bersifat generik atas
suatu tipe `T`. Fungsi ini memiliki satu parameter bernama `list`, yang
merupakan slice dari nilai bertipe `T`. Fungsi `largest` akan mengembalikan
reference ke nilai dengan tipe `T` yang sama.

Daftar 10-5 menunjukkan definisi fungsi `largest` gabungan yang menggunakan tipe
data generik di dalam signature-nya. Daftar ini juga menunjukkan cara kita dapat
memanggil fungsi tersebut baik dengan slice nilai `i32` maupun nilai `char`.
Perhatikan bahwa kode ini belum dapat dikompilasi, tetapi kita akan
memperbaikinya nanti di bab ini.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-05/src/main.rs}}
```

<span class="caption">Daftar 10-5: Fungsi `largest` menggunakan parameter tipe
generik; kode ini belum dapat dikompilasi</span>

Jika kita mengompilasi kode ini sekarang, kita akan mendapatkan kesalahan ini:

```console
{{#include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-05/output.txt}}
```

Teks bantuan tersebut menyebutkan `std::cmp::PartialOrd`, yang merupakan sebuah
_trait_, dan kita akan membahas tentang trait di bagian berikutnya. Untuk saat
ini, ketahuilah bahwa kesalahan ini menyatakan bahwa badan `largest` tidak akan
berfungsi untuk semua tipe yang mungkin menjadi `T`. Karena kita ingin
membandingkan nilai bertipe `T` di dalam badan fungsi, kita hanya dapat
menggunakan tipe yang nilainya dapat diurutkan. Untuk mengaktifkan perbandingan,
pustaka standar memiliki trait `std::cmp::PartialOrd` yang dapat Anda
implementasikan pada tipe (lihat Lampiran C untuk informasi lebih lanjut tentang
trait ini). Dengan mengikuti saran teks bantuan tersebut, kita membatasi tipe
yang valid untuk `T` hanya pada tipe yang mengimplementasikan `PartialOrd` dan
contoh ini akan dapat dikompilasi, karena pustaka standar mengimplementasikan
`PartialOrd` pada `i32` maupun `char`.

### Dalam Definisi Struct

Kita juga dapat mendefinisikan struct agar menggunakan parameter tipe generik
pada satu atau lebih field menggunakan sintaks `<>`. Daftar 10-6 mendefinisikan
struct `Point<T>` untuk menyimpan nilai koordinat `x` dan `y` dari tipe apa pun.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-06/src/main.rs}}
```

<span class="caption">Daftar 10-6: Struct `Point<T>` yang menyimpan nilai `x`
dan `y` bertipe `T`</span>

Sintaks untuk menggunakan generik dalam definisi struct mirip dengan yang
digunakan dalam definisi fungsi. Pertama, kita mendeklarasikan nama parameter
tipe di dalam tanda kurung siku tepat setelah nama struct. Kemudian kita
menggunakan tipe generik dalam definisi struct di tempat yang biasanya kita
tentukan tipe data konkretnya.

Perhatikan bahwa karena kita hanya menggunakan satu tipe generik untuk
mendefinisikan `Point<T>`, definisi ini menyatakan bahwa struct `Point<T>`
bersifat generik atas suatu tipe `T`, dan field `x` serta `y` _keduanya_ memiliki
tipe yang sama tersebut, apa pun tipe itu. Jika kita membuat instance dari
`Point<T>` yang memiliki nilai dengan tipe berbeda, seperti pada Daftar 10-7,
kode kita tidak akan dapat dikompilasi.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-07/src/main.rs}}
```

<span class="caption">Daftar 10-7: Field `x` dan `y` harus bertipe sama karena
keduanya memiliki tipe data generik `T` yang sama.</span>

Dalam contoh ini, saat kita menetapkan nilai bilangan bulat 5 ke `x`, kita
memberi tahu kompiler bahwa tipe generik `T` akan menjadi bilangan bulat untuk
instance `Point<T>` ini. Lalu saat kita menentukan 4.0 untuk `y`, yang telah
kita definisikan memiliki tipe yang sama dengan `x`, kita akan mendapatkan
kesalahan ketidakcocokan tipe seperti ini:

```console
{{#include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-07/output.txt}}
```

Untuk mendefinisikan struct `Point` di mana `x` dan `y` sama-sama generik
tetapi dapat memiliki tipe yang berbeda, kita dapat menggunakan beberapa
parameter tipe generik. Misalnya, di Daftar 10-8, kita mengubah definisi
`Point` agar generik atas tipe `T` dan `U` di mana `x` bertipe `T` dan `y`
bertipe `U`.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-08/src/main.rs}}
```

<span class="caption">Daftar 10-8: `Point<T, U>` yang generik atas dua tipe
sehingga `x` dan `y` dapat bernilai dengan tipe yang berbeda</span>

Sekarang semua instance `Point` yang ditunjukkan diizinkan! Anda dapat
menggunakan parameter tipe generik sebanyak yang Anda inginkan dalam sebuah
definisi, tetapi menggunakan lebih dari beberapa parameter membuat kode Anda
sulit dibaca. Jika Anda merasa membutuhkan banyak tipe generik dalam kode Anda,
hal itu mungkin menandakan bahwa kode Anda perlu disusun ulang menjadi
bagian-bagian yang lebih kecil.

### Dalam Definisi Enum

Seperti yang kita lakukan pada struct, kita dapat mendefinisikan enum untuk
menyimpan tipe data generik di dalam variannya. Mari kita lihat kembali enum
`Option<T>` yang disediakan oleh pustaka standar, yang telah kita gunakan di
Bab 6:

```rust
enum Option<T> {
    Some(T),
    None,
}
```

Definisi ini seharusnya sekarang lebih masuk akal bagi Anda. Seperti yang dapat
Anda lihat, enum `Option<T>` bersifat generik atas tipe `T` dan memiliki dua
varian: `Some`, yang menyimpan satu nilai bertipe `T`, dan varian `None` yang
tidak menyimpan nilai apa pun. Dengan menggunakan enum `Option<T>`, kita dapat
mengekspresikan konsep abstrak dari nilai opsional, dan karena `Option<T>`
bersifat generik, kita dapat menggunakan abstraksi ini apa pun tipe dari nilai
opsional tersebut.

Enum juga dapat menggunakan beberapa tipe generik. Definisi enum `Result` yang
kita gunakan di Bab 9 adalah salah satu contohnya:

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

Enum `Result` bersifat generik atas dua tipe, `T` dan `E`, serta memiliki dua
varian: `Ok`, yang menyimpan nilai bertipe `T`, dan `Err`, yang menyimpan nilai
bertipe `E`. Definisi ini memudahkan penggunaan enum `Result` di mana saja kita
memiliki operasi yang mungkin berhasil (mengembalikan nilai dari suatu tipe `T`)
atau gagal (mengembalikan kesalahan dari suatu tipe `E`). Faktanya, inilah
yang kita gunakan untuk membuka file di Daftar 9-3, di mana `T` diisi dengan
tipe `std::fs::File` ketika file berhasil dibuka dan `E` diisi dengan tipe
`std::io::Error` ketika ada masalah saat membuka file.

Ketika Anda mengenali situasi dalam kode Anda dengan beberapa definisi struct
atau enum yang hanya berbeda pada tipe nilai yang mereka simpan, Anda dapat
menghindari duplikasi dengan menggunakan tipe generik sebagai gantinya.

### Dalam Definisi Method

Kita dapat mengimplementasikan method pada struct dan enum (seperti yang kita
lakukan di Bab 5) dan menggunakan tipe generik dalam definisinya juga. Daftar
10-9 menunjukkan struct `Point<T>` yang kita definisikan di Daftar 10-6 dengan
method bernama `x` yang diimplementasikan padanya.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-09/src/main.rs}}
```

<span class="caption">Daftar 10-9: Mengimplementasikan method bernama `x` pada
struct `Point<T>` yang akan mengembalikan reference ke field `x` bertipe
`T`</span>

Di sini, kita telah mendefinisikan method bernama `x` pada `Point<T>` yang
mengembalikan reference ke data dalam field `x`.

Perhatikan bahwa kita harus mendeklarasikan `T` tepat setelah `impl` sehingga
kita dapat menggunakan `T` untuk menentukan bahwa kita mengimplementasikan
method pada tipe `Point<T>`. Dengan mendeklarasikan `T` sebagai tipe generik
setelah `impl`, Rust dapat mengidentifikasi bahwa tipe di dalam tanda kurung
siku pada `Point` adalah tipe generik dan bukan tipe konkret. Kita bisa saja
memilih nama yang berbeda untuk parameter generik ini daripada parameter generik
yang dideklarasikan dalam definisi struct, tetapi menggunakan nama yang sama
adalah konvensi umum. Method yang ditulis di dalam `impl` yang mendeklarasikan
tipe generik akan didefinisikan pada setiap instance dari tipe tersebut, apa pun
tipe konkret yang akhirnya menggantikan tipe generik itu.

Kita juga dapat menentukan batasan pada tipe generik saat mendefinisikan method
pada tipe tersebut. Sebagai contoh, kita dapat mengimplementasikan method hanya
pada instance `Point<f32>` alih-alih pada instance `Point<T>` dengan tipe
generik apa pun. Pada Daftar 10-10 kita menggunakan tipe konkret `f32`, yang
berarti kita tidak mendeklarasikan tipe apa pun setelah `impl`.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-10/src/main.rs:here}}
```

<span class="caption">Daftar 10-10: Blok `impl` yang hanya berlaku untuk struct
dengan tipe konkret tertentu bagi parameter tipe generik `T`</span>

Kode ini berarti tipe `Point<f32>` akan memiliki method `distance_from_origin`;
instance `Point<T>` lainnya di mana `T` bukan bertipe `f32` tidak akan memiliki
method ini. Method tersebut mengukur seberapa jauh titik kita dari titik pada
koordinat (0.0, 0.0) dan menggunakan operasi matematika yang hanya tersedia
untuk tipe floating point.

Parameter tipe generik dalam definisi struct tidak selalu sama dengan yang Anda
gunakan dalam signature method struct yang sama tersebut. Daftar 10-11
menggunakan tipe generik `X1` dan `Y1` untuk struct `Point` serta `X2` `Y2`
untuk signature method `mixup` agar contoh ini lebih jelas. Method tersebut
membuat instance `Point` baru dengan nilai `x` dari `Point` `self` (bertipe
`X1`) dan nilai `y` dari `Point` yang diberikan sebagai argumen (bertipe `Y2`).

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-11/src/main.rs}}
```

<span class="caption">Daftar 10-11: Method yang menggunakan tipe generik yang
berbeda dari definisi struct-nya</span>

Di dalam `main`, kita telah mendefinisikan `Point` yang memiliki `i32` untuk
`x` (dengan nilai `5`) dan `f64` untuk `y` (dengan nilai `10.4`). Variabel `p2`
adalah struct `Point` yang memiliki string slice untuk `x` (dengan nilai
`"Hello"`) dan `char` untuk `y` (dengan nilai `c`). Memanggil `mixup` pada `p1`
dengan argumen `p2` memberi kita `p3`, yang akan memiliki `i32` untuk `x`,
karena `x` berasal dari `p1`. Variabel `p3` akan memiliki `char` untuk `y`,
karena `y` berasal dari `p2`. Pemanggilan makro `println!` akan mencetak
`p3.x = 5, p3.y = c`.

Tujuan dari contoh ini adalah untuk mendemonstrasikan situasi di mana beberapa
parameter generik dideklarasikan bersama `impl` dan beberapa dideklarasikan
bersama definisi method. Di sini, parameter generik `X1` dan `Y1`
dideklarasikan setelah `impl` karena keduanya menyatu dengan definisi struct.
Parameter generik `X2` dan `Y2` dideklarasikan setelah `fn mixup`, karena
keduanya hanya relevan untuk method tersebut.

### Performa Kode yang Menggunakan Generik

Anda mungkin bertanya-tanya apakah ada biaya saat runtime ketika menggunakan
parameter tipe generik. Kabar baiknya adalah menggunakan tipe generik tidak
akan membuat program Anda berjalan lebih lambat dibandingkan jika menggunakan
tipe konkret.

Rust mencapai hal ini dengan melakukan monomorfisasi kode yang menggunakan
generik pada waktu kompilasi. _Monomorphization_ (monomorfisasi) adalah proses
mengubah kode generik menjadi kode spesifik dengan mengisi tipe konkret yang
digunakan saat dikompilasi. Dalam proses ini, kompiler melakukan kebalikan dari
langkah-langkah yang kita gunakan untuk membuat fungsi generik di Daftar 10-5:
kompiler melihat semua tempat di mana kode generik dipanggil dan menghasilkan
kode untuk tipe konkret yang digunakan saat memanggil kode generik tersebut.

Mari kita lihat cara kerjanya dengan menggunakan enum generik `Option<T>` dari
pustaka standar:

```rust
let integer = Some(5);
let float = Some(5.0);
```

Saat Rust mengompilasi kode ini, ia melakukan monomorfisasi. Selama proses
tersebut, kompiler membaca nilai-nilai yang telah digunakan dalam instance
`Option<T>` dan mengidentifikasi dua jenis `Option<T>`: satu bertipe `i32` dan
yang lainnya bertipe `f64`. Dengan demikian, kompiler memperluas definisi
generik `Option<T>` menjadi dua definisi yang dikhususkan untuk `i32` dan
`f64`, sehingga menggantikan definisi generik dengan definisi yang spesifik.

Versi kode yang telah dimonomorfisasi terlihat mirip dengan yang berikut ini
(kompiler menggunakan nama yang berbeda dari yang kita gunakan di sini sebagai
ilustrasi):

<span class="filename">Nama file: src/main.rs</span>

```rust
enum Option_i32 {
    Some(i32),
    None,
}

enum Option_f64 {
    Some(f64),
    None,
}

fn main() {
    let integer = Option_i32::Some(5);
    let float = Option_f64::Some(5.0);
}
```

`Option<T>` yang generik digantikan dengan definisi spesifik yang dibuat oleh
kompiler. Karena Rust mengompilasi kode generik menjadi kode yang menentukan
tipe pada setiap instance, kita tidak membayar biaya runtime apa pun saat
menggunakan generik. Saat kode berjalan, performanya sama persis seperti jika
kita menduplikasi setiap definisi secara manual. Proses monomorfisasi membuat
generik Rust sangat efisien saat runtime.
