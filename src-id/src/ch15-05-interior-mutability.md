## `RefCell<T>` dan Pola Mutabilitas Interior

_Mutabilitas interior_ (_interior mutability_) adalah pola desain di Rust yang
memungkinkan Anda mengubah data bahkan ketika ada reference immutable ke data
tersebut; biasanya, tindakan ini tidak diizinkan oleh aturan borrowing. Untuk
mengubah data, pola ini menggunakan kode `unsafe` di dalam struktur data untuk
melenturkan aturan biasa Rust yang mengatur mutasi dan borrowing. Kode unsafe
menunjukkan kepada kompiler bahwa kita memeriksa aturan tersebut secara manual
alih-alih mengandalkan kompiler untuk memeriksanya bagi kita; kami akan membahas
kode unsafe lebih lanjut di Bab 19.

Kita dapat menggunakan tipe yang menerapkan pola mutabilitas interior hanya
ketika kita dapat memastikan bahwa aturan borrowing akan diikuti saat runtime,
meskipun kompiler tidak dapat menjamin hal itu. Kode `unsafe` yang terlibat
kemudian dibungkus dalam API yang aman, dan tipe luarnya tetap bersifat
immutable.

Mari kita jelajahi konsep ini dengan melihat tipe `RefCell<T>` yang mengikuti
pola mutabilitas interior.

### Menegakkan Aturan Borrowing saat Runtime dengan `RefCell<T>`

Berbeda dengan `Rc<T>`, tipe `RefCell<T>` merepresentasikan kepemilikan tunggal
(_single ownership_) atas data yang ditampungnya. Jadi, apa yang membuat
`RefCell<T>` berbeda dari tipe seperti `Box<T>`? Ingat kembali aturan borrowing
yang Anda pelajari di Bab 4:

- Pada waktu tertentu, Anda dapat memiliki _salah satu_ (tetapi tidak keduanya)
  satu reference mutable atau sejumlah berapa pun reference immutable.
- Reference harus selalu valid.

Dengan reference dan `Box<T>`, invarian aturan borrowing ditegakkan pada waktu
kompilasi. Dengan `RefCell<T>`, invarian ini ditegakkan _saat runtime_. Dengan
reference, jika Anda melanggar aturan ini, Anda akan mendapatkan error
kompiler. Dengan `RefCell<T>`, jika Anda melanggar aturan ini, program Anda
akan panik dan berhenti.

Keuntungan memeriksa aturan borrowing pada waktu kompilasi adalah kesalahan
akan tertangkap lebih awal dalam proses pengembangan, dan tidak ada dampak pada
performa runtime karena semua analisis diselesaikan sebelumnya. Karena
alasan-alasan tersebut, memeriksa aturan borrowing pada waktu kompilasi adalah
pilihan terbaik dalam sebagian besar kasus, itulah sebabnya hal ini menjadi
default Rust.

Keuntungan memeriksa aturan borrowing saat runtime sebagai gantinya adalah bahwa
skenario tertentu yang aman secara memori kemudian diizinkan, di mana skenario
tersebut sebelumnya tidak diizinkan oleh pemeriksaan waktu kompilasi. Analisis
statis, seperti kompiler Rust, pada dasarnya bersifat konservatif. Beberapa
properti kode mustahil dideteksi dengan menganalisis kode: contoh paling
terkenal adalah Halting Problem, yang berada di luar cakupan buku ini tetapi
merupakan topik yang menarik untuk diteliti.

Karena beberapa analisis mustahil dilakukan, jika kompiler Rust tidak dapat
memastikan kode mematuhi aturan ownership, ia mungkin menolak program yang
benar; dengan cara ini, ia bersikap konservatif. Jika Rust menerima program yang
salah, pengguna tidak akan dapat memercayai jaminan yang dibuat Rust. Namun,
jika Rust menolak program yang benar, pemrogram akan merasa tidak nyaman,
tetapi tidak ada bencana yang dapat terjadi. Tipe `RefCell<T>` berguna ketika
Anda yakin kode Anda mengikuti aturan borrowing tetapi kompiler tidak mampu
memahami dan menjamin hal tersebut.

Mirip dengan `Rc<T>`, `RefCell<T>` hanya untuk digunakan dalam skenario
single-threaded dan akan memberi Anda error waktu kompilasi jika Anda mencoba
menggunakannya dalam konteks multithreaded. Kami akan membahas cara mendapatkan
fungsionalitas `RefCell<T>` dalam program multithreaded di Bab 16.

Berikut adalah ringkasan alasan untuk memilih `Box<T>`, `Rc<T>`, atau
`RefCell<T>`:

- `Rc<T>` memungkinkan banyak pemilik atas data yang sama; `Box<T>` dan
  `RefCell<T>` memiliki pemilik tunggal.
- `Box<T>` mengizinkan peminjaman immutable atau mutable yang diperiksa pada
  waktu kompilasi; `Rc<T>` hanya mengizinkan peminjaman immutable yang
  diperiksa pada waktu kompilasi; `RefCell<T>` mengizinkan peminjaman
  immutable atau mutable yang diperiksa saat runtime.
- Karena `RefCell<T>` mengizinkan peminjaman mutable yang diperiksa saat
  runtime, Anda dapat mengubah nilai di dalam `RefCell<T>` bahkan ketika
  `RefCell<T>` bersifat immutable.

Mengubah nilai di dalam nilai yang immutable adalah pola _mutabilitas interior_.
Mari kita lihat situasi di mana mutabilitas interior berguna dan periksa
bagaimana hal itu dimungkinkan.

### Mutabilitas Interior: Peminjaman Mutable ke Nilai Immutable

Konsekuensi dari aturan borrowing adalah ketika Anda memiliki nilai immutable,
Anda tidak dapat meminjamnya secara mutable. Sebagai contoh, kode ini tidak akan
terkompilasi:

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch15-smart-pointers/no-listing-01-cant-borrow-immutable-as-mutable/src/main.rs}}
```

Jika Anda mencoba mengompilasi kode ini, Anda akan mendapatkan error berikut:

```console
{{#include ../../listings/ch15-smart-pointers/no-listing-01-cant-borrow-immutable-as-mutable/output.txt}}
```

Namun, ada situasi di mana akan sangat berguna bagi suatu nilai untuk mengubah
dirinya sendiri dalam method-methodnya tetapi tampak immutable bagi kode lain.
Kode di luar method nilai tersebut tidak akan dapat mengubah nilai tersebut.
Menggunakan `RefCell<T>` adalah salah satu cara untuk mendapatkan kemampuan
memiliki mutabilitas interior, tetapi `RefCell<T>` tidak menghindari aturan
borrowing sepenuhnya: borrow checker di kompiler mengizinkan mutabilitas
interior ini, dan aturan borrowing diperiksa saat runtime sebagai gantinya. Jika
Anda melanggar aturannya, Anda akan mendapatkan `panic!` alih-alih error
kompiler.

Mari kita kerjakan contoh praktis di mana kita dapat menggunakan `RefCell<T>`
untuk mengubah nilai immutable dan melihat mengapa hal itu berguna.

#### Kasus Penggunaan Mutabilitas Interior: Objek Mock

Terkadang selama pengujian, pemrogram akan menggunakan suatu tipe sebagai
pengganti tipe lain, untuk mengamati perilaku tertentu dan memastikan bahwa
perilaku tersebut diimplementasikan dengan benar. Tipe pengganti sementara ini
disebut _test double_. Bayangkan dalam arti “pemeran pengganti” (_stunt
double_) dalam pembuatan film, di mana seseorang masuk dan menggantikan seorang
aktor untuk melakukan adegan sulit tertentu. Test double menggantikan tipe lain
saat kita menjalankan tes. _Objek mock_ (_mock objects_) adalah jenis test
double tertentu yang mencatat apa yang terjadi selama tes sehingga Anda dapat
memastikan bahwa tindakan yang tepat telah berlangsung.

Rust tidak memiliki objek dalam arti yang sama seperti bahasa lain memiliki
objek, dan Rust tidak memiliki fungsionalitas objek mock yang dibangun ke dalam
pustaka standar seperti beberapa bahasa lainnya. Namun, Anda tentu dapat
membuat struct yang akan melayani tujuan yang sama seperti objek mock.

Berikut skenario yang akan kita uji: kita akan membuat library yang melacak
suatu nilai terhadap nilai maksimum dan mengirim pesan berdasarkan seberapa
dekat nilai saat ini dengan nilai maksimum tersebut. Library ini dapat
digunakan untuk melacak kuota pengguna atas jumlah panggilan API yang diizinkan
untuk dibuat, misalnya.

Library kita hanya akan menyediakan fungsionalitas untuk melacak seberapa dekat
suatu nilai dengan nilai maksimum dan pesan apa yang seharusnya dikirim pada
waktu tertentu. Aplikasi yang menggunakan library kita diharapkan menyediakan
mekanisme untuk mengirim pesan tersebut: aplikasi dapat meletakkan pesan di
dalam aplikasi, mengirim email, mengirim pesan teks, atau hal lainnya. Library
tidak perlu mengetahui detail tersebut. Yang dibutuhkan hanyalah sesuatu yang
mengimplementasikan trait yang akan kita sediakan bernama `Messenger`. Daftar
15-20 menunjukkan kode library tersebut:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-20/src/lib.rs}}
```

<span class="caption">Daftar 15-20: Library untuk melacak seberapa dekat suatu
nilai dengan nilai maksimum dan memberi peringatan ketika nilai berada pada
tingkat tertentu</span>

Satu bagian penting dari kode ini adalah bahwa trait `Messenger` memiliki satu
method bernama `send` yang mengambil reference immutable ke `self` dan teks
pesan. Trait ini adalah antarmuka yang perlu diimplementasikan oleh objek mock
kita agar mock dapat digunakan dengan cara yang sama seperti objek sungguhan.
Bagian penting lainnya adalah kita ingin menguji perilaku method `set_value` pada
`LimitTracker`. Kita dapat mengubah apa yang kita teruskan untuk parameter
`value`, tetapi `set_value` tidak mengembalikan apa pun untuk kita buat
asersinya. Kita ingin dapat menyatakan bahwa jika kita membuat `LimitTracker`
dengan sesuatu yang mengimplementasikan trait `Messenger` dan nilai tertentu
untuk `max`, ketika kita meneruskan angka yang berbeda untuk `value`,
messenger diperintahkan untuk mengirim pesan yang sesuai.

Kita membutuhkan objek mock yang, alih-alih mengirim email atau pesan teks saat
kita memanggil `send`, hanya akan mencatat pesan-pesan yang diperintahkan untuk
dikirimnya. Kita dapat membuat instance baru dari objek mock, membuat
`LimitTracker` yang menggunakan objek mock tersebut, memanggil method
`set_value` pada `LimitTracker`, lalu memeriksa apakah objek mock memiliki
pesan yang kita harapkan. Daftar 15-21 menunjukkan upaya untuk
mengimplementasikan objek mock guna melakukan hal tersebut, tetapi borrow
checker tidak mengizinkannya:

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-21/src/lib.rs:here}}
```

<span class="caption">Daftar 15-21: Upaya mengimplementasikan `MockMessenger`
yang tidak diizinkan oleh borrow checker</span>

Kode tes ini mendefinisikan struct `MockMessenger` yang memiliki field
`sent_messages` dengan `Vec` berisi nilai `String` untuk mencatat pesan-pesan
yang diperintahkan untuk dikirimnya. Kita juga mendefinisikan fungsi terkait
`new` untuk memudahkan pembuatan nilai `MockMessenger` baru yang dimulai dengan
daftar pesan kosong. Kita kemudian mengimplementasikan trait `Messenger` untuk
`MockMessenger` sehingga kita dapat memberikan `MockMessenger` ke
`LimitTracker`. Dalam definisi method `send`, kita mengambil pesan yang
diteruskan sebagai parameter dan menyimpannya di dalam daftar `sent_messages`
milik `MockMessenger`.

Dalam tes tersebut, kita menguji apa yang terjadi ketika `LimitTracker`
diperintahkan menyetel `value` ke sesuatu yang lebih dari 75 persen nilai `max`.
Pertama, kita membuat `MockMessenger` baru, yang akan dimulai dengan daftar
pesan kosong. Lalu kita membuat `LimitTracker` baru dan memberinya reference ke
`MockMessenger` baru tersebut serta nilai `max` sebesar 100. Kita memanggil
method `set_value` pada `LimitTracker` dengan nilai 80, yang lebih dari 75
persen dari 100. Lalu kita menegaskan bahwa daftar pesan yang dicatat oleh
`MockMessenger` sekarang harus berisi satu pesan di dalamnya.

Namun, ada satu masalah dengan tes ini, seperti yang ditunjukkan di sini:

```console
{{#include ../../listings/ch15-smart-pointers/listing-15-21/output.txt}}
```

Kita tidak dapat memodifikasi `MockMessenger` untuk mencatat pesan-pesan
tersebut, karena method `send` mengambil reference immutable ke `self`. Kita
juga tidak dapat mengambil saran dari teks error untuk menggunakan `&mut self`
sebagai gantinya, karena dengan begitu signature `send` tidak akan cocok dengan
signature dalam definisi trait `Messenger` (silakan coba dan lihat pesan error
apa yang Anda dapatkan).

Ini adalah situasi di mana mutabilitas interior dapat membantu! Kita akan
menyimpan `sent_messages` di dalam `RefCell<T>`, dan kemudian method `send` akan
dapat memodifikasi `sent_messages` untuk menyimpan pesan-pesan yang telah kita
lihat. Daftar 15-22 menunjukkan seperti apa tampilannya:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-22/src/lib.rs:here}}
```

<span class="caption">Daftar 15-22: Menggunakan `RefCell<T>` untuk mengubah
nilai di dalam sementara nilai luarnya dianggap immutable</span>

Field `sent_messages` sekarang bertipe `RefCell<Vec<String>>` alih-alih
`Vec<String>`. Dalam fungsi `new`, kita membuat instance
`RefCell<Vec<String>>` baru yang membungkus vector kosong tersebut.

Untuk implementasi method `send`, parameter pertamanya masih berupa peminjaman
immutable atas `self`, yang cocok dengan definisi trait. Kita memanggil
`borrow_mut` pada `RefCell<Vec<String>>` di `self.sent_messages` untuk
mendapatkan reference mutable ke nilai di dalam `RefCell<Vec<String>>`, yaitu
vector tersebut. Lalu kita dapat memanggil `push` pada reference mutable ke
vector itu untuk mencatat pesan-pesan yang dikirim selama tes.

Perubahan terakhir yang harus kita lakukan ada pada asersi: untuk melihat berapa
banyak item yang ada di dalam vector tersebut, kita memanggil `borrow` pada
`RefCell<Vec<String>>` untuk mendapatkan reference immutable ke vector.

Sekarang setelah Anda melihat cara menggunakan `RefCell<T>`, mari kita gali
bagaimana cara kerjanya!

#### Melacak Peminjaman saat Runtime dengan `RefCell<T>`

Saat membuat reference immutable dan mutable, kita masing-masing menggunakan
sintaks `&` dan `&mut`. Dengan `RefCell<T>`, kita menggunakan method `borrow`
dan `borrow_mut`, yang merupakan bagian dari API aman milik `RefCell<T>`.
Method `borrow` mengembalikan tipe smart pointer `Ref<T>`, dan `borrow_mut`
mengembalikan tipe smart pointer `RefMut<T>`. Kedua tipe tersebut
mengimplementasikan `Deref`, sehingga kita dapat memperlakukannya seperti
reference biasa.

`RefCell<T>` melacak berapa banyak smart pointer `Ref<T>` dan `RefMut<T>` yang
sedang aktif saat ini. Setiap kali kita memanggil `borrow`, `RefCell<T>`
menambah hitungannya atas berapa banyak peminjaman immutable yang aktif. Ketika
nilai `Ref<T>` keluar dari cakupan, hitungan peminjaman immutable berkurang
satu. Sama seperti aturan borrowing pada waktu kompilasi, `RefCell<T>`
mengizinkan kita memiliki banyak peminjaman immutable atau satu peminjaman
mutable pada titik waktu mana pun.

Jika kita mencoba melanggar aturan ini, alih-alih mendapatkan error kompiler
seperti yang akan kita dapatkan dengan reference, implementasi `RefCell<T>` akan
panik saat runtime. Daftar 15-23 menunjukkan modifikasi implementasi `send` di
Daftar 15-22. Kita sengaja mencoba membuat dua peminjaman mutable yang aktif
untuk cakupan yang sama guna mengilustrasikan bahwa `RefCell<T>` mencegah kita
melakukan ini saat runtime.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,panics
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-23/src/lib.rs:here}}
```

<span class="caption">Daftar 15-23: Membuat dua reference mutable dalam cakupan
yang sama untuk melihat bahwa `RefCell<T>` akan panik</span>

Kita membuat variabel `one_borrow` untuk smart pointer `RefMut<T>` yang
dikembalikan dari `borrow_mut`. Lalu kita membuat peminjaman mutable lain
dengan cara yang sama pada variabel `two_borrow`. Ini membuat dua reference
mutable dalam cakupan yang sama, yang tidak diizinkan. Ketika kita menjalankan
tes untuk library kita, kode di Daftar 15-23 akan terkompilasi tanpa error apa
pun, tetapi tesnya akan gagal:

```console
{{#include ../../listings/ch15-smart-pointers/listing-15-23/output.txt}}
```

Perhatikan bahwa kode tersebut panik dengan pesan `already borrowed:
BorrowMutError`. Beginilah cara `RefCell<T>` menangani pelanggaran aturan
borrowing saat runtime.

Memilih untuk menangkap kesalahan borrowing saat runtime alih-alih pada waktu
kompilasi, seperti yang telah kita lakukan di sini, berarti Anda berpotensi
menemukan kesalahan dalam kode Anda lebih lambat dalam proses pengembangan:
bahkan mungkin tidak sampai kode Anda di-deploy ke produksi. Selain itu, kode
Anda akan menanggung sedikit penalti performa runtime sebagai akibat dari
pelacakan peminjaman saat runtime alih-alih pada waktu kompilasi. Namun,
menggunakan `RefCell<T>` memungkinkan penulisan objek mock yang dapat mengubah
dirinya sendiri untuk mencatat pesan-pesan yang telah dilihatnya saat Anda
menggunakannya dalam konteks di mana hanya nilai immutable yang diizinkan. Anda
dapat menggunakan `RefCell<T>` terlepas dari komprominya untuk mendapatkan
fungsionalitas lebih dari yang disediakan oleh reference biasa.

### Memiliki Banyak Pemilik Data Mutable dengan Menggabungkan `Rc<T>` dan `RefCell<T>`

Cara umum untuk menggunakan `RefCell<T>` adalah dengan menggabungkannya bersama
`Rc<T>`. Ingat kembali bahwa `Rc<T>` memungkinkan Anda memiliki banyak pemilik
atas suatu data, tetapi hanya memberikan akses immutable ke data tersebut. Jika
Anda memiliki `Rc<T>` yang menampung `RefCell<T>`, Anda bisa mendapatkan nilai
yang dapat memiliki banyak pemilik _dan_ dapat Anda ubah!

Sebagai contoh, ingat kembali contoh cons list di Daftar 15-18 di mana kita
menggunakan `Rc<T>` untuk mengizinkan beberapa daftar berbagi ownership atas
daftar lain. Karena `Rc<T>` hanya menampung nilai immutable, kita tidak dapat
mengubah nilai mana pun dalam daftar tersebut setelah kita membuatnya. Mari kita
tambahkan `RefCell<T>` untuk mendapatkan kemampuan mengubah nilai dalam
daftar-daftar tersebut. Daftar 15-24 menunjukkan bahwa dengan menggunakan
`RefCell<T>` dalam definisi `Cons`, kita dapat memodifikasi nilai yang disimpan
di semua daftar:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-24/src/main.rs}}
```

<span class="caption">Daftar 15-24: Menggunakan `Rc<RefCell<i32>>` untuk membuat
`List` yang dapat kita ubah</span>

Kita membuat nilai yang merupakan instance dari `Rc<RefCell<i32>>` dan
menyimpannya dalam variabel bernama `value` sehingga kita dapat mengaksesnya
secara langsung nanti. Kemudian kita membuat `List` di `a` dengan varian `Cons`
yang menampung `value`. Kita perlu mengkloning `value` agar baik `a` maupun
`value` memiliki ownership atas nilai `5` di dalamnya alih-alih mentransfer
ownership dari `value` ke `a` atau membuat `a` meminjam dari `value`.

Kita membungkus daftar `a` dalam `Rc<T>` sehingga ketika kita membuat daftar `b`
dan `c`, keduanya dapat merujuk ke `a`, seperti yang kita lakukan di Daftar
15-18.

Setelah kita membuat daftar-daftar di `a`, `b`, dan `c`, kita ingin menambahkan
10 ke nilai di `value`. Kita melakukannya dengan memanggil `borrow_mut` pada
`value`, yang menggunakan fitur dereferencing otomatis yang kita bahas di Bab 5
(lihat bagian [“Di Mana Operator `->`?”][wheres-the---operator]<!-- ignore -->)
untuk melakukan dereference pada `Rc<T>` ke nilai `RefCell<T>` di dalamnya.
Method `borrow_mut` mengembalikan smart pointer `RefMut<T>`, dan kita
menggunakan operator dereference padanya serta mengubah nilai di dalamnya.

Ketika kita mencetak `a`, `b`, dan `c`, kita dapat melihat bahwa semuanya
memiliki nilai yang sudah dimodifikasi yaitu 15 alih-alih 5:

```console
{{#include ../../listings/ch15-smart-pointers/listing-15-24/output.txt}}
```

Teknik ini cukup rapi! Dengan menggunakan `RefCell<T>`, kita memiliki nilai
`List` yang tampak immutable dari luar. Namun kita dapat menggunakan
method-method pada `RefCell<T>` yang menyediakan akses ke mutabilitas
interiornya sehingga kita dapat memodifikasi data kita saat dibutuhkan.
Pemeriksaan runtime terhadap aturan borrowing melindungi kita dari data race, dan
terkadang layak menukar sedikit kecepatan demi fleksibilitas ini dalam struktur
data kita. Perhatikan bahwa `RefCell<T>` tidak bekerja untuk kode
multithreaded! `Mutex<T>` adalah versi thread-safe dari `RefCell<T>` dan kami
akan membahas `Mutex<T>` di Bab 16.

[wheres-the---operator]: ch05-03-method-syntax.html#di-mana-operator--
