## Konkurensi Shared-State

Message passing adalah cara yang baik untuk menangani konkurensi, tetapi bukan
satu-satunya cara. Metode lainnya adalah agar beberapa thread mengakses data
bersama yang sama. Pertimbangkan kembali bagian dari slogan dokumentasi bahasa
Go: “jangan berkomunikasi dengan berbagi memori.”

Seperti apa bentuk berkomunikasi dengan berbagi memori? Selain itu, mengapa para
penggemar message-passing memperingatkan agar tidak menggunakan berbagi memori?

Di satu sisi, channel dalam bahasa pemrograman apa pun mirip dengan ownership
tunggal, karena begitu Anda mentransfer nilai melalui channel, Anda seharusnya
tidak menggunakan nilai itu lagi. Konkurensi memori bersama (_shared memory
concurrency_) seperti multiple ownership: beberapa thread dapat mengakses lokasi
memori yang sama pada waktu yang bersamaan. Seperti yang Anda lihat di Bab 15,
di mana smart pointer memungkinkan multiple ownership, multiple ownership dapat
menambah kompleksitas karena berbagai pemilik ini perlu dikelola. Sistem tipe
dan aturan ownership Rust sangat membantu dalam mengelola hal ini dengan benar.
Sebagai contoh, mari kita lihat mutex, salah satu primitif konkurensi yang lebih
umum untuk memori bersama.

### Menggunakan Mutex untuk Mengizinkan Akses ke Data dari Satu Thread pada Satu Waktu

_Mutex_ adalah singkatan dari _mutual exclusion_, yang berarti mutex hanya
mengizinkan satu thread untuk mengakses suatu data pada waktu tertentu. Untuk
mengakses data di dalam mutex, sebuah thread harus memberi sinyal terlebih
dahulu bahwa ia ingin mengaksesnya dengan meminta memperoleh _lock_ (kunci)
milik mutex tersebut. Lock adalah struktur data yang menjadi bagian dari mutex
yang melacak siapa yang saat ini memiliki akses eksklusif ke data. Oleh karena
itu, mutex digambarkan sebagai _penjaga_ data yang disimpannya melalui sistem
penguncian.

Mutex memiliki reputasi sulit digunakan karena Anda harus mengingat dua aturan:

- Anda harus mencoba memperoleh lock sebelum menggunakan data.
- Ketika Anda selesai dengan data yang dijaga oleh mutex, Anda harus membuka
  kunci (_unlock_) data tersebut agar thread lain dapat memperoleh lock.

Untuk metafora dunia nyata dari mutex, bayangkan diskusi panel di sebuah
konferensi dengan hanya satu mikrofon. Sebelum seorang panelis dapat berbicara,
mereka harus meminta atau memberi sinyal bahwa mereka ingin menggunakan mikrofon.
Ketika mereka mendapatkan mikrofon, mereka dapat berbicara selama yang mereka
mau dan kemudian menyerahkan mikrofon ke panelis berikutnya yang meminta untuk
berbicara. Jika seorang panelis lupa menyerahkan mikrofon setelah selesai
menggunakannya, tidak ada orang lain yang dapat berbicara. Jika pengelolaan
mikrofon bersama itu salah, panel tidak akan berjalan sesuai rencana!

Pengelolaan mutex bisa sangat rumit untuk dilakukan dengan benar, itulah sebabnya
banyak orang sangat antusias terhadap channel. Namun, berkat sistem tipe dan
aturan ownership Rust, Anda tidak mungkin melakukan kesalahan dalam mengunci dan
membuka kunci.

#### API dari `Mutex<T>`

Sebagai contoh cara menggunakan mutex, mari kita mulai dengan menggunakan mutex
dalam konteks single-threaded, seperti yang ditunjukkan pada Daftar 16-12:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch16-fearless-concurrency/listing-16-12/src/main.rs}}
```

<span class="caption">Daftar 16-12: Menjelajahi API `Mutex<T>` dalam konteks
single-threaded demi kesederhanaan</span>

Seperti banyak tipe lainnya, kita membuat `Mutex<T>` menggunakan fungsi terkait
(_associated function_) `new`. Untuk mengakses data di dalam mutex, kita
menggunakan method `lock` untuk memperoleh lock. Pemanggilan ini akan memblokir
thread saat ini sehingga tidak dapat melakukan pekerjaan apa pun sampai giliran
kita mendapatkan lock.

Pemanggilan `lock` akan gagal jika thread lain yang memegang lock mengalami
panik. Dalam kasus tersebut, tidak seorang pun akan pernah bisa mendapatkan lock,
sehingga kita memilih untuk memanggil `unwrap` dan membuat thread ini panik jika
kita berada dalam situasi tersebut.

Setelah memperoleh lock, kita dapat memperlakukan nilai kembaliannya, yang dalam
kasus ini bernama `num`, sebagai mutable reference ke data di dalamnya. Sistem
tipe memastikan bahwa kita memperoleh lock sebelum menggunakan nilai di dalam
`m`. Tipe dari `m` adalah `Mutex<i32>`, bukan `i32`, sehingga kita _harus_
memanggil `lock` agar dapat menggunakan nilai `i32`. Kita tidak bisa lupa;
sistem tipe tidak akan membiarkan kita mengakses `i32` di dalamnya jika tidak
melakukannya.

Seperti yang mungkin Anda duga, `Mutex<T>` adalah sebuah smart pointer. Lebih
tepatnya, pemanggilan `lock` _mengembalikan_ smart pointer bernama
`MutexGuard`, yang dibungkus dalam `LockResult` yang kita tangani dengan
pemanggilan `unwrap`. Smart pointer `MutexGuard` mengimplementasikan `Deref`
untuk menunjuk ke data internal kita; smart pointer ini juga memiliki
implementasi `Drop` yang melepaskan lock secara otomatis ketika `MutexGuard`
keluar dari cakupan, yang terjadi pada akhir cakupan dalam (_inner scope_).
Akibatnya, kita tidak berisiko lupa melepaskan lock dan menghalangi mutex agar
tidak dapat digunakan oleh thread lain, karena pelepasan lock terjadi secara
otomatis.

Setelah melakukan drop terhadap lock, kita dapat mencetak nilai mutex dan
melihat bahwa kita berhasil mengubah `i32` di dalamnya menjadi 6.

#### Berbagi `Mutex<T>` Antar Beberapa Thread

Sekarang, mari kita coba berbagi nilai antar beberapa thread menggunakan
`Mutex<T>`. Kita akan menjalankan 10 thread dan membuat masing-masing menambah
nilai penghitung sebesar 1, sehingga penghitung berubah dari 0 menjadi 10. Contoh
berikutnya pada Daftar 16-13 akan memiliki kesalahan kompiler, dan kita akan
menggunakan kesalahan tersebut untuk mempelajari lebih lanjut tentang penggunaan
`Mutex<T>` dan bagaimana Rust membantu kita menggunakannya dengan benar.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch16-fearless-concurrency/listing-16-13/src/main.rs}}
```

<span class="caption">Daftar 16-13: Sepuluh thread masing-masing menambah
penghitung yang dijaga oleh `Mutex<T>`</span>

Kita membuat variabel `counter` untuk menyimpan sebuah `i32` di dalam
`Mutex<T>`, seperti yang kita lakukan pada Daftar 16-12. Berikutnya, kita
membuat 10 thread dengan melakukan iterasi pada rentang angka. Kita menggunakan
`thread::spawn` dan memberi semua thread closure yang sama: closure yang
memindahkan `counter` ke dalam thread, memperoleh lock pada `Mutex<T>` dengan
memanggil method `lock`, lalu menambahkan 1 ke nilai di dalam mutex. Ketika
sebuah thread selesai menjalankan closure-nya, `num` akan keluar dari cakupan
dan melepaskan lock sehingga thread lain dapat memperolehnya.

Di thread utama, kita mengumpulkan semua join handle. Kemudian, seperti yang kita
lakukan di Daftar 16-2, kita memanggil `join` pada setiap handle untuk
memastikan semua thread selesai. Pada titik itu, thread utama akan memperoleh
lock dan mencetak hasil program ini.

Kami memberi petunjuk bahwa contoh ini tidak akan berhasil dikompilasi.
Sekarang mari kita cari tahu mengapa!

```console
{{#include ../../listings/ch16-fearless-concurrency/listing-16-13/output.txt}}
```

Pesan kesalahan menyatakan bahwa nilai `counter` telah dipindahkan pada iterasi
loop sebelumnya. Rust memberi tahu kita bahwa kita tidak dapat memindahkan
ownership dari lock `counter` ke dalam banyak thread. Mari kita perbaiki
kesalahan kompiler ini dengan metode multiple-ownership yang telah kita bahas di
Bab 15.

#### Multiple Ownership dengan Banyak Thread

Pada Bab 15, kita memberi sebuah nilai banyak pemilik dengan menggunakan smart
pointer `Rc<T>` untuk membuat nilai reference counted. Mari kita lakukan hal
yang sama di sini dan lihat apa yang terjadi. Kita akan membungkus `Mutex<T>` di
dalam `Rc<T>` pada Daftar 16-14 dan mengkloning `Rc<T>` sebelum memindahkan
ownership ke thread.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch16-fearless-concurrency/listing-16-14/src/main.rs}}
```

<span class="caption">Daftar 16-14: Mencoba menggunakan `Rc<T>` agar banyak
thread dapat memiliki `Mutex<T>`</span>

Sekali lagi, kita mengompilasi dan mendapatkan... kesalahan yang berbeda!
Kompiler sedang mengajarkan banyak hal kepada kita.

```console
{{#include ../../listings/ch16-fearless-concurrency/listing-16-14/output.txt}}
```

Wah, pesan kesalahan itu sangat panjang! Berikut bagian penting yang perlu
difokuskan: `` `Rc<Mutex<i32>>` cannot be sent between threads safely ``.
Kompiler juga memberi tahu kita alasannya: `` the trait `Send` is not implemented for
`Rc<Mutex<i32>>`  ``. Kita akan membahas `Send` pada bagian berikutnya: ini
adalah salah satu trait yang memastikan tipe yang kita gunakan bersama thread
memang ditujukan untuk digunakan dalam situasi konkuren.

Sayangnya, `Rc<T>` tidak aman untuk dibagikan antar thread. Ketika `Rc<T>`
mengelola jumlah reference (_reference count_), ia menambah jumlah untuk setiap
pemanggilan `clone` dan mengurangi jumlah ketika setiap clone di-drop. Namun,
ia tidak menggunakan primitif konkurensi apa pun untuk memastikan bahwa perubahan
pada jumlah tersebut tidak dapat disela oleh thread lain. Hal ini dapat
menyebabkan jumlah yang salah—bug halus yang pada gilirannya dapat menyebabkan
kebocoran memori atau nilai di-drop sebelum kita selesai menggunakannya. Yang
kita butuhkan adalah tipe yang persis seperti `Rc<T>`, tetapi melakukan
perubahan pada jumlah reference dengan cara yang aman terhadap thread
(_thread-safe_).

#### Penghitungan Reference Atomik dengan `Arc<T>`

Untungnya, `Arc<T>` _adalah_ tipe seperti `Rc<T>` yang aman digunakan dalam
situasi konkuren. Huruf _a_ merupakan singkatan dari _atomic_, yang berarti ini
adalah tipe _atomically reference counted_. Atomik adalah jenis primitif
konkurensi tambahan yang tidak akan kita bahas secara rinci di sini: lihat
dokumentasi pustaka standar untuk [`std::sync::atomic`][atomic]<!-- ignore -->
untuk detail lebih lanjut. Pada titik ini, Anda hanya perlu mengetahui bahwa
atomik bekerja seperti tipe primitif tetapi aman untuk dibagikan antar thread.

Anda mungkin bertanya-tanya mengapa tidak semua tipe primitif bersifat atomik
dan mengapa tipe pustaka standar tidak diimplementasikan untuk menggunakan
`Arc<T>` secara default. Alasannya adalah keamanan thread membawa penalti
performa yang hanya ingin Anda bayar ketika benar-benar membutuhkannya. Jika
Anda hanya melakukan operasi pada nilai di dalam satu thread, kode Anda dapat
berjalan lebih cepat jika tidak harus menegakkan jaminan yang disediakan oleh
atomik.

Mari kita kembali ke contoh kita: `Arc<T>` dan `Rc<T>` memiliki API yang sama,
sehingga kita memperbaiki program kita dengan mengubah baris `use`, pemanggilan
`new`, dan pemanggilan `clone`. Kode pada Daftar 16-15 akhirnya akan dikompilasi
dan berjalan:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch16-fearless-concurrency/listing-16-15/src/main.rs}}
```

<span class="caption">Daftar 16-15: Menggunakan `Arc<T>` untuk membungkus
`Mutex<T>` agar dapat berbagi ownership di antara banyak thread</span>

Kode ini akan mencetak hasil berikut:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Result: 10
```

Kita berhasil! Kita menghitung dari 0 sampai 10, yang mungkin tampak tidak terlalu
mengesankan, tetapi hal ini mengajarkan kita banyak hal tentang `Mutex<T>` dan
keamanan thread. Anda juga dapat menggunakan struktur program ini untuk
melakukan operasi yang lebih rumit daripada sekadar menaikkan nilai penghitung.
Dengan menggunakan strategi ini, Anda dapat membagi perhitungan menjadi
bagian-bagian independen, memisahkan bagian-bagian tersebut ke beberapa thread,
lalu menggunakan `Mutex<T>` agar setiap thread memperbarui hasil akhir dengan
bagiannya masing-masing.

Perhatikan bahwa jika Anda melakukan operasi numerik sederhana, ada tipe yang
lebih sederhana daripada tipe `Mutex<T>` yang disediakan oleh
[modul `std::sync::atomic` dari pustaka standar][atomic]<!-- ignore -->. Tipe-tipe
ini menyediakan akses atomik yang aman dan konkuren ke tipe primitif. Kami
memilih menggunakan `Mutex<T>` dengan tipe primitif untuk contoh ini agar kita
dapat berkonsentrasi pada cara kerja `Mutex<T>`.

### Kesamaan Antara `RefCell<T>`/`Rc<T>` dan `Mutex<T>`/`Arc<T>`

Anda mungkin menyadari bahwa `counter` tidak dapat diubah (_immutable_), tetapi
kita bisa mendapatkan mutable reference ke nilai di dalamnya; ini berarti
`Mutex<T>` menyediakan mutabilitas interior, sebagaimana keluarga `Cell`. Dengan
cara yang sama seperti kita menggunakan `RefCell<T>` di Bab 15 untuk
memungkinkan kita mengubah isi di dalam `Rc<T>`, kita menggunakan `Mutex<T>`
untuk mengubah isi di dalam `Arc<T>`.

Detail lain yang perlu diperhatikan adalah Rust tidak dapat melindungi Anda dari
semua jenis kesalahan logika saat Anda menggunakan `Mutex<T>`. Ingat kembali di
Bab 15 bahwa penggunaan `Rc<T>` disertai risiko menciptakan siklus reference, di
mana dua nilai `Rc<T>` saling merujuk satu sama lain, menyebabkan kebocoran
memori. Demikian pula, `Mutex<T>` disertai risiko menciptakan _deadlock_. Hal ini
terjadi ketika suatu operasi perlu mengunci dua sumber daya dan dua thread
masing-masing telah memperoleh salah satu lock, menyebabkan keduanya saling
menunggu selamanya. Jika Anda tertarik dengan deadlock, cobalah membuat program
Rust yang mengalami deadlock; lalu teliti strategi mitigasi deadlock untuk mutex
dalam bahasa apa pun dan cobalah mengimplementasikannya di Rust. Dokumentasi API
pustaka standar untuk `Mutex<T>` dan `MutexGuard` menawarkan informasi yang
berguna.

Kita akan menutup bab ini dengan membahas trait `Send` dan `Sync` serta cara
kita menggunakannya dengan tipe kustom.

[atomic]: ../std/sync/atomic/index.html
