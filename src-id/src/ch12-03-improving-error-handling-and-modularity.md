## Refactoring untuk Meningkatkan Modularitas dan Penanganan Kesalahan

Untuk meningkatkan program kita, kita akan memperbaiki empat masalah yang
berkaitan dengan struktur program dan cara program menangani potensi kesalahan.
Pertama, fungsi `main` kita saat ini melakukan dua tugas: mengurai (_parse_)
argumen dan membaca file. Seiring berkembangnya program kita, jumlah tugas
terpisah yang ditangani oleh fungsi `main` akan bertambah. Semakin banyak
tanggung jawab suatu fungsi, semakin sulit fungsi tersebut dipahami, semakin
sulit diuji, dan semakin sulit diubah tanpa merusak salah satu bagiannya.
Sebaiknya pisahkan fungsionalitas agar setiap fungsi bertanggung jawab atas satu
tugas.

Masalah ini juga berkaitan dengan masalah kedua: meskipun `query` dan
`file_path` adalah variabel konfigurasi untuk program kita, variabel seperti
`contents` digunakan untuk menjalankan logika program. Semakin panjang `main`,
semakin banyak variabel yang perlu kita bawa ke dalam cakupan; semakin banyak
variabel dalam cakupan, semakin sulit melacak tujuan masing-masing variabel.
Sebaiknya kelompokkan variabel konfigurasi ke dalam satu struktur agar tujuannya
jelas.

Masalah ketiga adalah kita menggunakan `expect` untuk mencetak pesan kesalahan
ketika pembacaan file gagal, tetapi pesan kesalahannya hanya mencetak `Should
have been able to read the file`. Membaca file dapat gagal dalam berbagai cara:
misalnya, file tersebut mungkin tidak ada, atau kita mungkin tidak memiliki izin
untuk membukanya. Saat ini, apa pun situasinya, kita akan mencetak pesan
kesalahan yang sama untuk semuanya, yang tidak memberi informasi apa pun kepada
pengguna!

Keempat, kita menggunakan `expect` berulang kali untuk menangani kesalahan yang
berbeda, dan jika pengguna menjalankan program kita tanpa menyertakan cukup
argumen, mereka akan mendapatkan pesan kesalahan `index out of bounds` dari Rust
yang tidak menjelaskan masalahnya dengan jelas. Alangkah baiknya jika seluruh
kode penanganan kesalahan berada di satu tempat sehingga pemelihara kode di
masa depan hanya perlu memeriksa satu tempat jika logika penanganan kesalahan
perlu diubah. Menempatkan semua kode penanganan kesalahan di satu tempat juga
memastikan bahwa kita mencetak pesan yang bermakna bagi pengguna akhir kita.

Mari kita atasi keempat masalah ini dengan melakukan refactoring pada proyek
kita.

### Pemisahan Tanggung Jawab untuk Proyek Biner

Masalah pengorganisasian berupa pemberian tanggung jawab untuk banyak tugas
kepada fungsi `main` umum terjadi pada banyak proyek biner. Akibatnya,
komunitas Rust mengembangkan panduan untuk memisahkan tanggung jawab yang
berbeda pada program biner ketika `main` mulai membesar. Proses ini memiliki
langkah-langkah berikut:

- Pisahkan program Anda menjadi _main.rs_ dan _lib.rs_ dan pindahkan logika
  program Anda ke _lib.rs_.
- Selama logika penguraian baris perintah Anda masih kecil, logika tersebut
  dapat tetap berada di _main.rs_.
- Ketika logika penguraian baris perintah mulai rumit, ekstraklah dari
  _main.rs_ dan pindahkan ke _lib.rs_.

Tanggung jawab yang tersisa di fungsi `main` setelah proses ini harus dibatasi
pada hal-hal berikut:

- Memanggil logika penguraian baris perintah dengan nilai argumen
- Menyiapkan konfigurasi lain yang diperlukan
- Memanggil fungsi `run` di _lib.rs_
- Menangani kesalahan jika `run` mengembalikan kesalahan

Pola ini adalah tentang pemisahan tanggung jawab (_separation of concerns_):
_main.rs_ menangani jalannya program, dan _lib.rs_ menangani semua logika
dari tugas yang dijalankan. Karena Anda tidak dapat menguji fungsi `main`
secara langsung, struktur ini memungkinkan Anda menguji seluruh logika program
dengan memindahkannya ke fungsi-fungsi di _lib.rs_. Kode yang tersisa di
_main.rs_ akan cukup kecil sehingga kebenarannya dapat diverifikasi hanya
dengan membacanya. Mari kita rombak program kita dengan mengikuti proses ini.

#### Mengekstrak Pengurai Argumen

Kita akan mengekstrak fungsionalitas untuk mengurai argumen ke dalam sebuah
fungsi yang akan dipanggil `main` guna mempersiapkan pemindahan logika
penguraian baris perintah ke _src/lib.rs_. Daftar 12-5 menunjukkan awal baru
dari `main` yang memanggil fungsi baru `parse_config`, yang akan kita
definisikan di _src/main.rs_ untuk sementara waktu.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-05/src/main.rs:here}}
```

<span class="caption">Daftar 12-5: Mengekstrak fungsi `parse_config` dari
`main`</span>

Kita masih mengumpulkan argumen baris perintah ke dalam sebuah vector, tetapi
alih-alih menetapkan nilai argumen pada indeks 1 ke variabel `query` dan nilai
argumen pada indeks 2 ke variabel `file_path` di dalam fungsi `main`, kita
mengirimkan seluruh vector tersebut ke fungsi `parse_config`. Fungsi
`parse_config` kemudian menyimpan logika yang menentukan argumen mana masuk ke
variabel mana dan mengembalikan nilai-nilai tersebut ke `main`. Kita tetap
membuat variabel `query` dan `file_path` di `main`, tetapi `main` tidak lagi
memiliki tanggung jawab menentukan bagaimana argumen baris perintah dan variabel
saling berkorespondensi.

Pengerjaan ulang ini mungkin terlihat berlebihan untuk program kecil kita,
tetapi kita melakukan refactoring secara bertahap dalam langkah-langkah kecil.
Setelah membuat perubahan ini, jalankan kembali program untuk memverifikasi
bahwa penguraian argumen masih berfungsi. Memeriksa kemajuan Anda secara berkala
adalah kebiasaan baik agar lebih mudah mengidentifikasi penyebab masalah ketika
terjadi.

#### Mengelompokkan Nilai Konfigurasi

Kita dapat mengambil langkah kecil lainnya untuk lebih menyempurnakan fungsi
`parse_config`. Saat ini, kita mengembalikan sebuah tuple, tetapi kemudian kita
langsung memecah tuple tersebut menjadi bagian-bagian tersendiri lagi. Ini
adalah tanda bahwa barangkali kita belum memiliki abstraksi yang tepat.

Indikator lain yang menunjukkan adanya ruang untuk perbaikan adalah bagian
`config` dari `parse_config`, yang menyiratkan bahwa kedua nilai yang kita
kembalikan saling terkait dan keduanya merupakan bagian dari satu nilai
konfigurasi. Saat ini kita tidak menyampaikan makna ini dalam struktur data
selain dengan mengelompokkan kedua nilai tersebut ke dalam tuple; sebagai
gantinya, kita akan memasukkan kedua nilai itu ke dalam satu struct dan memberi
nama yang bermakna pada masing-masing field struct tersebut. Melakukan hal ini
akan memudahkan pemelihara kode ini di masa depan untuk memahami bagaimana
nilai-nilai yang berbeda saling berhubungan dan apa tujuannya.

Daftar 12-6 menunjukkan perbaikan pada fungsi `parse_config`.

<span class="filename">Nama file: src/main.rs</span>

```rust,should_panic,noplayground
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-06/src/main.rs:here}}
```

<span class="caption">Daftar 12-6: Melakukan refactoring `parse_config` untuk
mengembalikan instance dari struct `Config`</span>

Kita telah menambahkan struct bernama `Config` yang didefinisikan memiliki field
bernama `query` dan `file_path`. Tanda tangan (_signature_) `parse_config` kini
menunjukkan bahwa fungsi tersebut mengembalikan nilai `Config`. Di dalam badan
`parse_config`, tempat kita sebelumnya mengembalikan string slice yang merujuk
ke nilai `String` di dalam `args`, kini kita mendefinisikan `Config` agar
berisi nilai `String` yang dimiliki sendiri (_owned_). Variabel `args` di
`main` adalah pemilik nilai argumen dan hanya meminjamkannya (_borrow_) kepada
fungsi `parse_config`, yang berarti kita akan melanggar aturan borrowing Rust
jika `Config` mencoba mengambil ownership atas nilai-nilai di dalam `args`.

Ada beberapa cara yang dapat kita lakukan untuk mengelola data `String`; cara
termudah, meskipun agak kurang efisien, adalah dengan memanggil method `clone`
pada nilai-nilai tersebut. Ini akan membuat salinan lengkap dari data untuk
dimiliki oleh instance `Config`, yang memakan lebih banyak waktu dan memori
dibandingkan menyimpan reference ke data string. Namun, mengkloning data juga
membuat kode kita sangat lugas karena kita tidak perlu mengelola lifetime dari
reference tersebut; dalam situasi ini, mengorbankan sedikit performa demi
memperoleh kesederhanaan adalah kompromi yang sepadan.

> ### Kompromi dalam Menggunakan `clone`
>
> Ada kecenderungan di antara banyak Rustacean untuk menghindari penggunaan
> `clone` guna menyelesaikan masalah ownership karena biaya runtime-nya. Di [Bab
> 13][ch13]<!-- ignore -->, Anda akan mempelajari cara menggunakan metode yang
> lebih efisien dalam situasi seperti ini. Namun untuk saat ini, tidak masalah
> menyalin beberapa string agar tetap dapat melangkah maju karena Anda hanya
> membuat salinan ini satu kali dan jalur file serta string kueri Anda sangat
> kecil. Lebih baik memiliki program yang berfungsi meskipun sedikit kurang
> efisien daripada mencoba mengoptimalkan kode secara berlebihan pada percobaan
> pertama. Seiring bertambahnya pengalaman Anda dengan Rust, akan lebih mudah
> untuk langsung memulai dengan solusi yang paling efisien, tetapi untuk saat
> ini, memanggil `clone` sepenuhnya dapat diterima.

Kita telah memperbarui `main` sehingga menempatkan instance `Config` yang
dikembalikan oleh `parse_config` ke dalam variabel bernama `config`, dan kita
memperbarui kode yang sebelumnya menggunakan variabel `query` dan `file_path`
secara terpisah agar kini menggunakan field pada struct `Config` sebagai
gantinya.

Sekarang kode kita lebih jelas menyampaikan bahwa `query` dan `file_path`
saling berkaitan dan tujuannya adalah mengonfigurasi cara kerja program. Kode
apa pun yang menggunakan nilai-nilai ini tahu bahwa nilai tersebut dapat
ditemukan di dalam instance `config` pada field yang dinamai sesuai tujuannya.

#### Membuat Konstruktor untuk `Config`

Sejauh ini, kita telah mengekstrak logika yang bertanggung jawab mengurai
argumen baris perintah dari `main` dan menempatkannya di fungsi `parse_config`.
Melakukan hal itu membantu kita melihat bahwa nilai `query` dan `file_path`
saling terkait dan hubungan tersebut harus disampaikan dalam kode kita. Kita
kemudian menambahkan struct `Config` untuk menamai tujuan terkait dari `query`
dan `file_path` serta agar dapat mengembalikan nama nilai-nilai tersebut sebagai
nama field struct dari fungsi `parse_config`.

Jadi, sekarang karena tujuan fungsi `parse_config` adalah membuat instance
`Config`, kita dapat mengubah `parse_config` dari fungsi biasa menjadi fungsi
bernama `new` yang berasosiasi dengan struct `Config`. Perubahan ini akan
membuat kode lebih idiomatis. Kita dapat membuat instance dari tipe-tipe di
pustaka standar, seperti `String`, dengan memanggil `String::new`. Demikian
pula, dengan mengubah `parse_config` menjadi fungsi `new` yang berasosiasi
dengan `Config`, kita dapat membuat instance `Config` dengan memanggil
`Config::new`. Daftar 12-7 menunjukkan perubahan yang perlu kita buat.

<span class="filename">Nama file: src/main.rs</span>

```rust,should_panic,noplayground
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-07/src/main.rs:here}}
```

<span class="caption">Daftar 12-7: Mengubah `parse_config` menjadi
`Config::new`</span>

Kita telah memperbarui bagian `main` tempat kita memanggil `parse_config` agar
sebagai gantinya memanggil `Config::new`. Kita telah mengubah nama
`parse_config` menjadi `new` dan memindahkannya ke dalam blok `impl`, yang
mengasosiasikan fungsi `new` dengan `Config`. Cobalah kompilasi kode ini lagi
untuk memastikan kode berjalan.

### Memperbaiki Penanganan Kesalahan

Sekarang kita akan memperbaiki penanganan kesalahan kita. Ingat bahwa mencoba
mengakses nilai dalam vector `args` pada indeks 1 atau indeks 2 akan menyebabkan
program panik jika vector berisi kurang dari tiga item. Cobalah jalankan program
tanpa argumen apa pun; hasilnya akan tampak seperti ini:

```console
{{#include ../../listings/ch12-an-io-project/listing-12-07/output.txt}}
```

Baris `index out of bounds: the len is 1 but the index is 1` adalah pesan
kesalahan yang ditujukan untuk pemrogram. Pesan itu tidak akan membantu pengguna
akhir kita memahami apa yang seharusnya mereka lakukan sebagai gantinya. Mari
kita perbaiki sekarang.

#### Memperbaiki Pesan Kesalahan

Pada Daftar 12-8, kita menambahkan pemeriksaan di fungsi `new` yang akan
memverifikasi bahwa slice cukup panjang sebelum mengakses indeks 1 dan 2. Jika
slice tidak cukup panjang, program akan panik dan menampilkan pesan kesalahan
yang lebih baik.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-08/src/main.rs:here}}
```

<span class="caption">Daftar 12-8: Menambahkan pemeriksaan untuk jumlah
argumen</span>

Kode ini mirip dengan [fungsi `Guess::new` yang kita tulis di Daftar
9-13][ch9-custom-types]<!-- ignore -->, tempat kita memanggil `panic!` ketika
argumen `value` berada di luar rentang nilai yang valid. Alih-alih memeriksa
rentang nilai di sini, kita memeriksa bahwa panjang `args` minimal 3 dan sisa
fungsi dapat beroperasi dengan asumsi kondisi ini telah terpenuhi. Jika `args`
memiliki kurang dari tiga item, kondisi ini akan bernilai true, dan kita
memanggil makro `panic!` untuk langsung mengakhiri program.

Dengan beberapa baris kode tambahan di `new` ini, mari kita jalankan program
tanpa argumen apa pun lagi untuk melihat tampilan kesalahannya sekarang:

```console
{{#include ../../listings/ch12-an-io-project/listing-12-08/output.txt}}
```

Output ini lebih baik: sekarang kita memiliki pesan kesalahan yang masuk akal.
Namun, kita juga memiliki informasi tambahan yang tidak ingin kita berikan
kepada pengguna kita. Barangkali menggunakan teknik yang kita pakai di Daftar
9-13 bukanlah yang terbaik untuk digunakan di sini: pemanggilan `panic!` lebih
tepat untuk masalah pemrograman daripada masalah penggunaan, [sebagaimana
dibahas di Bab 9][ch9-error-guidelines]<!-- ignore -->. Sebagai gantinya, kita
akan menggunakan teknik lain yang Anda pelajari di Bab 9—[mengembalikan
`Result`][ch9-result]<!-- ignore --> yang menandakan keberhasilan atau
kesalahan.

<!-- Old headings. Do not remove or links may break. -->

<a id="returning-a-result-from-new-instead-of-calling-panic"></a>

#### Mengembalikan `Result` Alih-alih Memanggil `panic!`

Sebagai gantinya, kita dapat mengembalikan nilai `Result` yang akan berisi
instance `Config` pada kasus berhasil dan akan menjelaskan masalahnya pada kasus
kesalahan. Kita juga akan mengubah nama fungsi dari `new` menjadi `build` karena
banyak pemrogram berharap fungsi `new` tidak pernah gagal. Ketika `Config::build`
berkomunikasi dengan `main`, kita dapat menggunakan tipe `Result` untuk memberi
sinyal adanya masalah. Kemudian kita dapat mengubah `main` untuk mengonversi
varian `Err` menjadi kesalahan yang lebih praktis bagi pengguna kita tanpa teks
tambahan tentang `thread 'main'` dan `RUST_BACKTRACE` yang ditimbulkan oleh
pemanggilan `panic!`.

Daftar 12-9 menunjukkan perubahan yang perlu kita buat pada nilai kembalian dari
fungsi yang sekarang kita sebut `Config::build` dan badan fungsi yang diperlukan
untuk mengembalikan `Result`. Perhatikan bahwa kode ini belum dapat dikompilasi
sampai kita memperbarui `main` juga, yang akan kita lakukan pada daftar
berikutnya.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-09/src/main.rs:here}}
```

<span class="caption">Daftar 12-9: Mengembalikan `Result` dari
`Config::build`</span>

Fungsi `build` kita mengembalikan `Result` dengan instance `Config` pada kasus
berhasil dan `&'static str` pada kasus kesalahan. Nilai kesalahan kita akan
selalu berupa literal string yang memiliki lifetime `'static`.

Kita telah membuat dua perubahan pada badan fungsi: alih-alih memanggil
`panic!` ketika pengguna tidak memberikan cukup argumen, kini kita
mengembalikan nilai `Err`, dan kita telah membungkus nilai kembalian `Config` ke
dalam `Ok`. Perubahan ini membuat fungsi sesuai dengan tanda tangan tipe barunya.

Mengembalikan nilai `Err` dari `Config::build` memungkinkan fungsi `main`
menangani nilai `Result` yang dikembalikan dari fungsi `build` dan keluar dari
proses secara lebih bersih pada kasus kesalahan.

<!-- Old headings. Do not remove or links may break. -->

<a id="calling-confignew-and-handling-errors"></a>

#### Memanggil `Config::build` dan Menangani Kesalahan

Untuk menangani kasus kesalahan dan mencetak pesan yang ramah pengguna, kita
perlu memperbarui `main` guna menangani `Result` yang dikembalikan oleh
`Config::build`, seperti yang ditunjukkan pada Daftar 12-10. Kita juga akan
mengambil alih tanggung jawab keluar dari alat baris perintah dengan kode
kesalahan bukan nol dari `panic!` dan mengimplementasikannya secara manual.
Status keluar bukan nol adalah konvensi untuk memberi sinyal kepada proses yang
memanggil program kita bahwa program keluar dalam keadaan kesalahan.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-10/src/main.rs:here}}
```

<span class="caption">Daftar 12-10: Keluar dengan kode kesalahan jika membangun
`Config` gagal</span>

Dalam daftar ini, kita menggunakan method yang belum kita bahas secara
mendetail: `unwrap_or_else`, yang didefinisikan pada `Result<T, E>` oleh pustaka
standar. Menggunakan `unwrap_or_else` memungkinkan kita mendefinisikan
penanganan kesalahan khusus tanpa `panic!`. Jika `Result` adalah nilai `Ok`,
perilaku method ini mirip dengan `unwrap`: mengembalikan nilai bagian dalam
yang dibungkus `Ok`. Namun, jika nilainya adalah `Err`, method ini memanggil
kode di dalam _closure_, yaitu fungsi anonim yang kita definisikan dan teruskan
sebagai argumen ke `unwrap_or_else`. Kita akan membahas closure secara lebih
mendetail di [Bab 13][ch13]<!-- ignore -->. Untuk saat ini, Anda hanya perlu
tahu bahwa `unwrap_or_else` akan meneruskan nilai bagian dalam dari `Err`, yang
dalam hal ini adalah string statis `"not enough arguments"` yang kita tambahkan
di Daftar 12-9, ke closure kita dalam argumen `err` yang berada di antara garis
vertikal. Kode di dalam closure kemudian dapat menggunakan nilai `err` saat
dijalankan.

Kita telah menambahkan baris `use` baru untuk membawa `process` dari pustaka
standar ke dalam cakupan. Kode dalam closure yang akan dijalankan pada kasus
kesalahan hanya terdiri atas dua baris: kita mencetak nilai `err` lalu memanggil
`process::exit`. Fungsi `process::exit` akan menghentikan program seketika dan
mengembalikan angka yang diteruskan sebagai kode status keluar. Ini mirip dengan
penanganan berbasis `panic!` yang kita gunakan di Daftar 12-8, tetapi kita
tidak lagi mendapatkan semua output tambahan tersebut. Mari kita coba:

```console
{{#include ../../listings/ch12-an-io-project/listing-12-10/output.txt}}
```

Bagus! Output ini jauh lebih ramah bagi pengguna kita.

### Mengekstrak Logika dari `main`

Setelah selesai melakukan refactoring penguraian konfigurasi, mari beralih ke
logika program. Seperti yang telah kita nyatakan di [“Pemisahan Tanggung Jawab
untuk Proyek Biner”](#pemisahan-tanggung-jawab-untuk-proyek-biner)<!-- ignore
-->, kita akan mengekstrak fungsi bernama `run` yang akan menampung semua logika
yang saat ini ada di fungsi `main` yang tidak terlibat dengan penyiapan
konfigurasi atau penanganan kesalahan. Setelah selesai, `main` akan ringkas dan
mudah diverifikasi melalui inspeksi, dan kita akan dapat menulis tes untuk
semua logika lainnya.

Daftar 12-11 menunjukkan fungsi `run` yang diekstrak. Untuk saat ini, kita hanya
melakukan perbaikan kecil dan bertahap berupa mengekstrak fungsi tersebut. Kita
masih mendefinisikan fungsi di dalam _src/main.rs_.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-11/src/main.rs:here}}
```

<span class="caption">Daftar 12-11: Mengekstrak fungsi `run` yang berisi sisa
logika program</span>

Fungsi `run` kini berisi semua logika yang tersisa dari `main`, dimulai dari
membaca file. Fungsi `run` mengambil instance `Config` sebagai argumen.

#### Mengembalikan Kesalahan dari Fungsi `run`

Setelah sisa logika program dipisahkan ke dalam fungsi `run`, kita dapat
meningkatkan penanganan kesalahan, seperti yang kita lakukan dengan
`Config::build` pada Daftar 12-9. Alih-alih membiarkan program panik dengan
memanggil `expect`, fungsi `run` akan mengembalikan `Result<T, E>` ketika
terjadi kesalahan. Ini akan memungkinkan kita lebih lanjut mengonsolidasikan
logika seputar penanganan kesalahan ke dalam `main` dengan cara yang ramah
pengguna. Daftar 12-12 menunjukkan perubahan yang perlu kita buat pada tanda
tangan dan badan `run`.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-12/src/main.rs:here}}
```

<span class="caption">Daftar 12-12: Mengubah fungsi `run` untuk mengembalikan
`Result`</span>

Kita telah membuat tiga perubahan signifikan di sini. Pertama, kita mengubah tipe
kembalian fungsi `run` menjadi `Result<(), Box<dyn Error>>`. Fungsi ini
sebelumnya mengembalikan tipe unit, `()`, dan kita mempertahankannya sebagai
nilai yang dikembalikan pada kasus `Ok`.

Untuk tipe kesalahan, kita menggunakan _objek trait_ `Box<dyn Error>` (dan kita
telah membawa `std::error::Error` ke dalam cakupan dengan pernyataan `use` di
bagian atas). Kita akan membahas objek trait di [Bab 17][ch17]<!-- ignore -->.
Untuk saat ini, cukup ketahui bahwa `Box<dyn Error>` berarti fungsi akan
mengembalikan tipe yang mengimplementasikan trait `Error`, tetapi kita tidak
harus menentukan tipe spesifik apa yang akan menjadi nilai kembaliannya. Hal ini
memberi kita fleksibilitas untuk mengembalikan nilai kesalahan yang mungkin
bertipe berbeda pada kasus kesalahan yang berbeda. Kata kunci `dyn` adalah
singkatan dari “dynamic.”

Kedua, kita telah menghapus pemanggilan `expect` dan menggantinya dengan
operator `?`, seperti yang telah kita bahas di [Bab
9][ch9-question-mark]<!-- ignore -->. Alih-alih memicu `panic!` saat terjadi
kesalahan, `?` akan mengembalikan nilai kesalahan dari fungsi saat ini untuk
ditangani oleh pemanggil.

Ketiga, fungsi `run` kini mengembalikan nilai `Ok` pada kasus berhasil. Kita
telah mendeklarasikan tipe berhasil fungsi `run` sebagai `()` di dalam tanda
tangan, yang berarti kita perlu membungkus nilai tipe unit dalam nilai `Ok`.
Sintaks `Ok(())` ini mungkin terlihat agak aneh pada awalnya, tetapi menggunakan
`()` seperti ini adalah cara idiomatis untuk menunjukkan bahwa kita memanggil
`run` hanya untuk efek sampingnya; fungsi tersebut tidak mengembalikan nilai
yang kita perlukan.

Ketika Anda menjalankan kode ini, kode akan terkompilasi tetapi menampilkan
peringatan:

```console
{{#include ../../listings/ch12-an-io-project/listing-12-12/output.txt}}
```

Rust memberi tahu kita bahwa kode kita mengabaikan nilai `Result` dan nilai
`Result` tersebut mungkin menandakan bahwa telah terjadi kesalahan. Namun kita
tidak memeriksa apakah ada kesalahan atau tidak, dan kompiler mengingatkan kita
bahwa kemungkinan besar kita bermaksud menyertakan kode penanganan kesalahan di
sini! Mari kita perbaiki masalah itu sekarang.

#### Menangani Kesalahan yang Dikembalikan dari `run` di `main`

Kita akan memeriksa kesalahan dan menanganinya menggunakan teknik yang mirip
dengan yang kita gunakan pada `Config::build` di Daftar 12-10, tetapi dengan
sedikit perbedaan:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch12-an-io-project/no-listing-01-handling-errors-in-main/src/main.rs:here}}
```

Kita menggunakan `if let` alih-alih `unwrap_or_else` untuk memeriksa apakah
`run` mengembalikan nilai `Err` dan memanggil `process::exit(1)` jika ya. Fungsi
`run` tidak mengembalikan nilai yang ingin kita `unwrap` dengan cara yang sama
seperti `Config::build` mengembalikan instance `Config`. Karena `run`
mengembalikan `()` pada kasus berhasil, kita hanya peduli untuk mendeteksi
kesalahan, sehingga kita tidak memerlukan `unwrap_or_else` untuk mengembalikan
nilai yang di-unwrap, yang hanya akan berupa `()`.

Badan fungsi `if let` dan `unwrap_or_else` sama dalam kedua kasus: kita mencetak
kesalahan dan keluar.

### Memisahkan Kode ke dalam Library Crate

Proyek `minigrep` kita terlihat bagus sejauh ini! Sekarang kita akan memisahkan
file _src/main.rs_ dan menaruh sebagian kode ke dalam file _src/lib.rs_. Dengan
begitu kita dapat menguji kode tersebut dan memiliki file _src/main.rs_ dengan
tanggung jawab yang lebih sedikit.

Mari kita pindahkan semua kode selain fungsi `main` dari _src/main.rs_ ke
_src/lib.rs_:

- Definisi fungsi `run`
- Pernyataan `use` yang relevan
- Definisi `Config`
- Definisi fungsi `Config::build`

Isi _src/lib.rs_ harus memiliki tanda tangan seperti yang ditunjukkan pada
Daftar 12-13 (kita menghilangkan badan fungsi agar ringkas). Perhatikan bahwa
kode ini belum dapat dikompilasi hingga kita memodifikasi _src/main.rs_ pada
Daftar 12-14.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-13/src/lib.rs:here}}
```

<span class="caption">Daftar 12-13: Memindahkan `Config` dan `run` ke dalam
_src/lib.rs_</span>

Kita telah banyak menggunakan kata kunci `pub`: pada `Config`, pada field dan
method `build`-nya, serta pada fungsi `run`. Sekarang kita memiliki library
crate yang memiliki API publik yang dapat kita uji!

Sekarang kita perlu membawa kode yang telah kita pindahkan ke _src/lib.rs_ ke
dalam cakupan binary crate di _src/main.rs_, seperti yang ditunjukkan pada
Daftar 12-14.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-14/src/main.rs:here}}
```

<span class="caption">Daftar 12-14: Menggunakan library crate `minigrep` di
_src/main.rs_</span>

Kita menambahkan baris `use minigrep::Config` untuk membawa tipe `Config` dari
library crate ke dalam cakupan binary crate, dan kita mengawali fungsi `run`
dengan nama crate kita. Sekarang seluruh fungsionalitas seharusnya sudah
terhubung dan berfungsi. Jalankan program dengan `cargo run` dan pastikan
semuanya berjalan dengan benar.

Fuh! Pekerjaan yang cukup banyak, tetapi kita telah menyiapkan diri kita untuk
sukses di masa depan. Kini penanganan kesalahan jauh lebih mudah, dan kita telah
membuat kode menjadi lebih modular. Hampir seluruh pekerjaan kita akan dilakukan
di _src/lib.rs_ mulai dari sini dan seterusnya.

Mari kita manfaatkan modularitas yang baru kita peroleh ini dengan melakukan
sesuatu yang sebelumnya sulit dilakukan dengan kode lama tetapi mudah dengan
kode baru: kita akan menulis beberapa tes!

[ch13]: ch13-00-functional-features.html
[ch9-custom-types]: ch09-03-to-panic-or-not-to-panic.html#membuat-tipe-kustom-untuk-validasi
[ch9-error-guidelines]: ch09-03-to-panic-or-not-to-panic.html#panduan-untuk-penanganan-kesalahan
[ch9-result]: ch09-02-recoverable-errors-with-result.html
[ch17]: ch17-00-oop.html
[ch9-question-mark]: ch09-02-recoverable-errors-with-result.html#jalan-pintas-untuk-menyebarkan-kesalahan-operator-
