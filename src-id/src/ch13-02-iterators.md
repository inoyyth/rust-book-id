## Memproses Serangkaian Item dengan Iterator

Pola iterator memungkinkan Anda melakukan suatu tugas pada urutan item secara
bergantian. Iterator bertanggung jawab atas logika pengulangan (*iterating*)
pada setiap item dan menentukan kapan urutan tersebut selesai. Saat menggunakan
iterator, Anda tidak perlu mengimplementasikan ulang logika tersebut sendiri.

Di Rust, iterator bersifat _malas_ (_lazy_), artinya iterator tidak memberikan
efek apa pun sampai Anda memanggil method yang mengonsumsi iterator tersebut
untuk menghabiskannya. Sebagai contoh, kode pada Daftar 13-10 membuat sebuah
iterator atas item-item dalam vector `v1` dengan memanggil method `iter` yang
didefinisikan pada `Vec<T>`. Kode ini sendiri tidak melakukan sesuatu yang
berguna.

```rust
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-10/src/main.rs:here}}
```

<span class="caption">Daftar 13-10: Membuat sebuah iterator</span>

Iterator tersebut disimpan dalam variabel `v1_iter`. Setelah membuat iterator,
kita dapat menggunakannya dengan berbagai cara. Pada Daftar 3-5 di Bab 3, kita
melakukan iterasi atas sebuah array menggunakan loop `for` untuk mengeksekusi
beberapa kode pada setiap itemnya. Di balik layar, hal tersebut secara implisit
membuat dan kemudian mengonsumsi sebuah iterator, tetapi kita melewatkan
penjelasan tentang cara kerjanya hingga sekarang.

Pada contoh di Daftar 13-11, kita memisahkan pembuatan iterator dari penggunaan
iterator di dalam loop `for`. Ketika loop `for` dipanggil menggunakan iterator
dalam `v1_iter`, setiap elemen di dalam iterator digunakan dalam satu iterasi
loop, yang mencetak setiap nilainya.

```rust
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-11/src/main.rs:here}}
```

<span class="caption">Daftar 13-11: Menggunakan iterator dalam loop `for`</span>

Dalam bahasa yang tidak memiliki iterator yang disediakan oleh pustaka
standarnya, Anda kemungkinan besar akan menulis fungsionalitas yang sama ini
dengan memulai variabel pada indeks 0, menggunakan variabel tersebut untuk
mengindeks ke dalam vector guna mendapatkan nilai, dan menambah nilai variabel
dalam sebuah loop hingga mencapai jumlah total item dalam vector.

Iterator menangani semua logika itu untuk Anda, mengurangi kode berulang yang
berpotensi Anda buat keliru. Iterator memberi Anda lebih banyak fleksibilitas
untuk menggunakan logika yang sama pada berbagai jenis urutan, tidak hanya
struktur data yang dapat Anda indeks, seperti vector. Mari kita periksa
bagaimana iterator melakukan hal tersebut.

### Trait `Iterator` dan Method `next`

Semua iterator mengimplementasikan sebuah trait bernama `Iterator` yang
didefinisikan di pustaka standar. Definisi trait tersebut terlihat seperti ini:

```rust
pub trait Iterator {
    type Item;

    fn next(&mut self) -> Option<Self::Item>;

    // methods with default implementations elided
}
```

Perhatikan bahwa definisi ini menggunakan beberapa sintaks baru: `type Item`
dan `Self::Item`, yang mendefinisikan *tipe terkait* (*associated type*) dengan
trait ini. Kita akan membahas tipe terkait secara mendalam di Bab 19. Untuk
saat ini, yang perlu Anda ketahui hanyalah kode ini menyatakan bahwa
mengimplementasikan trait `Iterator` mengharuskan Anda juga mendefinisikan tipe
`Item`, dan tipe `Item` ini digunakan dalam tipe kembalian method `next`. Dengan
kata lain, tipe `Item` akan menjadi tipe yang dikembalikan dari iterator.

Trait `Iterator` hanya mengharuskan pengimplementasi untuk mendefinisikan satu
method: method `next`, yang mengembalikan satu item dari iterator dalam satu
waktu yang dibungkus dalam `Some` dan, ketika iterasi selesai, mengembalikan
`None`.

Kita dapat memanggil method `next` pada iterator secara langsung; Daftar 13-12
mendemonstrasikan nilai apa yang dikembalikan dari pemanggilan berulang ke
`next` pada iterator yang dibuat dari vector.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-12/src/lib.rs:here}}
```

<span class="caption">Daftar 13-12: Memanggil method `next` pada sebuah
iterator</span>

Perhatikan bahwa kita perlu membuat `v1_iter` dapat diubah (*mutable*):
memanggil method `next` pada sebuah iterator mengubah status internal yang
digunakan iterator untuk melacak posisinya dalam urutan. Dengan kata lain, kode
ini _mengonsumsi_, atau menghabiskan, iterator tersebut. Setiap pemanggilan ke
`next` menghabiskan satu item dari iterator. Kita tidak perlu membuat `v1_iter`
dapat diubah saat menggunakan loop `for` karena loop tersebut mengambil
ownership atas `v1_iter` dan membuatnya dapat diubah di balik layar.

Perhatikan juga bahwa nilai yang kita dapatkan dari pemanggilan ke `next` adalah
reference yang tidak dapat diubah (_immutable reference_) ke nilai-nilai dalam
vector. Method `iter` menghasilkan iterator atas reference yang tidak dapat
diubah. Jika kita ingin membuat iterator yang mengambil ownership atas `v1` dan
mengembalikan nilai yang dimiliki (*owned values*), kita dapat memanggil
`into_iter` alih-alih `iter`. Demikian pula, jika kita ingin melakukan iterasi
atas reference yang dapat diubah (_mutable references_), kita dapat memanggil
`iter_mut` alih-alih `iter`.

### Method yang Mengonsumsi Iterator

Trait `Iterator` memiliki sejumlah method berbeda dengan implementasi default
yang disediakan oleh pustaka standar; Anda dapat mencari tahu tentang
method-method ini dengan melihat dokumentasi API pustaka standar untuk trait
`Iterator`. Beberapa dari method ini memanggil method `next` dalam definisinya,
itulah sebabnya Anda diharuskan mengimplementasikan method `next` saat
mengimplementasikan trait `Iterator`.

Method yang memanggil `next` disebut _consuming adaptor_ (*adaptor pengonsumsi*),
karena memanggilnya akan menghabiskan iterator tersebut. Salah satu contohnya
adalah method `sum`, yang mengambil ownership atas iterator dan melakukan
iterasi melalui item-item dengan memanggil `next` berulang kali, sehingga
mengonsumsi iterator. Saat melakukan iterasi, method ini menambahkan setiap
item ke total berjalan dan mengembalikan totalnya ketika iterasi selesai.
Daftar 13-13 memiliki tes yang mengilustrasikan penggunaan method `sum`:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-13/src/lib.rs:here}}
```

<span class="caption">Daftar 13-13: Memanggil method `sum` untuk mendapatkan
total dari semua item dalam iterator</span>

Kita tidak diizinkan menggunakan `v1_iter` setelah pemanggilan ke `sum` karena
`sum` mengambil ownership atas iterator yang kita panggil dengannya.

### Method yang Menghasilkan Iterator Lain

_Iterator adaptor_ adalah method yang didefinisikan pada trait `Iterator` yang
tidak mengonsumsi iterator. Sebaliknya, method ini menghasilkan iterator yang
berbeda dengan mengubah beberapa aspek dari iterator asli.

Daftar 13-14 menunjukkan contoh pemanggilan method iterator adaptor `map`, yang
menerima sebuah closure untuk dipanggil pada setiap item saat item-item
tersebut diiterasi. Method `map` mengembalikan iterator baru yang menghasilkan
item-item yang telah dimodifikasi. Closure di sini membuat iterator baru di mana
setiap item dari vector akan ditambah 1:

<span class="filename">Nama file: src/main.rs</span>

```rust,not_desired_behavior
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-14/src/main.rs:here}}
```

<span class="caption">Daftar 13-14: Memanggil iterator adaptor `map` untuk
membuat iterator baru</span>

Namun, kode ini menghasilkan peringatan:

```console
{{#include ../../listings/ch13-functional-features/listing-13-14/output.txt}}
```

Kode pada Daftar 13-14 tidak melakukan apa pun; closure yang telah kita tentukan
tidak pernah dipanggil. Peringatan tersebut mengingatkan kita alasannya:
iterator adaptor bersifat malas, dan kita perlu mengonsumsi iteratornya di
sini.

Untuk memperbaiki peringatan ini dan mengonsumsi iterator, kita akan menggunakan
method `collect`, yang telah kita gunakan di Bab 12 dengan `env::args` pada
Daftar 12-1. Method ini mengonsumsi iterator dan mengumpulkan nilai-nilai yang
dihasilkan ke dalam tipe data koleksi.

Pada Daftar 13-15, kita mengumpulkan hasil iterasi atas iterator yang
dikembalikan dari pemanggilan ke `map` ke dalam sebuah vector. Vector ini pada
akhirnya akan berisi setiap item dari vector asli yang sudah ditambah 1.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-15/src/main.rs:here}}
```

<span class="caption">Daftar 13-15: Memanggil method `map` untuk membuat
iterator baru dan kemudian memanggil method `collect` untuk mengonsumsi
iterator baru tersebut dan membuat vector</span>

Karena `map` menerima closure, kita dapat menentukan operasi apa pun yang ingin
kita lakukan pada setiap item. Ini adalah contoh bagus tentang bagaimana
closure memungkinkan Anda menyesuaikan beberapa perilaku sambil menggunakan
kembali perilaku iterasi yang disediakan oleh trait `Iterator`.

Anda dapat merangkai (*chain*) beberapa pemanggilan ke iterator adaptor untuk
melakukan tindakan yang kompleks dengan cara yang mudah dibaca. Namun karena
semua iterator bersifat malas, Anda harus memanggil salah satu method consuming
adaptor untuk mendapatkan hasil dari pemanggilan iterator adaptor.

### Menggunakan Closure yang Menangkap Lingkungannya

Banyak iterator adaptor menerima closure sebagai argumen, dan biasanya closure
yang akan kita tentukan sebagai argumen untuk iterator adaptor adalah closure
yang menangkap lingkungannya.

Untuk contoh ini, kita akan menggunakan method `filter` yang menerima sebuah
closure. Closure tersebut menerima item dari iterator dan mengembalikan `bool`.
Jika closure mengembalikan `true`, nilai tersebut akan disertakan dalam iterasi
yang dihasilkan oleh `filter`. Jika closure mengembalikan `false`, nilai
tersebut tidak akan disertakan.

Pada Daftar 13-16, kita menggunakan `filter` dengan closure yang menangkap
variabel `shoe_size` dari lingkungannya untuk melakukan iterasi atas koleksi
instans struct `Shoe`. Ini hanya akan mengembalikan sepatu dengan ukuran yang
ditentukan.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-16/src/lib.rs}}
```

<span class="caption">Daftar 13-16: Menggunakan method `filter` dengan closure
yang menangkap `shoe_size`</span>

Fungsi `shoes_in_size` mengambil ownership atas sebuah vector sepatu dan ukuran
sepatu sebagai parameter. Fungsi ini mengembalikan vector yang hanya berisi
sepatu dengan ukuran yang ditentukan.

Di dalam isi `shoes_in_size`, kita memanggil `into_iter` untuk membuat iterator
yang mengambil ownership atas vector tersebut. Kemudian kita memanggil
`filter` untuk mengadaptasi iterator tersebut menjadi iterator baru yang hanya
berisi elemen-elemen yang membuat closure mengembalikan `true`.

Closure menangkap parameter `shoe_size` dari lingkungan dan membandingkan
nilainya dengan ukuran setiap sepatu, hanya menyimpan sepatu dengan ukuran yang
ditentukan. Terakhir, memanggil `collect` mengumpulkan nilai-nilai yang
dikembalikan oleh iterator yang telah diadaptasi ke dalam vector yang
dikembalikan oleh fungsi.

Tes menunjukkan bahwa ketika kita memanggil `shoes_in_size`, kita hanya
mendapatkan kembali sepatu yang memiliki ukuran yang sama dengan nilai yang
kita tentukan.
