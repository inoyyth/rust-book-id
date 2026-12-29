## Aliran Kontrol Ringkas dengan `if let`

Sintaks `if let` memungkinkan Anda menggabungkan `if` dan `let` menjadi cara
yang tidak terlalu bertele-tele untuk menangani nilai yang cocok dengan satu
pola sambil mengabaikan sisanya. Pertimbangkan program pada Daftar 6-6 yang
mencocokkan nilai `Option<u8>` dalam variabel `config_max` tetapi hanya ingin
mengeksekusi kode jika nilainya adalah varian `Some`.

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/listing-06-06/src/main.rs:here}}
```

<span class="caption">Daftar 6-6: Sebuah `match` yang hanya peduli untuk
mengeksekusi kode ketika nilainya adalah `Some`</span>

Jika nilainya adalah `Some`, kita mencetak nilai di dalam varian `Some` dengan
mengikat nilai tersebut ke variabel `max` dalam pola. Kita tidak ingin
melakukan apa pun dengan nilai `None`. Untuk memenuhi syarat ekspresi `match`,
kita harus menambahkan `_ => ()` setelah memproses hanya satu varian, yang
merupakan kode boilerplate yang mengganggu untuk ditambahkan.

Sebagai gantinya, kita dapat menulis ini dengan cara yang lebih singkat
menggunakan `if let`. Kode berikut berperilaku sama dengan `match` pada
Daftar 6-6:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-12-if-let/src/main.rs:here}}
```

Sintaks `if let` menerima sebuah pola dan sebuah ekspresi yang dipisahkan oleh
tanda sama dengan. Cara kerjanya sama dengan `match`, di mana ekspresi tersebut
diberikan ke `match` dan polanya adalah lengan pertamanya. Dalam kasus ini,
polanya adalah `Some(max)`, dan `max` mengikat ke nilai di dalam `Some`. Kita
kemudian dapat menggunakan `max` di dalam badan blok `if let` dengan cara yang
sama seperti kita menggunakan `max` di dalam lengan `match` yang bersangkutan.
Kode di dalam blok `if let` tidak dijalankan jika nilainya tidak cocok dengan
pola tersebut.

Menggunakan `if let` berarti lebih sedikit mengetik, lebih sedikit indentasi,
dan lebih sedikit kode boilerplate. Namun, Anda kehilangan pemeriksaan
menyeluruh (_exhaustive checking_) yang diterapkan oleh `match`. Memilih antara
`match` dan `if let` bergantung pada apa yang Anda lakukan dalam situasi
tertentu dan apakah memperoleh keringkasan merupakan kompromi yang tepat untuk
kehilangan pemeriksaan menyeluruh.

Dengan kata lain, Anda dapat menganggap `if let` sebagai pemanis sintaks
(_syntax sugar_) untuk `match` yang menjalankan kode ketika nilai cocok dengan
satu pola lalu mengabaikan semua nilai lainnya.

Kita dapat menyertakan `else` bersama `if let`. Blok kode yang menyertai `else`
sama dengan blok kode yang akan menyertai kasus `_` dalam ekspresi `match` yang
setara dengan `if let` dan `else`. Ingat kembali definisi enum `Coin` pada
Daftar 6-4, di mana varian `Quarter` juga menyimpan nilai `UsState`. Jika kita
ingin menghitung semua koin selain quarter yang kita lihat sekaligus
mengumumkan negara bagian dari koin quarter tersebut, kita dapat melakukannya
dengan ekspresi `match`, seperti ini:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-13-count-and-announce-match/src/main.rs:here}}
```

Atau kita dapat menggunakan ekspresi `if let` dan `else`, seperti ini:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-14-count-and-announce-if-let-else/src/main.rs:here}}
```

Jika Anda berada dalam situasi di mana program Anda memiliki logika yang
terlalu bertele-tele untuk dinyatakan menggunakan `match`, ingatlah bahwa
`if let` juga ada di dalam kotak perkakas Rust Anda.

## Ringkasan

Kita sekarang telah membahas cara menggunakan enum untuk membuat tipe kustom
yang dapat berupa salah satu dari sekumpulan nilai yang terenumerasi. Kita
telah menunjukkan bagaimana tipe `Option<T>` dari pustaka standar membantu Anda
menggunakan sistem tipe untuk mencegah kesalahan. Ketika nilai enum memiliki
data di dalamnya, Anda dapat menggunakan `match` atau `if let` untuk
mengekstrak dan menggunakan nilai tersebut, bergantung pada berapa banyak kasus
yang perlu Anda tangani.

Program Rust Anda kini dapat menyatakan konsep-konsep dalam domain Anda
menggunakan struct dan enum. Membuat tipe kustom untuk digunakan dalam API Anda
memastikan keamanan tipe: kompiler akan memastikan bahwa fungsi Anda hanya
menerima nilai dengan tipe yang diharapkan oleh masing-masing fungsi.

Untuk menyediakan API yang terorganisasi dengan baik bagi pengguna Anda yang
mudah digunakan dan hanya mengekspos hal-hal yang benar-benar dibutuhkan
pengguna Anda, sekarang mari kita beralih ke modul-modul Rust.
