## Fungsi Lanjutan dan Closure

Bagian ini mengeksplorasi beberapa fitur lanjutan terkait fungsi dan closure,
termasuk pointer fungsi (_function pointer_) dan mengembalikan closure.

### Pointer Fungsi

Kita telah membahas cara meneruskan closure ke fungsi; Anda juga dapat
meneruskan fungsi biasa ke fungsi! Teknik ini berguna ketika Anda ingin
meneruskan fungsi yang sudah Anda definisikan alih-alih mendefinisikan closure
baru. Fungsi mengalami koersi ke tipe `fn` (dengan huruf f kecil), jangan
keliru dengan trait closure `Fn`. Tipe `fn` disebut _pointer fungsi_ (_function
pointer_). Meneruskan fungsi dengan pointer fungsi akan memungkinkan Anda
menggunakan fungsi sebagai argumen untuk fungsi lain.

Sintaks untuk menentukan bahwa suatu parameter adalah pointer fungsi mirip
dengan sintaks closure, seperti yang ditunjukkan pada Daftar 19-27, di mana
kita telah mendefinisikan fungsi `add_one` yang menambahkan satu ke
parameternya. Fungsi `do_twice` menerima dua parameter: pointer fungsi ke fungsi
apa pun yang menerima parameter `i32` dan mengembalikan `i32`, serta satu nilai
`i32`. Fungsi `do_twice` memanggil fungsi `f` dua kali dengan meneruskan nilai
`arg`, lalu menjumlahkan hasil dari kedua pemanggilan fungsi tersebut. Fungsi
`main` memanggil `do_twice` dengan argumen `add_one` dan `5`.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-27/src/main.rs}}
```

<span class="caption">Daftar 19-27: Menggunakan tipe `fn` untuk menerima
pointer fungsi sebagai argumen</span>

Kode ini mencetak `The answer is: 12`. Kita menentukan bahwa parameter `f` dalam
`do_twice` adalah sebuah `fn` yang menerima satu parameter bertipe `i32` dan
mengembalikan `i32`. Kita kemudian dapat memanggil `f` di dalam tubuh
`do_twice`. Di dalam `main`, kita dapat meneruskan nama fungsi `add_one` sebagai
argumen pertama ke `do_twice`.

Tidak seperti closure, `fn` adalah sebuah tipe alih-alih trait, jadi kita
menentukan `fn` sebagai tipe parameter secara langsung alih-alih
mendeklarasikan parameter tipe generik dengan salah satu trait `Fn` sebagai
trait bound.

Pointer fungsi mengimplementasikan ketiga trait closure (`Fn`, `FnMut`, dan
`FnOnce`), yang berarti Anda selalu dapat meneruskan pointer fungsi sebagai
argumen untuk fungsi yang mengharapkan closure. Sebaiknya tulis fungsi
menggunakan tipe generik dan salah satu trait closure agar fungsi Anda dapat
menerima baik fungsi biasa maupun closure.

Meskipun demikian, salah satu contoh di mana Anda hanya ingin menerima `fn` dan
bukan closure adalah saat berinteraksi dengan kode eksternal yang tidak memiliki
closure: fungsi C dapat menerima fungsi sebagai argumen, tetapi C tidak memiliki
closure.

Sebagai contoh di mana Anda dapat menggunakan closure yang didefinisikan secara
inline atau fungsi bernama, mari kita lihat penggunaan method `map` yang
disediakan oleh trait `Iterator` di pustaka standar. Untuk menggunakan fungsi
`map` guna mengubah vector angka menjadi vector string, kita dapat menggunakan
closure, seperti ini:

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-15-map-closure/src/main.rs:here}}
```

Atau kita dapat menyebutkan nama fungsi sebagai argumen untuk `map` alih-alih
closure, seperti ini:

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-16-map-function/src/main.rs:here}}
```

Perhatikan bahwa kita harus menggunakan sintaks terkualifikasi penuh yang kita
bahas sebelumnya pada bagian [“Trait Lanjutan”][advanced-traits]<!-- ignore -->
karena ada beberapa fungsi bernama `to_string` yang tersedia. Di sini, kita
menggunakan fungsi `to_string` yang didefinisikan dalam trait `ToString`, yang
telah diimplementasikan oleh pustaka standar untuk setiap tipe yang
mengimplementasikan `Display`.

Ingat dari bagian [“Nilai Enum”][enum-values]<!-- ignore --> di Bab 6 bahwa nama
dari setiap varian enum yang kita definisikan juga menjadi fungsi penginisialisasi
(_initializer function_). Kita dapat menggunakan fungsi-fungsi penginisialisasi
ini sebagai pointer fungsi yang mengimplementasikan trait closure, yang berarti
kita dapat menentukan fungsi penginisialisasi sebagai argumen untuk method yang
menerima closure, seperti ini:

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-17-map-initializer/src/main.rs:here}}
```

Di sini kita membuat instance `Status::Value` menggunakan setiap nilai `u32`
dalam rentang tempat `map` dipanggil dengan memanfaatkan fungsi penginisialisasi
dari `Status::Value`. Sebagian orang lebih menyukai gaya ini, dan sebagian
lainnya lebih menyukai penggunaan closure. Keduanya dikompilasi menjadi kode
yang sama, jadi gunakan gaya mana pun yang lebih jelas bagi Anda.

### Mengembalikan Closure

Closure direpresentasikan oleh trait, yang berarti Anda tidak dapat mengembalikan
closure secara langsung. Dalam kebanyakan kasus di mana Anda mungkin ingin
mengembalikan suatu trait, Anda dapat menggunakan tipe konkret yang
mengimplementasikan trait tersebut sebagai nilai kembalian fungsi. Namun, Anda
tidak dapat melakukan hal itu dengan closure karena closure tidak memiliki tipe
konkret yang dapat dikembalikan; Anda tidak diizinkan menggunakan pointer fungsi
`fn` sebagai tipe kembalian, misalnya.

Kode berikut mencoba mengembalikan closure secara langsung, tetapi tidak akan
terkompilasi:

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-18-returns-closure/src/lib.rs}}
```

Kesalahan kompilernya adalah sebagai berikut:

```console
{{#include ../../listings/ch19-advanced-features/no-listing-18-returns-closure/output.txt}}
```

Kesalahan tersebut merujuk pada trait `Sized` lagi! Rust tidak tahu berapa banyak
ruang yang akan dibutuhkannya untuk menyimpan closure tersebut. Kita sudah
melihat solusi untuk masalah ini sebelumnya. Kita dapat menggunakan objek trait:

```rust,noplayground
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-19-returns-closure-trait-object/src/lib.rs}}
```

Kode ini akan terkompilasi dengan baik. Untuk informasi lebih lanjut tentang
objek trait, lihat bagian [“Menggunakan Objek Trait yang Memungkinkan Nilai dari
Berbagai Tipe”][using-trait-objects-that-allow-for-values-of-different-types]<!--
ignore --> di Bab 17.

Selanjutnya, mari kita lihat makro!

[advanced-traits]: ch19-03-advanced-traits.html#trait-lanjutan
[enum-values]: ch06-01-defining-an-enum.html#nilai-enum
[using-trait-objects-that-allow-for-values-of-different-types]: ch17-02-trait-objects.html#menggunakan-objek-trait-yang-memungkinkan-nilai-dari-berbagai-tipe
