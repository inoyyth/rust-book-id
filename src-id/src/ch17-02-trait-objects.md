## Menggunakan Objek Trait yang Memungkinkan Nilai dari Berbagai Tipe

Di Bab 8, kita menyebutkan bahwa salah satu keterbatasan vector adalah vector
hanya dapat menyimpan elemen dengan satu tipe saja. Kita membuat solusi
sementara pada Daftar 8-9 di mana kita mendefinisikan enum `SpreadsheetCell` yang
memiliki varian untuk menampung bilangan bulat, angka floating-point, dan teks.
Ini berarti kita dapat menyimpan berbagai tipe data di setiap sel dan tetap
memiliki vector yang merepresentasikan satu baris sel. Ini adalah solusi yang
sangat baik ketika item-item yang dapat dipertukarkan merupakan sekumpulan tipe
tetap yang kita ketahui saat kode kita dikompilasi.

Namun, terkadang kita ingin pengguna pustaka (*library*) kita dapat memperluas
kumpulan tipe yang valid dalam situasi tertentu. Untuk menunjukkan bagaimana
kita dapat mencapai hal ini, kita akan membuat contoh perkakas antarmuka
pengguna grafis (*graphical user interface*, GUI) yang melakukan iterasi melalui
daftar item, memanggil method `draw` pada masing-masing item untuk
menggambarnya ke layar—teknik umum untuk perkakas GUI. Kita akan membuat library
crate bernama `gui` yang berisi struktur pustaka GUI. Crate ini mungkin
menyertakan beberapa tipe untuk digunakan orang, seperti `Button` atau
`TextField`. Selain itu, pengguna `gui` akan ingin membuat tipe mereka sendiri
yang dapat digambar: misalnya, satu pemrogram mungkin menambahkan `Image` dan
pemrogram lain mungkin menambahkan `SelectBox`.

Kita tidak akan mengimplementasikan pustaka GUI secara lengkap untuk contoh ini,
melainkan akan menunjukkan bagaimana bagian-bagiannya saling terhubung. Pada
saat menulis pustaka, kita tidak dapat mengetahui dan mendefinisikan semua tipe
yang mungkin ingin dibuat oleh pemrogram lain. Namun, kita tahu bahwa `gui`
perlu melacak banyak nilai dari tipe yang berbeda, dan `gui` perlu memanggil
method `draw` pada masing-masing nilai bertipe berbeda ini. Pustaka tersebut
tidak perlu tahu persis apa yang akan terjadi ketika kita memanggil method
`draw`, cukup bahwa nilai tersebut akan memiliki method itu yang tersedia untuk
kita panggil.

Untuk melakukan ini dalam bahasa dengan pewarisan, kita mungkin mendefinisikan
kelas bernama `Component` yang memiliki method bernama `draw`. Kelas-kelas
lain, seperti `Button`, `Image`, dan `SelectBox`, akan mewarisi dari `Component`
dan dengan demikian mewarisi method `draw`. Masing-masing kelas tersebut dapat
menimpa method `draw` untuk mendefinisikan perilaku khususnya, tetapi framework
dapat memperlakukan semua tipe tersebut seolah-olah merupakan instans
`Component` dan memanggil `draw` pada mereka. Namun karena Rust tidak memiliki
pewarisan, kita memerlukan cara lain untuk menyusun pustaka `gui` agar
pengguna dapat memperluasnya dengan tipe-tipe baru.

### Mendefinisikan Trait untuk Perilaku Umum

Untuk mengimplementasikan perilaku yang kita inginkan pada `gui`, kita akan
mendefinisikan trait bernama `Draw` yang akan memiliki satu method bernama
`draw`. Kemudian kita dapat mendefinisikan vector yang menerima _objek trait_.
Sebuah objek trait menunjuk ke instans suatu tipe yang mengimplementasikan trait
yang kita tentukan sekaligus ke tabel yang digunakan untuk mencari method trait
pada tipe tersebut pada waktu berjalan. Kita membuat objek trait dengan
menentukan semacam pointer, seperti reference `&` atau smart pointer `Box<T>`,
lalu kata kunci `dyn`, dan kemudian menentukan trait yang relevan. (Kita akan
membahas alasan objek trait harus menggunakan pointer di Bab 19 pada bagian
[“Tipe Berukuran Dinamis dan Trait `Sized`.”][dynamically-sized]<!-- ignore -->)
Kita dapat menggunakan objek trait sebagai pengganti tipe generik atau tipe
konkret. Di mana pun kita menggunakan objek trait, sistem tipe Rust akan
memastikan pada waktu kompilasi bahwa setiap nilai yang digunakan dalam konteks
tersebut akan mengimplementasikan trait milik objek trait itu. Akibatnya, kita
tidak perlu mengetahui semua tipe yang mungkin ada pada waktu kompilasi.

Kita telah menyebutkan bahwa, di Rust, kita menghindari menyebut struct dan enum
sebagai “objek” untuk membedakannya dari objek pada bahasa lain. Dalam struct
atau enum, data pada field struct dan perilaku pada blok `impl` dipisahkan,
sedangkan di bahasa lain, data dan perilaku yang digabungkan menjadi satu konsep
sering dilabeli sebagai objek. Namun, objek trait _memang_ lebih mirip objek di
bahasa lain dalam arti bahwa keduanya menggabungkan data dan perilaku. Tetapi
objek trait berbeda dari objek tradisional karena kita tidak dapat menambahkan
data ke objek trait. Objek trait tidak berguna secara umum seperti objek di
bahasa lain: tujuan spesifiknya adalah memungkinkan abstraksi di seluruh
perilaku yang sama.

Daftar 17-3 menunjukkan cara mendefinisikan trait bernama `Draw` dengan satu
method bernama `draw`:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch17-oop/listing-17-03/src/lib.rs}}
```

<span class="caption">Daftar 17-3: Definisi trait `Draw`</span>

Sintaks ini seharusnya terlihat akrab dari pembahasan kita tentang cara
mendefinisikan trait di Bab 10. Berikutnya ada sintaks baru: Daftar 17-4
mendefinisikan struct bernama `Screen` yang menampung vector bernama
`components`. Vector ini bertipe `Box<dyn Draw>`, yang merupakan objek trait;
ini adalah pengganti untuk tipe apa pun di dalam `Box` yang mengimplementasikan
trait `Draw`.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch17-oop/listing-17-04/src/lib.rs:here}}
```

<span class="caption">Daftar 17-4: Definisi struct `Screen` dengan field
`components` yang menampung vector objek trait yang mengimplementasikan trait
`Draw`</span>

Pada struct `Screen`, kita akan mendefinisikan method bernama `run` yang akan
memanggil method `draw` pada setiap elemen `components`-nya, seperti yang
ditunjukkan pada Daftar 17-5:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch17-oop/listing-17-05/src/lib.rs:here}}
```

<span class="caption">Daftar 17-5: Method `run` pada `Screen` yang memanggil
method `draw` pada setiap komponen</span>

Cara ini bekerja secara berbeda dari mendefinisikan struct yang menggunakan
parameter tipe generik dengan trait bound. Parameter tipe generik hanya dapat
digantikan dengan satu tipe konkret pada satu waktu, sedangkan objek trait
memungkinkan beberapa tipe konkret untuk mengisi objek trait tersebut pada
waktu berjalan. Misalnya, kita bisa saja mendefinisikan struct `Screen`
menggunakan tipe generik dan trait bound seperti pada Daftar 17-6:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch17-oop/listing-17-06/src/lib.rs:here}}
```

<span class="caption">Daftar 17-6: Implementasi alternatif dari struct `Screen`
dan method `run`-nya menggunakan generik dan trait bound</span>

Ini membatasi kita pada instans `Screen` yang memiliki daftar komponen yang
semuanya bertipe `Button` atau semuanya bertipe `TextField`. Jika Anda hanya
akan memiliki koleksi yang homogen, menggunakan generik dan trait bound lebih
disukai karena definisinya akan dimonomorfisasi pada waktu kompilasi untuk
menggunakan tipe konkret.

Di sisi lain, dengan metode menggunakan objek trait, satu instans `Screen`
dapat menampung `Vec<T>` yang berisi `Box<Button>` sekaligus `Box<TextField>`.
Mari kita lihat bagaimana cara kerjanya, lalu kita akan membahas implikasi
performa waktu berjalannya.

### Mengimplementasikan Trait

Sekarang kita akan menambahkan beberapa tipe yang mengimplementasikan trait
`Draw`. Kita akan menyediakan tipe `Button`. Sekali lagi, mengimplementasikan
pustaka GUI secara nyata berada di luar cakupan buku ini, sehingga method `draw`
tidak akan memiliki implementasi yang berguna di dalam tubuhnya. Untuk
membayangkan seperti apa implementasinya nanti, struct `Button` mungkin
memiliki field untuk `width`, `height`, dan `label`, seperti yang ditunjukkan
pada Daftar 17-7:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch17-oop/listing-17-07/src/lib.rs:here}}
```

<span class="caption">Daftar 17-7: Struct `Button` yang mengimplementasikan trait
`Draw`</span>

Field `width`, `height`, dan `label` pada `Button` akan berbeda dari field pada
komponen lain; misalnya, tipe `TextField` mungkin memiliki field yang sama
ditambah field `placeholder`. Setiap tipe yang ingin kita gambar di layar akan
mengimplementasikan trait `Draw`, tetapi akan menggunakan kode yang berbeda di
dalam method `draw` untuk mendefinisikan cara menggambar tipe tersebut, seperti
yang dimiliki `Button` di sini (tanpa kode GUI yang sebenarnya, seperti yang
telah disebutkan). Tipe `Button`, misalnya, mungkin memiliki blok `impl`
tambahan yang berisi method terkait apa yang terjadi saat pengguna mengklik
tombol. Method semacam ini tidak akan berlaku untuk tipe seperti `TextField`.

Jika seseorang yang menggunakan pustaka kita memutuskan untuk
mengimplementasikan struct `SelectBox` yang memiliki field `width`, `height`,
dan `options`, mereka juga mengimplementasikan trait `Draw` pada tipe
`SelectBox`, seperti yang ditunjukkan pada Daftar 17-8:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch17-oop/listing-17-08/src/main.rs:here}}
```

<span class="caption">Daftar 17-8: Crate lain yang menggunakan `gui` dan
mengimplementasikan trait `Draw` pada struct `SelectBox`</span>

Pengguna pustaka kita sekarang dapat menulis fungsi `main` mereka untuk membuat
instans `Screen`. Ke dalam instans `Screen` tersebut, mereka dapat menambahkan
`SelectBox` dan `Button` dengan meletakkan masing-masing di dalam `Box<T>` agar
menjadi objek trait. Mereka kemudian dapat memanggil method `run` pada instans
`Screen`, yang akan memanggil `draw` pada setiap komponen. Daftar 17-9
menunjukkan implementasi ini:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch17-oop/listing-17-09/src/main.rs:here}}
```

<span class="caption">Daftar 17-9: Menggunakan objek trait untuk menyimpan nilai
dari tipe berbeda yang mengimplementasikan trait yang sama</span>

Ketika kita menulis pustaka tersebut, kita tidak tahu bahwa seseorang mungkin
menambahkan tipe `SelectBox`, tetapi implementasi `Screen` kita mampu beroperasi
pada tipe baru tersebut dan menggambarnya karena `SelectBox` mengimplementasikan
trait `Draw`, yang berarti ia mengimplementasikan method `draw`.

Konsep ini—yang hanya memedulikan pesan apa yang direspons oleh suatu nilai
alih-alih tipe konkret nilai tersebut—mirip dengan konsep _duck typing_ dalam
bahasa bertipe dinamis: jika ia berjalan seperti bebek dan bersuara seperti
bebek, maka ia pasti bebek! Dalam implementasi `run` pada `Screen` di Daftar
17-5, `run` tidak perlu mengetahui apa tipe konkret dari masing-masing
komponen. Ia tidak memeriksa apakah suatu komponen merupakan instans `Button`
atau `SelectBox`, ia cukup memanggil method `draw` pada komponen tersebut.
Dengan menentukan `Box<dyn Draw>` sebagai tipe nilai dalam vector
`components`, kita telah mendefinisikan `Screen` agar membutuhkan nilai yang
padanya kita dapat memanggil method `draw`.

Keuntungan menggunakan objek trait dan sistem tipe Rust untuk menulis kode yang
mirip dengan kode yang menggunakan *duck typing* adalah kita tidak pernah harus
memeriksa apakah suatu nilai mengimplementasikan method tertentu pada waktu
berjalan atau khawatir mendapatkan kesalahan jika suatu nilai tidak
mengimplementasikan suatu method tetapi kita tetap memanggilnya. Rust tidak akan
mengompilasi kode kita jika nilai-nilai tersebut tidak mengimplementasikan trait
yang dibutuhkan oleh objek trait.

Sebagai contoh, Daftar 17-10 menunjukkan apa yang terjadi jika kita mencoba
membuat `Screen` dengan `String` sebagai komponennya:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch17-oop/listing-17-10/src/main.rs}}
```

<span class="caption">Daftar 17-10: Mencoba menggunakan tipe yang tidak
mengimplementasikan trait milik objek trait</span>

Kita akan mendapatkan kesalahan ini karena `String` tidak mengimplementasikan
trait `Draw`:

```console
{{#include ../../listings/ch17-oop/listing-17-10/output.txt}}
```

Kesalahan ini memberi tahu kita bahwa entah kita meneruskan sesuatu ke `Screen`
yang tidak bermaksud kita teruskan sehingga seharusnya meneruskan tipe yang
berbeda, atau kita harus mengimplementasikan `Draw` pada `String` agar `Screen`
dapat memanggil `draw` padanya.

### Objek Trait Melakukan Dynamic Dispatch

Ingat kembali di bagian [“Performa Kode Menggunakan
Generik”][performance-of-code-using-generics]<!-- ignore --> di Bab 10 pembahasan
kita mengenai proses monomorfisasi yang dilakukan oleh kompiler saat kita
menggunakan trait bound pada generik: kompiler menghasilkan implementasi
nongenerik dari fungsi dan method untuk setiap tipe konkret yang kita gunakan
sebagai pengganti parameter tipe generik. Kode yang dihasilkan dari
monomorfisasi melakukan _static dispatch_, yaitu saat kompiler mengetahui method
apa yang Anda panggil pada waktu kompilasi. Hal ini berlawanan dengan _dynamic
dispatch_, yaitu saat kompiler tidak dapat memastikan pada waktu kompilasi
method mana yang Anda panggil. Dalam kasus *dynamic dispatch*, kompiler
menghasilkan kode yang pada waktu berjalan akan mencari tahu method mana yang
harus dipanggil.

Ketika kita menggunakan objek trait, Rust harus menggunakan *dynamic dispatch*.
Kompiler tidak mengetahui semua tipe yang mungkin digunakan dengan kode yang
memakai objek trait, sehingga ia tidak tahu method mana yang diimplementasikan
pada tipe mana yang harus dipanggil. Sebagai gantinya, pada waktu berjalan, Rust
menggunakan pointer di dalam objek trait untuk mengetahui method mana yang harus
dipanggil. Pencarian (*lookup*) ini menimbulkan biaya waktu berjalan yang tidak
terjadi pada *static dispatch*. *Dynamic dispatch* juga mencegah kompiler
memilih untuk melakukan *inline* terhadap kode suatu method, yang pada gilirannya
mencegah beberapa optimasi. Namun, kita memperoleh fleksibilitas ekstra dalam
kode yang kita tulis di Daftar 17-5 dan mampu mendukungnya di Daftar 17-9, jadi
ini adalah pertukaran (*trade-off*) yang perlu dipertimbangkan.

[performance-of-code-using-generics]: ch10-01-syntax.html#performa-kode-yang-menggunakan-generik
[dynamically-sized]: ch19-04-advanced-types.html#tipe-berukuran-dinamis-dan-trait-sized
