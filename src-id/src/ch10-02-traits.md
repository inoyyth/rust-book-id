## Trait: Mendefinisikan Perilaku Bersama

Sebuah _trait_ mendefinisikan fungsionalitas yang dimiliki oleh tipe tertentu
dan dapat dibagikan dengan tipe lain. Kita dapat menggunakan trait untuk
mendefinisikan perilaku bersama secara abstrak. Kita dapat menggunakan _trait
bound_ untuk menentukan bahwa suatu tipe generik dapat berupa tipe apa pun yang
memiliki perilaku tertentu.

> Catatan: Trait mirip dengan fitur yang sering disebut _interface_ di bahasa
> lain, meskipun dengan beberapa perbedaan.

### Mendefinisikan Trait

Perilaku sebuah tipe terdiri dari method-method yang dapat kita panggil pada
tipe tersebut. Tipe-tipe yang berbeda berbagi perilaku yang sama jika kita
dapat memanggil method yang sama pada semua tipe tersebut. Definisi trait
adalah cara untuk mengelompokkan signature method bersama-sama guna
mendefinisikan sekumpulan perilaku yang diperlukan untuk mencapai suatu tujuan.

Sebagai contoh, misalkan kita memiliki beberapa struct yang menyimpan berbagai
jenis dan jumlah teks: struct `NewsArticle` yang menyimpan berita yang ditulis
di lokasi tertentu, dan `Tweet` yang dapat memiliki paling banyak 280 karakter
beserta metadata yang menunjukkan apakah itu tweet baru, retweet, atau balasan
ke tweet lain.

Kita ingin membuat crate pustaka agregator media bernama `aggregator` yang dapat
menampilkan ringkasan data yang mungkin tersimpan dalam instance `NewsArticle`
atau `Tweet`. Untuk melakukan ini, kita memerlukan ringkasan dari setiap tipe,
dan kita akan meminta ringkasan tersebut dengan memanggil method `summarize`
pada sebuah instance. Daftar 10-12 menunjukkan definisi trait publik `Summary`
yang mengekspresikan perilaku ini.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-12/src/lib.rs}}
```

<span class="caption">Daftar 10-12: Trait `Summary` yang terdiri dari perilaku
yang disediakan oleh method `summarize`</span>

Di sini, kita mendeklarasikan trait menggunakan kata kunci `trait` lalu diikuti
nama trait tersebut, yang dalam kasus ini adalah `Summary`. Kita juga telah
mendeklarasikan trait ini sebagai `pub` agar crate yang bergantung pada crate
ini dapat memanfaatkan trait ini juga, seperti yang akan kita lihat dalam
beberapa contoh. Di dalam tanda kurung kurawal, kita mendeklarasikan signature
method yang menggambarkan perilaku dari tipe-tipe yang mengimplementasikan
trait ini, yang dalam kasus ini adalah `fn summarize(&self) -> String`.

Setelah signature method, alih-alih menyediakan implementasi di dalam tanda
kurung kurawal, kita menggunakan titik koma. Setiap tipe yang mengimplementasikan
trait ini harus menyediakan perilaku kustomnya sendiri untuk badan method
tersebut. Kompiler akan memastikan bahwa setiap tipe yang memiliki trait
`Summary` akan memiliki method `summarize` yang didefinisikan dengan signature
ini secara persis.

Sebuah trait dapat memiliki beberapa method dalam badannya: signature method
dituliskan satu per baris dan setiap baris diakhiri dengan titik koma.

### Mengimplementasikan Trait pada Suatu Tipe

Sekarang setelah kita mendefinisikan signature yang diinginkan dari method
trait `Summary`, kita dapat mengimplementasikannya pada tipe-tipe di agregator
media kita. Daftar 10-13 menunjukkan implementasi trait `Summary` pada struct
`NewsArticle` yang menggunakan judul berita, penulis, dan lokasi untuk membuat
nilai kembalian `summarize`. Untuk struct `Tweet`, kita mendefinisikan
`summarize` sebagai nama pengguna diikuti seluruh teks tweet, dengan asumsi
bahwa konten tweet sudah dibatasi hingga 280 karakter.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-13/src/lib.rs:here}}
```

<span class="caption">Daftar 10-13: Mengimplementasikan trait `Summary` pada
tipe `NewsArticle` dan `Tweet`</span>

Mengimplementasikan trait pada suatu tipe mirip dengan mengimplementasikan
method biasa. Perbedaannya adalah setelah `impl`, kita menaruh nama trait yang
ingin diimplementasikan, lalu menggunakan kata kunci `for`, dan kemudian
menentukan nama tipe yang ingin kita beri implementasi trait tersebut. Di dalam
blok `impl`, kita meletakkan signature method yang telah ditetapkan oleh
definisi trait. Alih-alih menambahkan titik koma setelah setiap signature, kita
menggunakan kurung kurawal dan mengisi badan method dengan perilaku spesifik
yang kita inginkan agar dimiliki oleh method trait tersebut untuk tipe tertentu.

Sekarang setelah pustaka mengimplementasikan trait `Summary` pada `NewsArticle`
dan `Tweet`, pengguna crate dapat memanggil method trait pada instance
`NewsArticle` dan `Tweet` dengan cara yang sama seperti kita memanggil method
biasa. Satu-satunya perbedaan adalah pengguna harus membawa trait tersebut ke
dalam cakupan bersama dengan tipe-tipenya. Berikut adalah contoh bagaimana crate
biner dapat menggunakan crate pustaka `aggregator` kita:

```rust,ignore
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/no-listing-01-calling-trait-method/src/main.rs}}
```

Kode ini mencetak `1 new tweet: horse_ebooks: of course, as you probably already
know, people`.

Crate lain yang bergantung pada crate `aggregator` juga dapat membawa trait
`Summary` ke dalam cakupan untuk mengimplementasikan `Summary` pada tipe mereka
sendiri. Satu batasan yang perlu diperhatikan adalah kita dapat
mengimplementasikan trait pada suatu tipe hanya jika setidaknya salah satu dari
trait atau tipe tersebut bersifat lokal terhadap crate kita. Sebagai contoh,
kita dapat mengimplementasikan trait pustaka standar seperti `Display` pada tipe
kustom seperti `Tweet` sebagai bagian dari fungsionalitas crate `aggregator`
kita, karena tipe `Tweet` bersifat lokal terhadap crate `aggregator` kita. Kita
juga dapat mengimplementasikan `Summary` pada `Vec<T>` di dalam crate
`aggregator` kita, karena trait `Summary` bersifat lokal terhadap crate
`aggregator` kita.

Namun kita tidak dapat mengimplementasikan trait eksternal pada tipe eksternal.
Misalnya, kita tidak dapat mengimplementasikan trait `Display` pada `Vec<T>` di
dalam crate `aggregator` kita, karena `Display` dan `Vec<T>` keduanya
didefinisikan di pustaka standar dan tidak bersifat lokal terhadap crate
`aggregator` kita. Batasan ini merupakan bagian dari properti yang disebut
_coherence_ (koherensi), dan lebih spesifiknya _orphan rule_ (aturan yatim),
yang dinamai demikian karena tipe induknya tidak ada. Aturan ini memastikan
bahwa kode orang lain tidak dapat merusak kode Anda dan begitu pula sebaliknya.
Tanpa aturan ini, dua crate dapat mengimplementasikan trait yang sama untuk tipe
yang sama, dan Rust tidak akan tahu implementasi mana yang harus digunakan.

### Implementasi Default

Terkadang berguna untuk memiliki perilaku default bagi sebagian atau semua
method dalam suatu trait alih-alih mewajibkan implementasi untuk semua method
pada setiap tipe. Lalu, saat kita mengimplementasikan trait pada tipe tertentu,
kita dapat mempertahankan atau menimpa (_override_) perilaku default setiap
method.

Pada Daftar 10-14 kita menentukan string default untuk method `summarize` dari
trait `Summary` alih-alih hanya mendefinisikan signature method, seperti yang
kita lakukan pada Daftar 10-12.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-14/src/lib.rs:here}}
```

<span class="caption">Daftar 10-14: Mendefinisikan trait `Summary` dengan
implementasi default untuk method `summarize`</span>

Untuk menggunakan implementasi default guna meringkas instance `NewsArticle`,
kita menentukan blok `impl` kosong dengan `impl Summary for NewsArticle {}`.

Meskipun kita tidak lagi mendefinisikan method `summarize` pada `NewsArticle`
secara langsung, kita telah menyediakan implementasi default dan menetapkan
bahwa `NewsArticle` mengimplementasikan trait `Summary`. Hasilnya, kita tetap
dapat memanggil method `summarize` pada instance `NewsArticle`, seperti ini:

```rust,ignore
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/no-listing-02-calling-default-impl/src/main.rs:here}}
```

Kode ini mencetak `New article available! (Read more...)`.

Membuat implementasi default tidak mengharuskan kita mengubah apa pun tentang
implementasi `Summary` pada `Tweet` di Daftar 10-13. Alasannya adalah sintaks
untuk menimpa implementasi default sama dengan sintaks untuk
mengimplementasikan method trait yang tidak memiliki implementasi default.

Implementasi default dapat memanggil method lain dalam trait yang sama, bahkan
jika method lain tersebut tidak memiliki implementasi default. Dengan cara ini,
sebuah trait dapat menyediakan banyak fungsionalitas yang berguna dan hanya
mewajibkan pengimplementasi untuk menentukan sebagian kecil darinya. Misalnya,
kita dapat mendefinisikan trait `Summary` agar memiliki method
`summarize_author` yang implementasinya wajib, lalu mendefinisikan method
`summarize` yang memiliki implementasi default yang memanggil method
`summarize_author`:

```rust,noplayground
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/lib.rs:here}}
```

Untuk menggunakan versi `Summary` ini, kita hanya perlu mendefinisikan
`summarize_author` saat mengimplementasikan trait pada suatu tipe:

```rust,ignore
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/lib.rs:impl}}
```

Setelah kita mendefinisikan `summarize_author`, kita dapat memanggil `summarize`
pada instance struct `Tweet`, dan implementasi default dari `summarize` akan
memanggil definisi `summarize_author` yang telah kita sediakan. Karena kita
telah mengimplementasikan `summarize_author`, trait `Summary` telah memberi
kita perilaku method `summarize` tanpa mengharuskan kita menulis kode lagi.

```rust,ignore
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/main.rs:here}}
```

Kode ini mencetak `1 new tweet: (Read more from @horse_ebooks...)`.

Perhatikan bahwa tidak mungkin memanggil implementasi default dari dalam
implementasi penimpa (_overriding implementation_) untuk method yang sama.

### Trait sebagai Parameter

Sekarang setelah Anda mengetahui cara mendefinisikan dan mengimplementasikan
trait, kita dapat mengeksplorasi cara menggunakan trait untuk mendefinisikan
fungsi yang menerima banyak tipe berbeda. Kita akan menggunakan trait `Summary`
yang telah kita implementasikan pada tipe `NewsArticle` dan `Tweet` di Daftar
10-13 untuk mendefinisikan fungsi `notify` yang memanggil method `summarize`
pada parameter `item`-nya, yang merupakan suatu tipe yang mengimplementasikan
trait `Summary`. Untuk melakukannya, kita menggunakan sintaks `impl Trait`,
seperti ini:

```rust,ignore
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/no-listing-04-traits-as-parameters/src/lib.rs:here}}
```

Alih-alih tipe konkret untuk parameter `item`, kita menentukan kata kunci `impl`
dan nama trait-nya. Parameter ini menerima tipe apa pun yang mengimplementasikan
trait yang ditentukan. Di dalam badan `notify`, kita dapat memanggil method apa
pun pada `item` yang berasal dari trait `Summary`, seperti `summarize`. Kita
dapat memanggil `notify` dan memberikan instance `NewsArticle` atau `Tweet`
apa pun. Kode yang memanggil fungsi tersebut dengan tipe lain, seperti `String`
atau `i32`, tidak akan dikompilasi karena tipe-tipe tersebut tidak
mengimplementasikan `Summary`.

<!-- Old headings. Do not remove or links may break. -->

<a id="fixing-the-largest-function-with-trait-bounds"></a>

#### Sintaks Trait Bound

Sintaks `impl Trait` berfungsi untuk kasus-kasus sederhana, tetapi sebenarnya
merupakan _syntax sugar_ untuk bentuk yang lebih panjang yang dikenal sebagai
_trait bound_; bentuknya terlihat seperti ini:

```rust,ignore
pub fn notify<T: Summary>(item: &T) {
    println!("Breaking news! {}", item.summarize());
}
```

Bentuk yang lebih panjang ini setara dengan contoh di bagian sebelumnya tetapi
lebih rinci (_verbose_). Kita menempatkan trait bound bersama deklarasi
parameter tipe generik setelah titik dua dan di dalam tanda kurung siku.

Sintaks `impl Trait` praktis dan membuat kode lebih ringkas dalam kasus-kasus
sederhana, sedangkan sintaks trait bound yang lebih lengkap dapat
mengekspresikan kompleksitas yang lebih tinggi dalam kasus lain. Misalnya, kita
dapat memiliki dua parameter yang mengimplementasikan `Summary`. Melakukannya
dengan sintaks `impl Trait` terlihat seperti ini:

```rust,ignore
pub fn notify(item1: &impl Summary, item2: &impl Summary) {
```

Menggunakan `impl Trait` tepat dilakukan jika kita ingin fungsi ini mengizinkan
`item1` dan `item2` memiliki tipe yang berbeda (selama kedua tipe tersebut
mengimplementasikan `Summary`). Namun, jika kita ingin memaksa kedua parameter
memiliki tipe yang sama, kita harus menggunakan trait bound, seperti ini:

```rust,ignore
pub fn notify<T: Summary>(item1: &T, item2: &T) {
```

Tipe generik `T` yang ditentukan sebagai tipe dari parameter `item1` dan `item2`
membatasi fungsi sedemikian rupa sehingga tipe konkret dari nilai yang diberikan
sebagai argumen untuk `item1` dan `item2` harus sama.

#### Menentukan Beberapa Trait Bound dengan Sintaks `+`

Kita juga dapat menentukan lebih dari satu trait bound. Katakanlah kita ingin
`notify` menggunakan pemformatan tampilan (_display formatting_) sekaligus
`summarize` pada `item`: kita menentukan dalam definisi `notify` bahwa `item`
harus mengimplementasikan baik `Display` maupun `Summary`. Kita dapat
melakukannya menggunakan sintaks `+`:

```rust,ignore
pub fn notify(item: &(impl Summary + Display)) {
```

Sintaks `+` juga valid dengan trait bound pada tipe generik:

```rust,ignore
pub fn notify<T: Summary + Display>(item: &T) {
```

Dengan kedua trait bound yang ditentukan, badan `notify` dapat memanggil
`summarize` dan menggunakan `{}` untuk memformat `item`.

#### Trait Bound yang Lebih Jelas dengan Klausa `where`

Menggunakan terlalu banyak trait bound memiliki kekurangannya sendiri. Setiap
generik memiliki trait bound-nya masing-masing, sehingga fungsi dengan beberapa
parameter tipe generik dapat memuat banyak informasi trait bound di antara nama
fungsi dan daftar parameternya, yang membuat signature fungsi sulit dibaca.
Oleh karena itu, Rust memiliki sintaks alternatif untuk menentukan trait bound
di dalam klausa `where` setelah signature fungsi. Jadi alih-alih menulis ini:

```rust,ignore
fn some_function<T: Display + Clone, U: Clone + Debug>(t: &T, u: &U) -> i32 {
```

kita dapat menggunakan klausa `where`, seperti ini:

```rust,ignore
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/no-listing-07-where-clause/src/lib.rs:here}}
```

Signature fungsi ini menjadi tidak terlalu padat: nama fungsi, daftar
parameter, dan tipe kembaliannya berdekatan, mirip dengan fungsi tanpa banyak
trait bound.

### Mengembalikan Tipe yang Mengimplementasikan Trait

Kita juga dapat menggunakan sintaks `impl Trait` pada posisi kembalian untuk
mengembalikan nilai dari suatu tipe yang mengimplementasikan trait, seperti yang
ditunjukkan di sini:

```rust,ignore
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/no-listing-05-returning-impl-trait/src/lib.rs:here}}
```

Dengan menggunakan `impl Summary` untuk tipe kembalian, kita menentukan bahwa
fungsi `returns_summarizable` mengembalikan suatu tipe yang mengimplementasikan
trait `Summary` tanpa menyebutkan tipe konkretnya. Dalam kasus ini,
`returns_summarizable` mengembalikan sebuah `Tweet`, tetapi kode yang memanggil
fungsi ini tidak perlu mengetahui hal tersebut.

Kemampuan untuk menentukan tipe kembalian hanya berdasarkan trait yang
diimplementasikannya sangat berguna dalam konteks closure dan iterator, yang
kita bahas di Bab 13. Closure dan iterator membuat tipe yang hanya diketahui
oleh kompiler atau tipe yang sangat panjang untuk dituliskan. Sintaks `impl
Trait` memungkinkan Anda menentukan secara ringkas bahwa suatu fungsi
mengembalikan tipe tertentu yang mengimplementasikan trait `Iterator` tanpa
perlu menuliskan tipe yang sangat panjang.

Namun, Anda hanya dapat menggunakan `impl Trait` jika Anda mengembalikan satu
tipe tunggal. Sebagai contoh, kode berikut yang mengembalikan baik `NewsArticle`
maupun `Tweet` dengan tipe kembalian yang ditentukan sebagai `impl Summary`
tidak akan berfungsi:

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/no-listing-06-impl-trait-returns-one-type/src/lib.rs:here}}
```

Mengembalikan baik `NewsArticle` maupun `Tweet` tidak diizinkan karena adanya
batasan mengenai cara sintaks `impl Trait` diimplementasikan di dalam kompiler.
Kita akan membahas cara menulis fungsi dengan perilaku ini di bagian
[“Menggunakan Objek Trait yang Memungkinkan Nilai dari Berbagai
Tipe”][using-trait-objects-that-allow-for-values-of-different-types]<!--
ignore --> pada Bab 17.

### Menggunakan Trait Bound untuk Mengimplementasikan Method secara Kondisional

Dengan menggunakan trait bound bersama blok `impl` yang memakai parameter tipe
generik, kita dapat mengimplementasikan method secara kondisional untuk tipe
yang mengimplementasikan trait yang ditentukan. Misalnya, tipe `Pair<T>` pada
Daftar 10-15 selalu mengimplementasikan fungsi `new` untuk mengembalikan
instance baru dari `Pair<T>` (ingat kembali dari bagian [“Mendefinisikan
Method”][methods]<!-- ignore --> di Bab 5 bahwa `Self` adalah alias tipe untuk
tipe dari blok `impl`, yang dalam kasus ini adalah `Pair<T>`). Namun pada blok
`impl` berikutnya, `Pair<T>` hanya mengimplementasikan method `cmp_display` jika
tipe dalamnya `T` mengimplementasikan trait `PartialOrd` yang memungkinkan
perbandingan _dan_ trait `Display` yang memungkinkan pencetakan.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-15/src/lib.rs}}
```

<span class="caption">Daftar 10-15: Mengimplementasikan method secara
kondisional pada tipe generik bergantung pada trait bound</span>

Kita juga dapat mengimplementasikan trait secara kondisional untuk tipe apa pun
yang mengimplementasikan trait lain. Implementasi suatu trait pada tipe apa pun
yang memenuhi trait bound disebut _blanket implementation_ dan digunakan
secara luas di pustaka standar Rust. Sebagai contoh, pustaka standar
mengimplementasikan trait `ToString` pada tipe apa pun yang mengimplementasikan
trait `Display`. Blok `impl` di pustaka standar terlihat mirip dengan kode ini:

```rust,ignore
impl<T: Display> ToString for T {
    // --snip--
}
```

Karena pustaka standar memiliki blanket implementation ini, kita dapat memanggil
method `to_string` yang didefinisikan oleh trait `ToString` pada tipe apa pun
yang mengimplementasikan trait `Display`. Misalnya, kita dapat mengubah bilangan
bulat menjadi nilai `String` yang sesuai seperti ini karena bilangan bulat
mengimplementasikan `Display`:

```rust
let s = 3.to_string();
```

Blanket implementation muncul di dokumentasi trait pada bagian “Implementors”.

Trait dan trait bound memungkinkan kita menulis kode yang menggunakan parameter
tipe generik untuk mengurangi duplikasi sekaligus memberi tahu kompiler bahwa
kita menginginkan tipe generik tersebut memiliki perilaku tertentu. Kompiler
kemudian dapat menggunakan informasi trait bound untuk memeriksa bahwa semua
tipe konkret yang digunakan dengan kode kita menyediakan perilaku yang tepat.
Dalam bahasa yang bertipe dinamis (_dynamically typed_), kita akan mendapatkan
kesalahan saat runtime jika kita memanggil method pada tipe yang tidak
mendefinisikan method tersebut. Namun Rust memindahkan kesalahan-kesalahan ini
ke waktu kompilasi sehingga kita dipaksa memperbaiki masalah sebelum kode kita
bahkan dapat dijalankan. Selain itu, kita tidak perlu menulis kode yang
memeriksa perilaku saat runtime karena kita sudah memeriksanya pada waktu
kompilasi. Melakukan hal tersebut meningkatkan performa tanpa harus mengorbankan
fleksibilitas generik.

[using-trait-objects-that-allow-for-values-of-different-types]: ch17-02-trait-objects.html#menggunakan-objek-trait-yang-memungkinkan-nilai-dari-berbagai-tipe
[methods]: ch05-03-method-syntax.html#mendefinisikan-method
