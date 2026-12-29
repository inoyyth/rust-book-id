## Menggunakan Thread untuk Menjalankan Kode secara Bersamaan

Pada sebagian besar sistem operasi saat ini, kode program yang dieksekusi
dijalankan dalam sebuah _proses_, dan sistem operasi akan mengelola beberapa
proses sekaligus. Di dalam suatu program, Anda juga dapat memiliki bagian-bagian
independen yang berjalan secara bersamaan. Fitur yang menjalankan bagian-bagian
independen ini disebut _thread_. Misalnya, sebuah server web dapat memiliki
beberapa thread sehingga dapat merespons lebih dari satu permintaan pada waktu
yang bersamaan.

Membagi komputasi dalam program Anda menjadi beberapa thread untuk menjalankan
banyak tugas secara bersamaan dapat meningkatkan performa, tetapi juga menambah
kompleksitas. Karena thread dapat berjalan secara bersamaan, tidak ada jaminan
bawaan mengenai urutan eksekusi bagian-bagian kode Anda di thread yang berbeda.
Hal ini dapat menyebabkan masalah, seperti:

- Kondisi balapan (_race condition_), di mana thread mengakses data atau sumber
  daya dalam urutan yang tidak konsisten
- _Deadlock_, di mana dua thread saling menunggu, sehingga kedua thread tidak
  dapat melanjutkan eksekusi
- Bug yang hanya terjadi dalam situasi tertentu dan sulit direproduksi serta
  diperbaiki secara andal

Rust berupaya memitigasi efek negatif dari penggunaan thread, tetapi pemrograman
dalam konteks multithreaded tetap memerlukan pemikiran yang cermat dan struktur
kode yang berbeda dari program yang berjalan dalam satu thread.

Bahasa pemrograman mengimplementasikan thread dengan beberapa cara berbeda, dan
banyak sistem operasi menyediakan API yang dapat dipanggil bahasa tersebut untuk
membuat thread baru. Pustaka standar Rust menggunakan model implementasi thread
_1:1_, di mana sebuah program menggunakan satu thread sistem operasi per satu
thread bahasa. Terdapat crate yang mengimplementasikan model threading lain
yang menawarkan pertukaran (_tradeoff_) berbeda dibandingkan model 1:1.

### Membuat Thread Baru dengan `spawn`

Untuk membuat thread baru, kita memanggil fungsi `thread::spawn` dan meneruskan
sebuah closure (kita membahas closure di Bab 13) yang berisi kode yang ingin
kita jalankan di thread baru tersebut. Contoh pada Daftar 16-1 mencetak
sejumlah teks dari thread utama dan teks lain dari thread baru:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch16-fearless-concurrency/listing-16-01/src/main.rs}}
```

<span class="caption">Daftar 16-1: Membuat thread baru untuk mencetak satu hal
sementara thread utama mencetak hal lainnya</span>

Perhatikan bahwa ketika thread utama dari program Rust selesai, semua thread
yang di-spawn akan dimatikan, baik sudah selesai berjalan maupun belum. Output
dari program ini mungkin sedikit berbeda setiap kali dijalankan, tetapi akan
terlihat mirip dengan berikut ini:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the main thread!
hi number 1 from the spawned thread!
hi number 2 from the main thread!
hi number 2 from the spawned thread!
hi number 3 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the main thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
```

Pemanggilan `thread::sleep` memaksa suatu thread berhenti mengeksekusi selama
durasi singkat, sehingga memberi kesempatan thread lain untuk berjalan.
Thread-thread tersebut kemungkinan akan bergantian, tetapi hal itu tidak
dijamin: itu bergantung pada bagaimana sistem operasi Anda menjadwalkan thread.
Pada eksekusi ini, thread utama mencetak terlebih dahulu, meskipun pernyataan
cetak dari thread yang di-spawn muncul lebih dulu di dalam kode. Dan meskipun
kita meminta thread yang di-spawn untuk mencetak hingga `i` bernilai 9, thread
tersebut hanya sempat mencapai 5 sebelum thread utama berhenti.

Jika Anda menjalankan kode ini dan hanya melihat output dari thread utama, atau
tidak melihat adanya tumpang tindih, cobalah memperbesar angka dalam rentang
untuk menciptakan lebih banyak kesempatan bagi sistem operasi untuk beralih
antar thread.

### Menunggu Semua Thread Selesai Menggunakan `join` Handle

Kode pada Daftar 16-1 tidak hanya menghentikan thread yang di-spawn secara
prematur hampir setiap saat karena thread utama berakhir, tetapi karena tidak
ada jaminan mengenai urutan thread berjalan, kita juga tidak dapat menjamin bahwa
thread yang di-spawn akan sempat berjalan sama sekali!

Kita dapat memperbaiki masalah thread yang di-spawn tidak berjalan atau berakhir
terlalu cepat dengan menyimpan nilai kembalian dari `thread::spawn` dalam sebuah
variabel. Tipe kembalian dari `thread::spawn` adalah `JoinHandle`. `JoinHandle`
adalah nilai yang dimiliki (_owned value_) yang, ketika kita memanggil method
`join` padanya, akan menunggu thread-nya selesai. Daftar 16-2 menunjukkan cara
menggunakan `JoinHandle` dari thread yang kita buat di Daftar 16-1 dan memanggil
`join` untuk memastikan thread yang di-spawn selesai sebelum `main` keluar:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch16-fearless-concurrency/listing-16-02/src/main.rs}}
```

<span class="caption">Daftar 16-2: Menyimpan `JoinHandle` dari `thread::spawn`
untuk menjamin thread dijalankan hingga selesai</span>

Memanggil `join` pada handle akan memblokir thread yang sedang berjalan hingga
thread yang diwakili oleh handle tersebut berakhir. _Memblokir_ (_blocking_)
sebuah thread berarti thread tersebut dicegah untuk melakukan pekerjaan atau
keluar. Karena kita meletakkan pemanggilan `join` setelah loop `for` di thread
utama, menjalankan Daftar 16-2 seharusnya menghasilkan output yang mirip dengan
ini:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the main thread!
hi number 2 from the main thread!
hi number 1 from the spawned thread!
hi number 3 from the main thread!
hi number 2 from the spawned thread!
hi number 4 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
hi number 6 from the spawned thread!
hi number 7 from the spawned thread!
hi number 8 from the spawned thread!
hi number 9 from the spawned thread!
```

Kedua thread terus bergantian, tetapi thread utama menunggu karena pemanggilan
`handle.join()` dan tidak berakhir hingga thread yang di-spawn selesai.

Namun, mari kita lihat apa yang terjadi jika kita memindahkan `handle.join()`
sebelum loop `for` di `main`, seperti ini:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch16-fearless-concurrency/no-listing-01-join-too-early/src/main.rs}}
```

Thread utama akan menunggu thread yang di-spawn selesai, baru kemudian
menjalankan loop `for`-nya, sehingga output-nya tidak akan berselang-seling lagi,
seperti yang ditunjukkan di sini:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the spawned thread!
hi number 2 from the spawned thread!
hi number 3 from the spawned thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
hi number 6 from the spawned thread!
hi number 7 from the spawned thread!
hi number 8 from the spawned thread!
hi number 9 from the spawned thread!
hi number 1 from the main thread!
hi number 2 from the main thread!
hi number 3 from the main thread!
hi number 4 from the main thread!
```

Detail kecil, seperti di mana `join` dipanggil, dapat memengaruhi apakah thread
Anda berjalan pada waktu yang bersamaan atau tidak.

### Menggunakan Closure `move` dengan Thread

Kita akan sering menggunakan kata kunci `move` dengan closure yang diteruskan
ke `thread::spawn` karena closure tersebut kemudian akan mengambil ownership
dari nilai yang digunakannya dari lingkungan, sehingga memindahkan ownership
nilai tersebut dari satu thread ke thread lain. Di bagian [“Menangkap Reference
atau Memindahkan Ownership”][capture]<!-- ignore --> pada Bab 13, kita membahas
`move` dalam konteks closure. Sekarang, kita akan lebih berfokus pada interaksi
antara `move` dan `thread::spawn`.

Perhatikan pada Daftar 16-1 bahwa closure yang kita teruskan ke `thread::spawn`
tidak menerima argumen apa pun: kita tidak menggunakan data apa pun dari thread
utama di dalam kode thread yang di-spawn. Untuk menggunakan data dari thread
utama di dalam thread yang di-spawn, closure thread yang di-spawn harus
menangkap nilai-nilai yang dibutuhkannya. Daftar 16-3 menunjukkan upaya untuk
membuat sebuah vector di thread utama dan menggunakannya di thread yang
di-spawn. Namun, ini belum akan berhasil, seperti yang akan Anda lihat sebentar
lagi.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch16-fearless-concurrency/listing-16-03/src/main.rs}}
```

<span class="caption">Daftar 16-3: Mencoba menggunakan vector yang dibuat oleh
thread utama di thread lain</span>

Closure menggunakan `v`, sehingga ia akan menangkap `v` dan menjadikannya bagian
dari lingkungan closure. Karena `thread::spawn` menjalankan closure ini di
thread baru, kita seharusnya dapat mengakses `v` di dalam thread baru tersebut.
Namun saat kita mengompilasi contoh ini, kita mendapatkan kesalahan berikut:

```console
{{#include ../../listings/ch16-fearless-concurrency/listing-16-03/output.txt}}
```

Rust _menyimpulkan_ (_infers_) cara menangkap `v`, dan karena `println!` hanya
membutuhkan reference ke `v`, closure mencoba meminjam (_borrow_) `v`. Namun,
ada masalah: Rust tidak dapat mengetahui berapa lama thread yang di-spawn akan
berjalan, sehingga ia tidak tahu apakah reference ke `v` akan selalu valid.

Daftar 16-4 memberikan skenario yang lebih mungkin memiliki reference ke `v`
yang tidak akan valid:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch16-fearless-concurrency/listing-16-04/src/main.rs}}
```

<span class="caption">Daftar 16-4: Sebuah thread dengan closure yang mencoba
menangkap reference ke `v` dari thread utama yang melakukan drop terhadap
`v`</span>

Jika Rust mengizinkan kita menjalankan kode ini, ada kemungkinan thread yang
di-spawn langsung diletakkan di latar belakang tanpa berjalan sama sekali.
Thread yang di-spawn memiliki reference ke `v` di dalamnya, tetapi thread utama
langsung melakukan drop terhadap `v`, menggunakan fungsi `drop` yang kita bahas
di Bab 15. Kemudian, ketika thread yang di-spawn mulai dieksekusi, `v` tidak
lagi valid, sehingga reference ke `v` juga tidak valid. Oh tidak!

Untuk memperbaiki kesalahan kompiler pada Daftar 16-3, kita dapat menggunakan
saran dari pesan kesalahan tersebut:

<!-- manual-regeneration
after automatic regeneration, look at listings/ch16-fearless-concurrency/listing-16-03/output.txt and copy the relevant part
-->

```text
help: to force the closure to take ownership of `v` (and any other referenced variables), use the `move` keyword
  |
6 |     let handle = thread::spawn(move || {
  |                                ++++
```

Dengan menambahkan kata kunci `move` sebelum closure, kita memaksa closure
mengambil ownership dari nilai-nilai yang digunakannya, alih-alih membiarkan
Rust menyimpulkan bahwa ia harus meminjam nilai-nilai tersebut. Modifikasi pada
Daftar 16-3 yang ditunjukkan pada Daftar 16-5 akan dikompilasi dan berjalan
sesuai keinginan kita:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch16-fearless-concurrency/listing-16-05/src/main.rs}}
```

<span class="caption">Daftar 16-5: Menggunakan kata kunci `move` untuk memaksa
closure mengambil ownership dari nilai-nilai yang digunakannya</span>

Kita mungkin tergoda untuk mencoba hal yang sama guna memperbaiki kode di Daftar
16-4, tempat thread utama memanggil `drop`, dengan menggunakan closure `move`.
Namun, perbaikan ini tidak akan berhasil karena apa yang coba dilakukan Daftar
16-4 dilarang oleh alasan yang berbeda. Jika kita menambahkan `move` ke closure,
kita akan memindahkan `v` ke dalam lingkungan closure, dan kita tidak lagi dapat
memanggil `drop` padanya di thread utama. Kita justru akan mendapatkan kesalahan
kompiler ini:

```console
{{#include ../../listings/ch16-fearless-concurrency/output-only-01-move-drop/output.txt}}
```

Aturan ownership Rust telah menyelamatkan kita lagi! Kita mendapat kesalahan
dari kode di Daftar 16-3 karena Rust bersikap konservatif dan hanya meminjam `v`
untuk thread tersebut, yang berarti thread utama secara teoretis dapat membuat
reference milik thread yang di-spawn menjadi tidak valid. Dengan memberi tahu
Rust untuk memindahkan ownership `v` ke thread yang di-spawn, kita menjamin
kepada Rust bahwa thread utama tidak akan menggunakan `v` lagi. Jika kita
mengubah Daftar 16-4 dengan cara yang sama, kita kemudian melanggar aturan
ownership ketika mencoba menggunakan `v` di thread utama. Kata kunci `move`
menimpa perilaku default Rust yang konservatif dalam hal peminjaman; ia tidak
mengizinkan kita melanggar aturan ownership.

Dengan pemahaman dasar mengenai thread dan API thread, mari kita lihat apa yang
dapat kita _lakukan_ dengan thread.

[capture]: ch13-01-closures.html#menangkap-reference-atau-memindahkan-ownership
