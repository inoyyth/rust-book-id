## Cara Menulis Tes

Tes adalah fungsi Rust yang memverifikasi bahwa kode non-tes berfungsi dengan
cara yang diharapkan. Badan fungsi tes biasanya melakukan tiga tindakan berikut:

1. Menyiapkan data atau status (*state*) yang diperlukan.
2. Menjalankan kode yang ingin Anda uji.
3. Menegaskan (*assert*) bahwa hasilnya sesuai dengan yang Anda harapkan.

Mari kita lihat fitur-fitur yang disediakan Rust secara khusus untuk menulis
tes yang melakukan tindakan tersebut, yang mencakup atribut `test`, beberapa
makro, dan atribut `should_panic`.

### Anatomi Fungsi Tes

Pada bentuknya yang paling sederhana, sebuah tes di Rust adalah fungsi yang
dianotasi dengan atribut `test`. Atribut adalah metadata tentang bagian-bagian
kode Rust; salah satu contohnya adalah atribut `derive` yang kita gunakan pada
struct di Bab 5. Untuk mengubah suatu fungsi menjadi fungsi tes, tambahkan
`#[test]` pada baris sebelum `fn`. Ketika Anda menjalankan tes Anda dengan
perintah `cargo test`, Rust membangun sebuah binari *test runner* yang
menjalankan fungsi-fungsi yang dianotasi tersebut dan melaporkan apakah setiap
fungsi tes lulus atau gagal.

Setiap kali kita membuat proyek pustaka (*library project*) baru dengan Cargo,
sebuah modul tes dengan satu fungsi tes di dalamnya dibuat secara otomatis
untuk kita. Modul ini memberi Anda templat untuk menulis tes sehingga Anda
tidak perlu mencari struktur dan sintaks pastinya setiap kali memulai proyek
baru. Anda dapat menambahkan fungsi tes tambahan dan modul tes sebanyak yang
Anda mau!

Kita akan menjelajahi beberapa aspek tentang cara kerja tes dengan bereksperimen
pada tes templat sebelum kita benar-benar menguji kode apa pun. Kemudian kita
akan menulis beberapa tes dunia nyata yang memanggil kode yang telah kita tulis
dan menegaskan bahwa perilakunya benar.

Mari kita buat proyek pustaka baru bernama `adder` yang akan menjumlahkan dua
angka:

```console
$ cargo new adder --lib
     Created library `adder` project
$ cd adder
```

Isi file _src/lib.rs_ dalam pustaka `adder` Anda akan terlihat seperti Daftar
11-1.

<span class="filename">Nama file: src/lib.rs</span>

<!-- manual-regeneration
cd listings/ch11-writing-automated-tests
rm -rf listing-11-01
cargo new listing-11-01 --lib --name adder
cd listing-11-01
cargo test
git co output.txt
cd ../../..
-->

```rust,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/listing-11-01/src/lib.rs}}
```

<span class="caption">Daftar 11-1: Modul tes dan fungsi yang dibuat secara
otomatis oleh `cargo new`</span>

Untuk saat ini, mari kita abaikan dua baris teratas dan fokus pada fungsinya.
Perhatikan anotasi `#[test]`: atribut ini menunjukkan bahwa ini adalah fungsi
tes, sehingga *test runner* tahu untuk memperlakukan fungsi ini sebagai tes.
Kita mungkin juga memiliki fungsi non-tes di dalam modul `tests` untuk membantu
menyiapkan skenario umum atau melakukan operasi umum, sehingga kita selalu
perlu menunjukkan fungsi mana saja yang merupakan tes.

Badan fungsi contoh menggunakan makro `assert_eq!` untuk menegaskan bahwa
`result`, yang berisi hasil penjumlahan 2 dan 2, sama dengan 4. Asersi
(*assertion*) ini berfungsi sebagai contoh format untuk tes pada umumnya. Mari
kita jalankan untuk melihat bahwa tes ini lulus.

Perintah `cargo test` menjalankan semua tes dalam proyek kita, seperti yang
ditunjukkan pada Daftar 11-2.

```console
{{#include ../../listings/ch11-writing-automated-tests/listing-11-01/output.txt}}
```

<span class="caption">Daftar 11-2: Output dari menjalankan tes yang dibuat
secara otomatis</span>

Cargo mengompilasi dan menjalankan tes tersebut. Kita melihat baris `running 1
test`. Baris berikutnya menampilkan nama fungsi tes yang dibuat, yang disebut
`it_works`, dan hasil dari menjalankan tes tersebut adalah `ok`. Ringkasan
keseluruhan `test result: ok.` berarti semua tes lulus, dan bagian yang
berbunyi `1 passed; 0 failed` menjumlahkan banyaknya tes yang lulus atau gagal.

Kita juga dapat menandai suatu tes sebagai diabaikan (*ignored*) agar tidak
dijalankan dalam kesempatan tertentu; kita akan membahasnya di bagian
[“Mengabaikan Beberapa Tes Kecuali Diminta Secara Khusus”][ignoring]<!-- ignore
--> nanti di bab ini. Karena kita belum melakukannya di sini, ringkasan
menunjukkan `0 ignored`. Kita juga dapat meneruskan argumen ke perintah `cargo
test` untuk hanya menjalankan tes yang namanya cocok dengan string tertentu;
ini disebut _pemfilteran_ dan kita akan membahasnya di bagian [“Menjalankan
Sebagian Tes Berdasarkan Nama”][subset]<!-- ignore -->. Kita juga belum
memfilter tes yang dijalankan, sehingga bagian akhir ringkasan menunjukkan `0
filtered out`.

Statistik `0 measured` adalah untuk tes benchmark yang mengukur performa. Tes
benchmark, pada saat penulisan ini, hanya tersedia di nightly Rust. Lihat
[dokumentasi tentang tes benchmark][bench] untuk mempelajari lebih lanjut.

Bagian selanjutnya dari output tes yang dimulai dari `Doc-tests adder` adalah
untuk hasil dari setiap tes dokumentasi. Kita belum memiliki tes dokumentasi,
tetapi Rust dapat mengompilasi contoh kode apa pun yang muncul dalam dokumentasi
API kita. Fitur ini membantu menjaga dokumentasi dan kode Anda tetap sinkron!
Kita akan membahas cara menulis tes dokumentasi di bagian [“Komentar Dokumentasi
sebagai Tes”][doc-comments]<!-- ignore --> pada Bab 14. Untuk saat ini, kita
akan mengabaikan output `Doc-tests`.

Mari kita mulai menyesuaikan tes dengan kebutuhan kita sendiri. Pertama, ubah
nama fungsi `it_works` menjadi nama lain, seperti `exploration`, seperti ini:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/no-listing-01-changing-test-name/src/lib.rs}}
```

Lalu jalankan `cargo test` lagi. Outputnya sekarang menampilkan `exploration`
alih-alih `it_works`:

```console
{{#include ../../listings/ch11-writing-automated-tests/no-listing-01-changing-test-name/output.txt}}
```

Sekarang kita akan menambahkan tes lain, tetapi kali ini kita akan membuat tes
yang gagal! Tes gagal ketika sesuatu di dalam fungsi tes mengalami panik.
Setiap tes dijalankan dalam thread baru, dan ketika thread utama melihat bahwa
sebuah thread tes telah mati, tes tersebut ditandai sebagai gagal. Di Bab 9,
kita telah membahas bagaimana cara paling sederhana untuk memicu panik adalah
dengan memanggil makro `panic!`. Masukkan tes baru sebagai fungsi bernama
`another`, sehingga file _src/lib.rs_ Anda terlihat seperti Daftar 11-3.

<span class="filename">Nama file: src/lib.rs</span>

```rust,panics,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/listing-11-03/src/lib.rs:here}}
```

<span class="caption">Daftar 11-3: Menambahkan tes kedua yang akan gagal karena
kita memanggil makro `panic!`</span>

Jalankan tes lagi menggunakan `cargo test`. Outputnya harus terlihat seperti
Daftar 11-4, yang menunjukkan bahwa tes `exploration` kita lulus dan `another`
gagal.

```console
{{#include ../../listings/ch11-writing-automated-tests/listing-11-03/output.txt}}
```

<span class="caption">Daftar 11-4: Hasil tes ketika satu tes lulus dan satu tes
gagal</span>

Alih-alih `ok`, baris `test tests::another` menampilkan `FAILED`. Dua bagian
baru muncul di antara hasil individual dan ringkasan: bagian pertama
menampilkan alasan terperinci untuk setiap kegagalan tes. Dalam kasus ini,
kita mendapatkan detail bahwa `another` gagal karena `panicked at 'Make this
test fail'` pada baris 10 di file _src/lib.rs_. Bagian berikutnya hanya
mencantumkan nama-nama semua tes yang gagal, yang berguna ketika terdapat
banyak tes dan banyak output tes yang gagal secara terperinci. Kita dapat
menggunakan nama tes yang gagal untuk menjalankan hanya tes tersebut agar lebih
mudah melakukan debug; kita akan membahas lebih lanjut tentang cara menjalankan
tes di bagian [“Mengontrol Bagaimana Tes Dijalankan”][controlling-how-tests-are-run]<!--
ignore -->.

Baris ringkasan ditampilkan di bagian akhir: secara keseluruhan, hasil tes kita
adalah `FAILED`. Kita memiliki satu tes yang lulus dan satu tes yang gagal.

Setelah Anda melihat bagaimana tampilan hasil tes dalam berbagai skenario,
mari kita lihat beberapa makro selain `panic!` yang berguna dalam tes.

### Memeriksa Hasil dengan Makro `assert!`

Makro `assert!`, yang disediakan oleh pustaka standar, berguna ketika Anda ingin
memastikan bahwa suatu kondisi dalam tes bernilai `true`. Kita memberikan
argumen kepada makro `assert!` yang mengevaluasi ke nilai Boolean. Jika nilainya
`true`, tidak ada yang terjadi dan tes lulus. Jika nilainya `false`, makro
`assert!` memanggil `panic!` untuk menyebabkan tes gagal. Menggunakan makro
`assert!` membantu kita memeriksa bahwa kode kita berfungsi sesuai dengan yang
kita inginkan.

Di Bab 5, Daftar 5-15, kita menggunakan struct `Rectangle` dan method
`can_hold`, yang diulang di sini pada Daftar 11-5. Mari kita masukkan kode ini
ke dalam file _src/lib.rs_, lalu tulis beberapa tes untuknya menggunakan makro
`assert!`.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/listing-11-05/src/lib.rs:here}}
```

<span class="caption">Daftar 11-5: Menggunakan struct `Rectangle` dan method
`can_hold`-nya dari Bab 5</span>

Method `can_hold` mengembalikan nilai Boolean, yang berarti ini adalah kasus
penggunaan yang sempurna untuk makro `assert!`. Pada Daftar 11-6, kita menulis
tes yang menguji method `can_hold` dengan membuat instance `Rectangle` yang
memiliki lebar 8 dan tinggi 7, serta menegaskan bahwa ia dapat menampung instance
`Rectangle` lain yang memiliki lebar 5 dan tinggi 1.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/listing-11-06/src/lib.rs:here}}
```

<span class="caption">Daftar 11-6: Tes untuk `can_hold` yang memeriksa apakah
persegi panjang yang lebih besar memang dapat menampung persegi panjang yang
lebih kecil</span>

Perhatikan bahwa kita telah menambahkan baris baru di dalam modul `tests`:
`use super::*;`. Modul `tests` adalah modul biasa yang mengikuti aturan
visibilitas biasa yang telah kita bahas di Bab 7 pada bagian [“Jalur untuk
Merujuk ke Item di Pohon Modul”][paths-for-referring-to-an-item-in-the-module-tree]<!--
ignore -->. Karena modul `tests` adalah modul bagian dalam (*inner module*),
kita perlu membawa kode yang diuji di modul luar ke dalam cakupan modul bagian
dalam. Kita menggunakan glob di sini sehingga apa pun yang kita definisikan di
modul luar tersedia bagi modul `tests` ini.

Kita menamai tes kita `larger_can_hold_smaller`, dan kita telah membuat dua
instance `Rectangle` yang kita butuhkan. Kemudian kita memanggil makro
`assert!` dan meneruskan hasil pemanggilan `larger.can_hold(&smaller)`
kepadanya. Ekspresi ini seharusnya mengembalikan `true`, jadi tes kita harus
lulus. Mari kita lihat!

```console
{{#include ../../listings/ch11-writing-automated-tests/listing-11-06/output.txt}}
```

Tesnya lulus! Mari kita tambahkan tes lain, kali ini menegaskan bahwa persegi
panjang yang lebih kecil tidak dapat menampung persegi panjang yang lebih besar:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/no-listing-02-adding-another-rectangle-test/src/lib.rs:here}}
```

Karena hasil yang benar dari fungsi `can_hold` dalam kasus ini adalah `false`,
kita perlu menegasi hasil tersebut sebelum meneruskannya ke makro `assert!`.
Akibatnya, tes kita akan lulus jika `can_hold` mengembalikan `false`:

```console
{{#include ../../listings/ch11-writing-automated-tests/no-listing-02-adding-another-rectangle-test/output.txt}}
```

Dua tes lulus! Sekarang mari kita lihat apa yang terjadi pada hasil tes kita
ketika kita memasukkan bug ke dalam kode kita. Kita akan mengubah implementasi
method `can_hold` dengan mengganti tanda lebih besar dari menjadi tanda lebih
kecil dari saat membandingkan lebar:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/no-listing-03-introducing-a-bug/src/lib.rs:here}}
```

Menjalankan tes sekarang menghasilkan output berikut:

```console
{{#include ../../listings/ch11-writing-automated-tests/no-listing-03-introducing-a-bug/output.txt}}
```

Tes kita menangkap bug tersebut! Karena `larger.width` adalah 8 dan
`smaller.width` adalah 5, perbandingan lebar pada `can_hold` sekarang
mengembalikan `false`: 8 tidak lebih kecil dari 5.

### Menguji Kesamaan dengan Makro `assert_eq!` dan `assert_ne!`

Cara umum untuk memverifikasi fungsionalitas adalah dengan menguji kesamaan
antara hasil dari kode yang diuji dan nilai yang Anda harapkan untuk
dikembalikan oleh kode tersebut. Anda dapat melakukan ini menggunakan makro
`assert!` dan meneruskannya ekspresi menggunakan operator `==`. Namun, ini
adalah pengujian yang sangat umum sehingga pustaka standar menyediakan sepasang
makro—`assert_eq!` dan `assert_ne!`—untuk melakukan tes ini dengan lebih mudah.
Makro-makro ini masing-masing membandingkan dua argumen untuk kesamaan atau
ketidaksamaan. Mereka juga akan mencetak kedua nilai jika asersi gagal, yang
membuatnya lebih mudah untuk melihat _mengapa_ tes gagal; sebaliknya, makro
`assert!` hanya menunjukkan bahwa ia mendapatkan nilai `false` untuk ekspresi
`==`, tanpa mencetak nilai-nilai yang menyebabkan nilai `false` tersebut.

Pada Daftar 11-7, kita menulis fungsi bernama `add_two` yang menambahkan `2` ke
parameternya, lalu kita menguji fungsi ini menggunakan makro `assert_eq!`.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/listing-11-07/src/lib.rs}}
```

<span class="caption">Daftar 11-7: Menguji fungsi `add_two` menggunakan makro
`assert_eq!`</span>

Mari kita periksa apakah tes ini lulus!

```console
{{#include ../../listings/ch11-writing-automated-tests/listing-11-07/output.txt}}
```

Kita meneruskan `4` sebagai argumen ke `assert_eq!`, yang sama dengan hasil
pemanggilan `add_two(2)`. Baris untuk tes ini adalah `test tests::it_adds_two
... ok`, dan teks `ok` menunjukkan bahwa tes kita lulus!

Mari kita masukkan bug ke dalam kode kita untuk melihat seperti apa tampilan
`assert_eq!` ketika gagal. Ubah implementasi fungsi `add_two` agar malah
menambahkan `3`:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/no-listing-04-bug-in-add-two/src/lib.rs:here}}
```

Jalankan tes lagi:

```console
{{#include ../../listings/ch11-writing-automated-tests/no-listing-04-bug-in-add-two/output.txt}}
```

Tes kita menangkap bug tersebut! Tes `it_adds_two` gagal, dan pesan memberi
tahu kita bahwa asersi yang gagal adalah `` assertion failed: `(left == right)`
`` serta apa nilai `left` dan `right`-nya. Pesan ini membantu kita mulai
melakukan debug: argumen `left` adalah `4` tetapi argumen `right`, tempat kita
menempatkan `add_two(2)`, adalah `5`. Anda dapat membayangkan bahwa ini akan
sangat membantu ketika kita memiliki banyak tes yang berjalan.

Perhatikan bahwa dalam beberapa bahasa pemrograman dan framework pengujian,
parameter untuk fungsi asersi kesamaan disebut `expected` dan `actual`, dan
urutan penulisan argumennya berpengaruh. Namun, di Rust, keduanya disebut
`left` dan `right`, dan urutan penulisan nilai yang kita harapkan dengan nilai
yang dihasilkan kode tidak berpengaruh. Kita dapat menulis asersi dalam tes ini
sebagai `assert_eq!(add_two(2), 4)`, yang akan menghasilkan pesan kegagalan
yang sama yang menampilkan `` assertion failed: `(left == right)` ``.

Makro `assert_ne!` akan lulus jika dua nilai yang kita berikan tidak sama dan
gagal jika keduanya sama. Makro ini paling berguna untuk kasus ketika kita
tidak yakin nilai apa yang _akan_ dihasilkan, tetapi kita tahu nilai apa yang
pasti _tidak boleh_ dihasilkan. Misalnya, jika kita menguji fungsi yang dijamin
mengubah inputnya dengan cara tertentu, tetapi cara input tersebut diubah
bergantung pada hari dalam seminggu saat kita menjalankan tes, hal terbaik untuk
ditegaskan mungkin adalah bahwa output fungsi tersebut tidak sama dengan
inputnya.

Di balik layar, makro `assert_eq!` dan `assert_ne!` masing-masing menggunakan
operator `==` dan `!=`. Ketika asersi gagal, makro-makro ini mencetak
argumennya menggunakan pemformatan debug, yang berarti nilai yang dibandingkan
harus mengimplementasikan trait `PartialEq` dan `Debug`. Semua tipe primitif
dan sebagian besar tipe pustaka standar mengimplementasikan trait-trait ini.
Untuk struct dan enum yang Anda definisikan sendiri, Anda perlu
mengimplementasikan `PartialEq` untuk menegaskan kesamaan tipe-tipe tersebut.
Anda juga perlu mengimplementasikan `Debug` untuk mencetak nilai ketika asersi
gagal. Karena kedua trait tersebut adalah derivable trait, seperti yang
disebutkan pada Daftar 5-12 di Bab 5, hal ini biasanya semudah menambahkan
anotasi `#[derive(PartialEq, Debug)]` pada definisi struct atau enum Anda.
Lihat Lampiran C, [“Derivable Trait,”][derivable-traits]<!-- ignore --> untuk
detail lebih lanjut tentang trait ini dan derivable trait lainnya.

### Menambahkan Pesan Kegagalan Kustom

Anda juga dapat menambahkan pesan kustom untuk dicetak bersama pesan kegagalan
sebagai argumen opsional pada makro `assert!`, `assert_eq!`, dan `assert_ne!`.
Argumen apa pun yang ditentukan setelah argumen wajib akan diteruskan ke makro
`format!` (yang dibahas di Bab 8 pada bagian [“Penggabungan dengan Operator `+`
atau Makro `format!`”][concatenation-with-the--operator-or-the-format-macro]<!--
ignore -->), sehingga Anda dapat meneruskan string format yang berisi
placeholder `{}` dan nilai untuk mengisi placeholder tersebut. Pesan kustom
berguna untuk mendokumentasikan arti suatu asersi; ketika tes gagal, Anda akan
memiliki gambaran yang lebih baik tentang masalah apa yang ada pada kode.

Sebagai contoh, katakanlah kita memiliki fungsi yang menyapa orang berdasarkan
nama dan kita ingin menguji apakah nama yang kita teruskan ke fungsi muncul di
dalam outputnya:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/no-listing-05-greeter/src/lib.rs}}
```

Persyaratan untuk program ini belum disepakati, dan kita cukup yakin teks
`Hello` di awal sapaan akan berubah. Kita memutuskan tidak ingin harus
memperbarui tes ketika persyaratan berubah, sehingga alih-alih memeriksa
kesamaan persis dengan nilai yang dikembalikan dari fungsi `greeting`, kita
hanya akan menegaskan bahwa outputnya berisi teks dari parameter input.

Sekarang mari kita masukkan bug ke dalam kode ini dengan mengubah `greeting`
untuk mengecualikan `name` agar kita dapat melihat seperti apa tampilan
kegagalan tes default:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/no-listing-06-greeter-with-bug/src/lib.rs:here}}
```

Menjalankan tes ini menghasilkan output berikut:

```console
{{#include ../../listings/ch11-writing-automated-tests/no-listing-06-greeter-with-bug/output.txt}}
```

Hasil ini hanya menunjukkan bahwa asersi gagal dan pada baris mana asersi
tersebut berada. Pesan kegagalan yang lebih berguna akan mencetak nilai dari
fungsi `greeting`. Mari kita tambahkan pesan kegagalan kustom yang terdiri dari
string format dengan placeholder yang diisi dengan nilai aktual yang kita
dapatkan dari fungsi `greeting`:

```rust,ignore
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/no-listing-07-custom-failure-message/src/lib.rs:here}}
```

Sekarang ketika kita menjalankan tes, kita akan mendapatkan pesan kesalahan
yang lebih informatif:

```console
{{#include ../../listings/ch11-writing-automated-tests/no-listing-07-custom-failure-message/output.txt}}
```

Kita dapat melihat nilai yang sebenarnya kita dapatkan di output tes, yang akan
membantu kita men-debug apa yang terjadi alih-alih apa yang kita harapkan
terjadi.

### Memeriksa Panik dengan `should_panic`

Selain memeriksa nilai kembalian, penting juga untuk memeriksa bahwa kode kita
menangani kondisi kesalahan seperti yang kita harapkan. Misalnya, pertimbangkan
tipe `Guess` yang kita buat di Bab 9, Daftar 9-13. Kode lain yang menggunakan
`Guess` bergantung pada jaminan bahwa instance `Guess` hanya akan berisi nilai
antara 1 dan 100. Kita dapat menulis tes yang memastikan bahwa upaya membuat
instance `Guess` dengan nilai di luar rentang tersebut akan memicu panik.

Kita melakukan ini dengan menambahkan atribut `should_panic` ke fungsi tes kita.
Tes lulus jika kode di dalam fungsi mengalami panik; tes gagal jika kode di
dalam fungsi tidak mengalami panik.

Daftar 11-8 menunjukkan tes yang memeriksa bahwa kondisi kesalahan pada
`Guess::new` terjadi saat kita mengharapkannya.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/listing-11-08/src/lib.rs}}
```

<span class="caption">Daftar 11-8: Menguji bahwa suatu kondisi akan
menyebabkan `panic!`</span>

Kita menempatkan atribut `#[should_panic]` setelah atribut `#[test]` dan sebelum
fungsi tes yang diterapkannya. Mari kita lihat hasilnya ketika tes ini lulus:

```console
{{#include ../../listings/ch11-writing-automated-tests/listing-11-08/output.txt}}
```

Terlihat bagus! Sekarang mari kita masukkan bug ke dalam kode kita dengan
menghapus kondisi bahwa fungsi `new` akan panik jika nilainya lebih besar dari
100:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/no-listing-08-guess-with-bug/src/lib.rs:here}}
```

Ketika kita menjalankan tes pada Daftar 11-8, tes tersebut akan gagal:

```console
{{#include ../../listings/ch11-writing-automated-tests/no-listing-08-guess-with-bug/output.txt}}
```

Kita tidak mendapatkan pesan yang sangat membantu dalam kasus ini, tetapi
ketika kita melihat fungsi tesnya, kita melihat bahwa ia dianotasi dengan
`#[should_panic]`. Kegagalan yang kita dapatkan berarti kode di dalam fungsi
tes tidak menyebabkan panik.

Tes yang menggunakan `should_panic` bisa menjadi kurang tepat. Tes
`should_panic` akan lulus meskipun tes mengalami panik karena alasan yang
berbeda dari yang kita harapkan. Untuk membuat tes `should_panic` lebih tepat,
kita dapat menambahkan parameter opsional `expected` ke atribut `should_panic`.
*Test harness* akan memastikan bahwa pesan kegagalan berisi teks yang
diberikan. Misalnya, pertimbangkan kode yang dimodifikasi untuk `Guess` pada
Daftar 11-9 di mana fungsi `new` mengalami panik dengan pesan yang berbeda
bergantung pada apakah nilainya terlalu kecil atau terlalu besar.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/listing-11-09/src/lib.rs:here}}
```

<span class="caption">Daftar 11-9: Menguji `panic!` dengan pesan panik yang
berisi substring tertentu</span>

Tes ini akan lulus karena nilai yang kita masukkan ke dalam parameter `expected`
atribut `should_panic` adalah substring dari pesan yang dipicu oleh fungsi
`Guess::new` saat panik. Kita bisa saja menentukan keseluruhan pesan panik yang
kita harapkan, yang dalam kasus ini adalah `Guess value must be less than or
equal to 100, got 200.` Apa yang Anda pilih untuk ditentukan bergantung pada
seberapa banyak pesan panik tersebut yang unik atau dinamis dan seberapa tepat
Anda ingin tes Anda. Dalam kasus ini, substring dari pesan panik sudah cukup
untuk memastikan bahwa kode dalam fungsi tes mengeksekusi cabang `else if value
> 100`.

Untuk melihat apa yang terjadi ketika tes `should_panic` dengan pesan
`expected` gagal, mari kita masukkan lagi bug ke dalam kode kita dengan menukar
badan blok `if value < 1` dan `else if value > 100`:

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/no-listing-09-guess-with-panic-msg-bug/src/lib.rs:here}}
```

Kali ini ketika kita menjalankan tes `should_panic`, tes tersebut akan gagal:

```console
{{#include ../../listings/ch11-writing-automated-tests/no-listing-09-guess-with-panic-msg-bug/output.txt}}
```

Pesan kegagalan menunjukkan bahwa tes ini memang mengalami panik seperti yang
kita harapkan, tetapi pesan paniknya tidak menyertakan string yang diharapkan
`'Guess value must be less than or equal to 100'`. Pesan panik yang kita
dapatkan dalam kasus ini adalah `Guess value must be greater than or equal to
1, got 200.` Sekarang kita dapat mulai mencari tahu di mana bug kita berada!

### Menggunakan `Result<T, E>` dalam Tes

Sejauh ini semua tes kita mengalami panik ketika gagal. Kita juga dapat menulis
tes yang menggunakan `Result<T, E>`! Berikut adalah tes dari Daftar 11-1, yang
ditulis ulang untuk menggunakan `Result<T, E>` dan mengembalikan `Err` alih-alih
mengalami panik:

```rust,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/no-listing-10-result-in-tests/src/lib.rs}}
```

Fungsi `it_works` sekarang memiliki tipe kembalian `Result<(), String>`. Di
dalam badan fungsi, alih-alih memanggil makro `assert_eq!`, kita mengembalikan
`Ok(())` ketika tes lulus dan `Err` dengan `String` di dalamnya ketika tes
gagal.

Menulis tes agar mengembalikan `Result<T, E>` memungkinkan Anda menggunakan
operator tanda tanya di dalam badan tes, yang dapat menjadi cara yang praktis
untuk menulis tes yang seharusnya gagal jika ada operasi di dalamnya yang
mengembalikan varian `Err`.

Anda tidak dapat menggunakan anotasi `#[should_panic]` pada tes yang
menggunakan `Result<T, E>`. Untuk menegaskan bahwa suatu operasi mengembalikan
varian `Err`, _jangan_ gunakan operator tanda tanya pada nilai `Result<T, E>`.
Sebaliknya, gunakan `assert!(value.is_err())`.

Setelah Anda mengetahui beberapa cara untuk menulis tes, mari kita lihat apa
yang terjadi saat kita menjalankan tes dan menjelajahi berbagai opsi yang dapat
kita gunakan dengan `cargo test`.

[concatenation-with-the--operator-or-the-format-macro]: ch08-02-strings.html#penggabungan-dengan-operator--atau-makro-format
[bench]: ../unstable-book/library-features/test.html
[ignoring]: ch11-02-running-tests.html#mengabaikan-beberapa-tes-kecuali-diminta-secara-khusus
[subset]: ch11-02-running-tests.html#menjalankan-sebagian-tes-berdasarkan-nama
[controlling-how-tests-are-run]: ch11-02-running-tests.html#mengontrol-bagaimana-tes-dijalankan
[derivable-traits]: appendix-03-derivable-traits.html
[doc-comments]: ch14-02-publishing-to-crates-io.html#komentar-dokumentasi-sebagai-tes
[paths-for-referring-to-an-item-in-the-module-tree]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
