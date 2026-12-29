## Mengubah Server Single-Threaded ke Server Multithreaded

Saat ini, server akan memproses setiap permintaan secara bergiliran, artinya
server tidak akan memproses koneksi kedua sampai koneksi pertama selesai
diproses. Jika server menerima semakin banyak permintaan, eksekusi berurutan
ini akan menjadi semakin tidak optimal. Jika server menerima permintaan yang
membutuhkan waktu lama untuk diproses, permintaan berikutnya harus menunggu
sampai permintaan yang lama tersebut selesai, meskipun permintaan baru tersebut
dapat diproses dengan cepat. Kita perlu memperbaiki hal ini, tetapi pertama-tama,
mari kita lihat masalah ini secara langsung.

### Menyimulasikan Permintaan Lambat pada Implementasi Server Saat Ini

Kita akan melihat bagaimana permintaan yang pemrosesannya lambat dapat
memengaruhi permintaan lain yang dibuat ke implementasi server kita saat ini.
Daftar 20-10 mengimplementasikan penanganan permintaan ke _/sleep_ dengan respons
lambat yang disimulasikan yang akan menyebabkan server tidur selama 5 detik
sebelum merespons.

<span class="filename">Nama file: src/main.rs</span>

```rust,no_run
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-10/src/main.rs:here}}
```

<span class="caption">Daftar 20-10: Menyimulasikan permintaan lambat dengan
tidur selama 5 detik</span>

Kita beralih dari `if` ke `match` sekarang karena kita memiliki tiga kasus. Kita
perlu mencocokkan secara eksplisit pada sebuah slice dari `request_line` untuk
melakukan pencocokan pola terhadap nilai literal string; `match` tidak
melakukan referencing dan dereferencing otomatis seperti yang dilakukan method
kesetaraan.

Lengan pertama sama dengan blok `if` dari Daftar 20-9. Lengan kedua cocok
dengan permintaan ke _/sleep_. Ketika permintaan itu diterima, server akan
tidur selama 5 detik sebelum merender halaman HTML yang berhasil. Lengan ketiga
sama dengan blok `else` dari Daftar 20-9.

Anda dapat melihat betapa primitifnya server kita: pustaka yang sesungguhnya akan
menangani pengenalan beberapa permintaan dengan cara yang jauh lebih ringkas!

Mulai server menggunakan `cargo run`. Lalu buka dua jendela peramban: satu
untuk *http://127.0.0.1:7878/* dan yang lainnya untuk
*http://127.0.0.1:7878/sleep*. Jika Anda memasukkan URI _/_ beberapa kali,
seperti sebelumnya, Anda akan melihatnya merespons dengan cepat. Tetapi jika
Anda memasukkan _/sleep_ lalu memuat _/_, Anda akan melihat bahwa _/_ menunggu
hingga `sleep` selesai tidur selama 5 detik penuh sebelum dimuat.

Ada beberapa teknik yang dapat kita gunakan untuk menghindari penumpukan
permintaan di belakang permintaan yang lambat; teknik yang akan kita
implementasikan adalah thread pool.

### Meningkatkan Throughput dengan Thread Pool

_Thread pool_ adalah sekelompok thread yang telah dibuat (_spawned_) yang
sedang menunggu dan siap menangani suatu tugas. Ketika program menerima tugas
baru, program menugaskan salah satu thread dalam pool untuk tugas tersebut, dan
thread itu akan memproses tugas tersebut. Thread yang tersisa di dalam pool
tersedia untuk menangani tugas lain yang masuk saat thread pertama sedang
memproses. Ketika thread pertama selesai memproses tugasnya, ia dikembalikan ke
pool thread yang menganggur, siap menangani tugas baru. Thread pool
memungkinkan Anda memproses koneksi secara konkuren, meningkatkan throughput
server Anda.

Kita akan membatasi jumlah thread dalam pool ke jumlah yang kecil untuk
melindungi kita dari serangan Denial of Service (DoS); jika kita membuat program
kita membuat thread baru untuk setiap permintaan yang masuk, seseorang yang
membuat 10 juta permintaan ke server kita dapat membuat kekacauan dengan
menghabiskan seluruh sumber daya server kita dan menghentikan pemrosesan
permintaan sama sekali.

Oleh karena itu, alih-alih membuat thread tanpa batas, kita akan memiliki
sejumlah tetap thread yang menunggu di dalam pool. Permintaan yang masuk dikirim
ke pool untuk diproses. Pool akan memelihara antrean permintaan yang masuk.
Setiap thread di dalam pool akan mengambil satu permintaan dari antrean ini,
menangani permintaan tersebut, lalu meminta permintaan lain dari antrean. Dengan
desain ini, kita dapat memproses hingga `N` permintaan secara konkuren, di mana
`N` adalah jumlah thread. Jika setiap thread sedang merespons permintaan yang
berjalan lama, permintaan berikutnya masih dapat menumpuk di antrean, tetapi
kita telah meningkatkan jumlah permintaan berjalan lama yang dapat kita tangani
sebelum mencapai titik tersebut.

Teknik ini hanyalah salah satu dari banyak cara untuk meningkatkan throughput
server web. Pilihan lain yang dapat Anda jelajahi adalah _model fork/join_,
_model async I/O single-threaded_, atau _model async I/O multi-threaded_. Jika
Anda tertarik dengan topik ini, Anda dapat membaca lebih lanjut tentang solusi
lain dan mencoba mengimplementasikannya; dengan bahasa tingkat rendah seperti
Rust, semua pilihan ini dimungkinkan.

Sebelum kita mulai mengimplementasikan thread pool, mari kita bicarakan seperti
apa seharusnya penggunaan pool tersebut. Saat Anda mencoba merancang kode,
menulis antarmuka client terlebih dahulu dapat membantu memandu desain Anda.
Tulis API dari kode agar terstruktur sesuai dengan cara Anda ingin memanggilnya;
lalu implementasikan fungsionalitas di dalam struktur tersebut alih-alih
mengimplementasikan fungsionalitas lalu merancang API publiknya.

Mirip dengan cara kita menggunakan pengembangan berbasis tes (_test-driven
development_) pada proyek di Bab 12, kita akan menggunakan pengembangan berbasis
kompiler (_compiler-driven development_) di sini. Kita akan menulis kode yang
memanggil fungsi-fungsi yang kita inginkan, lalu kita akan melihat kesalahan
dari kompiler untuk menentukan apa yang harus kita ubah selanjutnya agar kode
dapat bekerja. Namun sebelum melakukannya, kita akan mengeksplorasi teknik yang
tidak akan kita gunakan sebagai titik awal.

<!-- Old headings. Do not remove or links may break. -->

<a id="code-structure-if-we-could-spawn-a-thread-for-each-request"></a>

#### Membuat Thread untuk Setiap Permintaan

Pertama, mari kita jelajahi bagaimana tampilan kode kita jika memang membuat
thread baru untuk setiap koneksi. Seperti yang disebutkan sebelumnya, ini bukan
rencana akhir kita karena masalah kemungkinan membuat thread dalam jumlah tak
terbatas, tetapi ini adalah titik awal untuk mendapatkan server multithreaded
yang bekerja terlebih dahulu. Kemudian kita akan menambahkan thread pool sebagai
peningkatan, dan membandingkan kedua solusi akan menjadi lebih mudah. Daftar
20-11 menunjukkan perubahan yang perlu dilakukan pada `main` untuk membuat
thread baru guna menangani setiap aliran di dalam loop `for`.

<span class="filename">Nama file: src/main.rs</span>

```rust,no_run
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-11/src/main.rs:here}}
```

<span class="caption">Daftar 20-11: Membuat thread baru untuk setiap
aliran</span>

Seperti yang Anda pelajari di Bab 16, `thread::spawn` akan membuat thread baru
dan kemudian menjalankan kode dalam closure di thread baru tersebut. Jika Anda
menjalankan kode ini dan memuat _/sleep_ di peramban Anda, lalu _/_ di dua tab
peramban lagi, Anda memang akan melihat bahwa permintaan ke _/_ tidak harus
menunggu _/sleep_ selesai. Namun, seperti yang telah kami sebutkan, hal ini
pada akhirnya akan membebani sistem secara berlebihan karena Anda akan membuat
thread baru tanpa batas apa pun.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-a-similar-interface-for-a-finite-number-of-threads"></a>

#### Membuat Jumlah Thread yang Terbatas

Kita ingin thread pool kita bekerja dengan cara yang mirip dan akrab sehingga
beralih dari thread ke thread pool tidak memerlukan perubahan besar pada kode
yang menggunakan API kita. Daftar 20-12 menunjukkan antarmuka hipotetis untuk
struct `ThreadPool` yang ingin kita gunakan sebagai pengganti `thread::spawn`.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-12/src/main.rs:here}}
```

<span class="caption">Daftar 20-12: Antarmuka `ThreadPool` ideal kita</span>

Kita menggunakan `ThreadPool::new` untuk membuat thread pool baru dengan jumlah
thread yang dapat dikonfigurasi, dalam hal ini empat. Kemudian, di dalam loop
`for`, `pool.execute` memiliki antarmuka yang mirip dengan `thread::spawn`
karena menerima closure yang harus dijalankan oleh pool untuk setiap aliran.
Kita perlu mengimplementasikan `pool.execute` agar mengambil closure tersebut
dan memberikannya ke sebuah thread di dalam pool untuk dijalankan. Kode ini
belum dapat dikompilasi, tetapi kita akan mencobanya sehingga kompiler dapat
memandu kita dalam memperbaikinya.

<!-- Old headings. Do not remove or links may break. -->

<a id="building-the-threadpool-struct-using-compiler-driven-development"></a>

#### Membangun `ThreadPool` Menggunakan Pengembangan Berbasis Kompiler

Buat perubahan pada Daftar 20-12 ke _src/main.rs_, lalu mari kita gunakan
kesalahan kompiler dari `cargo check` untuk memandu pengembangan kita. Berikut
adalah kesalahan pertama yang kita dapatkan:

```console
{{#include ../../listings/ch20-web-server/listing-20-12/output.txt}}
```

Bagus! Kesalahan ini memberi tahu kita bahwa kita memerlukan tipe atau modul
`ThreadPool`, jadi kita akan membuatnya sekarang. Implementasi `ThreadPool` kita
akan independen dari jenis pekerjaan yang dilakukan server web kita. Jadi, mari
kita ubah crate `hello` dari binary crate menjadi library crate untuk
menampung implementasi `ThreadPool` kita. Setelah berubah menjadi library crate,
kita juga dapat menggunakan pustaka thread pool terpisah ini untuk pekerjaan
apa pun yang ingin kita lakukan dengan thread pool, bukan hanya untuk melayani
permintaan web.

Buat file _src/lib.rs_ yang berisi kode berikut, yang merupakan definisi
paling sederhana dari struct `ThreadPool` yang dapat kita miliki untuk saat
ini:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch20-web-server/no-listing-01-define-threadpool-struct/src/lib.rs}}
```

Kemudian edit file _main.rs_ untuk membawa `ThreadPool` ke dalam cakupan dari
library crate dengan menambahkan kode berikut ke bagian atas _src/main.rs_:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch20-web-server/no-listing-01-define-threadpool-struct/src/main.rs:here}}
```

Kode ini masih belum dapat bekerja, tetapi mari kita periksa lagi untuk
mendapatkan kesalahan berikutnya yang perlu kita tangani:

```console
{{#include ../../listings/ch20-web-server/no-listing-01-define-threadpool-struct/output.txt}}
```

Kesalahan ini menunjukkan bahwa selanjutnya kita perlu membuat fungsi terkait
bernama `new` untuk `ThreadPool`. Kita juga tahu bahwa `new` harus memiliki satu
parameter yang dapat menerima `4` sebagai argumen dan harus mengembalikan
instance `ThreadPool`. Mari kita implementasikan fungsi `new` paling sederhana
yang memiliki karakteristik tersebut:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch20-web-server/no-listing-02-impl-threadpool-new/src/lib.rs}}
```

Kita memilih `usize` sebagai tipe parameter `size`, karena kita tahu bahwa
jumlah thread negatif tidak masuk akal. Kita juga tahu kita akan menggunakan
angka 4 ini sebagai jumlah elemen dalam koleksi thread, yang merupakan tujuan
dari tipe `usize`, seperti yang dibahas di bagian [“Tipe
Integer”][integer-types]<!-- ignore --> di Bab 3.

Mari kita periksa kodenya lagi:

```console
{{#include ../../listings/ch20-web-server/no-listing-02-impl-threadpool-new/output.txt}}
```

Sekarang kesalahan terjadi karena kita tidak memiliki method `execute` pada
`ThreadPool`. Ingat kembali dari bagian [“Membuat Jumlah Thread yang
Terbatas”](#creating-a-similar-interface-for-a-finite-number-of-threads)<!--
ignore --> bahwa kita memutuskan thread pool kita harus memiliki antarmuka yang
mirip dengan `thread::spawn`. Selain itu, kita akan mengimplementasikan fungsi
`execute` sehingga mengambil closure yang diberikan kepadanya dan memberikannya
ke thread yang menganggur di dalam pool untuk dijalankan.

Kita akan mendefinisikan method `execute` pada `ThreadPool` agar menerima
closure sebagai parameter. Ingat kembali dari bagian [“Memindahkan Nilai yang
Ditangkap Keluar dari Closure dan Trait `Fn`”][fn-traits]<!-- ignore --> di Bab
13 bahwa kita dapat menerima closure sebagai parameter dengan tiga trait
berbeda: `Fn`, `FnMut`, dan `FnOnce`. Kita perlu memutuskan jenis closure mana
yang akan digunakan di sini. Kita tahu pada akhirnya kita akan melakukan sesuatu
yang mirip dengan implementasi `thread::spawn` pustaka standar, sehingga kita
dapat melihat batasan (_bound_) apa yang dimiliki signature `thread::spawn` pada
parameternya. Dokumentasi menunjukkan hal berikut kepada kita:

```rust,ignore
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
    where
        F: FnOnce() -> T,
        F: Send + 'static,
        T: Send + 'static,
```

Parameter tipe `F` adalah yang menjadi perhatian kita di sini; parameter tipe
`T` terkait dengan nilai kembalian, dan kita tidak membutuhkannya. Kita dapat
melihat bahwa `spawn` menggunakan `FnOnce` sebagai trait bound pada `F`. Ini
kemungkinan juga yang kita inginkan, karena pada akhirnya kita akan meneruskan
argumen yang kita dapatkan di `execute` ke `spawn`. Kita dapat semakin yakin
bahwa `FnOnce` adalah trait yang ingin kita gunakan karena thread yang
menjalankan sebuah permintaan hanya akan mengeksekusi closure permintaan itu
satu kali, yang sesuai dengan `Once` pada `FnOnce`.

Parameter tipe `F` juga memiliki trait bound `Send` dan lifetime bound
`'static`, yang berguna dalam situasi kita: kita membutuhkan `Send` untuk
mentransfer closure dari satu thread ke thread lain dan `'static` karena kita
tidak tahu berapa lama thread akan dieksekusi. Mari kita buat method `execute`
pada `ThreadPool` yang akan menerima parameter generik bertipe `F` dengan
batasan-batasan ini:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch20-web-server/no-listing-03-define-execute/src/lib.rs:here}}
```

Kita masih menggunakan `()` setelah `FnOnce` karena `FnOnce` ini
merepresentasikan closure yang tidak menerima parameter dan mengembalikan tipe
unit `()`. Sama seperti definisi fungsi, tipe kembalian dapat dihilangkan dari
signature, tetapi meskipun kita tidak memiliki parameter, kita tetap memerlukan
tanda kurung.

Sekali lagi, ini adalah implementasi paling sederhana dari method `execute`: ia
tidak melakukan apa-apa, tetapi kita hanya berusaha membuat kode kita
terkompilasi. Mari kita periksa lagi:

```console
{{#include ../../listings/ch20-web-server/no-listing-03-define-execute/output.txt}}
```

Berhasil dikompilasi! Namun perhatikan bahwa jika Anda mencoba `cargo run` dan
membuat permintaan di peramban, Anda akan melihat kesalahan di peramban yang
kita lihat di awal bab ini. Pustaka kita sebenarnya belum memanggil closure yang
diteruskan ke `execute`!

> Catatan: Sebuah pepatah yang mungkin pernah Anda dengar tentang bahasa dengan
> kompiler yang ketat, seperti Haskell dan Rust, adalah “jika kodenya
> terkompilasi, berarti ia bekerja.” Namun pepatah ini tidak berlaku secara
> universal. Proyek kita terkompilasi, tetapi sama sekali tidak melakukan apa
> pun! Jika kita membangun proyek nyata yang lengkap, ini akan menjadi waktu
> yang tepat untuk mulai menulis unit test guna memeriksa bahwa kode
> terkompilasi _dan_ memiliki perilaku yang kita inginkan.

#### Memvalidasi Jumlah Thread di `new`

Kita belum melakukan apa pun dengan parameter untuk `new` dan `execute`. Mari
kita implementasikan badan fungsi-fungsi ini dengan perilaku yang kita inginkan.
Untuk memulai, mari pikirkan tentang `new`. Sebelumnya kita memilih tipe tidak
bertanda (_unsigned_) untuk parameter `size`, karena pool dengan jumlah thread
negatif tidak masuk akal. Namun, pool dengan nol thread juga tidak masuk akal,
padahal nol adalah `usize` yang sepenuhnya valid. Kita akan menambahkan kode
untuk memeriksa bahwa `size` lebih besar dari nol sebelum mengembalikan instance
`ThreadPool` dan membuat program panik jika menerima nol dengan menggunakan
makro `assert!`, seperti yang ditunjukkan pada Daftar 20-13.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-13/src/lib.rs:here}}
```

<span class="caption">Daftar 20-13: Mengimplementasikan `ThreadPool::new` agar
panik jika `size` bernilai nol</span>

Kita juga telah menambahkan beberapa dokumentasi untuk `ThreadPool` kita dengan
komentar doc. Perhatikan bahwa kita mengikuti praktik dokumentasi yang baik
dengan menambahkan bagian yang menyebutkan situasi di mana fungsi kita dapat
panik, seperti yang dibahas di Bab 14. Coba jalankan `cargo doc --open` dan
klik struct `ThreadPool` untuk melihat seperti apa dokumentasi yang dihasilkan
untuk `new`!

Alih-alih menambahkan makro `assert!` seperti yang kita lakukan di sini, kita
dapat mengubah `new` menjadi `build` dan mengembalikan `Result` seperti yang
kita lakukan dengan `Config::build` di proyek I/O pada Daftar 12-9. Namun dalam
kasus ini kita memutuskan bahwa mencoba membuat thread pool tanpa thread sama
sekali harus menjadi kesalahan yang tidak dapat dipulihkan. Jika Anda merasa
tertarik, cobalah menulis fungsi bernama `build` dengan signature berikut untuk
dibandingkan dengan fungsi `new`:

```rust,ignore
pub fn build(size: usize) -> Result<ThreadPool, PoolCreationError> {
```

#### Membuat Ruang untuk Menyimpan Thread

Sekarang setelah kita memiliki cara untuk mengetahui bahwa kita memiliki jumlah
thread yang valid untuk disimpan di dalam pool, kita dapat membuat thread-thread
tersebut dan menyimpannya di dalam struct `ThreadPool` sebelum mengembalikan
struct tersebut. Tetapi bagaimana cara kita “menyimpan” sebuah thread? Mari
kita lihat kembali signature `thread::spawn`:

```rust,ignore
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
    where
        F: FnOnce() -> T,
        F: Send + 'static,
        T: Send + 'static,
```

Fungsi `spawn` mengembalikan `JoinHandle<T>`, di mana `T` adalah tipe yang
dikembalikan oleh closure. Mari kita coba menggunakan `JoinHandle` juga dan
lihat apa yang terjadi. Dalam kasus kita, closure yang kita teruskan ke thread
pool akan menangani koneksi dan tidak mengembalikan apa pun, sehingga `T` akan
menjadi tipe unit `()`.

Kode pada Daftar 20-14 akan terkompilasi tetapi belum membuat thread apa pun.
Kita telah mengubah definisi `ThreadPool` untuk menyimpan vector dari instance
`thread::JoinHandle<()>`, menginisialisasi vector dengan kapasitas `size`,
menyiapkan loop `for` yang akan menjalankan beberapa kode untuk membuat thread,
dan mengembalikan instance `ThreadPool` yang berisi thread-thread tersebut.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-14/src/lib.rs:here}}
```

<span class="caption">Daftar 20-14: Membuat vector untuk `ThreadPool` guna
menyimpan thread</span>

Kita telah membawa `std::thread` ke dalam cakupan di library crate, karena kita
menggunakan `thread::JoinHandle` sebagai tipe item dalam vector di `ThreadPool`.

Begitu ukuran yang valid diterima, `ThreadPool` kita membuat vector baru yang
dapat menampung `size` item. Fungsi `with_capacity` melakukan tugas yang sama
seperti `Vec::new` tetapi dengan satu perbedaan penting: ia melakukan
pra-alokasi ruang di dalam vector. Karena kita tahu bahwa kita perlu menyimpan
`size` elemen di dalam vector, melakukan alokasi ini di awal sedikit lebih
efisien daripada menggunakan `Vec::new`, yang mengubah ukurannya sendiri saat
elemen dimasukkan.

Ketika Anda menjalankan `cargo check` lagi, seharusnya berhasil.

#### Struct `Worker` yang Bertanggung Jawab Mengirim Kode dari `ThreadPool` ke Thread

Kita meninggalkan sebuah komentar di dalam loop `for` pada Daftar 20-14 terkait
pembuatan thread. Di sini, kita akan melihat bagaimana kita benar-benar membuat
thread. Pustaka standar menyediakan `thread::spawn` sebagai cara untuk membuat
thread, dan `thread::spawn` mengharapkan untuk mendapatkan sejumlah kode yang
harus dijalankan thread segera setelah thread dibuat. Namun, dalam kasus kita,
kita ingin membuat thread dan membuatnya _menunggu_ kode yang akan kita kirim
nanti. Implementasi thread dari pustaka standar tidak menyertakan cara apa pun
untuk melakukan itu; kita harus mengimplementasikannya secara manual.

Kita akan mengimplementasikan perilaku ini dengan memperkenalkan struktur data
baru di antara `ThreadPool` dan thread-thread yang akan mengelola perilaku baru
ini. Kita akan menyebut struktur data ini _Worker_, yang merupakan istilah umum
dalam implementasi pooling. Worker mengambil kode yang perlu dijalankan dan
menjalankan kode tersebut di thread milik Worker. Bayangkan orang-orang yang
bekerja di dapur restoran: para pekerja menunggu sampai pesanan datang dari
pelanggan, lalu mereka bertanggung jawab untuk mengambil pesanan tersebut dan
menyelesaikannya.

Alih-alih menyimpan vector instance `JoinHandle<()>` di dalam thread pool, kita
akan menyimpan instance struct `Worker`. Setiap `Worker` akan menyimpan satu
instance `JoinHandle<()>`. Kemudian kita akan mengimplementasikan sebuah method
pada `Worker` yang akan mengambil closure berisi kode untuk dijalankan dan
mengirimkannya ke thread yang sudah berjalan untuk dieksekusi. Kita juga akan
memberi setiap worker sebuah `id` sehingga kita dapat membedakan antara
worker yang berbeda di dalam pool saat melakukan logging atau debugging.

Berikut adalah proses baru yang akan terjadi saat kita membuat `ThreadPool`.
Kita akan mengimplementasikan kode yang mengirimkan closure ke thread setelah
kita menyiapkan `Worker` dengan cara ini:

1. Definisikan struct `Worker` yang menyimpan `id` dan `JoinHandle<()>`.
2. Ubah `ThreadPool` agar menyimpan vector instance `Worker`.
3. Definisikan fungsi `Worker::new` yang menerima nomor `id` dan mengembalikan
   instance `Worker` yang menyimpan `id` dan sebuah thread yang dibuat dengan
   closure kosong.
4. Di dalam `ThreadPool::new`, gunakan penghitung loop `for` untuk menghasilkan
   `id`, buat `Worker` baru dengan `id` tersebut, dan simpan worker di dalam
   vector.

Jika Anda siap menghadapi tantangan, cobalah mengimplementasikan perubahan ini
sendiri sebelum melihat kode pada Daftar 20-15.

Siap? Berikut adalah Daftar 20-15 dengan salah satu cara untuk melakukan
modifikasi sebelumnya.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-15/src/lib.rs:here}}
```

<span class="caption">Daftar 20-15: Memodifikasi `ThreadPool` untuk menyimpan
instance `Worker` alih-alih menyimpan thread secara langsung</span>

Kita telah mengubah nama field pada `ThreadPool` dari `threads` menjadi
`workers` karena sekarang menyimpan instance `Worker` alih-alih instance
`JoinHandle<()>`. Kita menggunakan penghitung di loop `for` sebagai argumen
untuk `Worker::new`, dan kita menyimpan setiap `Worker` baru ke dalam vector
bernama `workers`.

Kode eksternal (seperti server kita di _src/main.rs_) tidak perlu mengetahui
detail implementasi mengenai penggunaan struct `Worker` di dalam `ThreadPool`,
jadi kita menjadikan struct `Worker` dan fungsi `new`-nya bersifat privat.
Fungsi `Worker::new` menggunakan `id` yang kita berikan dan menyimpan instance
`JoinHandle<()>` yang dibuat dengan membuat thread baru menggunakan closure
kosong.

> Catatan: Jika sistem operasi tidak dapat membuat thread karena sumber daya
> sistem tidak mencukupi, `thread::spawn` akan panik. Itu akan menyebabkan
> seluruh server kita panik, meskipun pembuatan beberapa thread mungkin
> berhasil. Demi kesederhanaan, perilaku ini tidak masalah, tetapi dalam
> implementasi thread pool produksi, Anda mungkin ingin menggunakan
> [`std::thread::Builder`][builder]<!-- ignore --> dan method
> [`spawn`][builder-spawn]<!-- ignore -->-nya yang mengembalikan `Result`.

Kode ini akan terkompilasi dan akan menyimpan sejumlah instance `Worker` yang
kita tentukan sebagai argumen ke `ThreadPool::new`. Tetapi kita _masih_ belum
memproses closure yang kita dapatkan di `execute`. Mari kita lihat cara
melakukannya selanjutnya.

#### Mengirim Permintaan ke Thread melalui Channel

Masalah berikutnya yang akan kita atasi adalah closure yang diberikan ke
`thread::spawn` sama sekali tidak melakukan apa-apa. Saat ini, kita mendapatkan
closure yang ingin dieksekusi di dalam method `execute`. Namun kita perlu
memberikan closure kepada `thread::spawn` untuk dijalankan saat kita membuat
setiap `Worker` selama pembuatan `ThreadPool`.

Kita ingin struct `Worker` yang baru saja kita buat mengambil kode yang akan
dijalankan dari antrean yang disimpan di `ThreadPool` dan mengirimkan kode itu
ke thread-nya untuk dijalankan.

Channel yang kita pelajari di Bab 16—cara sederhana untuk berkomunikasi antara
dua thread—akan sangat cocok untuk kasus penggunaan ini. Kita akan menggunakan
channel agar berfungsi sebagai antrean pekerjaan, dan `execute` akan mengirimkan
pekerjaan dari `ThreadPool` ke instance `Worker`, yang akan mengirimkan
pekerjaan tersebut ke thread-nya. Berikut rencananya:

1. `ThreadPool` akan membuat sebuah channel dan memegang pengirimnya (`sender`).
2. Setiap `Worker` akan memegang penerimanya (`receiver`).
3. Kita akan membuat struct `Job` baru yang akan menampung closure yang ingin
   kita kirimkan melalui channel.
4. Method `execute` akan mengirimkan pekerjaan yang ingin dieksekusi melalui
   pengirim.
5. Di dalam thread-nya, `Worker` akan melakukan loop pada penerimanya dan
   mengeksekusi closure dari setiap pekerjaan yang diterimanya.

Mari kita mulai dengan membuat channel di `ThreadPool::new` dan menyimpan
pengirimnya di dalam instance `ThreadPool`, seperti yang ditunjukkan pada Daftar
20-16. Struct `Job` tidak menyimpan apa pun untuk saat ini, tetapi akan menjadi
tipe item yang kita kirimkan melalui channel.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-16/src/lib.rs:here}}
```

<span class="caption">Daftar 20-16: Memodifikasi `ThreadPool` untuk menyimpan
pengirim dari sebuah channel yang mentransmisikan instance `Job`</span>

Di dalam `ThreadPool::new`, kita membuat channel baru dan membuat pool
menyimpan pengirimnya. Ini akan berhasil dikompilasi.

Mari kita coba meneruskan penerima channel ke setiap worker saat thread pool
membuat channel. Kita tahu kita ingin menggunakan penerima di thread yang dibuat
oleh worker, jadi kita akan merujuk ke parameter `receiver` di dalam closure.
Kode pada Daftar 20-17 belum akan dapat dikompilasi sepenuhnya.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-17/src/lib.rs:here}}
```

<span class="caption">Daftar 20-17: Meneruskan penerima ke para worker</span>

Kita telah membuat beberapa perubahan kecil dan lugas: kita meneruskan
penerima ke dalam `Worker::new`, lalu kita menggunakannya di dalam closure.

Ketika kita mencoba memeriksa kode ini, kita mendapatkan kesalahan berikut:

```console
{{#include ../../listings/ch20-web-server/listing-20-17/output.txt}}
```

Kode tersebut mencoba meneruskan `receiver` ke beberapa instance `Worker`. Hal
ini tidak akan berhasil, seperti yang Anda ingat dari Bab 16: implementasi
channel yang disediakan Rust adalah multiple _producer_, single _consumer_. Ini
berarti kita tidak dapat begitu saja mengkloning ujung konsumen dari channel
untuk memperbaiki kode ini. Kita juga tidak ingin mengirim satu pesan beberapa
kali ke beberapa konsumen; kita menginginkan satu daftar pesan dengan beberapa
worker sedemikian rupa sehingga setiap pesan diproses satu kali.

Selain itu, mengambil pekerjaan dari antrean channel melibatkan pengubahan
(_mutating_) `receiver`, sehingga thread-thread memerlukan cara yang aman untuk
berbagi dan memodifikasi `receiver`; jika tidak, kita mungkin mengalami race
condition (seperti yang dibahas di Bab 16).

Ingat kembali smart pointer yang thread-safe yang dibahas di Bab 16: untuk
berbagi ownership di beberapa thread dan memungkinkan thread mengubah nilainya,
kita perlu menggunakan `Arc<Mutex<T>>`. Tipe `Arc` akan memungkinkan beberapa
worker memiliki receiver, dan `Mutex` akan memastikan bahwa hanya satu worker
yang mendapatkan pekerjaan dari receiver pada satu waktu. Daftar 20-18
menunjukkan perubahan yang perlu kita lakukan.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-18/src/lib.rs:here}}
```

<span class="caption">Daftar 20-18: Berbagi penerima di antara para worker
menggunakan `Arc` dan `Mutex`</span>

Di dalam `ThreadPool::new`, kita meletakkan penerima di dalam `Arc` dan `Mutex`.
Untuk setiap worker baru, kita mengkloning `Arc` guna menaikkan hitungan
reference sehingga para worker dapat berbagi ownership penerima.

Dengan perubahan ini, kode terkompilasi! Kita hampir sampai!

#### Mengimplementasikan Method `execute`

Mari kita akhirnya mengimplementasikan method `execute` pada `ThreadPool`. Kita
juga akan mengubah `Job` dari sebuah struct menjadi type alias untuk objek
trait yang menampung tipe closure yang diterima oleh `execute`. Seperti yang
dibahas di bagian [“Membuat Sinonim Tipe dengan Type
Alias”][creating-type-synonyms-with-type-aliases]<!-- ignore --> di Bab 19,
type alias memungkinkan kita memperpendek tipe yang panjang agar mudah
digunakan. Lihat Daftar 20-19.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-19/src/lib.rs:here}}
```

<span class="caption">Daftar 20-19: Membuat type alias `Job` untuk sebuah `Box`
yang menampung setiap closure lalu mengirimkan pekerjaan tersebut melalui
channel</span>

Setelah membuat instance `Job` baru menggunakan closure yang kita dapatkan di
`execute`, kita mengirimkan pekerjaan tersebut melalui ujung pengirim channel.
Kita memanggil `unwrap` pada `send` untuk mengantisipasi kasus pengiriman gagal.
Hal ini mungkin terjadi jika, misalnya, kita menghentikan semua thread kita dari
eksekusi, yang berarti ujung penerima telah berhenti menerima pesan baru. Saat
ini, kita tidak dapat menghentikan thread kita dari eksekusi: thread-thread kita
terus mengeksekusi selama pool ada. Alasan kita menggunakan `unwrap` adalah
karena kita tahu kasus kegagalan tidak akan terjadi, tetapi kompiler tidak tahu
itu.

Tetapi kita belum sepenuhnya selesai! Di dalam worker, closure kita yang
diteruskan ke `thread::spawn` masih hanya _merujuk_ ujung penerima channel.
Sebaliknya, kita perlu closure tersebut melakukan loop selamanya, meminta
pekerjaan dari ujung penerima channel dan menjalankan pekerjaan tersebut ketika
mendapatkannya. Mari kita buat perubahan yang ditunjukkan pada Daftar 20-20 ke
`Worker::new`.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-20/src/lib.rs:here}}
```

<span class="caption">Daftar 20-20: Menerima dan mengeksekusi pekerjaan di
thread milik worker</span>

Di sini, pertama-tama kita memanggil `lock` pada `receiver` untuk memperoleh
mutex, lalu kita memanggil `unwrap` untuk panik jika ada kesalahan. Memperoleh
kunci (_lock_) dapat gagal jika mutex berada dalam keadaan _poisoned_ (teracuni),
yang dapat terjadi jika beberapa thread lain mengalami panik saat memegang kunci
alih-alih melepaskannya. Dalam situasi ini, memanggil `unwrap` agar thread ini
panik adalah tindakan yang tepat untuk diambil. Jangan ragu untuk mengubah
`unwrap` ini menjadi `expect` dengan pesan kesalahan yang bermakna bagi Anda.

Jika kita mendapatkan kunci pada mutex, kita memanggil `recv` untuk menerima
`Job` dari channel. `unwrap` terakhir menangani kesalahan di sini juga, yang
mungkin terjadi jika thread yang memegang pengirim telah dimatikan, mirip dengan
bagaimana method `send` mengembalikan `Err` jika penerima dimatikan.

Pemanggilan `recv` bersifat memblokir (_blocking_), sehingga jika belum ada
pekerjaan, thread saat ini akan menunggu hingga pekerjaan tersedia. `Mutex<T>`
memastikan bahwa hanya satu thread `Worker` pada satu waktu yang mencoba
meminta pekerjaan.

Thread pool kita sekarang dalam kondisi bekerja! Jalankan `cargo run` dan buat
beberapa permintaan:

<!-- manual-regeneration
cd listings/ch20-web-server/listing-20-20
cargo run
make some requests to 127.0.0.1:7878
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
warning: field is never read: `workers`
 --> src/lib.rs:7:5
  |
7 |     workers: Vec<Worker>,
  |     ^^^^^^^^^^^^^^^^^^^^
  |
  = note: `#[warn(dead_code)]` on by default

warning: field is never read: `id`
  --> src/lib.rs:48:5
   |
48 |     id: usize,
   |     ^^^^^^^^^

warning: field is never read: `thread`
  --> src/lib.rs:49:5
   |
49 |     thread: thread::JoinHandle<()>,
   |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

warning: `hello` (lib) generated 3 warnings
    Finished dev [unoptimized + debuginfo] target(s) in 1.40s
     Running `target/debug/hello`
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
```

Berhasil! Sekarang kita memiliki thread pool yang mengeksekusi koneksi secara
asinkron. Tidak pernah ada lebih dari empat thread yang dibuat, sehingga sistem
kita tidak akan kelebihan beban jika server menerima banyak permintaan. Jika
kita membuat permintaan ke _/sleep_, server akan dapat melayani permintaan lain
dengan meminta thread lain menjalankannya.

> Catatan: jika Anda membuka _/sleep_ di beberapa jendela peramban secara
> bersamaan, halaman-halaman tersebut mungkin dimuat satu per satu dalam
> interval 5 detik. Beberapa peramban web mengeksekusi beberapa instance dari
> permintaan yang sama secara berurutan karena alasan caching. Keterbatasan ini
> tidak disebabkan oleh server web kita.

Setelah mempelajari tentang loop `while let` di Bab 18, Anda mungkin bertanya-tanya
mengapa kita tidak menulis kode thread worker seperti yang ditunjukkan pada
Daftar 20-21.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-21/src/lib.rs:here}}
```

<span class="caption">Daftar 20-21: Implementasi alternatif `Worker::new`
menggunakan `while let`</span>

Kode ini terkompilasi dan berjalan tetapi tidak menghasilkan perilaku threading
yang diinginkan: permintaan yang lambat tetap akan menyebabkan permintaan lain
menunggu untuk diproses. Alasannya agak halus: struct `Mutex` tidak memiliki
method `unlock` publik karena ownership kunci didasarkan pada lifetime dari
`MutexGuard<T>` di dalam `LockResult<MutexGuard<T>>` yang dikembalikan oleh
method `lock`. Pada waktu kompilasi, borrow checker kemudian dapat menegakkan
aturan bahwa sumber daya yang dijaga oleh `Mutex` tidak dapat diakses kecuali
kita memegang kunci tersebut. Namun, implementasi ini juga dapat menyebabkan
kunci dipegang lebih lama dari yang dimaksudkan jika kita tidak memperhatikan
lifetime dari `MutexGuard<T>`.

Kode pada Daftar 20-20 yang menggunakan `let job =
receiver.lock().unwrap().recv().unwrap();` bekerja karena dengan `let`, nilai
sementara apa pun yang digunakan dalam ekspresi di sisi kanan tanda sama dengan
segera di-drop saat pernyataan `let` berakhir. Namun, `while let` (serta `if
let` dan `match`) tidak melakukan drop pada nilai sementara hingga akhir blok
terkait. Pada Daftar 20-21, kunci tetap dipegang selama pemanggilan `job()`,
yang berarti worker lain tidak dapat menerima pekerjaan.

[creating-type-synonyms-with-type-aliases]: ch19-04-advanced-types.html#membuat-sinonim-tipe-dengan-alias-tipe
[integer-types]: ch03-02-data-types.html#tipe-integer
[fn-traits]: ch13-01-closures.html#moving-captured-values-out-of-the-closure-and-the-fn-traits
[builder]: ../std/thread/struct.Builder.html
[builder-spawn]: ../std/thread/struct.Builder.html#method.spawn
