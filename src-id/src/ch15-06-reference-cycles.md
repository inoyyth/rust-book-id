## Siklus Reference Dapat Membocorkan Memori

Jaminan keamanan memori Rust membuatnya sulit, tetapi bukan tidak mungkin,
untuk secara tidak sengaja membuat memori yang tidak pernah dibersihkan (dikenal
sebagai _kebocoran memori_ atau _memory leak_). Mencegah kebocoran memori
sepenuhnya bukanlah salah satu jaminan Rust, yang berarti kebocoran memori
bersifat aman secara memori (_memory safe_) di Rust. Kita dapat melihat bahwa
Rust mengizinkan kebocoran memori dengan menggunakan `Rc<T>` dan `RefCell<T>`:
dimungkinkan untuk membuat reference di mana item-item saling merujuk satu sama
lain dalam sebuah siklus. Hal ini menimbulkan kebocoran memori karena hitungan
reference dari setiap item dalam siklus tersebut tidak akan pernah mencapai 0,
dan nilainya tidak akan pernah di-drop.

### Membuat Siklus Reference

Mari kita lihat bagaimana siklus reference dapat terjadi dan cara mencegahnya,
dimulai dengan definisi enum `List` dan method `tail` pada Daftar 15-25:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-25/src/main.rs}}
```

<span class="caption">Daftar 15-25: Definisi cons list yang menampung
`RefCell<T>` sehingga kita dapat memodifikasi apa yang dirujuk oleh varian
`Cons`</span>

Kita menggunakan variasi lain dari definisi `List` dari Daftar 15-5. Elemen
kedua dalam varian `Cons` sekarang adalah `RefCell<Rc<List>>`, yang berarti
alih-alih memiliki kemampuan untuk memodifikasi nilai `i32` seperti yang kita
lakukan di Daftar 15-24, kita ingin memodifikasi nilai `List` yang ditunjuk oleh
varian `Cons`. Kita juga menambahkan method `tail` untuk memudahkan kita
mengakses item kedua jika kita memiliki varian `Cons`.

Dalam Daftar 15-26, kita menambahkan fungsi `main` yang menggunakan definisi di
Daftar 15-25. Kode ini membuat daftar di `a` dan daftar di `b` yang menunjuk ke
daftar di `a`. Lalu kode ini memodifikasi daftar di `a` agar menunjuk ke `b`,
sehingga menciptakan sebuah siklus reference. Ada beberapa pernyataan `println!`
di sepanjang kode untuk menunjukkan berapa hitungan reference pada berbagai
titik dalam proses ini.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-26/src/main.rs:here}}
```

<span class="caption">Daftar 15-26: Membuat siklus reference dari dua nilai
`List` yang saling menunjuk satu sama lain</span>

Kita membuat instance `Rc<List>` yang menampung nilai `List` di variabel `a`
dengan daftar awal `5, Nil`. Lalu kita membuat instance `Rc<List>` yang
menampung nilai `List` lain di variabel `b` yang berisi nilai 10 dan menunjuk ke
daftar di `a`.

Kita memodifikasi `a` sehingga ia menunjuk ke `b` alih-alih `Nil`, menciptakan
sebuah siklus. Kita melakukannya dengan menggunakan method `tail` untuk
mendapatkan reference ke `RefCell<Rc<List>>` di `a`, yang kita simpan dalam
variabel `link`. Lalu kita menggunakan method `borrow_mut` pada
`RefCell<Rc<List>>` untuk mengubah nilai di dalamnya dari `Rc<List>` yang
menampung nilai `Nil` menjadi `Rc<List>` di `b`.

Ketika kita menjalankan kode ini, dengan membiarkan `println!` terakhir tetap
dikomentari untuk sementara waktu, kita akan mendapatkan output ini:

```console
{{#include ../../listings/ch15-smart-pointers/listing-15-26/output.txt}}
```

Hitungan reference dari instance `Rc<List>` di `a` dan `b` keduanya bernilai 2
setelah kita mengubah daftar di `a` agar menunjuk ke `b`. Di akhir `main`, Rust
men-drop variabel `b`, yang menurunkan hitungan reference dari instance
`Rc<List>` milik `b` dari 2 menjadi 1. Memori yang dimiliki `Rc<List>` di heap
tidak akan di-drop pada titik ini, karena hitungan reference-nya adalah 1, bukan
0. Lalu Rust men-drop `a`, yang menurunkan hitungan reference dari instance
`Rc<List>` milik `a` dari 2 menjadi 1 juga. Memori instance ini juga tidak dapat
di-drop, karena instance `Rc<List>` yang lain masih merujuk kepadanya. Memori
yang dialokasikan untuk daftar tersebut akan tetap tidak terkumpul selamanya.
Untuk memvisualisasikan siklus reference ini, kami telah membuat diagram pada
Gambar 15-4.

<img alt="Siklus reference daftar" src="img/trpl15-04.svg" class="center" />

<span class="caption">Gambar 15-4: Siklus reference dari daftar `a` dan `b` yang
saling menunjuk satu sama lain</span>

Jika Anda menghapus komentar pada `println!` terakhir dan menjalankan program,
Rust akan mencoba mencetak siklus ini dengan `a` menunjuk ke `b` menunjuk ke
`a` dan seterusnya hingga meluapkan stack (_stack overflow_).

Dibandingkan dengan program di dunia nyata, konsekuensi pembuatan siklus
reference dalam contoh ini tidak terlalu fatal: tepat setelah kita membuat
siklus reference, program berakhir. Namun, jika program yang lebih kompleks
mengalokasikan banyak memori dalam sebuah siklus dan menyimpannya dalam waktu
yang lama, program tersebut akan menggunakan lebih banyak memori daripada yang
dibutuhkan dan mungkin membebani sistem, menyebabkannya kehabisan memori yang
tersedia.

Membuat siklus reference tidak mudah dilakukan, tetapi bukan tidak mungkin
juga. Jika Anda memiliki nilai `RefCell<T>` yang berisi nilai `Rc<T>` atau
kombinasi bersarang serupa dari tipe dengan mutabilitas interior dan reference
counting, Anda harus memastikan bahwa Anda tidak membuat siklus; Anda tidak
dapat mengandalkan Rust untuk menangkapnya. Membuat siklus reference akan
menjadi bug logika dalam program Anda yang harus Anda minimalkan dengan tes
otomatis, tinjauan kode (_code review_), dan praktik pengembangan perangkat
lunak lainnya.

Solusi lain untuk menghindari siklus reference adalah mengatur ulang struktur
data Anda sehingga beberapa reference menyatakan ownership dan beberapa
reference lainnya tidak. Hasilnya, Anda dapat memiliki siklus yang terdiri dari
sebagian hubungan ownership dan sebagian hubungan non-ownership, dan hanya
hubungan ownership yang memengaruhi apakah suatu nilai dapat di-drop atau tidak.
Dalam Daftar 15-25, kita selalu ingin varian `Cons` memiliki daftarnya, sehingga
mengatur ulang struktur data tidak dimungkinkan. Mari kita lihat contoh yang
menggunakan graf yang terdiri dari simpul induk (_parent node_) dan simpul anak
(_child node_) untuk melihat kapan hubungan non-ownership adalah cara yang
tepat untuk mencegah siklus reference.

### Mencegah Siklus Reference: Mengubah `Rc<T>` menjadi `Weak<T>`

Sejauh ini, kami telah mendemonstrasikan bahwa memanggil `Rc::clone` menambah
`strong_count` dari sebuah instance `Rc<T>`, dan sebuah instance `Rc<T>` hanya
dibersihkan jika `strong_count`-nya bernilai 0. Anda juga dapat membuat _weak
reference_ ke nilai di dalam instance `Rc<T>` dengan memanggil `Rc::downgrade`
dan meneruskan reference ke `Rc<T>`. Strong reference adalah cara Anda dapat
berbagi ownership atas sebuah instance `Rc<T>`. Weak reference tidak menyatakan
hubungan ownership, dan hitungannya tidak memengaruhi kapan suatu instance
`Rc<T>` dibersihkan. Weak reference tidak akan menyebabkan siklus reference karena
siklus apa pun yang melibatkan beberapa weak reference akan terputus begitu
hitungan strong reference dari nilai-nilai yang terlibat menjadi 0.

Ketika Anda memanggil `Rc::downgrade`, Anda mendapatkan smart pointer bertipe
`Weak<T>`. Alih-alih menambah `strong_count` dalam instance `Rc<T>` sebesar 1,
memanggil `Rc::downgrade` menambah `weak_count` sebesar 1. Tipe `Rc<T>`
menggunakan `weak_count` untuk melacak berapa banyak reference `Weak<T>` yang
ada, mirip dengan `strong_count`. Perbedaannya adalah `weak_count` tidak perlu
bernilai 0 agar instance `Rc<T>` dapat dibersihkan.

Karena nilai yang dirujuk oleh `Weak<T>` mungkin sudah di-drop, untuk melakukan
apa pun dengan nilai yang ditunjuk oleh `Weak<T>`, Anda harus memastikan bahwa
nilai tersebut masih ada. Lakukan hal ini dengan memanggil method `upgrade`
pada instance `Weak<T>`, yang akan mengembalikan `Option<Rc<T>>`. Anda akan
mendapatkan hasil `Some` jika nilai `Rc<T>` belum di-drop dan hasil `None` jika
nilai `Rc<T>` sudah di-drop. Karena `upgrade` mengembalikan `Option<Rc<T>>`,
Rust akan memastikan bahwa kasus `Some` dan kasus `None` ditangani, dan tidak
akan ada pointer yang tidak valid.

Sebagai contoh, alih-alih menggunakan daftar yang item-itemnya hanya mengetahui
tentang item berikutnya, kita akan membuat pohon (_tree_) yang item-itemnya
mengetahui tentang item anaknya _dan_ item induknya.

#### Membuat Struktur Data Pohon: `Node` dengan Simpul Anak

Untuk memulai, kita akan membangun pohon dengan simpul-simpul yang mengetahui
tentang simpul anaknya. Kita akan membuat struct bernama `Node` yang menampung
nilai `i32`-nya sendiri serta reference ke nilai `Node` anak-anaknya:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-27/src/main.rs:here}}
```

Kita ingin sebuah `Node` memiliki anak-anaknya, dan kita ingin berbagi
ownership tersebut dengan variabel-variabel agar kita dapat mengakses setiap
`Node` di dalam pohon secara langsung. Untuk melakukan ini, kita mendefinisikan
item-item `Vec<T>` menjadi nilai bertipe `Rc<Node>`. Kita juga ingin
memodifikasi simpul mana yang menjadi anak dari simpul lain, jadi kita memiliki
`RefCell<T>` di `children` yang membungkus `Vec<Rc<Node>>`.

Selanjutnya, kita akan menggunakan definisi struct kita dan membuat satu
instance `Node` bernama `leaf` dengan nilai 3 dan tanpa anak, serta instance
lain bernama `branch` dengan nilai 5 dan `leaf` sebagai salah satu anaknya,
seperti yang ditunjukkan pada Daftar 15-27:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-27/src/main.rs:there}}
```

<span class="caption">Daftar 15-27: Membuat simpul `leaf` tanpa anak dan simpul
`branch` dengan `leaf` sebagai salah satu anaknya</span>

Kita mengkloning `Rc<Node>` di `leaf` dan menyimpannya di `branch`, yang berarti
`Node` di `leaf` sekarang memiliki dua pemilik: `leaf` dan `branch`. Kita dapat
berpindah dari `branch` ke `leaf` melalui `branch.children`, tetapi tidak ada
cara untuk berpindah dari `leaf` ke `branch`. Alasannya adalah `leaf` tidak
memiliki reference ke `branch` dan tidak tahu bahwa keduanya saling terkait.
Kita ingin `leaf` mengetahui bahwa `branch` adalah induknya. Kita akan
melakukannya selanjutnya.

#### Menambahkan Reference dari Anak ke Induknya

Untuk membuat simpul anak mengetahui induknya, kita perlu menambahkan field
`parent` ke definisi struct `Node` kita. Kesulitannya terletak pada penentuan
apa tipe `parent` seharusnya. Kita tahu tipe ini tidak boleh berisi `Rc<T>`,
karena hal itu akan menciptakan siklus reference dengan `leaf.parent` menunjuk ke
`branch` dan `branch.children` menunjuk ke `leaf`, yang akan menyebabkan nilai
`strong_count` mereka tidak pernah menjadi 0.

Memikirkan hubungan tersebut dengan cara lain, simpul induk harus memiliki
anak-anaknya: jika sebuah simpul induk di-drop, simpul-simpul anaknya harus
di-drop juga. Namun, seorang anak tidak boleh memiliki induknya: jika kita
men-drop simpul anak, induknya harus tetap ada. Ini adalah kasus yang tepat
untuk weak reference!

Jadi alih-alih `Rc<T>`, kita akan membuat tipe `parent` menggunakan `Weak<T>`,
khususnya `RefCell<Weak<Node>>`. Sekarang definisi struct `Node` kita terlihat
seperti ini:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-28/src/main.rs:here}}
```

Sebuah simpul akan dapat merujuk ke simpul induknya tetapi tidak memiliki
induknya tersebut. Dalam Daftar 15-28, kita memperbarui `main` untuk
menggunakan definisi baru ini sehingga simpul `leaf` akan memiliki cara untuk
merujuk ke induknya, `branch`:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-28/src/main.rs:there}}
```

<span class="caption">Daftar 15-28: Simpul `leaf` dengan weak reference ke
simpul induknya `branch`</span>

Membuat simpul `leaf` terlihat mirip dengan Daftar 15-27 kecuali untuk field
`parent`: `leaf` dimulai tanpa induk, jadi kita membuat instance reference
`Weak<Node>` baru yang kosong.

Pada titik ini, ketika kita mencoba mendapatkan reference ke induk dari `leaf`
dengan menggunakan method `upgrade`, kita mendapatkan nilai `None`. Kita
melihat ini pada output dari pernyataan `println!` pertama:

```text
leaf parent = None
```

Ketika kita membuat simpul `branch`, ia juga akan memiliki reference
`Weak<Node>` baru di field `parent`, karena `branch` tidak memiliki simpul
induk. Kita masih memiliki `leaf` sebagai salah satu anak dari `branch`. Setelah
kita memiliki instance `Node` di `branch`, kita dapat memodifikasi `leaf` untuk
memberinya reference `Weak<Node>` ke induknya. Kita menggunakan method
`borrow_mut` pada `RefCell<Weak<Node>>` di field `parent` milik `leaf`, lalu
kita menggunakan fungsi `Rc::downgrade` untuk membuat reference `Weak<Node>` ke
`branch` dari `Rc<Node>` di `branch`.

Ketika kita mencetak induk dari `leaf` lagi, kali ini kita akan mendapatkan
varian `Some` yang menampung `branch`: sekarang `leaf` dapat mengakses
induknya! Ketika kita mencetak `leaf`, kita juga menghindari siklus yang pada
akhirnya berakhir dengan stack overflow seperti yang kita alami di Daftar 15-26;
reference `Weak<Node>` dicetak sebagai `(Weak)`:

```text
leaf parent = Some(Node { value: 5, parent: RefCell { value: (Weak) },
children: RefCell { value: [Node { value: 3, parent: RefCell { value: (Weak) },
children: RefCell { value: [] } }] } })
```

Tidak adanya output tak terhingga menunjukkan bahwa kode ini tidak membuat
siklus reference. Kita juga dapat mengetahuinya dengan melihat nilai yang kita
peroleh dari pemanggilan `Rc::strong_count` dan `Rc::weak_count`.

#### Memvisualisasikan Perubahan pada `strong_count` dan `weak_count`

Mari kita lihat bagaimana nilai `strong_count` dan `weak_count` dari instance
`Rc<Node>` berubah dengan membuat cakupan dalam yang baru dan memindahkan
pembuatan `branch` ke dalam cakupan tersebut. Dengan demikian, kita dapat
melihat apa yang terjadi ketika `branch` dibuat lalu di-drop saat keluar dari
cakupan. Modifikasinya ditunjukkan pada Daftar 15-29:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-29/src/main.rs:here}}
```

<span class="caption">Daftar 15-29: Membuat `branch` dalam cakupan dalam dan
memeriksa hitungan strong dan weak reference</span>

Setelah `leaf` dibuat, `Rc<Node>`-nya memiliki strong count sebesar 1 dan weak
count sebesar 0. Di dalam cakupan dalam, kita membuat `branch` dan
mengaitkannya dengan `leaf`, yang mana pada titik tersebut ketika kita mencetak
hitungannya, `Rc<Node>` di `branch` akan memiliki strong count sebesar 1 dan
weak count sebesar 1 (karena `leaf.parent` menunjuk ke `branch` dengan
`Weak<Node>`). Ketika kita mencetak hitungan di `leaf`, kita akan melihat bahwa
ia akan memiliki strong count sebesar 2, karena `branch` sekarang memiliki
klon `Rc<Node>` milik `leaf` yang disimpan di `branch.children`, tetapi tetap
memiliki weak count sebesar 0.

Ketika cakupan dalam berakhir, `branch` keluar dari cakupan dan strong count
dari `Rc<Node>` berkurang menjadi 0, sehingga `Node`-nya di-drop. Weak count
sebesar 1 dari `leaf.parent` tidak berpengaruh pada apakah `Node` di-drop atau
tidak, sehingga kita tidak mengalami kebocoran memori apa pun!

Jika kita mencoba mengakses induk dari `leaf` setelah akhir cakupan, kita akan
mendapatkan `None` lagi. Di akhir program, `Rc<Node>` di `leaf` memiliki strong
count sebesar 1 dan weak count sebesar 0, karena variabel `leaf` sekarang
menjadi satu-satunya reference ke `Rc<Node>` lagi.

Semua logika yang mengelola hitungan dan pen-drop-an nilai sudah tertanam di
dalam `Rc<T>` dan `Weak<T>` serta implementasi trait `Drop` mereka. Dengan
menentukan bahwa hubungan dari anak ke induknya harus berupa reference
`Weak<T>` dalam definisi `Node`, Anda dapat membuat simpul induk menunjuk ke
simpul anak dan sebaliknya tanpa menciptakan siklus reference dan kebocoran
memori.

## Ringkasan

Bab ini telah membahas cara menggunakan smart pointer untuk membuat jaminan dan
kompromi yang berbeda dari yang dibuat Rust secara default dengan reference
biasa. Tipe `Box<T>` memiliki ukuran yang diketahui dan menunjuk ke data yang
dialokasikan di heap. Tipe `Rc<T>` melacak jumlah reference ke data di heap
sehingga data tersebut dapat memiliki banyak pemilik. Tipe `RefCell<T>` dengan
mutabilitas interiornya memberi kita tipe yang dapat kita gunakan ketika kita
membutuhkan tipe immutable tetapi perlu mengubah nilai di dalam tipe tersebut;
tipe ini juga menegakkan aturan borrowing saat runtime alih-alih pada waktu
kompilasi.

Juga telah dibahas trait `Deref` dan `Drop`, yang memungkinkan banyak
fungsionalitas smart pointer. Kami mengeksplorasi siklus reference yang dapat
menyebabkan kebocoran memori dan cara mencegahnya menggunakan `Weak<T>`.

Jika bab ini telah menggugah minat Anda dan Anda ingin mengimplementasikan
smart pointer Anda sendiri, lihat [“The Rustonomicon”][nomicon] untuk informasi
lebih lanjut yang berguna.

Selanjutnya, kita akan membahas konkurensi di Rust. Anda bahkan akan belajar
tentang beberapa smart pointer baru.

[nomicon]: ../nomicon/index.html
