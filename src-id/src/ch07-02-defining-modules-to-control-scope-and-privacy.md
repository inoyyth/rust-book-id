## Mendefinisikan Modul untuk Mengontrol Ruang Lingkup dan Privasi

Di bagian ini, kita akan membahas tentang modul dan bagian lain dari sistem
modul, yaitu _jalur_ (_paths_) yang memungkinkan Anda menamai item; kata kunci
`use` yang membawa suatu jalur ke dalam cakupan; dan kata kunci `pub` untuk
membuat item menjadi publik. Kami juga akan membahas kata kunci `as`, package
eksternal, dan operator glob.

Pertama, kita akan mulai dengan daftar aturan sebagai referensi cepat saat Anda
mengorganisasi kode Anda di masa mendatang. Kemudian kita akan menjelaskan setiap
aturan secara mendetail.

### Lembar Contekan Modul

Di sini kami menyediakan referensi cepat tentang cara kerja modul, jalur, kata
kunci `use`, dan kata kunci `pub` di dalam kompiler, serta cara sebagian besar
pengembang mengorganisasi kode mereka. Kita akan membahas contoh untuk setiap
aturan ini di sepanjang bab ini, tetapi tempat ini sangat cocok untuk dijadikan
pengingat mengenai cara kerja modul.

- **Mulai dari crate root**: Saat mengompilasi sebuah crate, kompiler pertama
  kali melihat file crate root (biasanya _src/lib.rs_ untuk library crate atau
  _src/main.rs_ untuk binary crate) untuk mencari kode yang akan dikompilasi.
- **Mendeklarasikan modul**: Di dalam file crate root, Anda dapat
  mendeklarasikan modul baru; misalnya, Anda mendeklarasikan modul “garden”
  dengan `mod garden;`. Kompiler akan mencari kode modul tersebut di
  tempat-tempat berikut:
  - Secara inline, di dalam tanda kurung kurawal yang menggantikan titik koma
    setelah `mod garden`
  - Di dalam file _src/garden.rs_
  - Di dalam file _src/garden/mod.rs_
- **Mendeklarasikan submodul**: Di dalam file apa pun selain crate root, Anda
  dapat mendeklarasikan submodul. Misalnya, Anda mungkin mendeklarasikan
  `mod vegetables;` di _src/garden.rs_. Kompiler akan mencari kode submodul
  tersebut di dalam direktori yang dinamai sesuai modul induknya di
  tempat-tempat berikut:
  - Secara inline, langsung setelah `mod vegetables`, di dalam tanda kurung
    kurawal alih-alih titik koma
  - Di dalam file _src/garden/vegetables.rs_
  - Di dalam file _src/garden/vegetables/mod.rs_
- **Jalur menuju kode dalam modul**: Setelah sebuah modul menjadi bagian dari
  crate Anda, Anda dapat merujuk ke kode dalam modul tersebut dari mana saja di
  dalam crate yang sama, selama aturan privasi mengizinkan, menggunakan jalur
  ke kode tersebut. Misalnya, tipe `Asparagus` dalam modul garden vegetables
  dapat ditemukan di `crate::garden::vegetables::Asparagus`.
- **Privat vs publik**: Kode di dalam sebuah modul bersifat privat terhadap
  modul induknya secara bawaan. Untuk menjadikan sebuah modul bersifat publik,
  deklarasikan dengan `pub mod` alih-alih `mod`. Untuk menjadikan item di dalam
  modul publik bersifat publik juga, gunakan `pub` sebelum deklarasinya.
- **Kata kunci `use`**: Di dalam suatu cakupan, kata kunci `use` membuat jalan
  pintas ke item untuk mengurangi pengulangan jalur yang panjang. Di cakupan
  mana pun yang dapat merujuk ke `crate::garden::vegetables::Asparagus`, Anda
  dapat membuat jalan pintas dengan `use crate::garden::vegetables::Asparagus;`
  dan sejak saat itu Anda hanya perlu menulis `Asparagus` untuk menggunakan
  tipe tersebut di dalam cakupan tersebut.

Di sini kita membuat sebuah binary crate bernama `backyard` yang
mengilustrasikan aturan-aturan ini. Direktori crate tersebut, yang juga bernama
`backyard`, berisi file dan direktori berikut:

```text
backyard
├── Cargo.lock
├── Cargo.toml
└── src
    ├── garden
    │   └── vegetables.rs
    ├── garden.rs
    └── main.rs
```

File crate root dalam kasus ini adalah _src/main.rs_, dan berisi:

<span class="filename">Nama file: src/main.rs</span>

```rust,noplayground,ignore
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/quick-reference-example/src/main.rs}}
```

Baris `pub mod garden;` memberi tahu kompiler untuk menyertakan kode yang
ditemukannya di _src/garden.rs_, yaitu:

<span class="filename">Nama file: src/garden.rs</span>

```rust,noplayground,ignore
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/quick-reference-example/src/garden.rs}}
```

Di sini, `pub mod vegetables;` berarti kode di _src/garden/vegetables.rs_ juga
disertakan. Kode tersebut adalah:

```rust,noplayground,ignore
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/quick-reference-example/src/garden/vegetables.rs}}
```

Sekarang mari kita masuk ke detail aturan-aturan ini dan mendemonstrasikannya
dalam aksi!

### Mengelompokkan Kode Terkait di dalam Modul

_Modul_ memungkinkan kita mengorganisasi kode di dalam sebuah crate agar mudah
dibaca dan mudah digunakan kembali. Modul juga memungkinkan kita mengontrol
_privasi_ item, karena kode di dalam modul bersifat privat secara bawaan. Item
privat adalah detail implementasi internal yang tidak tersedia untuk penggunaan
dari luar. Kita dapat memilih untuk menjadikan modul dan item di dalamnya
bersifat publik, yang mengeksposnya agar kode eksternal dapat menggunakan dan
bergantung padanya.

Sebagai contoh, mari kita tulis sebuah library crate yang menyediakan
fungsionalitas sebuah restoran. Kita akan mendefinisikan tanda tangan fungsi
(*function signatures*) tetapi membiarkan tubuhnya kosong untuk berfokus pada
organisasi kode, alih-alih implementasi sebuah restoran.

Dalam industri restoran, beberapa bagian restoran disebut sebagai _front of
house_ (bagian depan) dan bagian lainnya sebagai _back of house_ (bagian
belakang). Front of house adalah tempat pelanggan berada; ini mencakup tempat
pramusaji menerima dan mendudukkan pelanggan, pelayan mencatat pesanan dan
pembayaran, serta bartender membuat minuman. Back of house adalah tempat para
koki dan juru masak bekerja di dapur, pencuci piring membersihkan peralatan, dan
manajer melakukan pekerjaan administratif.

Untuk menyusun crate kita dengan cara ini, kita dapat mengorganisasi
fungsi-fungsinya ke dalam modul bersarang. Buat library baru bernama
`restaurant` dengan menjalankan `cargo new restaurant --lib`; lalu masukkan
kode pada Daftar 7-1 ke dalam _src/lib.rs_ untuk mendefinisikan beberapa modul
dan tanda tangan fungsi. Berikut adalah bagian front of house:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-01/src/lib.rs}}
```

<span class="caption">Daftar 7-1: Modul `front_of_house` yang berisi modul lain
yang di dalamnya berisi fungsi-fungsi</span>

Kita mendefinisikan sebuah modul dengan kata kunci `mod` diikuti dengan nama
modul (dalam kasus ini, `front_of_house`). Tubuh modul kemudian berada di dalam
tanda kurung kurawal. Di dalam modul, kita dapat menempatkan modul lain, seperti
dalam kasus ini dengan modul `hosting` dan `serving`. Modul juga dapat menampung
definisi untuk item lain, seperti struct, enum, konstanta, trait, dan—seperti
pada Daftar 7-1—fungsi.

Dengan menggunakan modul, kita dapat mengelompokkan definisi-definisi terkait
bersama-sama dan menamai alasan mengapa mereka terkait. Pemrogram yang
menggunakan kode ini dapat menavigasi kode berdasarkan kelompoknya alih-alih
harus membaca seluruh definisi, sehingga lebih mudah menemukan definisi yang
relevan bagi mereka. Pemrogram yang menambahkan fungsionalitas baru ke kode ini
akan tahu di mana harus menempatkan kode agar program tetap terorganisasi.

Sebelumnya, kita menyebutkan bahwa _src/main.rs_ dan _src/lib.rs_ disebut crate
roots. Alasan penamaan tersebut adalah karena isi dari salah satu dari kedua
file tersebut membentuk sebuah modul bernama `crate` di akar struktur modul
crate tersebut, yang dikenal sebagai _pohon modul_ (*module tree*).

Daftar 7-2 menunjukkan pohon modul untuk struktur pada Daftar 7-1.

```text
crate
 └── front_of_house
     ├── hosting
     │   ├── add_to_waitlist
     │   └── seat_at_table
     └── serving
         ├── take_order
         ├── serve_order
         └── take_payment
```

<span class="caption">Daftar 7-2: Pohon modul untuk kode pada Daftar 7-1</span>

Pohon ini menunjukkan bagaimana beberapa modul bersarang di dalam modul lain;
misalnya, `hosting` bersarang di dalam `front_of_house`. Pohon ini juga
menunjukkan bahwa beberapa modul merupakan _saudara_ (*siblings*) satu sama
lain, yang berarti mereka didefinisikan dalam modul yang sama; `hosting` dan
`serving` adalah saudara yang didefinisikan di dalam `front_of_house`. Jika
modul A berada di dalam modul B, kita mengatakan bahwa modul A adalah _anak_
(*child*) dari modul B dan bahwa modul B adalah _induk_ (*parent*) dari modul
A. Perhatikan bahwa seluruh pohon modul berakar di bawah modul implisit bernama
`crate`.

Pohon modul mungkin mengingatkan Anda pada pohon direktori sistem file di
komputer Anda; ini adalah perbandingan yang sangat tepat! Sama seperti direktori
di dalam sistem file, Anda menggunakan modul untuk mengorganisasi kode Anda.
Dan sama seperti file di dalam direktori, kita memerlukan cara untuk menemukan
modul-modul kita.
