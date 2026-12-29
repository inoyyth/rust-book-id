## Menggunakan `Box<T>` untuk Menunjuk ke Data di Heap

Smart pointer yang paling sederhana adalah _box_, yang tipenya ditulis sebagai
`Box<T>`. Box memungkinkan Anda menyimpan data di heap alih-alih di stack. Yang
tersisa di stack hanyalah pointer ke data di heap tersebut. Lihat kembali Bab 4
untuk meninjau perbedaan antara stack dan heap.

Box tidak memiliki overhead performa, selain menyimpan datanya di heap
alih-alih di stack. Namun, box juga tidak memiliki banyak kemampuan ekstra.
Anda akan paling sering menggunakannya dalam situasi berikut:

- Ketika Anda memiliki tipe yang ukurannya tidak dapat diketahui pada waktu
  kompilasi dan Anda ingin menggunakan nilai dari tipe tersebut dalam konteks
  yang memerlukan ukuran pasti
- Ketika Anda memiliki data dalam jumlah besar dan Anda ingin mentransfer
  ownership tetapi ingin memastikan data tersebut tidak akan disalin saat Anda
  melakukannya
- Ketika Anda ingin memiliki sebuah nilai dan Anda hanya peduli bahwa nilai
  tersebut adalah tipe yang mengimplementasikan trait tertentu, bukan bertipe
  spesifik tertentu

Kami akan mendemonstrasikan situasi pertama di bagian [“Mengaktifkan Tipe
Rekursif dengan Box”](#mengaktifkan-tipe-rekursif-dengan-box)<!-- ignore -->.
Pada kasus kedua, mentransfer ownership data dalam jumlah besar dapat memakan
waktu lama karena data disalin ke sana kemari di stack. Untuk meningkatkan
performa dalam situasi ini, kita dapat menyimpan data dalam jumlah besar
tersebut di heap dalam sebuah box. Kemudian, hanya data pointer yang berukuran
kecil yang disalin di stack, sementara data yang dirujuknya tetap berada di
satu tempat di heap. Kasus ketiga dikenal sebagai _trait object_, dan Bab 17
mendedikasikan satu bagian penuh, [“Menggunakan Objek Trait yang Memungkinkan
Nilai dari Berbagai Tipe,”][trait-objects]<!-- ignore --> khusus untuk topik
tersebut. Jadi, apa yang Anda pelajari di sini akan Anda terapkan lagi di Bab
17!

### Menggunakan `Box<T>` untuk Menyimpan Data di Heap

Sebelum kita membahas kasus penggunaan penyimpanan heap untuk `Box<T>`, kita
akan membahas sintaksnya dan cara berinteraksi dengan nilai yang disimpan di
dalam `Box<T>`.

Daftar 15-1 menunjukkan cara menggunakan box untuk menyimpan nilai `i32` di
heap:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-01/src/main.rs}}
```

<span class="caption">Daftar 15-1: Menyimpan nilai `i32` di heap menggunakan
box</span>

Kita mendefinisikan variabel `b` agar memiliki nilai berupa `Box` yang menunjuk
ke nilai `5`, yang dialokasikan di heap. Program ini akan mencetak `b = 5`;
dalam kasus ini, kita dapat mengakses data di dalam box mirip dengan cara kita
mengaksesnya seandainya data ini berada di stack. Sama seperti nilai yang
dimiliki (_owned value_) lainnya, ketika sebuah box keluar dari cakupan, seperti
halnya `b` di akhir `main`, memori tersebut akan didealokasikan. Dealokasi
terjadi baik untuk box itu sendiri (yang disimpan di stack) maupun data yang
ditunjuknya (yang disimpan di heap).

Menempatkan satu nilai tunggal di heap tidak terlalu berguna, jadi Anda tidak
akan sering menggunakan box sendirian dengan cara ini. Menyimpan nilai seperti
satu `i32` di stack, tempat nilai tersebut disimpan secara default, lebih tepat
untuk sebagian besar situasi. Mari kita lihat kasus di mana box memungkinkan
kita mendefinisikan tipe yang tidak akan diizinkan jika kita tidak memiliki box.

### Mengaktifkan Tipe Rekursif dengan Box

Nilai dari _tipe rekursif_ dapat memiliki nilai lain dari tipe yang sama sebagai
bagian dari dirinya sendiri. Tipe rekursif menimbulkan masalah karena pada
waktu kompilasi Rust perlu mengetahui berapa banyak ruang yang dibutuhkan oleh
suatu tipe. Namun, penyarangan (_nesting_) nilai dari tipe rekursif secara
teoretis dapat berlanjut tanpa batas, sehingga Rust tidak dapat mengetahui
berapa banyak ruang yang dibutuhkan nilai tersebut. Karena box memiliki ukuran
yang diketahui, kita dapat mengaktifkan tipe rekursif dengan menyisipkan sebuah
box ke dalam definisi tipe rekursif.

Sebagai contoh tipe rekursif, mari kita jelajahi _cons list_. Ini adalah tipe
data yang umum ditemukan dalam bahasa pemrograman fungsional. Tipe cons list
yang akan kita definisikan terbilang sederhana kecuali bagian rekursinya; oleh
karena itu, konsep dalam contoh yang akan kita kerjakan ini akan berguna kapan
pun Anda menghadapi situasi yang lebih kompleks yang melibatkan tipe rekursif.

#### Informasi Lebih Lanjut Tentang Cons List

_Cons list_ adalah struktur data yang berasal dari bahasa pemrograman Lisp dan
dialek-dialeknya yang tersusun dari pasangan bersarang (_nested pairs_), dan
merupakan versi Lisp dari linked list. Namanya berasal dari fungsi `cons`
(singkatan dari “construct function”) di Lisp yang menyusun pasangan baru dari
dua argumennya. Dengan memanggil `cons` pada pasangan yang terdiri dari sebuah
nilai dan pasangan lainnya, kita dapat menyusun cons list yang terdiri dari
pasangan-pasangan rekursif.

Sebagai contoh, berikut adalah representasi pseudocode dari cons list yang
berisi daftar 1, 2, 3 dengan setiap pasangan berada di dalam tanda kurung:

```text
(1, (2, (3, Nil)))
```

Setiap item dalam cons list berisi dua elemen: nilai dari item saat ini dan
item berikutnya. Item terakhir dalam daftar hanya berisi nilai yang disebut
`Nil` tanpa item berikutnya. Cons list dihasilkan dengan memanggil fungsi `cons`
secara rekursif. Nama kanonis untuk menandakan kasus dasar (_base case_) dari
rekursi ini adalah `Nil`. Perhatikan bahwa ini tidak sama dengan konsep “null”
atau “nil” di Bab 6, yang merupakan nilai yang tidak valid atau tidak ada.

Cons list bukanlah struktur data yang umum digunakan di Rust. Sebagian besar
waktu ketika Anda memiliki daftar item di Rust, `Vec<T>` adalah pilihan yang
lebih baik untuk digunakan. Tipe data rekursif lain yang lebih kompleks
_memang_ berguna dalam berbagai situasi, tetapi dengan memulai dari cons list
di bab ini, kita dapat mengeksplorasi bagaimana box memungkinkan kita
mendefinisikan tipe data rekursif tanpa banyak gangguan.

Daftar 15-2 berisi definisi enum untuk cons list. Perhatikan bahwa kode ini
belum dapat dikompilasi karena tipe `List` belum memiliki ukuran yang diketahui,
yang akan kita demonstrasikan.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-02/src/main.rs:here}}
```

<span class="caption">Daftar 15-2: Upaya pertama mendefinisikan enum untuk
merepresentasikan struktur data cons list dari nilai `i32`</span>

> Catatan: Kami mengimplementasikan cons list yang hanya menampung nilai `i32`
> untuk keperluan contoh ini. Kita sebenarnya bisa mengimplementasikannya
> menggunakan generik, seperti yang telah kita bahas di Bab 10, untuk
> mendefinisikan tipe cons list yang dapat menyimpan nilai dari tipe apa pun.

Menggunakan tipe `List` untuk menyimpan daftar `1, 2, 3` akan terlihat seperti
kode pada Daftar 15-3:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-03/src/main.rs:here}}
```

<span class="caption">Daftar 15-3: Menggunakan enum `List` untuk menyimpan daftar
`1, 2, 3`</span>

Nilai `Cons` pertama menampung `1` dan nilai `List` lainnya. Nilai `List` ini
adalah nilai `Cons` lainnya yang menampung `2` dan nilai `List` lainnya. Nilai
`List` ini adalah satu lagi nilai `Cons` yang menampung `3` dan nilai `List`,
yang pada akhirnya adalah `Nil`, varian non-rekursif yang menandakan akhir dari
daftar.

Jika kita mencoba mengompilasi kode di Daftar 15-3, kita mendapatkan error yang
ditunjukkan pada Daftar 15-4:

```console
{{#include ../../listings/ch15-smart-pointers/listing-15-03/output.txt}}
```

<span class="caption">Daftar 15-4: Error yang kita dapatkan ketika mencoba
mendefinisikan enum rekursif</span>

Error tersebut menunjukkan tipe ini “memiliki ukuran tak terhingga” (_has
infinite size_). Alasannya adalah karena kita telah mendefinisikan `List`
dengan varian yang rekursif: ia menampung nilai lain dari dirinya sendiri
secara langsung. Akibatnya, Rust tidak dapat mengetahui berapa banyak ruang
yang dibutuhkan untuk menyimpan sebuah nilai `List`. Mari kita uraikan mengapa
kita mendapatkan error ini. Pertama, kita akan melihat bagaimana Rust memutuskan
berapa banyak ruang yang dibutuhkan untuk menyimpan nilai dari tipe
non-rekursif.

#### Menghitung Ukuran Tipe Non-Rekursif

Ingat kembali enum `Message` yang kita definisikan di Daftar 6-2 ketika kita
membahas definisi enum di Bab 6:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/listing-06-02/src/main.rs:here}}
```

Untuk menentukan berapa banyak ruang yang harus dialokasikan untuk nilai
`Message`, Rust memeriksa setiap varian untuk melihat varian mana yang
membutuhkan ruang paling banyak. Rust melihat bahwa `Message::Quit` tidak
membutuhkan ruang sama sekali, `Message::Move` membutuhkan ruang yang cukup
untuk menyimpan dua nilai `i32`, dan seterusnya. Karena hanya satu varian yang
akan digunakan, ruang terbanyak yang dibutuhkan sebuah nilai `Message` adalah
ruang yang diperlukan untuk menyimpan varian terbesarnya.

Bandingkan hal ini dengan apa yang terjadi ketika Rust mencoba menentukan berapa
banyak ruang yang dibutuhkan oleh tipe rekursif seperti enum `List` di Daftar
15-2. Kompiler mulai dengan melihat varian `Cons`, yang menampung nilai bertipe
`i32` dan nilai bertipe `List`. Oleh karena itu, `Cons` membutuhkan jumlah
ruang yang sama dengan ukuran `i32` ditambah ukuran `List`. Untuk mengetahui
berapa banyak memori yang dibutuhkan tipe `List`, kompiler melihat varian-varian
tersebut, dimulai dari varian `Cons`. Varian `Cons` menampung nilai bertipe
`i32` dan nilai bertipe `List`, dan proses ini berlanjut tanpa batas, seperti
yang ditunjukkan pada Gambar 15-1.

<img alt="Daftar Cons tak terhingga" src="img/trpl15-01.svg" class="center" style="width: 50%;" />

<span class="caption">Gambar 15-1: Sebuah `List` tak terhingga yang terdiri dari
varian `Cons` yang tak terhingga</span>

#### Menggunakan `Box<T>` untuk Mendapatkan Tipe Rekursif dengan Ukuran Diketahui

Karena Rust tidak dapat mengetahui berapa banyak ruang yang harus dialokasikan
untuk tipe yang didefinisikan secara rekursif, kompiler memberikan error dengan
saran yang membantu ini:

<!-- manual-regeneration
after doing automatic regeneration, look at listings/ch15-smart-pointers/listing-15-03/output.txt and copy the relevant line
-->

```text
help: insert some indirection (e.g., a `Box`, `Rc`, or `&`) to make `List` representable
  |
2 |     Cons(i32, Box<List>),
  |               ++++    +
```

Dalam saran ini, “indirection” (perujukan tidak langsung) berarti bahwa
alih-alih menyimpan nilai secara langsung, kita harus mengubah struktur data
untuk menyimpan nilai secara tidak langsung dengan menyimpan pointer ke nilai
tersebut.

Karena `Box<T>` adalah pointer, Rust selalu tahu berapa banyak ruang yang
dibutuhkan `Box<T>`: ukuran pointer tidak berubah berdasarkan jumlah data yang
ditunjuknya. Ini berarti kita dapat meletakkan `Box<T>` di dalam varian `Cons`
alih-alih nilai `List` lain secara langsung. `Box<T>` tersebut akan menunjuk ke
nilai `List` berikutnya yang akan berada di heap alih-alih di dalam varian
`Cons`. Secara konseptual, kita tetap memiliki sebuah daftar, yang dibuat dengan
daftar yang menampung daftar lain, tetapi implementasi ini sekarang lebih
seperti meletakkan item-item secara bersebelahan alih-alih di dalam satu sama
lain.

Kita dapat mengubah definisi enum `List` di Daftar 15-2 dan penggunaan `List`
di Daftar 15-3 menjadi kode pada Daftar 15-5, yang akan berhasil dikompilasi:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-05/src/main.rs}}
```

<span class="caption">Daftar 15-5: Definisi `List` yang menggunakan `Box<T>`
agar memiliki ukuran yang diketahui</span>

Varian `Cons` membutuhkan ukuran `i32` ditambah ruang untuk menyimpan data
pointer box. Varian `Nil` tidak menyimpan nilai apa pun, sehingga membutuhkan
ruang lebih sedikit daripada varian `Cons`. Sekarang kita tahu bahwa nilai
`List` apa pun akan memakan ukuran sebesar `i32` ditambah ukuran data pointer
box. Dengan menggunakan box, kita telah memutus rantai rekursif tak terhingga,
sehingga kompiler dapat mengetahui ukuran yang dibutuhkannya untuk menyimpan
nilai `List`. Gambar 15-2 menunjukkan seperti apa tampilan varian `Cons`
sekarang.

<img alt="Daftar Cons berhingga" src="img/trpl15-02.svg" class="center" />

<span class="caption">Gambar 15-2: Sebuah `List` yang tidak berukuran tak
terhingga karena `Cons` menampung sebuah `Box`</span>

Box hanya menyediakan indirection dan alokasi heap; box tidak memiliki
kemampuan khusus lainnya, seperti yang akan kita lihat pada tipe smart pointer
lainnya. Box juga tidak memiliki overhead performa yang ditimbulkan oleh
kemampuan khusus tersebut, sehingga box bisa berguna dalam kasus seperti cons
list di mana indirection adalah satu-satunya fitur yang kita butuhkan. Kita
juga akan melihat lebih banyak kasus penggunaan box di Bab 17.

Tipe `Box<T>` adalah smart pointer karena mengimplementasikan trait `Deref`,
yang memungkinkan nilai `Box<T>` diperlakukan seperti reference. Ketika nilai
`Box<T>` keluar dari cakupan, data heap yang ditunjuk oleh box tersebut juga
dibersihkan karena implementasi trait `Drop`. Kedua trait ini akan menjadi jauh
lebih penting bagi fungsionalitas yang disediakan oleh tipe smart pointer
lainnya yang akan kita bahas di sisa bab ini. Mari kita jelajahi kedua trait
ini secara lebih rinci.

[trait-objects]: ch17-02-trait-objects.html#menggunakan-objek-trait-yang-memungkinkan-nilai-dari-berbagai-tipe
