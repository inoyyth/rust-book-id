## Trait Lanjutan

Kita pertama kali membahas trait pada bagian [“Trait: Mendefinisikan Perilaku
Bersama”][traits-defining-shared-behavior]<!-- ignore --> di Bab 10, tetapi kita
belum membahas detail yang lebih lanjut. Sekarang setelah Anda tahu lebih banyak
tentang Rust, kita dapat masuk ke detail-detail intinya.

### Menentukan Tipe Placeholder dalam Definisi Trait dengan Associated Type

_Associated type_ menghubungkan placeholder tipe dengan suatu trait sedemikian
rupa sehingga definisi method trait dapat menggunakan placeholder tipe ini dalam
signature-nya. Pihak yang mengimplementasikan suatu trait akan menentukan tipe
konkret yang digunakan sebagai pengganti placeholder tipe untuk implementasi
tertentu tersebut. Dengan begitu, kita dapat mendefinisikan trait yang
menggunakan beberapa tipe tanpa perlu mengetahui persis tipe apa saja itu
sampai trait tersebut diimplementasikan.

Kita telah menggambarkan sebagian besar fitur lanjutan di bab ini sebagai fitur
yang jarang dibutuhkan. Associated type berada di tengah-tengah: ia lebih
jarang digunakan dibandingkan fitur yang dijelaskan di bagian lain buku ini,
tetapi lebih umum digunakan dibandingkan banyak fitur lain yang dibahas di bab
ini.

Salah satu contoh trait dengan associated type adalah trait `Iterator` yang
disediakan oleh pustaka standar. Associated type tersebut bernama `Item` dan
mewakili tipe dari nilai-nilai yang diiterasi oleh tipe yang mengimplementasikan
trait `Iterator`. Definisi dari trait `Iterator` ditunjukkan pada Daftar 19-12.

```rust,noplayground
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-12/src/lib.rs}}
```

<span class="caption">Daftar 19-12: Definisi trait `Iterator` yang memiliki
associated type `Item`</span>

Tipe `Item` adalah sebuah placeholder, dan definisi method `next` menunjukkan
bahwa ia akan mengembalikan nilai bertipe `Option<Self::Item>`. Pihak yang
mengimplementasikan trait `Iterator` akan menentukan tipe konkret untuk `Item`,
dan method `next` akan mengembalikan `Option` yang berisi nilai dari tipe
konkret tersebut.

Associated type mungkin tampak seperti konsep yang mirip dengan generik,
karena generik memungkinkan kita mendefinisikan fungsi tanpa menentukan tipe apa
saja yang dapat ditanganinya. Untuk melihat perbedaan antara kedua konsep
tersebut, kita akan melihat implementasi trait `Iterator` pada tipe bernama
`Counter` yang menentukan bahwa tipe `Item` adalah `u32`:

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-22-iterator-on-counter/src/lib.rs:ch19}}
```

Sintaks ini tampak sebanding dengan sintaks generik. Jadi mengapa tidak
mendefinisikan trait `Iterator` saja dengan generik, seperti yang ditunjukkan
pada Daftar 19-13?

```rust,noplayground
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-13/src/lib.rs}}
```

<span class="caption">Daftar 19-13: Definisi hipotetis dari trait `Iterator`
menggunakan generik</span>

Perbedaannya adalah bahwa ketika menggunakan generik, seperti pada Daftar
19-13, kita harus memberikan anotasi tipe pada setiap implementasi; karena kita
juga dapat mengimplementasikan `Iterator<String> for Counter` atau tipe lainnya,
kita bisa memiliki beberapa implementasi `Iterator` untuk `Counter`. Dengan
kata lain, ketika suatu trait memiliki parameter generik, trait tersebut dapat
diimplementasikan untuk suatu tipe berkali-kali, dengan mengubah tipe konkret
dari parameter tipe generiknya setiap kali. Ketika kita menggunakan method
`next` pada `Counter`, kita harus memberikan anotasi tipe untuk menunjukkan
implementasi `Iterator` mana yang ingin kita gunakan.

Dengan associated type, kita tidak perlu memberikan anotasi tipe karena kita
tidak dapat mengimplementasikan suatu trait pada suatu tipe berkali-kali. Pada
Daftar 19-12 dengan definisi yang menggunakan associated type, kita hanya dapat
memilih tipe dari `Item` satu kali, karena hanya boleh ada satu `impl Iterator
for Counter`. Kita tidak harus menentukan bahwa kita menginginkan iterator
bernilai `u32` di setiap tempat kita memanggil `next` pada `Counter`.

Associated type juga menjadi bagian dari kontrak trait: pihak yang
mengimplementasikan trait harus menyediakan sebuah tipe untuk menggantikan
placeholder associated type tersebut. Associated type sering kali memiliki nama
yang menjelaskan bagaimana tipe tersebut akan digunakan, dan mendokumentasikan
associated type dalam dokumentasi API merupakan praktik yang baik.

### Parameter Tipe Generik Default dan Operator Overloading

Ketika kita menggunakan parameter tipe generik, kita dapat menentukan tipe
konkret default untuk tipe generik tersebut. Hal ini menghilangkan kebutuhan
bagi pihak yang mengimplementasikan trait untuk menentukan tipe konkret jika
tipe default sudah memadai. Anda menentukan tipe default saat mendeklarasikan
tipe generik dengan sintaks `<PlaceholderType=ConcreteType>`.

Contoh bagus dari situasi di mana teknik ini berguna adalah dengan _operator
overloading_, di mana Anda menyesuaikan perilaku suatu operator (seperti `+`)
dalam situasi tertentu.

Rust tidak mengizinkan Anda membuat operator sendiri atau melakukan overload
operator secara sembarang. Namun, Anda dapat melakukan overload terhadap
operasi dan trait terkait yang tercantum di `std::ops` dengan
mengimplementasikan trait yang berasosiasi dengan operator tersebut. Sebagai
contoh, pada Daftar 19-14 kita melakukan overload operator `+` untuk menjumlahkan
dua instance `Point`. Kita melakukannya dengan mengimplementasikan trait `Add`
pada struct `Point`:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-14/src/main.rs}}
```

<span class="caption">Daftar 19-14: Mengimplementasikan trait `Add` untuk
melakukan overload operator `+` bagi instance `Point`</span>

Method `add` menjumlahkan nilai `x` dari dua instance `Point` dan nilai `y`
dari dua instance `Point` untuk membuat `Point` baru. Trait `Add` memiliki
associated type bernama `Output` yang menentukan tipe yang dikembalikan dari
method `add`.

Tipe generik default dalam kode ini berada di dalam trait `Add`. Berikut adalah
definisinya:

```rust
trait Add<Rhs=Self> {
    type Output;

    fn add(self, rhs: Rhs) -> Self::Output;
}
```

Kode ini seharusnya terlihat cukup familiar: sebuah trait dengan satu method dan
satu associated type. Bagian barunya adalah `Rhs=Self`: sintaks ini disebut
_parameter tipe default_ (_default type parameters_). Parameter tipe generik
`Rhs` (singkatan dari “right hand side” / sisi kanan) mendefinisikan tipe dari
parameter `rhs` dalam method `add`. Jika kita tidak menentukan tipe konkret
untuk `Rhs` saat mengimplementasikan trait `Add`, tipe `Rhs` akan bernilai
default `Self`, yang merupakan tipe tempat kita mengimplementasikan `Add`.

Ketika kita mengimplementasikan `Add` untuk `Point`, kita menggunakan default
untuk `Rhs` karena kita ingin menjumlahkan dua instance `Point`. Mari kita
lihat contoh implementasi trait `Add` di mana kita ingin menyesuaikan tipe `Rhs`
alih-alih menggunakan default-nya.

Kita memiliki dua struct, `Millimeters` dan `Meters`, yang menyimpan nilai dalam
satuan yang berbeda. Pembungkusan tipis atas tipe yang sudah ada ke dalam
struct lain ini dikenal sebagai _pola newtype_, yang kami jelaskan lebih rinci
pada bagian [“Menggunakan Pola Newtype untuk Mengimplementasikan Trait Eksternal
pada Tipe Eksternal”][newtype]<!-- ignore -->. Kita ingin menjumlahkan nilai
dalam milimeter ke nilai dalam meter dan membuat implementasi `Add` melakukan
konversi dengan benar. Kita dapat mengimplementasikan `Add` untuk `Millimeters`
dengan `Meters` sebagai `Rhs`, seperti yang ditunjukkan pada Daftar 19-15.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-15/src/lib.rs}}
```

<span class="caption">Daftar 19-15: Mengimplementasikan trait `Add` pada
`Millimeters` untuk menjumlahkan `Millimeters` dengan `Meters`</span>

Untuk menjumlahkan `Millimeters` dan `Meters`, kita menentukan `impl Add<Meters>`
untuk menetapkan nilai parameter tipe `Rhs` alih-alih menggunakan nilai default
`Self`.

Anda akan menggunakan parameter tipe default dalam dua cara utama:

- Untuk memperluas suatu tipe tanpa merusak kode yang sudah ada
- Untuk memungkinkan penyesuaian dalam kasus spesifik yang tidak akan dibutuhkan
  oleh sebagian besar pengguna

Trait `Add` di pustaka standar adalah contoh dari tujuan kedua: biasanya, Anda
akan menjumlahkan dua tipe yang sama, tetapi trait `Add` menyediakan kemampuan
untuk menyesuaikan lebih dari itu. Menggunakan parameter tipe default dalam
definisi trait `Add` berarti Anda tidak perlu menentukan parameter tambahan
tersebut hampir sepanjang waktu. Dengan kata lain, sedikit boilerplate
implementasi tidak diperlukan, sehingga trait menjadi lebih mudah digunakan.

Tujuan pertama mirip dengan yang kedua tetapi terbalik: jika Anda ingin
menambahkan parameter tipe ke trait yang sudah ada, Anda dapat memberinya nilai
default untuk memungkinkan perluasan fungsionalitas trait tanpa merusak kode
implementasi yang sudah ada.

### Sintaks Terkualifikasi Penuh untuk Disambiguasi: Memanggil Method dengan Nama yang Sama

Tidak ada yang menghalangi suatu trait di Rust untuk memiliki method dengan
nama yang sama dengan method milik trait lain, dan Rust juga tidak melarang
Anda mengimplementasikan kedua trait tersebut pada satu tipe. Dimungkinkan juga
untuk mengimplementasikan method secara langsung pada tipe dengan nama yang sama
seperti method dari trait.

Saat memanggil method dengan nama yang sama, Anda perlu memberi tahu Rust method
mana yang ingin Anda gunakan. Perhatikan kode pada Daftar 19-16 di mana kita
telah mendefinisikan dua trait, `Pilot` dan `Wizard`, yang keduanya memiliki
method bernama `fly`. Kita kemudian mengimplementasikan kedua trait pada tipe
`Human` yang sudah memiliki method bernama `fly` yang diimplementasikan
langsung padanya. Setiap method `fly` melakukan hal yang berbeda.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-16/src/main.rs:here}}
```

<span class="caption">Daftar 19-16: Dua trait didefinisikan memiliki method
`fly` dan diimplementasikan pada tipe `Human`, dan sebuah method `fly`
diimplementasikan langsung pada `Human`</span>

Ketika kita memanggil `fly` pada sebuah instance `Human`, kompiler secara
default memanggil method yang diimplementasikan langsung pada tipe tersebut,
seperti yang ditunjukkan pada Daftar 19-17.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-17/src/main.rs:here}}
```

<span class="caption">Daftar 19-17: Memanggil `fly` pada sebuah instance
`Human`</span>

Menjalankan kode ini akan mencetak `*waving arms furiously*`, yang menunjukkan
bahwa Rust memanggil method `fly` yang diimplementasikan langsung pada `Human`.

Untuk memanggil method `fly` dari trait `Pilot` atau trait `Wizard`, kita perlu
menggunakan sintaks yang lebih eksplisit untuk menentukan method `fly` mana yang
kita maksud. Daftar 19-18 mendemonstrasikan sintaks ini.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-18/src/main.rs:here}}
```

<span class="caption">Daftar 19-18: Menentukan method `fly` dari trait mana yang
ingin kita panggil</span>

Menyebutkan nama trait sebelum nama method memperjelas kepada Rust implementasi
`fly` mana yang ingin kita panggil. Kita juga bisa menulis
`Human::fly(&person)`, yang setara dengan `person.fly()` yang kita gunakan pada
Daftar 19-18, tetapi ini agak lebih panjang untuk ditulis jika kita tidak perlu
melakukan disambiguasi.

Menjalankan kode ini mencetak keluaran berikut:

```console
{{#include ../../listings/ch19-advanced-features/listing-19-18/output.txt}}
```

Karena method `fly` menerima parameter `self`, jika kita memiliki dua _tipe_
yang keduanya mengimplementasikan satu _trait_, Rust dapat mengetahui
implementasi trait mana yang harus digunakan berdasarkan tipe dari `self`.

Namun, fungsi terkait (_associated function_) yang bukan method tidak memiliki
parameter `self`. Ketika ada beberapa tipe atau trait yang mendefinisikan fungsi
non-method dengan nama fungsi yang sama, Rust tidak selalu tahu tipe mana yang
Anda maksud kecuali Anda menggunakan _sintaks terkualifikasi penuh_ (_fully
qualified syntax_). Misalnya, pada Daftar 19-19 kita membuat trait untuk tempat
penampungan hewan yang ingin menamai semua bayi anjing _Spot_. Kita membuat
trait `Animal` dengan fungsi terkait non-method `baby_name`. Trait `Animal`
diimplementasikan untuk struct `Dog`, yang di atasnya kita juga menyediakan
fungsi terkait non-method `baby_name` secara langsung.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-19/src/main.rs}}
```

<span class="caption">Daftar 19-19: Sebuah trait dengan fungsi terkait dan
sebuah tipe dengan fungsi terkait bernama sama yang juga mengimplementasikan
trait tersebut</span>

Kita mengimplementasikan kode untuk menamai semua anak anjing Spot dalam fungsi
terkait `baby_name` yang didefinisikan pada `Dog`. Tipe `Dog` juga
mengimplementasikan trait `Animal`, yang menggambarkan karakteristik yang
dimiliki semua hewan. Bayi anjing disebut anak anjing (_puppy_), dan hal itu
dinyatakan dalam implementasi trait `Animal` pada `Dog` dalam fungsi
`baby_name` yang berasosiasi dengan trait `Animal`.

Di dalam `main`, kita memanggil fungsi `Dog::baby_name`, yang memanggil fungsi
terkait yang didefinisikan langsung pada `Dog`. Kode ini mencetak keluaran
berikut:

```console
{{#include ../../listings/ch19-advanced-features/listing-19-19/output.txt}}
```

Keluaran ini bukan yang kita inginkan. Kita ingin memanggil fungsi `baby_name`
yang merupakan bagian dari trait `Animal` yang kita implementasikan pada `Dog`
sehingga kode mencetak `A baby dog is called a puppy`. Teknik menentukan nama
trait yang kita gunakan pada Daftar 19-18 tidak membantu di sini; jika kita
mengubah `main` menjadi kode pada Daftar 19-20, kita akan mendapatkan kesalahan
kompilasi.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-20/src/main.rs:here}}
```

<span class="caption">Daftar 19-20: Mencoba memanggil fungsi `baby_name` dari
trait `Animal`, tetapi Rust tidak tahu implementasi mana yang harus
digunakan</span>

Karena `Animal::baby_name` tidak memiliki parameter `self`, dan bisa saja ada
tipe lain yang mengimplementasikan trait `Animal`, Rust tidak dapat mengetahui
implementasi `Animal::baby_name` mana yang kita inginkan. Kita akan mendapatkan
kesalahan kompiler ini:

```console
{{#include ../../listings/ch19-advanced-features/listing-19-20/output.txt}}
```

Untuk melakukan disambiguasi dan memberi tahu Rust bahwa kita ingin menggunakan
implementasi `Animal` untuk `Dog` alih-alih implementasi `Animal` untuk tipe
lain, kita perlu menggunakan sintaks terkualifikasi penuh. Daftar 19-21
mendemonstrasikan cara menggunakan sintaks terkualifikasi penuh.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-21/src/main.rs:here}}
```

<span class="caption">Daftar 19-21: Menggunakan sintaks terkualifikasi penuh
untuk menentukan bahwa kita ingin memanggil fungsi `baby_name` dari trait
`Animal` sebagaimana diimplementasikan pada `Dog`</span>

Kita memberi Rust anotasi tipe di dalam tanda kurung siku sudut, yang
menunjukkan bahwa kita ingin memanggil method `baby_name` dari trait `Animal`
sebagaimana diimplementasikan pada `Dog` dengan menyatakan bahwa kita ingin
memperlakukan tipe `Dog` sebagai `Animal` untuk pemanggilan fungsi ini. Kode
ini sekarang akan mencetak apa yang kita inginkan:

```console
{{#include ../../listings/ch19-advanced-features/listing-19-21/output.txt}}
```

Secara umum, sintaks terkualifikasi penuh didefinisikan sebagai berikut:

```rust,ignore
<Type as Trait>::function(receiver_if_method, next_arg, ...);
```

Untuk fungsi terkait yang bukan method, tidak akan ada `receiver`: hanya akan
ada daftar argumen lainnya. Anda dapat menggunakan sintaks terkualifikasi penuh
di mana saja saat memanggil fungsi atau method. Namun, Anda diperbolehkan untuk
menghilangkan bagian mana pun dari sintaks ini yang dapat diketahui Rust dari
informasi lain di dalam program. Anda hanya perlu menggunakan sintaks yang lebih
panjang ini dalam kasus di mana ada beberapa implementasi yang menggunakan nama
yang sama dan Rust membutuhkan bantuan untuk mengidentifikasi implementasi mana
yang ingin Anda panggil.

### Menggunakan Supertrait untuk Mewajibkan Fungsionalitas Satu Trait di Dalam Trait Lain

Terkadang, Anda mungkin menulis definisi trait yang bergantung pada trait lain:
agar suatu tipe dapat mengimplementasikan trait pertama, Anda ingin mewajibkan
tipe tersebut untuk juga mengimplementasikan trait kedua. Anda melakukan ini
agar definisi trait Anda dapat memanfaatkan item-item terkait dari trait kedua.
Trait yang menjadi tumpuan definisi trait Anda disebut _supertrait_ dari trait
Anda.

Sebagai contoh, katakanlah kita ingin membuat trait `OutlinePrint` dengan method
`outline_print` yang akan mencetak suatu nilai yang diberikan dalam format
berbingkai tanda bintang. Artinya, diberikan struct `Point` yang
mengimplementasikan trait pustaka standar `Display` sehingga menghasilkan
`(x, y)`, ketika kita memanggil `outline_print` pada instance `Point` yang
memiliki `1` untuk `x` dan `3` untuk `y`, ia harus mencetak keluaran berikut:

```text
**********
*        *
* (1, 3) *
*        *
**********
```

Dalam implementasi method `outline_print`, kita ingin menggunakan fungsionalitas
trait `Display`. Oleh karena itu, kita perlu menentukan bahwa trait
`OutlinePrint` hanya akan bekerja untuk tipe yang juga mengimplementasikan
`Display` dan menyediakan fungsionalitas yang dibutuhkan `OutlinePrint`. Kita
dapat melakukannya dalam definisi trait dengan menentukan `OutlinePrint:
Display`. Teknik ini mirip dengan menambahkan trait bound pada trait. Daftar
19-22 menunjukkan implementasi dari trait `OutlinePrint`.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-22/src/main.rs:here}}
```

<span class="caption">Daftar 19-22: Mengimplementasikan trait `OutlinePrint`
yang membutuhkan fungsionalitas dari `Display`</span>

Karena kita telah menentukan bahwa `OutlinePrint` membutuhkan trait `Display`,
kita dapat menggunakan fungsi `to_string` yang secara otomatis diimplementasikan
untuk setiap tipe yang mengimplementasikan `Display`. Jika kita mencoba
menggunakan `to_string` tanpa menambahkan titik dua dan menentukan trait
`Display` setelah nama trait, kita akan mendapatkan kesalahan yang menyatakan
bahwa tidak ada method bernama `to_string` yang ditemukan untuk tipe `&Self` di
cakupan saat ini.

Mari kita lihat apa yang terjadi ketika kita mencoba mengimplementasikan
`OutlinePrint` pada tipe yang tidak mengimplementasikan `Display`, seperti
struct `Point`:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-02-impl-outlineprint-for-point/src/main.rs:here}}
```

Kita mendapatkan kesalahan yang menyatakan bahwa `Display` diperlukan tetapi
tidak diimplementasikan:

```console
{{#include ../../listings/ch19-advanced-features/no-listing-02-impl-outlineprint-for-point/output.txt}}
```

Untuk memperbaikinya, kita mengimplementasikan `Display` pada `Point` dan
memenuhi batasan yang dibutuhkan `OutlinePrint`, seperti ini:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-03-impl-display-for-point/src/main.rs:here}}
```

Kemudian mengimplementasikan trait `OutlinePrint` pada `Point` akan berhasil
dikompilasi, dan kita dapat memanggil `outline_print` pada instance `Point`
untuk menampilkannya di dalam garis luar tanda bintang.

### Menggunakan Pola Newtype untuk Mengimplementasikan Trait Eksternal pada Tipe Eksternal

Di Bab 10 pada bagian [“Mengimplementasikan Trait pada Suatu
Tipe”][implementing-a-trait-on-a-type]<!-- ignore -->, kita menyebutkan aturan
yatim (_orphan rule_) yang menyatakan bahwa kita hanya diizinkan
mengimplementasikan trait pada suatu tipe jika trait atau tipe tersebut bersifat
lokal terhadap crate kita. Dimungkinkan untuk menyiasati batasan ini
menggunakan _pola newtype_, yang melibatkan pembuatan tipe baru dalam sebuah
tuple struct. (Kita telah membahas tuple struct pada bagian [“Menggunakan Tuple
Struct Tanpa Field Bernama untuk Membuat Tipe yang Berbeda”][tuple-structs]<!--
ignore --> di Bab 5.) Tuple struct tersebut akan memiliki satu field dan
menjadi pembungkus tipis di sekitar tipe yang ingin kita buatkan implementasi
trait-nya. Kemudian tipe pembungkus tersebut bersifat lokal terhadap crate kita,
dan kita dapat mengimplementasikan trait tersebut pada pembungkusnya. _Newtype_
adalah istilah yang berasal dari bahasa pemrograman Haskell. Tidak ada penalti
performa waktu proses (_runtime_) untuk menggunakan pola ini, dan tipe
pembungkusnya dihilangkan pada waktu kompilasi.

Sebagai contoh, katakanlah kita ingin mengimplementasikan `Display` pada
`Vec<T>`, yang dilarang oleh aturan yatim untuk dilakukan secara langsung karena
trait `Display` dan tipe `Vec<T>` didefinisikan di luar crate kita. Kita dapat
membuat struct `Wrapper` yang menyimpan sebuah instance `Vec<T>`; lalu kita
dapat mengimplementasikan `Display` pada `Wrapper` dan menggunakan nilai
`Vec<T>`, seperti yang ditunjukkan pada Daftar 19-23.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-23/src/main.rs}}
```

<span class="caption">Daftar 19-23: Membuat tipe `Wrapper` di sekitar
`Vec<String>` untuk mengimplementasikan `Display`</span>

Implementasi `Display` menggunakan `self.0` untuk mengakses `Vec<T>` di
dalamnya, karena `Wrapper` adalah tuple struct dan `Vec<T>` adalah item pada
indeks 0 dalam tuple tersebut. Kemudian kita dapat menggunakan fungsionalitas
tipe `Display` pada `Wrapper`.

Kekurangan dari penggunaan teknik ini adalah bahwa `Wrapper` adalah tipe baru,
sehingga ia tidak memiliki method dari nilai yang disimpannya. Kita harus
mengimplementasikan semua method `Vec<T>` secara langsung pada `Wrapper`
sedemikian rupa sehingga method-method tersebut mendelegasikan ke `self.0`, yang
memungkinkan kita memperlakukan `Wrapper` persis seperti `Vec<T>`. Jika kita
ingin tipe baru tersebut memiliki setiap method yang dimiliki tipe dalamnya,
mengimplementasikan trait `Deref` (dibahas di Bab 15 pada bagian [“Memperlakukan
Smart Pointer Seperti Reference Biasa dengan Trait `Deref`”][smart-pointer-deref]<!--
ignore -->) pada `Wrapper` untuk mengembalikan tipe dalamnya adalah sebuah
solusi. Jika kita tidak ingin tipe `Wrapper` memiliki semua method dari tipe
dalamnya—misalnya, untuk membatasi perilaku tipe `Wrapper`—kita harus
mengimplementasikan secara manual hanya method-method yang kita inginkan.

Pola newtype ini juga berguna bahkan ketika trait tidak terlibat. Mari kita
alihkan fokus dan lihat beberapa cara lanjutan untuk berinteraksi dengan sistem
tipe Rust.

[newtype]: ch19-03-advanced-traits.html#menggunakan-pola-newtype-untuk-mengimplementasikan-trait-eksternal-pada-tipe-eksternal
[implementing-a-trait-on-a-type]: ch10-02-traits.html#mengimplementasikan-trait-pada-suatu-tipe
[traits-defining-shared-behavior]: ch10-02-traits.html#trait-mendefinisikan-perilaku-bersama
[smart-pointer-deref]: ch15-02-deref.html#memperlakukan-smart-pointer-seperti-reference-biasa-dengan-trait-deref
[tuple-structs]: ch05-01-defining-structs.html#menggunakan-tuple-struct-tanpa-field-bernama-untuk-membuat-tipe-berbeda
