## Mendefinisikan dan Instansiasi Struct

Struct mirip dengan tuple, yang dibahas di bagian [“Tipe Tuple”][tuples]<!--
ignore -->, karena keduanya menyimpan beberapa nilai terkait. Seperti tuple,
bagian-bagian dalam struct dapat memiliki tipe yang berbeda. Berbeda dengan
tuple, dalam sebuah struct Anda memberi nama pada setiap bagian data sehingga
jelas apa arti nilai-nilai tersebut. Penambahan nama-nama ini berarti struct
lebih fleksibel daripada tuple: Anda tidak harus bergantung pada urutan data
untuk menentukan atau mengakses nilai dari suatu instance.

Untuk mendefinisikan sebuah struct, kita menuliskan kata kunci `struct` dan
memberi nama keseluruhan struct tersebut. Nama struct harus menggambarkan makna
dari bagian-bagian data yang dikelompokkan bersama. Kemudian, di dalam tanda
kurung kurawal, kita mendefinisikan nama dan tipe dari bagian-bagian data
tersebut, yang kita sebut _field_. Sebagai contoh, Daftar 5-1 menunjukkan
sebuah struct yang menyimpan informasi tentang akun pengguna.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-01/src/main.rs:here}}
```

<span class="caption">Daftar 5-1: Definisi struct `User`</span>

Untuk menggunakan struct setelah kita mendefinisikannya, kita membuat sebuah
_instance_ dari struct tersebut dengan menentukan nilai konkret untuk
masing-masing field. Kita membuat instance dengan menuliskan nama struct lalu
menambahkan tanda kurung kurawal yang berisi pasangan _key: value_, dengan key
berupa nama field dan value berupa data yang ingin kita simpan dalam field
tersebut. Kita tidak harus menentukan field dalam urutan yang sama seperti
saat mendeklarasikannya di struct. Dengan kata lain, definisi struct seperti
templat umum untuk tipe tersebut, dan instance mengisi templat itu dengan data
tertentu untuk membuat nilai dari tipe tersebut. Sebagai contoh, kita dapat
mendeklarasikan pengguna tertentu seperti yang ditunjukkan pada Daftar 5-2.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-02/src/main.rs:here}}
```

<span class="caption">Daftar 5-2: Membuat instance dari struct `User`</span>

Untuk mendapatkan nilai tertentu dari sebuah struct, kita menggunakan notasi
titik. Misalnya, untuk mengakses alamat email pengguna ini, kita menggunakan
`user1.email`. Jika instance tersebut dapat diubah (_mutable_), kita dapat
mengubah nilainya dengan menggunakan notasi titik dan melakukan assignment ke
field tertentu. Daftar 5-3 menunjukkan cara mengubah nilai pada field `email`
dari sebuah instance `User` yang dapat diubah.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-03/src/main.rs:here}}
```

<span class="caption">Daftar 5-3: Mengubah nilai pada field `email` dari sebuah
instance `User`</span>

Perhatikan bahwa seluruh instance harus dapat diubah (_mutable_); Rust tidak
mengizinkan kita menandai hanya field tertentu saja sebagai dapat diubah.
Seperti halnya ekspresi lainnya, kita dapat membangun instance baru dari struct
sebagai ekspresi terakhir di dalam tubuh fungsi untuk mengembalikan instance
baru tersebut secara implisit.

Daftar 5-4 menunjukkan fungsi `build_user` yang mengembalikan instance `User`
dengan email dan username yang diberikan. Field `active` mendapatkan nilai
`true`, dan `sign_in_count` mendapatkan nilai `1`.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-04/src/main.rs:here}}
```

<span class="caption">Daftar 5-4: Fungsi `build_user` yang menerima email dan
username lalu mengembalikan instance `User`</span>

Masuk akal jika kita memberi nama parameter fungsi dengan nama yang sama persis
dengan nama field struct, tetapi harus mengulang nama field dan variabel
`email` serta `username` terasa sedikit melelahkan. Jika struct memiliki lebih
banyak field, mengulang setiap nama akan menjadi semakin menjengkelkan.
Untungnya, ada cara singkat yang praktis!

<!-- Old heading. Do not remove or links may break. -->

<a id="using-the-field-init-shorthand-when-variables-and-fields-have-the-same-name"></a>

### Menggunakan Field Init Shorthand

Karena nama parameter dan nama field struct sama persis pada Daftar 5-4, kita
dapat menggunakan sintaks _field init shorthand_ untuk menulis ulang
`build_user` sehingga berperilaku sama persis tetapi tanpa pengulangan
`username` dan `email`, seperti yang ditunjukkan pada Daftar 5-5.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-05/src/main.rs:here}}
```

<span class="caption">Daftar 5-5: Fungsi `build_user` yang menggunakan field
init shorthand karena parameter `username` dan `email` memiliki nama yang sama
dengan field struct</span>

Di sini, kita membuat instance baru dari struct `User`, yang memiliki field
bernama `email`. Kita ingin mengatur nilai field `email` ke nilai yang ada di
dalam parameter `email` milik fungsi `build_user`. Karena field `email` dan
parameter `email` memiliki nama yang sama, kita cukup menulis `email` alih-alih
`email: email`.

### Membuat Instance dari Instance Lain dengan Sintaks Struct Update

Sering kali berguna untuk membuat instance baru dari sebuah struct yang
menyertakan sebagian besar nilai dari instance lain, tetapi mengubah sebagian di
antaranya. Anda dapat melakukan ini menggunakan _struct update syntax_.

Pertama, pada Daftar 5-6 kita menunjukkan cara membuat instance `User` baru di
`user2` secara biasa, tanpa sintaks update. Kita menetapkan nilai baru untuk
`email`, tetapi selain itu menggunakan nilai yang sama dari `user1` yang kita
buat pada Daftar 5-2.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-06/src/main.rs:here}}
```

<span class="caption">Daftar 5-6: Membuat instance `User` baru menggunakan
salah satu nilai dari `user1`</span>

Menggunakan struct update syntax, kita dapat mencapai efek yang sama dengan kode
yang lebih sedikit, seperti yang ditunjukkan pada Daftar 5-7. Sintaks `..`
menentukan bahwa field-field tersisa yang tidak ditetapkan secara eksplisit
harus memiliki nilai yang sama dengan field-field pada instance yang diberikan.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-07/src/main.rs:here}}
```

<span class="caption">Daftar 5-7: Menggunakan struct update syntax untuk
menetapkan nilai `email` baru bagi sebuah instance `User`, tetapi menggunakan
sisa nilai lainnya dari `user1`</span>

Kode pada Daftar 5-7 juga membuat sebuah instance di `user2` yang memiliki
nilai berbeda untuk `email`, tetapi memiliki nilai yang sama untuk field
`username`, `active`, dan `sign_in_count` dari `user1`. `..user1` harus
diletakkan paling akhir untuk menentukan bahwa field apa pun yang tersisa harus
mengambil nilainya dari field yang sesuai di `user1`, tetapi kita dapat memilih
untuk menetapkan nilai bagi sebanyak mungkin field yang kita inginkan dalam
urutan apa pun, terlepas dari urutan field dalam definisi struct.

Perhatikan bahwa struct update syntax menggunakan `=` seperti sebuah assignment;
hal ini karena sintaks tersebut memindahkan (_move_) data, sama seperti yang
kita lihat di bagian [“Variabel dan Data Berinteraksi dengan
Move”][move]<!-- ignore -->. Dalam contoh ini, kita tidak dapat lagi
menggunakan `user1` secara keseluruhan setelah membuat `user2` karena `String`
di dalam field `username` milik `user1` telah dipindahkan ke `user2`. Jika kita
memberikan nilai `String` baru kepada `user2` untuk `email` maupun `username`,
dan dengan demikian hanya menggunakan nilai `active` dan `sign_in_count` dari
`user1`, maka `user1` masih tetap valid setelah membuat `user2`. Baik `active`
maupun `sign_in_count` merupakan tipe yang mengimplementasikan trait `Copy`,
sehingga perilaku yang telah kita bahas di bagian [“Data Khusus Stack:
Copy”][copy]<!-- ignore --> akan berlaku.

### Menggunakan Tuple Struct Tanpa Field Bernama untuk Membuat Tipe Berbeda

Rust juga mendukung struct yang terlihat mirip dengan tuple, yang disebut
_tuple structs_. Tuple struct memiliki makna tambahan yang diberikan oleh nama
struct, tetapi tidak memiliki nama yang dikaitkan dengan field-nya; melainkan
hanya memiliki tipe dari field-field tersebut. Tuple struct berguna ketika Anda
ingin memberi nama pada keseluruhan tuple dan menjadikan tuple tersebut sebagai
tipe yang berbeda dari tuple lainnya, serta ketika memberi nama pada setiap
field seperti di struct biasa akan terasa bertele-tele atau berlebihan.

Untuk mendefinisikan tuple struct, mulailah dengan kata kunci `struct` dan nama
struct diikuti oleh tipe-tipe di dalam tuple. Sebagai contoh, di sini kita
mendefinisikan dan menggunakan dua tuple struct bernama `Color` dan `Point`:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/no-listing-01-tuple-structs/src/main.rs}}
```

Perhatikan bahwa nilai `black` dan `origin` memiliki tipe yang berbeda karena
keduanya merupakan instance dari tuple struct yang berbeda. Setiap struct yang
Anda definisikan adalah tipenya sendiri, meskipun field di dalam struct
tersebut mungkin memiliki tipe yang sama. Sebagai contoh, sebuah fungsi yang
menerima parameter bertipe `Color` tidak dapat menerima `Point` sebagai argumen,
meskipun kedua tipe tersebut terdiri dari tiga nilai `i32`. Selain itu, instance
tuple struct mirip dengan tuple karena Anda dapat mendestrukturisasinya menjadi
bagian-bagian individualnya, dan Anda dapat menggunakan `.` diikuti oleh indeks
untuk mengakses nilai tertentu.

### Unit-Like Struct Tanpa Field Apa Pun

Anda juga dapat mendefinisikan struct yang tidak memiliki field sama sekali!
Ini disebut _unit-like structs_ karena berperilaku mirip dengan `()`, tipe unit
yang kita sebutkan di bagian [“Tipe Tuple”][tuples]<!-- ignore -->. Unit-like
struct dapat berguna ketika Anda perlu mengimplementasikan suatu trait pada
sebuah tipe, tetapi tidak memiliki data apa pun yang ingin Anda simpan di dalam
tipe itu sendiri. Kita akan membahas trait di Bab 10. Berikut adalah contoh
mendeklarasikan dan membuat instance unit struct bernama `AlwaysEqual`:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/no-listing-04-unit-like-structs/src/main.rs}}
```

Untuk mendefinisikan `AlwaysEqual`, kita menggunakan kata kunci `struct`, nama
yang kita inginkan, lalu titik koma. Tidak perlu tanda kurung kurawal atau
tanda kurung biasa! Kemudian kita bisa mendapatkan instance `AlwaysEqual` di
variabel `subject` dengan cara serupa: menggunakan nama yang kita definisikan,
tanpa tanda kurung kurawal atau tanda kurung biasa. Bayangkan bahwa nanti kita
akan mengimplementasikan perilaku untuk tipe ini sedemikian rupa sehingga setiap
instance `AlwaysEqual` selalu sama dengan setiap instance tipe lain mana pun,
barangkali untuk memiliki hasil yang diketahui demi keperluan pengujian. Kita
tidak memerlukan data apa pun untuk mengimplementasikan perilaku tersebut! Anda
akan melihat di Bab 10 cara mendefinisikan trait dan mengimplementasikannya pada
tipe apa pun, termasuk unit-like struct.

> ### Ownership Data Struct
>
> Dalam definisi struct `User` pada Daftar 5-1, kita menggunakan tipe `String`
> yang dimiliki (_owned_) alih-alih tipe string slice `&str`. Ini adalah
> pilihan yang disengaja karena kita ingin setiap instance struct ini memiliki
> seluruh datanya dan agar data tersebut tetap valid selama seluruh struct
> tersebut valid.
>
> Struct juga dimungkinkan untuk menyimpan reference ke data yang dimiliki oleh
> sesuatu yang lain, tetapi untuk melakukannya diperlukan penggunaan _lifetime_,
> sebuah fitur Rust yang akan kita bahas di Bab 10. Lifetime memastikan bahwa
> data yang dirujuk oleh sebuah struct tetap valid selama struct tersebut ada.
> Katakanlah Anda mencoba menyimpan reference dalam sebuah struct tanpa
> menentukan lifetime, seperti berikut ini; ini tidak akan berhasil:
>
> <span class="filename">Nama file: src/main.rs</span>
>
> <!-- CAN'T EXTRACT SEE https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust,ignore,does_not_compile
> struct User {
>     active: bool,
>     username: &str,
>     email: &str,
>     sign_in_count: u64,
> }
>
> fn main() {
>     let user1 = User {
>         active: true,
>         username: "someusername123",
>         email: "someone@example.com",
>         sign_in_count: 1,
>     };
> }
> ```
>
> Kompiler akan mengeluhkan bahwa ia membutuhkan penentu lifetime:
>
> ```console
> $ cargo run
>    Compiling structs v0.1.0 (file:///projects/structs)
> error[E0106]: missing lifetime specifier
>  --> src/main.rs:3:15
>   |
> 3 |     username: &str,
>   |               ^ expected named lifetime parameter
>   |
> help: consider introducing a named lifetime parameter
>   |
> 1 ~ struct User<'a> {
> 2 |     active: bool,
> 3 ~     username: &'a str,
>   |
>
> error[E0106]: missing lifetime specifier
>  --> src/main.rs:4:12
>   |
> 4 |     email: &str,
>   |            ^ expected named lifetime parameter
>   |
> help: consider introducing a named lifetime parameter
>   |
> 1 ~ struct User<'a> {
> 2 |     active: bool,
> 3 |     username: &str,
> 4 ~     email: &'a str,
>   |
>
> For more information about this error, try `rustc --explain E0106`.
> error: could not compile `structs` due to 2 previous errors
> ```
>
> Di Bab 10, kita akan membahas cara memperbaiki kesalahan ini agar Anda dapat
> menyimpan reference di dalam struct, tetapi untuk saat ini, kita akan
> memperbaiki kesalahan seperti ini dengan menggunakan tipe owned seperti
> `String` alih-alih reference seperti `&str`.

<!-- manual-regeneration
for the error above
after running update-rustc.sh:
pbcopy < listings/ch05-using-structs-to-structure-related-data/no-listing-02-reference-in-struct/output.txt
paste above
add `> ` before every line -->

[tuples]: ch03-02-data-types.html#tipe-tuple
[move]: ch04-01-what-is-ownership.html#variabel-dan-data-berinteraksi-dengan-move
[copy]: ch04-01-what-is-ownership.html#data-khusus-stack-copy
