## Memperlakukan Smart Pointer Seperti Reference Biasa dengan Trait `Deref`

Mengimplementasikan trait `Deref` memungkinkan Anda menyesuaikan perilaku
_operator dereference_ `*` (jangan tertukar dengan operator perkalian atau
glob). Dengan mengimplementasikan `Deref` sedemikian rupa sehingga smart
pointer dapat diperlakukan seperti reference biasa, Anda dapat menulis kode
yang beroperasi pada reference dan menggunakan kode tersebut dengan smart
pointer juga.

Pertama-tama mari kita lihat bagaimana operator dereference bekerja dengan
reference biasa. Kemudian kita akan mencoba mendefinisikan tipe khusus yang
berperilaku seperti `Box<T>`, dan melihat mengapa operator dereference tidak
bekerja seperti reference pada tipe yang baru kita definisikan tersebut. Kita
akan mengeksplorasi bagaimana mengimplementasikan trait `Deref` memungkinkan
smart pointer bekerja dengan cara yang mirip dengan reference. Kemudian kita
akan melihat fitur _deref coercion_ dari Rust dan bagaimana fitur ini
memungkinkan kita bekerja dengan reference maupun smart pointer.

> Catatan: ada satu perbedaan besar antara tipe `MyBox<T>` yang akan kita
> bangun dengan `Box<T>` yang asli: versi kita tidak akan menyimpan datanya di
> heap. Kita memfokuskan contoh ini pada `Deref`, jadi di mana data sebenarnya
> disimpan tidak sepenting perilaku yang menyerupai pointer.

<!-- Old link, do not remove -->

<a id="following-the-pointer-to-the-value-with-the-dereference-operator"></a>

### Mengikuti Pointer ke Nilainya

Reference biasa adalah sejenis pointer, dan salah satu cara membayangkan
pointer adalah sebagai panah menuju nilai yang disimpan di tempat lain. Dalam
Daftar 15-6, kita membuat reference ke nilai `i32` lalu menggunakan operator
dereference untuk mengikuti reference tersebut ke nilainya:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-06/src/main.rs}}
```

<span class="caption">Daftar 15-6: Menggunakan operator dereference untuk
mengikuti reference ke nilai `i32`</span>

Variabel `x` menampung nilai `i32` yaitu `5`. Kita menyetel `y` sama dengan
reference ke `x`. Kita dapat menegaskan (_assert_) bahwa `x` sama dengan `5`.
Namun, jika kita ingin membuat asersi tentang nilai di dalam `y`, kita harus
menggunakan `*y` untuk mengikuti reference ke nilai yang ditunjuknya (karenanya
disebut _dereference_) agar kompiler dapat membandingkan nilai yang sebenarnya.
Setelah kita melakukan dereference pada `y`, kita memiliki akses ke nilai
integer yang ditunjuk `y` yang dapat kita bandingkan dengan `5`.

Jika kita mencoba menulis `assert_eq!(5, y);` sebagai gantinya, kita akan
mendapatkan error kompilasi berikut:

```console
{{#include ../../listings/ch15-smart-pointers/output-only-01-comparing-to-reference/output.txt}}
```

Membandingkan sebuah angka dan reference ke sebuah angka tidak diizinkan
karena keduanya adalah tipe yang berbeda. Kita harus menggunakan operator
dereference untuk mengikuti reference ke nilai yang ditunjuknya.

### Menggunakan `Box<T>` Seperti Reference

Kita dapat menulis ulang kode di Daftar 15-6 untuk menggunakan `Box<T>`
alih-alih reference; operator dereference yang digunakan pada `Box<T>` di
Daftar 15-7 berfungsi dengan cara yang sama seperti operator dereference yang
digunakan pada reference di Daftar 15-6:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-07/src/main.rs}}
```

<span class="caption">Daftar 15-7: Menggunakan operator dereference pada
`Box<i32>`</span>

Perbedaan utama antara Daftar 15-7 dan Daftar 15-6 adalah bahwa di sini kita
menyetel `y` menjadi instance dari `Box<T>` yang menunjuk ke salinan nilai `x`
alih-alih reference yang menunjuk ke nilai `x`. Pada asersi terakhir, kita
dapat menggunakan operator dereference untuk mengikuti pointer dari `Box<T>`
dengan cara yang sama seperti ketika `y` adalah sebuah reference. Selanjutnya,
kita akan mengeksplorasi apa yang istimewa tentang `Box<T>` sehingga
memungkinkan kita menggunakan operator dereference dengan mendefinisikan tipe
kita sendiri.

### Mendefinisikan Smart Pointer Kita Sendiri

Mari kita bangun smart pointer yang mirip dengan tipe `Box<T>` yang disediakan
oleh pustaka standar untuk merasakan bagaimana smart pointer berperilaku berbeda
dari reference secara default. Lalu kita akan melihat cara menambahkan
kemampuan untuk menggunakan operator dereference.

Tipe `Box<T>` pada akhirnya didefinisikan sebagai tuple struct dengan satu
elemen, jadi Daftar 15-8 mendefinisikan tipe `MyBox<T>` dengan cara yang sama.
Kita juga akan mendefinisikan fungsi `new` agar sesuai dengan fungsi `new` yang
didefinisikan pada `Box<T>`.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-08/src/main.rs:here}}
```

<span class="caption">Daftar 15-8: Mendefinisikan tipe `MyBox<T>`</span>

Kita mendefinisikan struct bernama `MyBox` dan mendeklarasikan parameter
generik `T`, karena kita ingin tipe kita dapat menampung nilai dari tipe apa
pun. Tipe `MyBox` adalah tuple struct dengan satu elemen bertipe `T`. Fungsi
`MyBox::new` menerima satu parameter bertipe `T` dan mengembalikan instance
`MyBox` yang menampung nilai yang diteruskan.

Mari kita coba menambahkan fungsi `main` di Daftar 15-7 ke Daftar 15-8 dan
mengubahnya agar menggunakan tipe `MyBox<T>` yang telah kita definisikan
alih-alih `Box<T>`. Kode di Daftar 15-9 tidak akan terkompilasi karena Rust
tidak tahu cara melakukan dereference pada `MyBox`.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-09/src/main.rs:here}}
```

<span class="caption">Daftar 15-9: Mencoba menggunakan `MyBox<T>` dengan cara
yang sama seperti kita menggunakan reference dan `Box<T>`</span>

Berikut adalah error kompilasi yang dihasilkan:

```console
{{#include ../../listings/ch15-smart-pointers/listing-15-09/output.txt}}
```

Tipe `MyBox<T>` kita tidak dapat di-dereference karena kita belum
mengimplementasikan kemampuan tersebut pada tipe kita. Untuk mengaktifkan
dereferencing dengan operator `*`, kita mengimplementasikan trait `Deref`.

### Memperlakukan Tipe Seperti Reference dengan Mengimplementasikan Trait `Deref`

Seperti yang dibahas di bagian [“Mengimplementasikan Trait pada suatu
Tipe”][impl-trait]<!-- ignore --> pada Bab 10, untuk mengimplementasikan suatu
trait, kita perlu menyediakan implementasi untuk method yang diwajibkan oleh
trait tersebut. Trait `Deref`, yang disediakan oleh pustaka standar,
mengharuskan kita mengimplementasikan satu method bernama `deref` yang meminjam
`self` dan mengembalikan reference ke data di dalamnya. Daftar 15-10 berisi
implementasi `Deref` untuk ditambahkan ke definisi `MyBox`:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-10/src/main.rs:here}}
```

<span class="caption">Daftar 15-10: Mengimplementasikan `Deref` pada
`MyBox<T>`</span>

Sintaks `type Target = T;` mendefinisikan _associated type_ untuk digunakan oleh
trait `Deref`. Associated type adalah cara yang sedikit berbeda dalam
mendeklarasikan parameter generik, tetapi Anda tidak perlu mengkhawatirkannya
untuk saat ini; kami akan membahasnya lebih rinci di Bab 19.

Kita mengisi badan method `deref` dengan `&self.0` sehingga `deref`
mengembalikan reference ke nilai yang ingin kita akses dengan operator `*`;
ingat kembali dari bagian [“Menggunakan Tuple Struct tanpa Field Bernama untuk
Membuat Tipe Berbeda”][tuple-structs]<!-- ignore --> pada Bab 5 bahwa `.0`
mengakses nilai pertama dalam tuple struct. Fungsi `main` di Daftar 15-9 yang
memanggil `*` pada nilai `MyBox<T>` sekarang dapat dikompilasi, dan asersinya
lolos!

Tanpa trait `Deref`, kompiler hanya dapat melakukan dereference pada reference
`&`. Method `deref` memberi kompiler kemampuan untuk mengambil nilai dari tipe
apa pun yang mengimplementasikan `Deref` dan memanggil method `deref` untuk
mendapatkan reference `&` yang diketahuinya cara melakukan dereference-nya.

Ketika kita menuliskan `*y` di Daftar 15-9, di balik layar Rust sebenarnya
menjalankan kode ini:

```rust,ignore
*(y.deref())
```

Rust mengganti operator `*` dengan pemanggilan ke method `deref` lalu
dereference biasa sehingga kita tidak perlu memikirkan apakah kita perlu
memanggil method `deref` atau tidak. Fitur Rust ini memungkinkan kita menulis
kode yang berfungsi secara identik baik saat kita memiliki reference biasa
maupun tipe yang mengimplementasikan `Deref`.

Alasan method `deref` mengembalikan reference ke suatu nilai, dan mengapa
dereference biasa di luar tanda kurung pada `*(y.deref())` tetap diperlukan,
berkaitan dengan sistem ownership. Jika method `deref` mengembalikan nilainya
secara langsung alih-alih reference ke nilai tersebut, nilai itu akan dipindahkan
(_moved_) keluar dari `self`. Kita tidak ingin mengambil ownership atas nilai
internal di dalam `MyBox<T>` dalam kasus ini atau dalam sebagian besar kasus di
mana kita menggunakan operator dereference.

Perhatikan bahwa operator `*` diganti dengan satu kali pemanggilan ke method
`deref` lalu satu kali pemanggilan ke operator `*`, setiap kali kita menggunakan
`*` dalam kode kita. Karena substitusi operator `*` tidak melakukan rekursi
tanpa batas, kita berakhir dengan data bertipe `i32`, yang cocok dengan `5`
dalam `assert_eq!` di Daftar 15-9.

### Deref Coercion Implisit dengan Fungsi dan Method

_Deref coercion_ mengonversi reference ke tipe yang mengimplementasikan trait
`Deref` menjadi reference ke tipe lain. Sebagai contoh, deref coercion dapat
mengonversi `&String` menjadi `&str` karena `String` mengimplementasikan trait
`Deref` sedemikian rupa sehingga mengembalikan `&str`. Deref coercion adalah
kemudahan yang dilakukan Rust pada argumen untuk fungsi dan method, dan hanya
bekerja pada tipe yang mengimplementasikan trait `Deref`. Hal ini terjadi
secara otomatis ketika kita meneruskan reference ke nilai tipe tertentu sebagai
argumen ke fungsi atau method yang tidak cocok dengan tipe parameter dalam
definisi fungsi atau method tersebut. Serangkaian pemanggilan ke method `deref`
mengonversi tipe yang kita berikan menjadi tipe yang dibutuhkan oleh parameter.

Deref coercion ditambahkan ke Rust agar pemrogram yang menulis pemanggilan
fungsi dan method tidak perlu menambahkan terlalu banyak reference dan
dereference eksplisit dengan `&` dan `*`. Fitur deref coercion juga
memungkinkan kita menulis lebih banyak kode yang dapat bekerja baik untuk
reference maupun smart pointer.

Untuk melihat deref coercion beraksi, mari kita gunakan tipe `MyBox<T>` yang
kita definisikan di Daftar 15-8 serta implementasi `Deref` yang kita tambahkan
di Daftar 15-10. Daftar 15-11 menunjukkan definisi sebuah fungsi yang memiliki
parameter string slice:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-11/src/main.rs:here}}
```

<span class="caption">Daftar 15-11: Fungsi `hello` yang memiliki parameter
`name` bertipe `&str`</span>

Kita dapat memanggil fungsi `hello` dengan string slice sebagai argumen,
seperti `hello("Rust");` misalnya. Deref coercion memungkinkan kita memanggil
`hello` dengan reference ke nilai bertipe `MyBox<String>`, seperti yang
ditunjukkan pada Daftar 15-12:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-12/src/main.rs:here}}
```

<span class="caption">Daftar 15-12: Memanggil `hello` dengan reference ke nilai
`MyBox<String>`, yang berhasil karena deref coercion</span>

Di sini kita memanggil fungsi `hello` dengan argumen `&m`, yang merupakan
reference ke nilai `MyBox<String>`. Karena kita mengimplementasikan trait
`Deref` pada `MyBox<T>` di Daftar 15-10, Rust dapat mengubah `&MyBox<String>`
menjadi `&String` dengan memanggil `deref`. Pustaka standar menyediakan
implementasi `Deref` pada `String` yang mengembalikan string slice, dan ini
ada di dokumentasi API untuk `Deref`. Rust memanggil `deref` lagi untuk
mengubah `&String` menjadi `&str`, yang cocok dengan definisi fungsi `hello`.

Jika Rust tidak mengimplementasikan deref coercion, kita harus menulis kode di
Daftar 15-13 alih-alih kode di Daftar 15-12 untuk memanggil `hello` dengan nilai
bertipe `&MyBox<String>`.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-13/src/main.rs:here}}
```

<span class="caption">Daftar 15-13: Kode yang harus kita tulis jika Rust tidak
memiliki deref coercion</span>

Bagian `(*m)` melakukan dereference pada `MyBox<String>` menjadi `String`.
Kemudian `&` dan `[..]` mengambil string slice dari `String` yang sama dengan
keseluruhan string agar cocok dengan signature `hello`. Kode tanpa deref
coercion ini lebih sulit dibaca, ditulis, dan dipahami karena semua simbol yang
terlibat. Deref coercion memungkinkan Rust menangani konversi ini untuk kita
secara otomatis.

Ketika trait `Deref` didefinisikan untuk tipe-tipe yang terlibat, Rust akan
menganalisis tipe-tipe tersebut dan menggunakan `Deref::deref` sebanyak yang
diperlukan untuk mendapatkan reference yang cocok dengan tipe parameter. Berapa
kali `Deref::deref` perlu disisipkan diselesaikan pada waktu kompilasi, sehingga
tidak ada penalti runtime untuk memanfaatkan deref coercion!

### Bagaimana Deref Coercion Berinteraksi dengan Mutabilitas

Serupa dengan cara Anda menggunakan trait `Deref` untuk menimpa (_override_)
operator `*` pada reference immutable, Anda dapat menggunakan trait `DerefMut`
untuk menimpa operator `*` pada reference mutable.

Rust melakukan deref coercion ketika menemukan tipe dan implementasi trait
dalam tiga kasus:

- Dari `&T` ke `&U` ketika `T: Deref<Target=U>`
- Dari `&mut T` ke `&mut U` ketika `T: DerefMut<Target=U>`
- Dari `&mut T` ke `&U` ketika `T: Deref<Target=U>`

Dua kasus pertama sama satu sama lain kecuali bahwa kasus kedua
mengimplementasikan mutabilitas. Kasus pertama menyatakan bahwa jika Anda
memiliki `&T`, dan `T` mengimplementasikan `Deref` ke suatu tipe `U`, Anda
bisa mendapatkan `&U` secara transparan. Kasus kedua menyatakan bahwa deref
coercion yang sama terjadi untuk reference mutable.

Kasus ketiga lebih rumit: Rust juga akan memaksa (_coerce_) reference mutable
menjadi reference immutable. Namun kebalikannya _tidak_ mungkin: reference
immutable tidak akan pernah berubah menjadi reference mutable. Karena aturan
borrowing, jika Anda memiliki reference mutable, reference mutable tersebut
harus menjadi satu-satunya reference ke data tersebut (jika tidak, program
tidak akan terkompilasi). Mengonversi satu reference mutable menjadi satu
reference immutable tidak akan pernah melanggar aturan borrowing. Mengonversi
reference immutable menjadi reference mutable akan mensyaratkan bahwa reference
immutable awal tersebut adalah satu-satunya reference immutable ke data itu,
tetapi aturan borrowing tidak menjamin hal tersebut. Oleh karena itu, Rust
tidak dapat membuat asumsi bahwa mengonversi reference immutable menjadi
reference mutable adalah hal yang mungkin dilakukan.

[impl-trait]: ch10-02-traits.html#mengimplementasikan-trait-pada-suatu-tipe
[tuple-structs]: ch05-01-defining-structs.html#menggunakan-tuple-struct-tanpa-field-bernama-untuk-membuat-tipe-berbeda
