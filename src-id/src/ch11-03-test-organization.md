## Organisasi Tes

Seperti yang disebutkan di awal bab ini, pengujian adalah disiplin ilmu yang
kompleks, dan orang yang berbeda menggunakan terminologi serta organisasi yang
berbeda pula. Komunitas Rust memandang tes dalam dua kategori utama: tes unit
(*unit tests*) dan tes integrasi (*integration tests*). _Tes unit_ berukuran
kecil dan lebih terfokus, menguji satu modul secara terisolasi pada satu
waktu, serta dapat menguji antarmuka privat. _Tes integrasi_ sepenuhnya berada
di luar pustaka Anda dan menggunakan kode Anda dengan cara yang sama seperti
kode eksternal lainnya, hanya menggunakan antarmuka publik dan berpotensi
menguji beberapa modul dalam setiap tes.

Menulis kedua jenis tes tersebut penting untuk memastikan bagian-bagian pustaka
Anda melakukan apa yang Anda harapkan, baik secara terpisah maupun bersama-sama.

### Tes Unit

Tujuan tes unit adalah untuk menguji setiap unit kode secara terisolasi dari
kode lainnya guna menentukan dengan cepat di mana kode berfungsi dan di mana
kode tidak berfungsi seperti yang diharapkan. Anda akan meletakkan tes unit di
direktori _src_ pada setiap file bersama kode yang sedang diujinya. Konvensinya
adalah membuat modul bernama `tests` di setiap file untuk menampung fungsi-fungsi
tes dan menganotasi modul tersebut dengan `cfg(test)`.

#### Modul Tests dan `#[cfg(test)]`

Anotasi `#[cfg(test)]` pada modul tests memberi tahu Rust untuk mengompilasi dan
menjalankan kode tes hanya saat Anda menjalankan `cargo test`, bukan saat Anda
menjalankan `cargo build`. Ini menghemat waktu kompilasi ketika Anda hanya
ingin membangun pustaka dan menghemat ruang pada artifak hasil kompilasi karena
tes tidak ikut disertakan. Anda akan melihat bahwa karena tes integrasi berada
di direktori yang berbeda, tes tersebut tidak memerlukan anotasi `#[cfg(test)]`.
Namun, karena tes unit berada dalam file yang sama dengan kodenya, Anda akan
menggunakan `#[cfg(test)]` untuk menentukan bahwa tes tersebut tidak boleh
disertakan dalam hasil kompilasi.

Ingat kembali bahwa ketika kita membuat proyek `adder` baru di bagian pertama
bab ini, Cargo membuatkan kode ini untuk kita:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/listing-11-01/src/lib.rs}}
```

Kode ini adalah modul tes yang dibuat secara otomatis. Atribut `cfg` merupakan
singkatan dari _configuration_ dan memberi tahu Rust bahwa item berikutnya hanya
boleh disertakan jika opsi konfigurasi tertentu diberikan. Dalam kasus ini,
opsi konfigurasinya adalah `test`, yang disediakan oleh Rust untuk mengompilasi
dan menjalankan tes. Dengan menggunakan atribut `cfg`, Cargo mengompilasi kode
tes kita hanya jika kita secara aktif menjalankan tes dengan `cargo test`. Ini
mencakup fungsi pembantu (*helper function*) apa pun yang mungkin ada di dalam
modul ini, selain fungsi yang dianotasi dengan `#[test]`.

#### Menguji Fungsi Privat

Ada perdebatan dalam komunitas pengujian mengenai apakah fungsi privat harus
diuji secara langsung atau tidak, dan bahasa pemrograman lain membuat pengujian
fungsi privat menjadi sulit atau tidak mungkin dilakukan. Terlepas dari ideologi
pengujian mana yang Anda anut, aturan privasi Rust memang memungkinkan Anda
untuk menguji fungsi privat. Pertimbangkan kode pada Daftar 11-12 dengan fungsi
privat `internal_adder`.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/listing-11-12/src/lib.rs}}
```

<span class="caption">Daftar 11-12: Menguji fungsi privat</span>

Perhatikan bahwa fungsi `internal_adder` tidak ditandai sebagai `pub`. Tes
hanyalah kode Rust, dan modul `tests` hanyalah modul biasa lainnya. Seperti
yang kita bahas di bagian [“Jalur untuk Merujuk ke Item di Pohon
Modul”][paths]<!-- ignore -->, item-item di dalam modul anak (*child module*)
dapat menggunakan item-item di modul leluhurnya (*ancestor module*). Dalam tes
ini, kita membawa semua item induk dari modul `test` ke dalam cakupan dengan
`use super::*`, dan kemudian tes dapat memanggil `internal_adder`. Jika Anda
berpendapat bahwa fungsi privat tidak seharusnya diuji, tidak ada hal di Rust
yang akan memaksa Anda melakukannya.

### Tes Integrasi

Di Rust, tes integrasi sepenuhnya berada di luar pustaka Anda. Tes ini
menggunakan pustaka Anda dengan cara yang sama seperti kode lain menggunakannya,
yang berarti tes integrasi hanya dapat memanggil fungsi yang merupakan bagian
dari API publik pustaka Anda. Tujuannya adalah untuk menguji apakah banyak
bagian dari pustaka Anda bekerja sama dengan benar. Unit-unit kode yang bekerja
dengan benar secara mandiri bisa saja mengalami masalah saat diintegrasikan,
sehingga cakupan tes terhadap kode yang terintegrasi juga penting. Untuk
membuat tes integrasi, pertama-tama Anda memerlukan direktori _tests_.

#### Direktori _tests_

Kita membuat direktori _tests_ di tingkat teratas direktori proyek kita, di
sebelah _src_. Cargo tahu untuk mencari file tes integrasi di direktori ini.
Kita kemudian dapat membuat file tes sebanyak yang kita mau, dan Cargo akan
mengompilasi setiap file tersebut sebagai crate tersendiri.

Mari kita buat tes integrasi. Dengan kode pada Daftar 11-12 masih berada di
dalam file _src/lib.rs_, buatlah direktori _tests_, dan buat file baru bernama
_tests/integration_test.rs_. Struktur direktori Anda akan terlihat seperti ini:

```text
adder
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    └── integration_test.rs
```

Masukkan kode pada Daftar 11-13 ke dalam file _tests/integration_test.rs_:

<span class="filename">Nama file: tests/integration_test.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/listing-11-13/tests/integration_test.rs}}
```

<span class="caption">Daftar 11-13: Tes integrasi dari sebuah fungsi di dalam
crate `adder`</span>

Setiap file di direktori `tests` adalah crate terpisah, jadi kita perlu membawa
pustaka kita ke dalam cakupan setiap crate tes. Oleh karena itu kita
menambahkan `use adder` di bagian atas kode, yang tidak kita perlukan di dalam
tes unit.

Kita tidak perlu menganotasi kode apa pun di _tests/integration_test.rs_ dengan
`#[cfg(test)]`. Cargo memperlakukan direktori `tests` secara khusus dan hanya
mengompilasi file di direktori ini ketika kita menjalankan `cargo test`.
Jalankan `cargo test` sekarang:

```console
{{#include ../../listings/ch11-writing-automated-tests/listing-11-13/output.txt}}
```

Tiga bagian output tersebut mencakup tes unit, tes integrasi, dan tes
dokumentasi (*doc tests*). Perhatikan bahwa jika ada tes di salah satu bagian
yang gagal, bagian-bagian berikutnya tidak akan dijalankan. Misalnya, jika
sebuah tes unit gagal, tidak akan ada output untuk tes integrasi dan tes
dokumentasi karena tes-tes tersebut hanya akan dijalankan jika semua tes unit
lulus.

Bagian pertama untuk tes unit sama seperti yang sudah kita lihat sebelumnya:
satu baris untuk setiap tes unit (satu bernama `internal` yang kita tambahkan di
Daftar 11-12) dan kemudian baris ringkasan untuk tes unit.

Bagian tes integrasi dimulai dengan baris `Running tests/integration_test.rs`.
Berikutnya, ada satu baris untuk setiap fungsi tes di dalam tes integrasi
tersebut dan baris ringkasan untuk hasil tes integrasi tepat sebelum bagian
`Doc-tests adder` dimulai.

Setiap file tes integrasi memiliki bagiannya sendiri, jadi jika kita
menambahkan lebih banyak file di direktori _tests_, akan ada lebih banyak bagian
tes integrasi.

Kita tetap dapat menjalankan fungsi tes integrasi tertentu dengan menentukan
nama fungsi tes tersebut sebagai argumen ke `cargo test`. Untuk menjalankan semua
tes di dalam file tes integrasi tertentu, gunakan argumen `--test` dari
`cargo test` yang diikuti dengan nama filenya:

```console
{{#include ../../listings/ch11-writing-automated-tests/output-only-05-single-integration/output.txt}}
```

Perintah ini hanya menjalankan tes yang ada di dalam file
_tests/integration_test.rs_.

#### Submodul dalam Tes Integrasi

Seiring Anda menambahkan lebih banyak tes integrasi, Anda mungkin ingin membuat
lebih banyak file di direktori _tests_ untuk membantu mengorganisasinya;
misalnya, Anda dapat mengelompokkan fungsi-fungsi tes berdasarkan
fungsionalitas yang diuji. Seperti yang disebutkan sebelumnya, setiap file di
direktori _tests_ dikompilasi sebagai crate-nya sendiri yang terpisah, yang
berguna untuk membuat cakupan terpisah agar lebih menyerupai cara pengguna akhir
menggunakan crate Anda. Namun, ini berarti file-file di direktori _tests_ tidak
memiliki perilaku yang sama dengan file-file di _src_, sebagaimana yang Anda
pelajari di Bab 7 mengenai cara memisahkan kode ke dalam modul dan file.

Perbedaan perilaku file di direktori _tests_ paling terlihat ketika Anda
memiliki sekumpulan fungsi pembantu untuk digunakan di beberapa file tes
integrasi dan Anda mencoba mengikuti langkah-langkah di bagian [“Memisahkan
Modul menjadi File yang Berbeda”][separating-modules-into-files]<!-- ignore -->
pada Bab 7 untuk mengekstraknya ke dalam modul bersama. Misalnya, jika kita
membuat _tests/common.rs_ dan menempatkan fungsi bernama `setup` di dalamnya,
kita dapat menambahkan beberapa kode ke `setup` yang ingin kita panggil dari
beberapa fungsi tes di beberapa file tes:

<span class="filename">Nama file: tests/common.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/no-listing-12-shared-test-code-problem/tests/common.rs}}
```

Ketika kita menjalankan tes lagi, kita akan melihat bagian baru di output tes
untuk file _common.rs_, meskipun file ini tidak berisi fungsi tes apa pun dan
kita juga tidak memanggil fungsi `setup` dari mana pun:

```console
{{#include ../../listings/ch11-writing-automated-tests/no-listing-12-shared-test-code-problem/output.txt}}
```

Kemunculan `common` di hasil tes dengan tampilan `running 0 tests` bukanlah yang
kita inginkan. Kita hanya ingin berbagi beberapa kode dengan file tes integrasi
lainnya.

Untuk menghindari kemunculan `common` di output tes, alih-alih membuat
_tests/common.rs_, kita akan membuat _tests/common/mod.rs_. Direktori proyek
sekarang terlihat seperti ini:

```text
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    ├── common
    │   └── mod.rs
    └── integration_test.rs
```

Ini adalah konvensi penamaan lama yang juga dipahami oleh Rust yang telah kita
sebutkan di bagian [“Jalur File Alternatif”][alt-paths]<!-- ignore --> pada Bab
7. Menamai file dengan cara ini memberi tahu Rust untuk tidak memperlakukan
modul `common` sebagai file tes integrasi. Ketika kita memindahkan kode fungsi
`setup` ke dalam _tests/common/mod.rs_ dan menghapus file _tests/common.rs_,
bagian tersebut di output tes tidak akan muncul lagi. File di dalam subdirektori
dari direktori _tests_ tidak dikompilasi sebagai crate terpisah ataupun memiliki
bagian sendiri di output tes.

Setelah kita membuat _tests/common/mod.rs_, kita dapat menggunakannya dari file
tes integrasi mana pun sebagai modul. Berikut adalah contoh pemanggilan fungsi
`setup` dari tes `it_adds_two` di _tests/integration_test.rs_:

<span class="filename">Nama file: tests/integration_test.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/no-listing-13-fix-shared-test-code-problem/tests/integration_test.rs}}
```

Perhatikan bahwa deklarasi `mod common;` sama dengan deklarasi modul yang kita
demonstrasikan pada Daftar 7-21. Kemudian di dalam fungsi tes, kita dapat
memanggil fungsi `common::setup()`.

#### Tes Integrasi untuk Crate Binari

Jika proyek kita adalah crate binari yang hanya berisi file _src/main.rs_ dan
tidak memiliki file _src/lib.rs_, kita tidak dapat membuat tes integrasi di
direktori _tests_ dan membawa fungsi yang didefinisikan dalam file
_src/main.rs_ ke dalam cakupan dengan pernyataan `use`. Hanya crate pustaka
yang mengekspos fungsi agar dapat digunakan oleh crate lain; crate binari
dimaksudkan untuk dijalankan sendiri.

Ini adalah salah satu alasan proyek Rust yang menyediakan binari memiliki file
_src/main.rs_ yang sederhana yang memanggil logika yang berada di file
_src/lib.rs_. Dengan menggunakan struktur tersebut, tes integrasi _dapat_
menguji crate pustaka dengan `use` untuk membuat fungsionalitas pentingnya
tersedia. Jika fungsionalitas pentingnya bekerja dengan baik, sejumlah kecil
kode di file _src/main.rs_ juga akan bekerja, dan sejumlah kecil kode tersebut
tidak perlu diuji.

## Ringkasan

Fitur pengujian Rust menyediakan cara untuk menentukan bagaimana kode seharusnya
berfungsi guna memastikannya terus bekerja seperti yang Anda harapkan, bahkan
ketika Anda membuat perubahan. Tes unit menguji berbagai bagian pustaka secara
terpisah dan dapat menguji detail implementasi privat. Tes integrasi memeriksa
apakah banyak bagian dari pustaka bekerja sama dengan benar, dan tes ini
menggunakan API publik pustaka untuk menguji kode dengan cara yang sama seperti
kode eksternal akan menggunakannya. Meskipun sistem tipe dan aturan ownership
Rust membantu mencegah beberapa jenis bug, tes tetap penting untuk mengurangi
bug logika yang berkaitan dengan bagaimana kode Anda diharapkan berperilaku.

Mari kita gabungkan pengetahuan yang telah Anda pelajari di bab ini dan bab-bab
sebelumnya untuk mengerjakan sebuah proyek!

[paths]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
[separating-modules-into-files]: ch07-05-separating-modules-into-different-files.html
[alt-paths]: ch07-05-separating-modules-into-different-files.html#jalur-file-alternatif
