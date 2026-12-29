## Makro

Kita telah menggunakan makro seperti `println!` di sepanjang buku ini, tetapi
kita belum sepenuhnya mengeksplorasi apa itu makro dan bagaimana cara kerjanya.
Istilah _makro_ merujuk pada keluarga fitur di Rust: makro _deklaratif_ dengan
`macro_rules!` dan tiga jenis makro _prosedural_:

- Makro `#[derive]` kustom yang menentukan kode yang ditambahkan bersama
  atribut `derive` yang digunakan pada struct dan enum
- Makro mirip atribut (_attribute-like_) yang mendefinisikan atribut kustom
  yang dapat digunakan pada item apa pun
- Makro mirip fungsi (_function-like_) yang terlihat seperti pemanggilan fungsi
  tetapi beroperasi pada token yang ditentukan sebagai argumennya

Kita akan membahas masing-masing secara bergantian, tetapi pertama-tama, mari
kita lihat mengapa kita membutuhkan makro padahal kita sudah memiliki fungsi.

### Perbedaan Antara Makro dan Fungsi

Pada dasarnya, makro adalah cara menulis kode yang menulis kode lain, yang
dikenal sebagai _metaprogramming_. Di Lampiran C, kita membahas atribut
`derive`, yang menghasilkan implementasi berbagai trait untuk Anda. Kita juga
telah menggunakan makro `println!` dan `vec!` di sepanjang buku ini. Semua makro
ini _mengembang_ (_expand_) untuk menghasilkan lebih banyak kode daripada kode
yang Anda tulis secara manual.

Metaprogramming berguna untuk mengurangi jumlah kode yang harus Anda tulis dan
pelihara, yang juga merupakan salah satu peran fungsi. Namun, makro memiliki
beberapa kekuatan tambahan yang tidak dimiliki fungsi.

Signature fungsi harus mendeklarasikan jumlah dan tipe parameter yang dimiliki
fungsi tersebut. Sebaliknya, makro dapat menerima jumlah parameter yang
bervariasi: kita dapat memanggil `println!("hello")` dengan satu argumen atau
`println!("hello {}", name)` dengan dua argumen. Selain itu, makro dikembangkan
sebelum kompiler menafsirkan makna kode, sehingga makro dapat, misalnya,
mengimplementasikan trait pada tipe tertentu. Sebuah fungsi tidak dapat
melakukannya, karena fungsi dipanggil pada waktu proses sedangkan trait perlu
diimplementasikan pada waktu kompilasi.

Kekurangan dalam mengimplementasikan makro alih-alih fungsi adalah definisi
makro lebih kompleks daripada definisi fungsi karena Anda menulis kode Rust
yang menulis kode Rust. Karena lapisan tidak langsung ini, definisi makro
umumnya lebih sulit dibaca, dipahami, dan dipelihara daripada definisi fungsi.

Perbedaan penting lainnya antara makro dan fungsi adalah bahwa Anda harus
mendefinisikan makro atau membawanya ke dalam cakupan _sebelum_ memanggilnya
dalam sebuah file, berbeda dengan fungsi yang dapat Anda definisikan di mana
saja dan panggil di mana saja.

### Makro Deklaratif dengan `macro_rules!` untuk Metaprogramming Umum

Bentuk makro yang paling banyak digunakan di Rust adalah _makro deklaratif_. Ini
juga terkadang disebut sebagai “macros by example,” “makro `macro_rules!`,” atau
sekadar “makro.” Pada intinya, makro deklaratif memungkinkan Anda menulis
sesuatu yang mirip dengan ekspresi `match` Rust. Sebagaimana dibahas di Bab 6,
ekspresi `match` adalah struktur kontrol yang menerima sebuah ekspresi,
membandingkan nilai hasil ekspresi tersebut dengan pola-pola, lalu menjalankan
kode yang berasosiasi dengan pola yang cocok. Makro juga membandingkan suatu
nilai dengan pola-pola yang berasosiasi dengan kode tertentu: dalam situasi ini,
nilainya adalah kode sumber Rust literal yang diteruskan ke makro; pola-pola
tersebut dibandingkan dengan struktur kode sumber itu; dan kode yang berasosiasi
dengan setiap pola, ketika cocok, menggantikan kode yang diteruskan ke makro.
Semua ini terjadi selama kompilasi.

Untuk mendefinisikan makro, Anda menggunakan konstruk `macro_rules!`. Mari kita
eksplorasi cara menggunakan `macro_rules!` dengan melihat bagaimana makro `vec!`
didefinisikan. Bab 8 membahas bagaimana kita dapat menggunakan makro `vec!`
untuk membuat vector baru dengan nilai tertentu. Misalnya, makro berikut
membuat vector baru yang berisi tiga integer:

```rust
let v: Vec<u32> = vec![1, 2, 3];
```

Kita juga dapat menggunakan makro `vec!` untuk membuat vector berisi dua
integer atau vector berisi lima string slice. Kita tidak akan bisa menggunakan
fungsi untuk melakukan hal yang sama karena kita tidak akan mengetahui jumlah
atau tipe nilai di awal.

Daftar 19-28 menunjukkan definisi makro `vec!` yang sedikit disederhanakan.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-28/src/lib.rs}}
```

<span class="caption">Daftar 19-28: Versi sederhana dari definisi makro
`vec!`</span>

> Catatan: Definisi aktual dari makro `vec!` di pustaka standar menyertakan
> kode untuk mengalokasikan jumlah memori yang tepat di awal. Kode tersebut
> adalah optimasi yang tidak kami sertakan di sini agar contohnya lebih
> sederhana.

Anotasi `#[macro_export]` menunjukkan bahwa makro ini harus tersedia kapan pun
crate tempat makro didefinisikan dibawa ke dalam cakupan. Tanpa anotasi ini,
makro tidak dapat dibawa ke dalam cakupan.

Kita kemudian memulai definisi makro dengan `macro_rules!` dan nama makro yang
kita definisikan _tanpa_ tanda seru. Nama tersebut, dalam hal ini `vec`, diikuti
oleh tanda kurung kurawal yang menandai tubuh definisi makro.

Struktur dalam tubuh `vec!` mirip dengan struktur ekspresi `match`. Di sini kita
memiliki satu cabang dengan pola `( $( $x:expr ),* )`, diikuti oleh `=>` dan
blok kode yang berasosiasi dengan pola ini. Jika pola cocok, blok kode yang
berasosiasi akan dihasilkan. Mengingat ini adalah satu-satunya pola dalam makro
ini, hanya ada satu cara yang valid untuk mencocokkan; pola lain apa pun akan
menghasilkan kesalahan. Makro yang lebih kompleks akan memiliki lebih dari satu
cabang.

Sintaks pola yang valid dalam definisi makro berbeda dengan sintaks pola yang
dibahas di Bab 18 karena pola makro dicocokkan terhadap struktur kode Rust,
bukan terhadap nilai. Mari kita telusuri arti bagian-bagian pola pada Daftar
19-28; untuk sintaks pola makro yang lengkap, lihat [Referensi Rust][ref].

Pertama, kita menggunakan sepasang tanda kurung untuk melingkupi keseluruhan
pola. Kita menggunakan tanda dolar (`$`) untuk mendeklarasikan variabel dalam
sistem makro yang akan menampung kode Rust yang cocok dengan pola. Tanda dolar
memperjelas bahwa ini adalah variabel makro, bukan variabel Rust biasa.
Berikutnya adalah sepasang tanda kurung yang menangkap nilai-nilai yang cocok
dengan pola di dalam tanda kurung untuk digunakan dalam kode pengganti. Di
dalam `$()` terdapat `$x:expr`, yang cocok dengan ekspresi Rust apa pun dan
memberi ekspresi tersebut nama `$x`.

Tanda koma setelah `$()` menunjukkan bahwa karakter pemisah koma literal dapat
secara opsional muncul setelah kode yang cocok dengan kode di dalam `$()`.
Tanda `*` menentukan bahwa pola tersebut cocok dengan nol atau lebih dari apa
pun yang mendahului `*`.

Ketika kita memanggil makro ini dengan `vec![1, 2, 3];`, pola `$x` cocok tiga
kali dengan tiga ekspresi `1`, `2`, dan `3`.

Sekarang mari kita lihat pola di dalam tubuh kode yang berasosiasi dengan cabang
ini: `temp_vec.push()` di dalam `$()*` dihasilkan untuk setiap bagian yang cocok
dengan `$()` pada pola sebanyak nol atau lebih kali tergantung pada berapa kali
pola tersebut cocok. `$x` diganti dengan setiap ekspresi yang cocok. Ketika
kita memanggil makro ini dengan `vec![1, 2, 3];`, kode yang dihasilkan untuk
menggantikan pemanggilan makro ini adalah sebagai berikut:

```rust,ignore
{
    let mut temp_vec = Vec::new();
    temp_vec.push(1);
    temp_vec.push(2);
    temp_vec.push(3);
    temp_vec
}
```

Kita telah mendefinisikan makro yang dapat menerima sejumlah argumen dari tipe
apa pun dan dapat menghasilkan kode untuk membuat vector yang berisi
elemen-elemen yang ditentukan.

Untuk mempelajari lebih lanjut tentang cara menulis makro, bacalah dokumentasi
daring atau sumber daya lain, seperti [“The Little Book of Rust
Macros”][tlborm] yang dimulai oleh Daniel Keep dan dilanjutkan oleh Lukas
Wirth.

### Makro Prosedural untuk Menghasilkan Kode dari Atribut

Bentuk kedua dari makro adalah _makro prosedural_, yang bertindak lebih seperti
fungsi (dan merupakan jenis prosedur). Makro prosedural menerima sejumlah kode
sebagai masukan, beroperasi pada kode tersebut, dan menghasilkan sejumlah kode
sebagai keluaran alih-alih mencocokkan terhadap pola dan mengganti kode dengan
kode lain seperti yang dilakukan makro deklaratif. Tiga jenis makro prosedural
adalah custom derive, attribute-like, dan function-like, dan semuanya bekerja
dengan cara yang serupa.

Saat membuat makro prosedural, definisinya harus berada di dalam crate-nya
sendiri dengan tipe crate khusus. Hal ini disebabkan oleh alasan teknis yang
kompleks yang kami harap dapat dihilangkan di masa mendatang. Pada Daftar 19-29,
kami menunjukkan cara mendefinisikan makro prosedural, di mana `some_attribute`
adalah placeholder untuk menggunakan variasi makro tertentu.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore
use proc_macro;

#[some_attribute]
pub fn some_name(input: TokenStream) -> TokenStream {
}
```

<span class="caption">Daftar 19-29: Contoh pendefinisian makro
prosedural</span>

Fungsi yang mendefinisikan makro prosedural menerima `TokenStream` sebagai
masukan dan menghasilkan `TokenStream` sebagai keluaran. Tipe `TokenStream`
didefinisikan oleh crate `proc_macro` yang disertakan bersama Rust dan
merepresentasikan urutan token. Ini adalah inti dari makro: kode sumber yang
sedang diproses oleh makro membentuk `TokenStream` masukan, dan kode yang
dihasilkan makro adalah `TokenStream` keluaran. Fungsi tersebut juga memiliki
atribut yang melekat padanya yang menentukan jenis makro prosedural apa yang
sedang kita buat. Kita dapat memiliki beberapa jenis makro prosedural di dalam
crate yang sama.

Mari kita lihat berbagai jenis makro prosedural. Kita akan mulai dengan makro
custom derive dan kemudian menjelaskan perbedaan kecil yang membuat bentuk
lainnya berbeda.

### Cara Menulis Makro `derive` Kustom

Mari kita buat crate bernama `hello_macro` yang mendefinisikan trait bernama
`HelloMacro` dengan satu fungsi terkait bernama `hello_macro`. Alih-alih
membuat pengguna kita mengimplementasikan trait `HelloMacro` untuk setiap tipe
mereka, kita akan menyediakan makro prosedural sehingga pengguna dapat memberi
anotasi pada tipe mereka dengan `#[derive(HelloMacro)]` untuk mendapatkan
implementasi default dari fungsi `hello_macro`. Implementasi default tersebut
akan mencetak `Hello, Macro! My name is TypeName!` di mana `TypeName` adalah
nama tipe tempat trait ini didefinisikan. Dengan kata lain, kita akan menulis
crate yang memungkinkan pemrogram lain menulis kode seperti Daftar 19-30
menggunakan crate kita.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-30/src/main.rs}}
```

<span class="caption">Daftar 19-30: Kode yang akan dapat ditulis oleh pengguna
crate kita saat menggunakan makro prosedural kita</span>

Kode ini akan mencetak `Hello, Macro! My name is Pancakes!` setelah kita selesai.
Langkah pertama adalah membuat library crate baru, seperti ini:

```console
$ cargo new hello_macro --lib
```

Selanjutnya, kita akan mendefinisikan trait `HelloMacro` dan fungsi terkaitnya:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-20-impl-hellomacro-for-pancakes/hello_macro/src/lib.rs}}
```

Kita memiliki sebuah trait dan fungsinya. Pada titik ini, pengguna crate kita
sudah dapat mengimplementasikan trait tersebut untuk mencapai fungsionalitas
yang diinginkan, seperti ini:

```rust,ignore
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-20-impl-hellomacro-for-pancakes/pancakes/src/main.rs}}
```

Namun, mereka harus menulis blok implementasi untuk setiap tipe yang ingin
mereka gunakan bersama `hello_macro`; kita ingin membebaskan mereka dari keharusan
melakukan pekerjaan ini.

Selain itu, kita belum dapat memberikan implementasi default pada fungsi
`hello_macro` yang akan mencetak nama tipe tempat trait tersebut
diimplementasikan: Rust tidak memiliki kemampuan refleksi, sehingga ia tidak
dapat mencari tahu nama tipe pada waktu proses. Kita memerlukan makro untuk
menghasilkan kode pada waktu kompilasi.

Langkah berikutnya adalah mendefinisikan makro prosedural. Pada saat penulisan
ini, makro prosedural harus berada di dalam crate-nya sendiri. Pada akhirnya,
batasan ini mungkin akan dicabut. Konvensi untuk menyusun crate dan crate makro
adalah sebagai berikut: untuk crate bernama `foo`, crate makro prosedural custom
derive disebut `foo_derive`. Mari kita mulai crate baru bernama
`hello_macro_derive` di dalam proyek `hello_macro` kita:

```console
$ cargo new hello_macro_derive --lib
```

Kedua crate kita saling terkait erat, jadi kita membuat crate makro prosedural
di dalam direktori crate `hello_macro` kita. Jika kita mengubah definisi trait
di `hello_macro`, kita harus mengubah implementasi makro prosedural di
`hello_macro_derive` juga. Kedua crate tersebut perlu diterbitkan secara
terpisah, dan pemrogram yang menggunakan crate ini perlu menambahkan keduanya
sebagai dependensi serta membawa keduanya ke dalam cakupan. Kita sebenarnya bisa
membuat crate `hello_macro` menggunakan `hello_macro_derive` sebagai dependensi
dan mengekspor ulang kode makro proseduralnya. Namun, cara kita menyusun proyek
ini memungkinkan pemrogram menggunakan `hello_macro` meskipun mereka tidak
menginginkan fungsionalitas `derive`.

Kita perlu mendeklarasikan crate `hello_macro_derive` sebagai crate makro
prosedural. Kita juga memerlukan fungsionalitas dari crate `syn` dan `quote`,
seperti yang akan Anda lihat sebentar lagi, sehingga kita perlu menambahkannya
sebagai dependensi. Tambahkan baris berikut ke file _Cargo.toml_ untuk
`hello_macro_derive`:

<span class="filename">Nama file: hello_macro_derive/Cargo.toml</span>

```toml
{{#include ../../listings/ch19-advanced-features/listing-19-31/hello_macro/hello_macro_derive/Cargo.toml:6:12}}
```

Untuk mulai mendefinisikan makro prosedural, letakkan kode pada Daftar 19-31 ke
dalam file _src/lib.rs_ Anda untuk crate `hello_macro_derive`. Perhatikan bahwa
kode ini tidak akan terkompilasi sampai kita menambahkan definisi untuk fungsi
`impl_hello_macro`.

<span class="filename">Nama file: hello_macro_derive/src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-31/hello_macro/hello_macro_derive/src/lib.rs}}
```

<span class="caption">Daftar 19-31: Kode yang akan dibutuhkan oleh sebagian
besar crate makro prosedural untuk memproses kode Rust</span>

Perhatikan bahwa kita telah memisahkan kode ke dalam fungsi
`hello_macro_derive`, yang bertanggung jawab mem-parse `TokenStream`, dan fungsi
`impl_hello_macro`, yang bertanggung jawab mentransformasi pohon sintaks: hal
ini membuat penulisan makro prosedural menjadi lebih nyaman. Kode pada fungsi
luar (`hello_macro_derive` dalam kasus ini) akan sama untuk hampir setiap crate
makro prosedural yang Anda lihat atau buat. Kode yang Anda tentukan di dalam
tubuh fungsi dalam (`impl_hello_macro` dalam kasus ini) akan berbeda tergantung
pada tujuan makro prosedural Anda.

Kita telah memperkenalkan tiga crate baru: `proc_macro`, [`syn`], dan [`quote`].
Crate `proc_macro` sudah disertakan bersama Rust, jadi kita tidak perlu
menambahkannya ke dependensi di _Cargo.toml_. Crate `proc_macro` adalah API
kompiler yang memungkinkan kita membaca dan memanipulasi kode Rust dari kode
kita.

Crate `syn` mem-parse kode Rust dari string menjadi struktur data yang dapat
kita operasikan. Crate `quote` mengubah struktur data `syn` kembali menjadi
kode Rust. Crate-crate ini membuat proses parsing segala jenis kode Rust yang
mungkin ingin kita tangani menjadi jauh lebih sederhana: menulis parser lengkap
untuk kode Rust bukanlah tugas yang mudah.

Fungsi `hello_macro_derive` akan dipanggil ketika pengguna pustaka kita
menentukan `#[derive(HelloMacro)]` pada suatu tipe. Hal ini dimungkinkan karena
kita telah memberi anotasi `proc_macro_derive` pada fungsi `hello_macro_derive`
di sini dan menentukan nama `HelloMacro`, yang cocok dengan nama trait kita; ini
adalah konvensi yang diikuti oleh sebagian besar makro prosedural.

Fungsi `hello_macro_derive` pertama-tama mengonversi `input` dari `TokenStream`
menjadi struktur data yang kemudian dapat kita interpretasikan dan operasikan. Di
sinilah `syn` berperan. Fungsi `parse` dalam `syn` menerima `TokenStream` dan
mengembalikan struct `DeriveInput` yang merepresentasikan kode Rust yang telah
di-parse. Daftar 19-32 menunjukkan bagian-bagian relevan dari struct
`DeriveInput` yang kita dapatkan dari mem-parse string `struct Pancakes;`:

```rust,ignore
DeriveInput {
    // --snip--

    ident: Ident {
        ident: "Pancakes",
        span: #0 bytes(95..103)
    },
    data: Struct(
        DataStruct {
            struct_token: Struct,
            fields: Unit,
            semi_token: Some(
                Semi
            )
        }
    )
}
```

<span class="caption">Daftar 19-32: Instance `DeriveInput` yang kita dapatkan
saat mem-parse kode yang memiliki atribut makro pada Daftar 19-30</span>

Field-field dari struct ini menunjukkan bahwa kode Rust yang telah kita parse
adalah unit struct dengan `ident` (identifier, yang berarti nama) `Pancakes`.
Ada lebih banyak field pada struct ini untuk mendeskripsikan segala macam kode
Rust; periksa [dokumentasi `syn` untuk `DeriveInput`][syn-docs] untuk informasi
lebih lanjut.

Sebentar lagi kita akan mendefinisikan fungsi `impl_hello_macro`, di mana kita
akan membangun kode Rust baru yang ingin kita sertakan. Namun sebelum
melakukannya, perhatikan bahwa keluaran untuk makro derive kita juga berupa
`TokenStream`. `TokenStream` yang dikembalikan ditambahkan ke kode yang ditulis
oleh pengguna crate kita, sehingga ketika mereka mengompilasi crate mereka,
mereka akan mendapatkan fungsionalitas tambahan yang kita sediakan dalam
`TokenStream` yang telah dimodifikasi tersebut.

Anda mungkin memperhatikan bahwa kita memanggil `unwrap` untuk membuat fungsi
`hello_macro_derive` panik jika pemanggilan fungsi `syn::parse` gagal di sini.
Makro prosedural kita perlu panik saat terjadi kesalahan karena fungsi
`proc_macro_derive` harus mengembalikan `TokenStream` alih-alih `Result` agar
sesuai dengan API makro prosedural. Kami telah menyederhanakan contoh ini dengan
menggunakan `unwrap`; dalam kode produksi, Anda harus memberikan pesan kesalahan
yang lebih spesifik tentang apa yang salah dengan menggunakan `panic!` atau
`expect`.

Sekarang setelah kita memiliki kode untuk mengubah kode Rust yang diberi anotasi
dari `TokenStream` menjadi instance `DeriveInput`, mari kita hasilkan kode yang
mengimplementasikan trait `HelloMacro` pada tipe yang diberi anotasi, seperti
yang ditunjukkan pada Daftar 19-33.

<span class="filename">Nama file: hello_macro_derive/src/lib.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-33/hello_macro/hello_macro_derive/src/lib.rs:here}}
```

<span class="caption">Daftar 19-33: Mengimplementasikan trait `HelloMacro`
menggunakan kode Rust yang telah di-parse</span>

Kita mendapatkan instance struct `Ident` yang berisi nama (identifier) dari tipe
yang diberi anotasi menggunakan `ast.ident`. Struct pada Daftar 19-32
menunjukkan bahwa ketika kita menjalankan fungsi `impl_hello_macro` pada kode
di Daftar 19-30, `ident` yang kita dapatkan akan memiliki field `ident` bernilai
`"Pancakes"`. Jadi, variabel `name` pada Daftar 19-33 akan berisi instance
struct `Ident` yang, ketika dicetak, akan menjadi string `"Pancakes"`, nama
struct pada Daftar 19-30.

Makro `quote!` memungkinkan kita mendefinisikan kode Rust yang ingin kita
kembalikan. Kompiler mengharapkan sesuatu yang berbeda dari hasil langsung
eksekusi makro `quote!`, jadi kita perlu mengonversinya menjadi `TokenStream`.
Kita melakukan ini dengan memanggil method `into`, yang mengonsumsi representasi
perantara ini dan mengembalikan nilai bertipe `TokenStream` yang diperlukan.

Makro `quote!` juga menyediakan mekanisme templating yang sangat keren: kita
dapat memasukkan `#name`, dan `quote!` akan menggantinya dengan nilai dalam
variabel `name`. Anda bahkan dapat melakukan beberapa pengulangan yang mirip
dengan cara kerja makro biasa. Lihat [dokumentasi crate `quote`][quote-docs]
untuk pengantar yang mendalam.

Kita ingin makro prosedural kita menghasilkan implementasi trait `HelloMacro`
untuk tipe yang diberi anotasi oleh pengguna, yang bisa kita dapatkan dengan
menggunakan `#name`. Implementasi trait tersebut memiliki satu fungsi
`hello_macro`, yang tubuhnya berisi fungsionalitas yang ingin kita sediakan:
mencetak `Hello, Macro! My name is` diikuti nama tipe yang diberi anotasi.

Makro `stringify!` yang digunakan di sini sudah terpasang di dalam Rust. Ia
menerima ekspresi Rust, seperti `1 + 2`, dan pada waktu kompilasi mengubah
ekspresi tersebut menjadi string literal, seperti `"1 + 2"`. Ini berbeda dengan
`format!` atau `println!`, yaitu makro yang mengevaluasi ekspresi lalu mengubah
hasilnya menjadi `String`. Ada kemungkinan masukan `#name` merupakan ekspresi
yang harus dicetak secara literal, jadi kita menggunakan `stringify!`.
Menggunakan `stringify!` juga menghemat alokasi dengan mengonversi `#name`
menjadi string literal pada waktu kompilasi.

Pada titik ini, `cargo build` seharusnya selesai dengan sukses baik di
`hello_macro` maupun `hello_macro_derive`. Mari kita hubungkan crate-crate ini
ke kode pada Daftar 19-30 untuk melihat makro prosedural beraksi! Buat proyek
binari baru di direktori _projects_ Anda menggunakan `cargo new pancakes`. Kita
perlu menambahkan `hello_macro` dan `hello_macro_derive` sebagai dependensi di
_Cargo.toml_ milik crate `pancakes`. Jika Anda menerbitkan versi `hello_macro`
dan `hello_macro_derive` Anda ke [crates.io](https://crates.io/), keduanya akan
menjadi dependensi biasa; jika tidak, Anda dapat menentukannya sebagai
dependensi `path` sebagai berikut:

```toml
{{#include ../../listings/ch19-advanced-features/no-listing-21-pancakes/pancakes/Cargo.toml:7:9}}
```

Masukkan kode pada Daftar 19-30 ke dalam _src/main.rs_, dan jalankan `cargo run`:
ia seharusnya mencetak `Hello, Macro! My name is Pancakes!` Implementasi trait
`HelloMacro` dari makro prosedural telah disertakan tanpa crate `pancakes` perlu
mengimplementasikannya; `#[derive(HelloMacro)]` menambahkan implementasi trait
tersebut.

Selanjutnya, mari kita eksplorasi bagaimana jenis makro prosedural lainnya
berbeda dari makro custom derive.

### Makro Mirip Atribut (_Attribute-like_)

Makro mirip atribut (_attribute-like macros_) mirip dengan makro custom derive,
tetapi alih-alih menghasilkan kode untuk atribut `derive`, makro ini
memungkinkan Anda membuat atribut baru. Makro ini juga lebih fleksibel: `derive`
hanya bekerja untuk struct dan enum; atribut dapat diterapkan ke item lain
juga, seperti fungsi. Berikut adalah contoh penggunaan makro mirip atribut:
katakanlah Anda memiliki atribut bernama `route` yang memberi anotasi pada
fungsi saat menggunakan framework aplikasi web:

```rust,ignore
#[route(GET, "/")]
fn index() {
```

Atribut `#[route]` ini akan didefinisikan oleh framework sebagai makro
prosedural. Signature dari fungsi definisi makro tersebut akan terlihat seperti
ini:

```rust,ignore
#[proc_macro_attribute]
pub fn route(attr: TokenStream, item: TokenStream) -> TokenStream {
```

Di sini, kita memiliki dua parameter bertipe `TokenStream`. Yang pertama adalah
untuk isi atribut: bagian `GET, "/"`. Yang kedua adalah tubuh dari item tempat
atribut tersebut ditempelkan: dalam kasus ini, `fn index() {}` dan sisa tubuh
fungsinya.

Selain itu, makro mirip atribut bekerja dengan cara yang sama seperti makro
custom derive: Anda membuat crate dengan tipe crate `proc-macro` dan
mengimplementasikan fungsi yang menghasilkan kode yang Anda inginkan!

### Makro Mirip Fungsi (_Function-like_)

Makro mirip fungsi (_function-like macros_) mendefinisikan makro yang terlihat
seperti pemanggilan fungsi. Mirip dengan makro `macro_rules!`, makro ini lebih
fleksibel daripada fungsi; misalnya, ia dapat menerima jumlah argumen yang tidak
diketahui. Namun, makro `macro_rules!` hanya dapat didefinisikan menggunakan
sintaks mirip `match` yang telah kita bahas pada bagian [“Makro Deklaratif
dengan `macro_rules!` untuk Metaprogramming Umum”][decl]<!-- ignore -->
sebelumnya. Makro mirip fungsi menerima parameter `TokenStream` dan definisinya
memanipulasi `TokenStream` tersebut menggunakan kode Rust sebagaimana dua jenis
makro prosedural lainnya. Contoh dari makro mirip fungsi adalah makro `sql!`
yang mungkin dipanggil seperti ini:

```rust,ignore
let sql = sql!(SELECT * FROM posts WHERE id=1);
```

Makro ini akan mem-parse pernyataan SQL di dalamnya dan memeriksa apakah
pernyataan tersebut benar secara sintaksis, yang merupakan pemrosesan yang jauh
lebih kompleks daripada yang dapat dilakukan makro `macro_rules!`. Makro `sql!`
akan didefinisikan seperti ini:

```rust,ignore
#[proc_macro]
pub fn sql(input: TokenStream) -> TokenStream {
```

Definisi ini mirip dengan signature makro custom derive: kita menerima token
yang berada di dalam tanda kurung dan mengembalikan kode yang ingin kita
hasilkan.

## Ringkasan

Wah! Sekarang Anda memiliki beberapa fitur Rust di dalam kotak peralatan Anda
yang kemungkinan tidak akan sering Anda gunakan, tetapi Anda akan tahu bahwa
fitur-fitur itu tersedia dalam keadaan yang sangat khusus. Kami telah
memperkenalkan beberapa topik kompleks sehingga ketika Anda menemukannya dalam
saran pesan kesalahan atau dalam kode orang lain, Anda akan dapat mengenali
konsep dan sintaks ini. Gunakan bab ini sebagai referensi untuk memandu Anda
menuju solusi.

Selanjutnya, kita akan mempraktikkan semua yang telah kita bahas di sepanjang
buku ini dan mengerjakan satu proyek lagi!

[ref]: ../reference/macros-by-example.html
[tlborm]: https://veykril.github.io/tlborm/
[`syn`]: https://crates.io/crates/syn
[`quote`]: https://crates.io/crates/quote
[syn-docs]: https://docs.rs/syn/1.0/syn/struct.DeriveInput.html
[quote-docs]: https://docs.rs/quote
[decl]: #makro-deklaratif-dengan-macro_rules-untuk-metaprogramming-umum
