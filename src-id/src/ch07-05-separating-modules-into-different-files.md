## Memisahkan Modul menjadi File yang Berbeda

Sejauh ini, semua contoh dalam bab ini mendefinisikan beberapa modul dalam satu
file. Ketika modul menjadi besar, Anda mungkin ingin memindahkan definisinya ke
file terpisah agar kode lebih mudah dinavigasi.

Sebagai contoh, mari kita mulai dari kode pada Daftar 7-17 yang memiliki
beberapa modul restoran. Kita akan mengekstrak modul ke dalam file alih-alih
memiliki semua modul didefinisikan di dalam file crate root. Dalam kasus ini,
file crate root-nya adalah _src/lib.rs_, tetapi prosedur ini juga berfungsi
dengan binary crate yang file crate root-nya adalah _src/main.rs_.

Pertama, kita akan mengekstrak modul `front_of_house` ke filenya sendiri. Hapus
kode di dalam tanda kurung kurawal untuk modul `front_of_house`, hanya
menyisakan deklarasi `mod front_of_house;`, sehingga _src/lib.rs_ berisi kode
yang ditunjukkan pada Daftar 7-21. Perhatikan bahwa kode ini tidak akan
terkompilasi sampai kita membuat file _src/front_of_house.rs_ pada Daftar 7-22.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-21-and-22/src/lib.rs}}
```

<span class="caption">Daftar 7-21: Mendeklarasikan modul `front_of_house` yang
tubuhnya akan berada di _src/front_of_house.rs_</span>

Selanjutnya, tempatkan kode yang tadinya berada di dalam kurung kurawal ke
dalam file baru bernama _src/front_of_house.rs_, seperti yang ditunjukkan pada
Daftar 7-22. Kompiler tahu untuk mencari di file ini karena ia menemukan
deklarasi modul di crate root dengan nama `front_of_house`.

<span class="filename">Nama file: src/front_of_house.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-21-and-22/src/front_of_house.rs}}
```

<span class="caption">Daftar 7-22: Definisi di dalam modul `front_of_house` di
_src/front_of_house.rs_</span>

Perhatikan bahwa Anda hanya perlu memuat sebuah file menggunakan deklarasi
`mod` _satu kali_ di pohon modul Anda. Setelah kompiler mengetahui file
tersebut adalah bagian dari proyek (dan mengetahui di mana letak kode dalam
pohon modul karena di mana Anda meletakkan pernyataan `mod`), file lain di
proyek Anda harus merujuk ke kode file yang dimuat tersebut menggunakan jalur ke
tempat ia dideklarasikan, sebagaimana dibahas di bagian [“Jalur untuk Merujuk ke
Item di Pohon Modul”][paths]<!-- ignore -->. Dengan kata lain, `mod` _bukanlah_
operasi “include” yang mungkin pernah Anda lihat di bahasa pemrograman lain.

Selanjutnya, kita akan mengekstrak modul `hosting` ke filenya sendiri. Prosesnya
sedikit berbeda karena `hosting` adalah modul anak dari `front_of_house`, bukan
dari modul akar. Kita akan menempatkan file untuk `hosting` di direktori baru
yang akan dinamai sesuai leluhurnya di pohon modul, dalam kasus ini
_src/front_of_house/_.

Untuk mulai memindahkan `hosting`, kita mengubah _src/front_of_house.rs_ agar
hanya berisi deklarasi modul `hosting`:

<span class="filename">Nama file: src/front_of_house.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/no-listing-02-extracting-hosting/src/front_of_house.rs}}
```

Kemudian kita membuat direktori _src/front_of_house_ dan file _hosting.rs_
untuk menampung definisi yang dibuat di dalam modul `hosting`:

<span class="filename">Nama file: src/front_of_house/hosting.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/no-listing-02-extracting-hosting/src/front_of_house/hosting.rs}}
```

Jika kita malah meletakkan _hosting.rs_ di direktori _src_, kompiler akan
mengharapkan kode _hosting.rs_ berada di modul `hosting` yang dideklarasikan di
crate root, dan bukan dideklarasikan sebagai anak dari modul `front_of_house`.
Aturan kompiler mengenai file mana yang harus diperiksa untuk kode modul mana
membuat direktori dan file lebih sesuai dengan pohon modul.

> ### Jalur File Alternatif
>
> Sejauh ini kita telah membahas jalur file paling idiomatik yang digunakan
> kompiler Rust, tetapi Rust juga mendukung gaya jalur file yang lebih lama.
> Untuk modul bernama `front_of_house` yang dideklarasikan di crate root,
> kompiler akan mencari kode modul tersebut di:
>
> - _src/front_of_house.rs_ (yang kita bahas)
> - _src/front_of_house/mod.rs_ (gaya lama, jalur yang masih didukung)
>
> Untuk modul bernama `hosting` yang merupakan submodul dari `front_of_house`,
> kompiler akan mencari kode modul tersebut di:
>
> - _src/front_of_house/hosting.rs_ (yang kita bahas)
> - _src/front_of_house/hosting/mod.rs_ (gaya lama, jalur yang masih didukung)
>
> Jika Anda menggunakan kedua gaya untuk modul yang sama, Anda akan mendapatkan
> kesalahan kompiler. Menggunakan campuran kedua gaya untuk modul yang berbeda
> dalam proyek yang sama diperbolehkan, tetapi mungkin membingungkan bagi orang
> yang menavigasi proyek Anda.
>
> Kelemahan utama dari gaya yang menggunakan file bernama _mod.rs_ adalah proyek
> Anda dapat berakhir dengan banyak file bernama _mod.rs_, yang dapat
> membingungkan ketika Anda membukanya di editor secara bersamaan.

Kita telah memindahkan kode setiap modul ke file terpisah, dan pohon modulnya
tetap sama. Pemanggilan fungsi di `eat_at_restaurant` akan bekerja tanpa
modifikasi apa pun, meskipun definisinya berada di file yang berbeda. Teknik ini
memungkinkan Anda memindahkan modul ke file baru seiring ukurannya bertambah.

Perhatikan bahwa pernyataan `pub use crate::front_of_house::hosting` di
_src/lib.rs_ juga tidak berubah, dan `use` juga tidak berdampak pada file mana
yang dikompilasi sebagai bagian dari crate. Kata kunci `mod` mendeklarasikan
modul, dan Rust mencari di file dengan nama yang sama dengan modul untuk kode
yang masuk ke dalam modul tersebut.

## Ringkasan

Rust memungkinkan Anda membagi sebuah package menjadi beberapa crates dan
sebuah crate menjadi modul sehingga Anda dapat merujuk ke item yang
didefinisikan di satu modul dari modul lain. Anda dapat melakukannya dengan
menentukan jalur absolut atau relatif. Jalur-jalur ini dapat dibawa ke dalam
cakupan dengan pernyataan `use` sehingga Anda dapat menggunakan jalur yang lebih
pendek untuk beberapa kali penggunaan item di dalam cakupan tersebut. Kode
modul bersifat privat secara bawaan, tetapi Anda dapat membuat definisi menjadi
publik dengan menambahkan kata kunci `pub`.

Pada bab berikutnya, kita akan melihat beberapa struktur data koleksi di dalam
pustaka standar yang dapat Anda gunakan dalam kode Anda yang telah tertata rapi.

[paths]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
