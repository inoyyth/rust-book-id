## Sintaks Method

_Method_ mirip dengan fungsi: kita mendeklarasikannya dengan kata kunci `fn` dan
sebuah nama, method dapat memiliki parameter dan nilai kembalian, serta berisi
kode yang dijalankan saat method tersebut dipanggil dari tempat lain. Berbeda
dengan fungsi, method didefinisikan dalam konteks sebuah struct (atau enum atau
objek trait, yang kita bahas di [Bab 6][enums]<!-- ignore --> dan [Bab
17][trait-objects]<!-- ignore -->, secara berturut-turut), dan parameter
pertamanya selalu `self`, yang merepresentasikan instance dari struct tempat
method tersebut dipanggil.

### Mendefinisikan Method

Mari kita ubah fungsi `area` yang memiliki instance `Rectangle` sebagai
parameter dan sebagai gantinya membuat method `area` yang didefinisikan pada
struct `Rectangle`, seperti yang ditunjukkan pada Daftar 5-13.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-13/src/main.rs}}
```

<span class="caption">Daftar 5-13: Mendefinisikan method `area` pada struct
`Rectangle`</span>

Untuk mendefinisikan fungsi dalam konteks `Rectangle`, kita memulai blok `impl`
(implementasi) untuk `Rectangle`. Segala sesuatu di dalam blok `impl` ini akan
diasosiasikan dengan tipe `Rectangle`. Kemudian kita memindahkan fungsi `area`
ke dalam tanda kurung kurawal `impl` dan mengubah parameter pertama (dan dalam
kasus ini, satu-satunya) menjadi `self` di dalam signature dan di mana pun di
dalam tubuhnya. Di dalam `main`, tempat kita memanggil fungsi `area` dan
meneruskan `rect1` sebagai argumen, kita dapat menggunakan _sintaks method_
untuk memanggil method `area` pada instance `Rectangle` kita. Sintaks method
diletakkan setelah sebuah instance: kita menambahkan titik diikuti nama method,
tanda kurung, dan argumen apa pun.

Pada signature untuk `area`, kita menggunakan `&self` alih-alih `rectangle:
&Rectangle`. `&self` sebenarnya adalah singkatan untuk `self: &Self`. Di dalam
blok `impl`, tipe `Self` adalah alias untuk tipe yang menjadi tujuan blok
`impl` tersebut. Method harus memiliki parameter bernama `self` bertipe `Self`
untuk parameter pertamanya, sehingga Rust mengizinkan Anda menyingkatnya hanya
dengan nama `self` pada posisi parameter pertama. Perhatikan bahwa kita tetap
perlu menggunakan `&` di depan singkatan `self` untuk menunjukkan bahwa method
ini meminjam instance `Self`, sama seperti yang kita lakukan pada `rectangle:
&Rectangle`. Method dapat mengambil ownership dari `self`, meminjam `self`
secara tidak dapat diubah (_immutable_), seperti yang telah kita lakukan di
sini, atau meminjam `self` secara dapat diubah (_mutable_), sama seperti
parameter lainnya.

Kita memilih `&self` di sini karena alasan yang sama dengan mengapa kita
menggunakan `&Rectangle` pada versi fungsi: kita tidak ingin mengambil
ownership, dan kita hanya ingin membaca data di dalam struct, bukan menulis ke
dalamnya. Jika kita ingin mengubah instance tempat kita memanggil method sebagai
bagian dari apa yang dilakukan method tersebut, kita akan menggunakan `&mut
self` sebagai parameter pertama. Memiliki method yang mengambil ownership dari
instance dengan hanya menggunakan `self` sebagai parameter pertama jarang
terjadi; teknik ini biasanya digunakan ketika method mengubah `self` menjadi
sesuatu yang lain dan Anda ingin mencegah pemanggil menggunakan instance asli
setelah transformasi tersebut.

Alasan utama penggunaan method alih-alih fungsi, selain menyediakan sintaks
method dan tidak perlu mengulang tipe `self` di setiap signature method, adalah
untuk pengorganisasian. Kita telah meletakkan semua hal yang dapat kita lakukan
dengan sebuah instance dari suatu tipe dalam satu blok `impl` alih-alih membuat
pengguna kode kita di masa depan mencari kemampuan `Rectangle` di berbagai
tempat di pustaka yang kita sediakan.

Perhatikan bahwa kita dapat memilih untuk memberi method nama yang sama dengan
salah satu field struct. Sebagai contoh, kita dapat mendefinisikan method pada
`Rectangle` yang juga bernama `width`:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/no-listing-06-method-field-interaction/src/main.rs:here}}
```

Di sini, kita memilih untuk membuat method `width` mengembalikan `true` jika
nilai pada field `width` milik instance lebih besar dari `0` dan `false` jika
nilainya `0`: kita dapat menggunakan sebuah field di dalam method dengan nama
yang sama untuk tujuan apa pun. Di dalam `main`, ketika kita mengikuti
`rect1.width` dengan tanda kurung, Rust tahu bahwa yang kita maksud adalah
method `width`. Ketika kita tidak menggunakan tanda kurung, Rust tahu bahwa
yang kita maksud adalah field `width`.

Sering kali, meski tidak selalu, ketika kita memberi method nama yang sama
dengan sebuah field, kita hanya ingin method tersebut mengembalikan nilai di
dalam field dan tidak melakukan hal lain. Method seperti ini disebut _getter_,
dan Rust tidak mengimplementasikannya secara otomatis untuk field struct
seperti yang dilakukan beberapa bahasa lain. Getter berguna karena Anda dapat
membuat field menjadi privat tetapi method-nya publik, sehingga memungkinkan
akses baca-saja (_read-only_) ke field tersebut sebagai bagian dari API publik
tipe tersebut. Kita akan membahas apa itu publik dan privat serta cara
menetapkan sebuah field atau method sebagai publik atau privat di [Bab
7][public]<!-- ignore -->.

> ### Di Mana Operator `->`?
>
> Di C dan C++, dua operator berbeda digunakan untuk memanggil method: Anda
> menggunakan `.` jika memanggil method pada objek secara langsung dan `->` jika
> memanggil method pada pointer ke objek dan perlu melakukan dereference
> pointer tersebut terlebih dahulu. Dengan kata lain, jika `object` adalah
> sebuah pointer, `object->something()` mirip dengan `(*object).something()`.
>
> Rust tidak memiliki padanan untuk operator `->`; sebagai gantinya, Rust
> memiliki fitur yang disebut _automatic referencing and dereferencing_.
> Memanggil method adalah salah satu dari sedikit tempat di Rust yang memiliki
> perilaku ini.
>
> Begini cara kerjanya: saat Anda memanggil method dengan `object.something()`,
> Rust secara otomatis menambahkan `&`, `&mut`, atau `*` sehingga `object` sesuai
> dengan signature method. Dengan kata lain, hal-hal berikut adalah sama:
>
> <!-- CAN'T EXTRACT SEE BUG https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust
> # #[derive(Debug,Copy,Clone)]
> # struct Point {
> #     x: f64,
> #     y: f64,
> # }
> #
> # impl Point {
> #    fn distance(&self, other: &Point) -> f64 {
> #        let x_squared = f64::powi(other.x - self.x, 2);
> #        let y_squared = f64::powi(other.y - self.y, 2);
> #
> #        f64::sqrt(x_squared + y_squared)
> #    }
> # }
> # let p1 = Point { x: 0.0, y: 0.0 };
> # let p2 = Point { x: 5.0, y: 6.5 };
> p1.distance(&p2);
> (&p1).distance(&p2);
> ```
>
> Yang pertama terlihat jauh lebih rapi. Perilaku automatic referencing ini
> bekerja karena method memiliki penerima (_receiver_) yang jelas—yaitu tipe
> `self`. Dengan mengetahui penerima dan nama sebuah method, Rust dapat
> menentukan secara pasti apakah method tersebut membaca (`&self`), mengubah
> (`&mut self`), atau mengonsumsi (`self`). Fakta bahwa Rust membuat
> peminjaman menjadi implisit bagi penerima method merupakan bagian besar dalam
> menjadikan ownership terasa ergonomis dalam praktiknya.

### Method dengan Lebih Banyak Parameter

Mari kita berlatih menggunakan method dengan mengimplementasikan method kedua
pada struct `Rectangle`. Kali ini kita ingin sebuah instance `Rectangle`
menerima instance `Rectangle` lain dan mengembalikan `true` jika `Rectangle`
kedua dapat muat sepenuhnya di dalam `self` (`Rectangle` pertama); jika tidak,
method harus mengembalikan `false`. Artinya, setelah kita mendefinisikan method
`can_hold`, kita ingin dapat menulis program yang ditunjukkan pada Daftar 5-14.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-14/src/main.rs}}
```

<span class="caption">Daftar 5-14: Menggunakan method `can_hold` yang belum
ditulis</span>

Keluaran yang diharapkan akan terlihat seperti berikut karena kedua dimensi
`rect2` lebih kecil daripada dimensi `rect1`, sedangkan `rect3` lebih lebar
daripada `rect1`:

```text
Can rect1 hold rect2? true
Can rect1 hold rect3? false
```

Kita tahu kita ingin mendefinisikan sebuah method, jadi method tersebut akan
berada di dalam blok `impl Rectangle`. Nama method tersebut adalah `can_hold`,
dan akan menerima pinjaman tidak dapat diubah (_immutable borrow_) dari
`Rectangle` lain sebagai parameter. Kita dapat mengetahui tipe parameternya
dengan melihat kode yang memanggil method tersebut: `rect1.can_hold(&rect2)`
meneruskan `&rect2`, yang merupakan pinjaman tidak dapat diubah ke `rect2`,
sebuah instance `Rectangle`. Ini masuk akal karena kita hanya perlu membaca
`rect2` (alih-alih menulis, yang berarti kita memerlukan pinjaman dapat diubah),
dan kita ingin `main` mempertahankan ownership `rect2` sehingga kita dapat
menggunakannya lagi setelah memanggil method `can_hold`. Nilai kembalian dari
`can_hold` akan berupa Boolean, dan implementasinya akan memeriksa apakah lebar
dan tinggi `self` masing-masing lebih besar daripada lebar dan tinggi
`Rectangle` lainnya. Mari kita tambahkan method `can_hold` yang baru ke blok
`impl` dari Daftar 5-13, seperti yang ditunjukkan pada Daftar 5-15.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-15/src/main.rs:here}}
```

<span class="caption">Daftar 5-15: Mengimplementasikan method `can_hold` pada
`Rectangle` yang menerima instance `Rectangle` lain sebagai parameter</span>

Saat kita menjalankan kode ini dengan fungsi `main` pada Daftar 5-14, kita akan
mendapatkan keluaran yang kita inginkan. Method dapat menerima beberapa
parameter yang kita tambahkan ke signature setelah parameter `self`, dan
parameter-parameter tersebut bekerja persis seperti parameter pada fungsi.

### Fungsi Terkait

Semua fungsi yang didefinisikan di dalam blok `impl` disebut _associated
functions_ karena fungsi-fungsi tersebut terkait dengan tipe yang disebutkan
setelah `impl`. Kita dapat mendefinisikan associated function yang tidak
memiliki `self` sebagai parameter pertamanya (dan dengan demikian bukan
merupakan method) karena fungsi tersebut tidak memerlukan instance dari tipe
untuk bekerja. Kita sudah pernah menggunakan satu fungsi seperti ini: fungsi
`String::from` yang didefinisikan pada tipe `String`.

Associated function yang bukan merupakan method sering digunakan untuk
konstruktor yang akan mengembalikan instance baru dari struct tersebut.
Fungsi-fungsi ini sering dinamai `new`, tetapi `new` bukanlah nama khusus dan
tidak dibangun ke dalam bahasa Rust. Sebagai contoh, kita dapat memilih untuk
menyediakan associated function bernama `square` yang memiliki satu parameter
dimensi dan menggunakannya sebagai lebar sekaligus tinggi, sehingga lebih mudah
untuk membuat `Rectangle` berbentuk persegi daripada harus menentukan nilai
yang sama dua kali:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/no-listing-03-associated-functions/src/main.rs:here}}
```

Kata kunci `Self` pada tipe kembalian dan di dalam tubuh fungsi merupakan alias
untuk tipe yang muncul setelah kata kunci `impl`, yang dalam kasus ini adalah
`Rectangle`.

Untuk memanggil associated function ini, kita menggunakan sintaks `::` bersama
nama struct; `let sq = Rectangle::square(3);` adalah contohnya. Fungsi ini
berada dalam namespace struct: sintaks `::` digunakan baik untuk associated
function maupun namespace yang dibuat oleh modul. Kita akan membahas modul di
[Bab 7][modules]<!-- ignore -->.

### Beberapa Blok `impl`

Setiap struct diizinkan memiliki beberapa blok `impl`. Sebagai contoh, Daftar
5-15 setara dengan kode yang ditunjukkan pada Daftar 5-16, yang menempatkan
setiap method di dalam blok `impl`-nya sendiri.

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-16/src/main.rs:here}}
```

<span class="caption">Daftar 5-16: Menulis ulang Daftar 5-15 menggunakan
beberapa blok `impl`</span>

Tidak ada alasan untuk memisahkan method-method ini ke dalam beberapa blok
`impl` di sini, tetapi ini adalah sintaks yang valid. Kita akan melihat kasus
di mana beberapa blok `impl` berguna di Bab 10, ketika kita membahas tipe
generik dan trait.

## Ringkasan

Struct memungkinkan Anda membuat tipe kustom yang bermakna bagi domain Anda.
Dengan menggunakan struct, Anda dapat menjaga bagian-bagian data yang terkait
tetap terhubung satu sama lain dan menamai setiap bagian agar kode Anda menjadi
jelas. Di dalam blok `impl`, Anda dapat mendefinisikan fungsi yang terkait
dengan tipe Anda, dan method adalah sejenis fungsi terkait yang memungkinkan
Anda menentukan perilaku yang dimiliki oleh instance struct Anda.

Namun struct bukanlah satu-satunya cara Anda dapat membuat tipe kustom: mari
kita beralih ke fitur enum di Rust untuk menambahkan satu alat lagi ke kotak
perkakas Anda.

[enums]: ch06-00-enums.html
[trait-objects]: ch17-02-trait-objects.md
[public]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#mengekspos-jalur-dengan-kata-kunci-pub
[modules]: ch07-02-defining-modules-to-control-scope-and-privacy.html
