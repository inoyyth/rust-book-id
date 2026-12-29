## Unsafe Rust

Semua kode yang telah kita bahas sejauh ini memiliki jaminan keamanan memori
Rust yang ditegakkan pada waktu kompilasi. Namun, Rust memiliki bahasa kedua yang
tersembunyi di dalamnya yang tidak menegakkan jaminan keamanan memori tersebut:
bahasa itu disebut _unsafe Rust_ dan bekerja persis seperti Rust biasa, tetapi
memberi kita kekuatan super tambahan.

Unsafe Rust ada karena, secara alami, analisis statis bersifat konservatif.
Ketika kompiler mencoba menentukan apakah suatu kode memenuhi jaminan atau
tidak, lebih baik baginya untuk menolak beberapa program yang valid daripada
menerima beberapa program yang tidak valid. Meskipun kodenya _mungkin_ baik-baik
saja, jika kompiler Rust tidak memiliki informasi yang cukup untuk merasa
yakin, kompiler akan menolak kode tersebut. Dalam kasus-kasus ini, Anda dapat
menggunakan kode unsafe untuk memberi tahu kompiler, “Percayalah pada saya, saya
tahu apa yang saya lakukan.” Namun, berhati-hatilah karena Anda menggunakan
unsafe Rust atas risiko Anda sendiri: jika Anda menggunakan kode unsafe secara
tidak benar, masalah dapat terjadi akibat ketidakamanan memori, seperti
dereferensi null pointer.

Alasan lain mengapa Rust memiliki alter ego yang unsafe adalah karena perangkat
keras komputer yang mendasarinya pada dasarnya bersifat unsafe. Jika Rust tidak
mengizinkan Anda melakukan operasi yang unsafe, Anda tidak akan dapat melakukan
tugas-tugas tertentu. Rust perlu mengizinkan Anda melakukan pemrograman sistem
tingkat rendah, seperti berinteraksi langsung dengan sistem operasi atau bahkan
menulis sistem operasi Anda sendiri. Bekerja dengan pemrograman sistem tingkat
rendah adalah salah satu tujuan dari bahasa ini. Mari kita jelajahi apa yang
dapat kita lakukan dengan unsafe Rust dan bagaimana cara melakukannya.

### Kekuatan Super Unsafe

Untuk beralih ke unsafe Rust, gunakan kata kunci `unsafe` lalu mulai blok baru
yang menampung kode unsafe tersebut. Anda dapat melakukan lima tindakan dalam
unsafe Rust yang tidak dapat Anda lakukan dalam safe Rust, yang kami sebut
_kekuatan super unsafe_ (_unsafe superpowers_). Kekuatan super tersebut meliputi
kemampuan untuk:

- Melakukan dereferensi raw pointer
- Memanggil fungsi atau method yang unsafe
- Mengakses atau memodifikasi variabel static yang dapat diubah (_mutable_)
- Mengimplementasikan trait yang unsafe
- Mengakses field dari `union`

Penting untuk dipahami bahwa `unsafe` tidak mematikan borrow checker atau
menonaktifkan pemeriksaan keamanan Rust lainnya: jika Anda menggunakan
reference dalam kode unsafe, reference tersebut tetap akan diperiksa. Kata
kunci `unsafe` hanya memberi Anda akses ke lima fitur ini yang kemudian tidak
diperiksa oleh kompiler untuk keamanan memorinya. Anda tetap mendapatkan tingkat
keamanan tertentu di dalam blok unsafe.

Selain itu, `unsafe` tidak berarti kode di dalam blok tersebut pasti berbahaya
atau pasti memiliki masalah keamanan memori: tujuannya adalah agar sebagai
pemrogram, Anda memastikan kode di dalam blok `unsafe` akan mengakses memori
dengan cara yang valid.

Manusia bisa berbuat salah, dan kesalahan pasti terjadi, tetapi dengan
mewajibkan lima operasi unsafe ini berada di dalam blok yang diberi anotasi
`unsafe`, Anda akan tahu bahwa setiap kesalahan yang berkaitan dengan keamanan
memori pasti berada di dalam blok `unsafe`. Buatlah blok `unsafe` tetap kecil;
Anda akan berterima kasih di kemudian hari ketika menyelidiki bug memori.

Untuk mengisolasi kode unsafe sebanyak mungkin, praktik terbaiknya adalah
membungkus kode unsafe di dalam abstraksi yang aman dan menyediakan API yang
aman, yang akan kita bahas nanti di bab ini ketika kita mempelajari fungsi dan
method yang unsafe. Sebagian dari pustaka standar diimplementasikan sebagai
abstraksi aman di atas kode unsafe yang telah diaudit. Membungkus kode unsafe
dalam abstraksi yang aman mencegah penggunaan `unsafe` bocor ke semua tempat
di mana Anda atau pengguna Anda ingin menggunakan fungsionalitas yang
diimplementasikan dengan kode `unsafe`, karena menggunakan abstraksi yang aman
itu sendiri bersifat aman.

Mari kita bahas masing-masing dari lima kekuatan super unsafe secara bergantian.
Kita juga akan melihat beberapa abstraksi yang menyediakan antarmuka yang aman
untuk kode unsafe.

### Melakukan Dereferensi Raw Pointer

Di Bab 4, pada bagian [“Dangling References”][dangling-references]<!-- ignore
-->, kita menyebutkan bahwa kompiler memastikan reference selalu valid. Unsafe
Rust memiliki dua tipe baru yang disebut _raw pointer_ yang mirip dengan
reference. Seperti halnya reference, raw pointer bisa tidak dapat diubah
(_immutable_) atau dapat diubah (_mutable_) dan masing-masing ditulis sebagai
`*const T` dan `*mut T`. Tanda bintang di sini bukan operator dereferensi;
tanda itu adalah bagian dari nama tipe. Dalam konteks raw pointer, _immutable_
berarti pointer tersebut tidak dapat langsung diisi nilai setelah
didereferensi.

Berbeda dengan reference dan smart pointer, raw pointer:

- Diizinkan untuk mengabaikan aturan borrowing dengan memiliki pointer immutable
  dan mutable sekaligus, atau beberapa pointer mutable ke lokasi yang sama
- Tidak dijamin menunjuk ke memori yang valid
- Diizinkan bernilai null
- Tidak mengimplementasikan pembersihan otomatis apa pun

Dengan memilih keluar dari penegakan jaminan-jaminan ini oleh Rust, Anda dapat
melepaskan keamanan yang terjamin sebagai ganti performa yang lebih besar atau
kemampuan berinteraksi dengan bahasa lain atau perangkat keras tempat jaminan
Rust tidak berlaku.

Daftar 19-1 menunjukkan cara membuat raw pointer immutable dan mutable dari
reference.

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-01/src/main.rs:here}}
```

<span class="caption">Daftar 19-1: Membuat raw pointer dari reference</span>

Perhatikan bahwa kita tidak menyertakan kata kunci `unsafe` pada kode ini. Kita
dapat membuat raw pointer dalam kode yang aman; kita hanya tidak bisa
mendereferensi raw pointer di luar blok unsafe, seperti yang akan Anda lihat
sebentar lagi.

Kita telah membuat raw pointer dengan menggunakan `as` untuk melakukan cast
reference immutable dan mutable ke tipe raw pointer yang sesuai. Karena kita
membuatnya langsung dari reference yang dijamin valid, kita tahu raw pointer
tertentu ini valid, tetapi kita tidak dapat membuat asumsi tersebut tentang
sembarang raw pointer.

Untuk mendemonstrasikan hal ini, selanjutnya kita akan membuat raw pointer yang
validitasnya tidak dapat kita pastikan. Daftar 19-2 menunjukkan cara membuat raw
pointer ke lokasi sembarang di memori. Mencoba menggunakan memori sembarang
bersifat tidak terdefinisi (_undefined_): mungkin ada data di alamat tersebut
atau mungkin tidak, kompiler mungkin mengoptimalkan kode sehingga tidak ada
akses memori, atau program mungkin mengalami kesalahan berupa segmentation fault.
Biasanya, tidak ada alasan yang baik untuk menulis kode seperti ini, tetapi hal
ini dimungkinkan.

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-02/src/main.rs:here}}
```

<span class="caption">Daftar 19-2: Membuat raw pointer ke alamat memori
sembarang</span>

Ingat bahwa kita dapat membuat raw pointer dalam kode yang aman, tetapi kita
tidak dapat _mendereferensi_ raw pointer dan membaca data yang ditunjuknya.
Dalam Daftar 19-3, kita menggunakan operator dereferensi `*` pada raw pointer yang
memerlukan blok `unsafe`.

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-03/src/main.rs:here}}
```

<span class="caption">Daftar 19-3: Melakukan dereferensi raw pointer di dalam
blok `unsafe`</span>

Membuat pointer tidak menimbulkan bahaya apa pun; hanya ketika kita mencoba
mengakses nilai yang ditunjuknyalah kita mungkin berakhir berurusan dengan
nilai yang tidak valid.

Perhatikan juga bahwa pada Daftar 19-1 dan 19-3, kita membuat raw pointer
`*const i32` dan `*mut i32` yang keduanya menunjuk ke lokasi memori yang sama,
tempat `num` disimpan. Jika sebagai gantinya kita mencoba membuat reference
immutable dan reference mutable ke `num`, kode tersebut tidak akan terkompilasi
karena aturan ownership Rust tidak mengizinkan reference mutable pada saat yang
sama dengan reference immutable apa pun. Dengan raw pointer, kita dapat membuat
pointer mutable dan pointer immutable ke lokasi yang sama dan mengubah data
melalui pointer mutable, yang berpotensi menimbulkan data race. Berhati-hatilah!

Dengan semua bahaya ini, mengapa Anda harus menggunakan raw pointer? Salah satu
kasus penggunaan utama adalah saat berinteraksi dengan kode C, seperti yang akan
Anda lihat pada bagian berikutnya, [“Memanggil Fungsi atau Method yang
Unsafe.”](#memanggil-fungsi-atau-method-yang-unsafe)<!-- ignore --> Kasus lainnya
adalah saat membangun abstraksi yang aman yang tidak dipahami oleh borrow
checker. Kita akan memperkenalkan fungsi yang unsafe lalu melihat contoh
abstraksi aman yang menggunakan kode unsafe.

### Memanggil Fungsi atau Method yang Unsafe

Jenis operasi kedua yang dapat Anda lakukan dalam blok unsafe adalah memanggil
fungsi yang unsafe. Fungsi dan method yang unsafe terlihat persis seperti fungsi
dan method biasa, tetapi memiliki tambahan `unsafe` sebelum bagian definisi
lainnya. Kata kunci `unsafe` dalam konteks ini menunjukkan bahwa fungsi
tersebut memiliki persyaratan yang perlu kita penuhi saat memanggilnya, karena
Rust tidak dapat menjamin bahwa kita telah memenuhi persyaratan tersebut. Dengan
memanggil fungsi unsafe di dalam blok `unsafe`, kita menyatakan bahwa kita
telah membaca dokumentasi fungsi ini dan bertanggung jawab untuk memenuhi
kontrak fungsi tersebut.

Berikut adalah fungsi unsafe bernama `dangerous` yang tidak melakukan apa pun di
dalam tubuhnya:

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-01-unsafe-fn/src/main.rs:here}}
```

Kita harus memanggil fungsi `dangerous` di dalam blok `unsafe` yang terpisah.
Jika kita mencoba memanggil `dangerous` tanpa blok `unsafe`, kita akan
mendapatkan kesalahan:

```console
{{#include ../../listings/ch19-advanced-features/output-only-01-missing-unsafe/output.txt}}
```

Dengan blok `unsafe`, kita menegaskan kepada Rust bahwa kita telah membaca
dokumentasi fungsi, memahami cara menggunakannya dengan benar, dan telah
memverifikasi bahwa kita memenuhi kontrak dari fungsi tersebut.

Tubuh dari fungsi unsafe secara efektif adalah blok `unsafe`, sehingga untuk
melakukan operasi unsafe lainnya di dalam fungsi unsafe, kita tidak perlu
menambahkan blok `unsafe` lagi.

#### Membuat Abstraksi yang Aman di Atas Kode Unsafe

Hanya karena sebuah fungsi berisi kode unsafe, bukan berarti kita perlu menandai
seluruh fungsi sebagai unsafe. Faktanya, membungkus kode unsafe di dalam fungsi
yang aman adalah abstraksi yang umum digunakan. Sebagai contoh, mari kita
pelajari fungsi `split_at_mut` dari pustaka standar, yang memerlukan beberapa
kode unsafe. Kita akan mengeksplorasi bagaimana kita mungkin
mengimplementasikannya. Method aman ini didefinisikan pada slice mutable: ia
mengambil satu slice dan menjadikannya dua dengan membelah slice tersebut pada
indeks yang diberikan sebagai argumen. Daftar 19-4 menunjukkan cara menggunakan
`split_at_mut`.

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-04/src/main.rs:here}}
```

<span class="caption">Daftar 19-4: Menggunakan fungsi `split_at_mut` yang
aman</span>

Kita tidak dapat mengimplementasikan fungsi ini hanya dengan menggunakan safe
Rust. Upaya untuk melakukannya mungkin terlihat seperti Daftar 19-5, yang tidak
akan terkompilasi. Demi kesederhanaan, kita akan mengimplementasikan
`split_at_mut` sebagai fungsi alih-alih method dan hanya untuk slice berisi
nilai `i32` alih-alih untuk tipe generik `T`.

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-05/src/main.rs:here}}
```

<span class="caption">Daftar 19-5: Upaya implementasi `split_at_mut` dengan
hanya menggunakan safe Rust</span>

Fungsi ini pertama-tama mengambil panjang total slice. Kemudian ia menegaskan
bahwa indeks yang diberikan sebagai parameter berada di dalam slice dengan
memeriksa apakah indeks tersebut kurang dari atau sama dengan panjangnya.
Asersi tersebut berarti bahwa jika kita meneruskan indeks yang lebih besar dari
panjang untuk membelah slice, fungsi akan panik sebelum mencoba menggunakan
indeks tersebut.

Kemudian kita mengembalikan dua slice mutable dalam sebuah tuple: satu dari awal
slice asli hingga indeks `mid` dan satu lagi dari `mid` hingga akhir slice.

Ketika kita mencoba mengompilasi kode pada Daftar 19-5, kita akan mendapatkan
kesalahan.

```console
{{#include ../../listings/ch19-advanced-features/listing-19-05/output.txt}}
```

Borrow checker Rust tidak dapat memahami bahwa kita sedang melakukan borrow
terhadap bagian yang berbeda dari slice tersebut; ia hanya tahu bahwa kita
melakukan borrow dari slice yang sama dua kali. Melakukan borrow bagian yang
berbeda dari sebuah slice pada dasarnya baik-baik saja karena kedua slice
tersebut tidak tumpang tindih, tetapi Rust tidak cukup pintar untuk mengetahui
hal ini. Ketika kita tahu kodenya baik-baik saja, tetapi Rust tidak tahu,
saatnya untuk menggunakan kode unsafe.

Daftar 19-6 menunjukkan cara menggunakan blok `unsafe`, raw pointer, dan
beberapa pemanggilan fungsi unsafe agar implementasi `split_at_mut` dapat
bekerja.

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-06/src/main.rs:here}}
```

<span class="caption">Daftar 19-6: Menggunakan kode unsafe dalam implementasi
fungsi `split_at_mut`</span>

Ingat dari bagian [“Tipe Slice”][the-slice-type]<!-- ignore --> di Bab 4 bahwa
slice adalah pointer ke sejumlah data dan panjang dari slice tersebut. Kita
menggunakan method `len` untuk mendapatkan panjang slice dan method
`as_mut_ptr` untuk mengakses raw pointer dari sebuah slice. Dalam kasus ini,
karena kita memiliki slice mutable ke nilai-nilai `i32`, `as_mut_ptr`
mengembalikan raw pointer bertipe `*mut i32`, yang telah kita simpan di dalam
variabel `ptr`.

Kita mempertahankan asersi bahwa indeks `mid` berada di dalam slice. Kemudian
kita masuk ke kode unsafe: fungsi `slice::from_raw_parts_mut` mengambil raw
pointer dan panjang, lalu membuat sebuah slice. Kita menggunakan fungsi ini untuk
membuat slice yang dimulai dari `ptr` dan memiliki panjang `mid` item. Kemudian
kita memanggil method `add` pada `ptr` dengan `mid` sebagai argumen untuk
mendapatkan raw pointer yang dimulai pada `mid`, dan kita membuat slice
menggunakan pointer tersebut serta jumlah item tersisa setelah `mid` sebagai
panjangnya.

Fungsi `slice::from_raw_parts_mut` bersifat unsafe karena ia mengambil raw
pointer dan harus memercayai bahwa pointer ini valid. Method `add` pada raw
pointer juga bersifat unsafe, karena ia harus memercayai bahwa lokasi offset
tersebut juga merupakan pointer yang valid. Oleh karena itu, kita harus
meletakkan blok `unsafe` di sekitar pemanggilan `slice::from_raw_parts_mut` dan
`add` agar kita dapat memanggilnya. Dengan melihat kode tersebut dan dengan
menambahkan asersi bahwa `mid` harus kurang dari atau sama dengan `len`, kita
dapat memastikan bahwa semua raw pointer yang digunakan di dalam blok `unsafe`
akan menjadi pointer yang valid ke data di dalam slice. Ini adalah penggunaan
`unsafe` yang dapat diterima dan tepat.

Perhatikan bahwa kita tidak perlu menandai fungsi `split_at_mut` yang dihasilkan
sebagai `unsafe`, dan kita dapat memanggil fungsi ini dari safe Rust. Kita telah
membuat abstraksi yang aman untuk kode unsafe dengan implementasi fungsi yang
menggunakan kode `unsafe` secara aman, karena ia hanya membuat pointer yang
valid dari data yang dapat diakses fungsi ini.

Sebaliknya, penggunaan `slice::from_raw_parts_mut` pada Daftar 19-7 kemungkinan
besar akan mengalami crash ketika slice tersebut digunakan. Kode ini mengambil
lokasi memori sembarang dan membuat slice sepanjang 10.000 item.

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-07/src/main.rs:here}}
```

<span class="caption">Daftar 19-7: Membuat slice dari lokasi memori
sembarang</span>

Kita tidak memiliki kepemilikan atas memori di lokasi sembarang ini, dan tidak
ada jaminan bahwa slice yang dibuat oleh kode ini berisi nilai `i32` yang valid.
Mencoba menggunakan `values` seolah-olah itu adalah slice yang valid akan
menghasilkan perilaku tidak terdefinisi (_undefined behavior_).

#### Menggunakan Fungsi `extern` untuk Memanggil Kode Eksternal

Terkadang, kode Rust Anda mungkin perlu berinteraksi dengan kode yang ditulis
dalam bahasa lain. Untuk tujuan ini, Rust memiliki kata kunci `extern` yang
memfasilitasi pembuatan dan penggunaan _Foreign Function Interface (FFI)_. FFI
adalah cara bagi suatu bahasa pemrograman untuk mendefinisikan fungsi dan
memungkinkan bahasa pemrograman lain (asing) untuk memanggil fungsi-fungsi
tersebut.

Daftar 19-8 mendemonstrasikan cara menyiapkan integrasi dengan fungsi `abs`
dari pustaka standar C. Fungsi yang dideklarasikan di dalam blok `extern`
selalu bersifat unsafe untuk dipanggil dari kode Rust. Alasannya adalah bahwa
bahasa lain tidak menegakkan aturan dan jaminan Rust, dan Rust tidak dapat
memeriksanya, sehingga tanggung jawab berada di tangan pemrogram untuk
memastikan keamanannya.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-08/src/main.rs}}
```

<span class="caption">Daftar 19-8: Mendeklarasikan dan memanggil fungsi `extern`
yang didefinisikan dalam bahasa lain</span>

Di dalam blok `extern "C"`, kita mencantumkan nama dan signature dari fungsi
eksternal dari bahasa lain yang ingin kita panggil. Bagian `"C"` menentukan
_application binary interface (ABI)_ mana yang digunakan oleh fungsi eksternal
tersebut: ABI mendefinisikan cara memanggil fungsi pada level assembly. ABI
`"C"` adalah yang paling umum dan mengikuti ABI bahasa pemrograman C.

> #### Memanggil Fungsi Rust dari Bahasa Lain
>
> Kita juga dapat menggunakan `extern` untuk membuat antarmuka yang
> memungkinkan bahasa lain memanggil fungsi Rust. Alih-alih membuat seluruh blok
> `extern`, kita menambahkan kata kunci `extern` dan menentukan ABI yang akan
> digunakan tepat sebelum kata kunci `fn` untuk fungsi terkait. Kita juga perlu
> menambahkan anotasi `#[no_mangle]` untuk memberi tahu kompiler Rust agar
> tidak melakukan mangle pada nama fungsi ini. _Mangling_ adalah ketika kompiler
> mengubah nama yang kita berikan pada sebuah fungsi menjadi nama lain yang
> berisi lebih banyak informasi untuk dikonsumsi oleh bagian lain dari proses
> kompilasi, tetapi kurang mudah dibaca manusia. Setiap kompiler bahasa
> pemrograman melakukan mangle nama dengan cara yang sedikit berbeda, jadi agar
> fungsi Rust dapat dinamai dan dikenali oleh bahasa lain, kita harus
> menonaktifkan name mangling milik kompiler Rust.
>
> Dalam contoh berikut, kita membuat fungsi `call_from_c` dapat diakses dari
> kode C, setelah dikompilasi menjadi shared library dan ditautkan dari C:
>
> ```rust
> #[no_mangle]
> pub extern "C" fn call_from_c() {
>     println!("Just called a Rust function from C!");
> }
> ```
>
> Penggunaan `extern` seperti ini tidak memerlukan `unsafe`.

### Mengakses atau Memodifikasi Variabel Static yang Dapat Diubah

Dalam buku ini, kita belum membicarakan _variabel global_, yang memang didukung
oleh Rust tetapi dapat bermasalah dengan aturan ownership Rust. Jika dua thread
mengakses variabel global mutable yang sama, hal itu dapat menyebabkan data
race.

Di Rust, variabel global disebut variabel _static_. Daftar 19-9 menunjukkan
contoh deklarasi dan penggunaan variabel static dengan nilai berupa string
slice.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-09/src/main.rs}}
```

<span class="caption">Daftar 19-9: Mendefinisikan dan menggunakan variabel
static yang immutable</span>

Variabel static mirip dengan konstanta, yang telah kita bahas pada bagian
[“Perbedaan Antara Variabel dan
Konstanta”][differences-between-variables-and-constants]<!-- ignore --> di Bab 3.
Nama variabel static ditulis dalam `SCREAMING_SNAKE_CASE` berdasarkan konvensi.
Variabel static hanya dapat menyimpan reference dengan lifetime `'static`, yang
berarti kompiler Rust dapat mengetahui lifetime tersebut dan kita tidak wajib
memberikan anotasinya secara eksplisit. Mengakses variabel static immutable
bersifat aman.

Perbedaan halus antara konstanta dan variabel static immutable adalah bahwa
nilai dalam variabel static memiliki alamat yang tetap di memori. Menggunakan
nilainya akan selalu mengakses data yang sama. Sebaliknya, konstanta diizinkan
untuk menduplikasi datanya kapan pun digunakan. Perbedaan lainnya adalah bahwa
variabel static bisa bersifat mutable. Mengakses dan memodifikasi variabel
static mutable bersifat _unsafe_. Daftar 19-10 menunjukkan cara
mendeklarasikan, mengakses, dan memodifikasi variabel static mutable bernama
`COUNTER`.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-10/src/main.rs}}
```

<span class="caption">Daftar 19-10: Membaca dari atau menulis ke variabel static
mutable bersifat unsafe</span>

Seperti halnya variabel biasa, kita menentukan mutabilitas menggunakan kata kunci
`mut`. Kode apa pun yang membaca atau menulis dari `COUNTER` harus berada di
dalam blok `unsafe`. Kode ini terkompilasi dan mencetak `COUNTER: 3` sesuai
harapan karena bersifat single-threaded. Jika beberapa thread mengakses
`COUNTER`, kemungkinan besar akan terjadi data race.

Dengan data mutable yang dapat diakses secara global, sulit untuk memastikan
tidak ada data race, itulah sebabnya Rust menganggap variabel static mutable
sebagai unsafe. Jika memungkinkan, lebih baik menggunakan teknik konkurensi
dan smart pointer yang thread-safe yang kita bahas di Bab 16 sehingga kompiler
memeriksa bahwa data yang diakses dari thread yang berbeda dilakukan secara
aman.

### Mengimplementasikan Trait yang Unsafe

Kita dapat menggunakan `unsafe` untuk mengimplementasikan trait yang unsafe.
Sebuah trait bersifat unsafe ketika setidaknya salah satu method-nya memiliki
beberapa invarian yang tidak dapat diverifikasi oleh kompiler. Kita
mendeklarasikan bahwa suatu trait bersifat `unsafe` dengan menambahkan kata
kunci `unsafe` sebelum `trait` dan menandai implementasi trait tersebut sebagai
`unsafe` juga, seperti yang ditunjukkan pada Daftar 19-11.

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-11/src/main.rs}}
```

<span class="caption">Daftar 19-11: Mendefinisikan dan mengimplementasikan trait
yang unsafe</span>

Dengan menggunakan `unsafe impl`, kita berjanji bahwa kita akan menjaga invarian
yang tidak dapat diverifikasi oleh kompiler.

Sebagai contoh, ingat trait penanda `Sync` dan `Send` yang kita bahas pada
bagian [“Konkurensi yang Dapat Diperluas dengan Trait `Sync` dan
`Send`”][extensible-concurrency-with-the-sync-and-send-traits]<!-- ignore --> di
Bab 16: kompiler mengimplementasikan trait-trait ini secara otomatis jika tipe
kita tersusun seluruhnya dari tipe `Send` dan `Sync`. Jika kita
mengimplementasikan tipe yang berisi tipe yang bukan `Send` atau `Sync`, seperti
raw pointer, dan kita ingin menandai tipe tersebut sebagai `Send` atau `Sync`,
kita harus menggunakan `unsafe`. Rust tidak dapat memverifikasi bahwa tipe kita
memenuhi jaminan bahwa tipe tersebut dapat dikirim antar thread dengan aman
atau diakses dari beberapa thread; oleh karena itu, kita perlu melakukan
pemeriksaan tersebut secara manual dan menyatakannya dengan `unsafe`.

### Mengakses Field dari Union

Tindakan terakhir yang hanya berfungsi dengan `unsafe` adalah mengakses field
dari sebuah _union_. `union` mirip dengan `struct`, tetapi hanya satu field
yang dideklarasikan yang digunakan dalam suatu instance tertentu pada satu
waktu. Union terutama digunakan untuk berinteraksi dengan union dalam kode C.
Mengakses field union bersifat unsafe karena Rust tidak dapat menjamin tipe
data yang sedang disimpan di dalam instance union tersebut. Anda dapat
mempelajari lebih lanjut tentang union di [Referensi Rust][reference].

### Kapan Menggunakan Kode Unsafe

Menggunakan `unsafe` untuk melakukan salah satu dari lima tindakan (kekuatan
super) yang baru saja dibahas bukanlah hal yang salah atau bahkan dicela. Namun,
membuat kode `unsafe` yang benar memang lebih rumit karena kompiler tidak dapat
membantu menjaga keamanan memori. Ketika Anda memiliki alasan untuk menggunakan
kode `unsafe`, Anda dapat melakukannya, dan adanya anotasi `unsafe` yang
eksplisit memudahkan Anda melacak sumber masalah ketika masalah terjadi.

[dangling-references]: ch04-02-references-and-borrowing.html#dangling-reference
[differences-between-variables-and-constants]: ch03-01-variables-and-mutability.html#konstanta
[extensible-concurrency-with-the-sync-and-send-traits]: ch16-04-extensible-concurrency-sync-and-send.html#konkurensi-yang-dapat-diperluas-dengan-trait-sync-dan-send
[the-slice-type]: ch04-03-slices.html#tipe-slice
[reference]: ../reference/items/unions.html
