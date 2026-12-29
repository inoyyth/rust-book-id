## Meningkatkan Proyek I/O Kami

Dengan pengetahuan baru tentang iterator ini, kita dapat meningkatkan proyek
I/O di Bab 12 dengan menggunakan iterator untuk membuat beberapa bagian kode
menjadi lebih jelas dan ringkas. Mari kita lihat bagaimana iterator dapat
meningkatkan implementasi fungsi `Config::build` dan fungsi `search`.

### Menghapus `clone` Menggunakan Iterator

Pada Daftar 12-6, kita menambahkan kode yang mengambil sebuah slice berisi nilai
`String` dan membuat instans struct `Config` dengan mengindeks ke dalam slice
dan mengkloning nilai-nilainya, sehingga struct `Config` dapat memiliki nilai
tersebut. Pada Daftar 13-17, kami telah mereproduksi implementasi fungsi
`Config::build` seperti pada Daftar 12-23:

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch13-functional-features/listing-12-23-reproduced/src/lib.rs:ch13}}
```

<span class="caption">Daftar 13-17: Reproduksi fungsi `Config::build` dari
Daftar 12-23</span>

Saat itu, kami mengatakan agar tidak khawatir tentang pemanggilan `clone` yang
tidak efisien karena kita akan menghapusnya di masa mendatang. Nah, sekaranglah
waktunya!

Kita membutuhkan `clone` di sini karena kita memiliki slice dengan elemen
`String` di dalam parameter `args`, tetapi fungsi `build` tidak memiliki
ownership atas `args`. Untuk mengembalikan ownership dari sebuah instans
`Config`, kita harus mengkloning nilai-nilai dari field `query` dan `file_path`
pada `Config` sehingga instans `Config` dapat memiliki nilai-nilainya sendiri.

Dengan pengetahuan baru kita tentang iterator, kita dapat mengubah fungsi
`build` untuk mengambil ownership atas sebuah iterator sebagai argumennya
alih-alih meminjam sebuah slice. Kita akan menggunakan fungsionalitas iterator
sebagai ganti kode yang memeriksa panjang slice dan mengindeks ke lokasi
tertentu. Ini akan memperjelas apa yang dilakukan oleh fungsi `Config::build`
karena iterator tersebut yang akan mengakses nilai-nilainya.

Setelah `Config::build` mengambil ownership atas iterator dan berhenti
menggunakan operasi pengindeksan yang meminjam, kita dapat memindahkan nilai
`String` dari iterator ke dalam `Config` alih-alih memanggil `clone` dan
membuat alokasi baru.

#### Menggunakan Iterator yang Dikembalikan Secara Langsung

Bukalah file _src/main.rs_ proyek I/O Anda, yang seharusnya terlihat seperti
ini:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch13-functional-features/listing-12-24-reproduced/src/main.rs:ch13}}
```

Pertama-tama, kita akan mengubah bagian awal fungsi `main` yang ada pada Daftar
12-24 menjadi kode di Daftar 13-18, yang kali ini menggunakan iterator. Kode ini
tidak akan bisa dikompilasi sebelum kita memperbarui `Config::build` juga.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-18/src/main.rs:here}}
```

<span class="caption">Daftar 13-18: Meneruskan nilai kembalian `env::args` ke
`Config::build`</span>

Fungsi `env::args` mengembalikan sebuah iterator! Alih-alih mengumpulkan nilai
iterator ke dalam vector dan kemudian meneruskan slice ke `Config::build`,
sekarang kita meneruskan ownership atas iterator yang dikembalikan dari
`env::args` secara langsung ke `Config::build`.

Berikutnya, kita perlu memperbarui definisi `Config::build`. Di file
_src/lib.rs_ proyek I/O Anda, mari kita ubah signature dari `Config::build`
agar terlihat seperti Daftar 13-19. Ini masih belum bisa dikompilasi karena
kita perlu memperbarui isi fungsinya.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-19/src/lib.rs:here}}
```

<span class="caption">Daftar 13-19: Memperbarui signature `Config::build` agar
mengharapkan sebuah iterator</span>

Dokumentasi pustaka standar untuk fungsi `env::args` menunjukkan bahwa tipe
iterator yang dikembalikannya adalah `std::env::Args`, dan tipe tersebut
mengimplementasikan trait `Iterator` serta mengembalikan nilai `String`.

Kita telah memperbarui signature fungsi `Config::build` sehingga parameter
`args` memiliki tipe generik dengan batas trait `impl Iterator<Item = String>`
alih-alih `&[String]`. Penggunaan sintaks `impl Trait` yang telah kita bahas di
bagian [“Trait sebagai Parameter”][impl-trait]<!-- ignore --> pada Bab 10 ini
berarti bahwa `args` dapat berupa tipe apa pun yang mengimplementasikan tipe
`Iterator` dan mengembalikan item `String`.

Karena kita mengambil ownership atas `args` dan kita akan mengubah (`mutate`)
`args` dengan melakukan iterasi di atasnya, kita dapat menambahkan kata kunci
`mut` ke dalam spesifikasi parameter `args` agar dapat diubah (*mutable*).

#### Menggunakan Method Trait `Iterator` Alih-alih Pengindeksan

Berikutnya, kita akan memperbaiki isi `Config::build`. Karena `args`
mengimplementasikan trait `Iterator`, kita tahu bahwa kita dapat memanggil
method `next` padanya! Daftar 13-20 memperbarui kode dari Daftar 12-23 untuk
menggunakan method `next`:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-20/src/lib.rs:here}}
```

<span class="caption">Daftar 13-20: Mengubah isi `Config::build` untuk
menggunakan method iterator</span>

Ingat bahwa nilai pertama dalam nilai kembalian `env::args` adalah nama
programnya. Kita ingin mengabaikan nilai tersebut dan beralih ke nilai
berikutnya, jadi pertama kita memanggil `next` dan tidak melakukan apa pun
dengan nilai kembaliannya. Kedua, kita memanggil `next` untuk mendapatkan nilai
yang ingin kita masukkan ke dalam field `query` milik `Config`. Jika `next`
mengembalikan `Some`, kita menggunakan `match` untuk mengekstrak nilainya. Jika
mengembalikan `None`, itu berarti tidak cukup argumen yang diberikan dan kita
kembali lebih awal (*return early*) dengan nilai `Err`. Kita melakukan hal yang
sama untuk nilai `file_path`.

### Membuat Kode Lebih Jelas dengan Iterator Adaptor

Kita juga dapat memanfaatkan iterator di dalam fungsi `search` pada proyek I/O
kita, yang direproduksi di sini pada Daftar 13-21 sebagaimana adanya di Daftar
12-19:

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-19/src/lib.rs:ch13}}
```

<span class="caption">Daftar 13-21: Implementasi fungsi `search` dari Daftar
12-19</span>

Kita dapat menulis kode ini dengan cara yang lebih ringkas menggunakan method
iterator adaptor. Melakukannya juga memungkinkan kita menghindari keberadaan
vector perantara `results` yang dapat diubah (*mutable*). Gaya pemrograman
fungsional lebih suka meminimalkan jumlah status yang dapat diubah (*mutable
state*) agar kode lebih jelas. Menghapus status yang dapat diubah dapat
memungkinkan peningkatan di masa mendatang agar pencarian terjadi secara
paralel, karena kita tidak perlu mengelola akses bersamaan (*concurrent access*)
ke vector `results`. Daftar 13-22 menunjukkan perubahan ini:

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-22/src/lib.rs:here}}
```

<span class="caption">Daftar 13-22: Menggunakan method iterator adaptor dalam
implementasi fungsi `search`</span>

Ingat bahwa tujuan fungsi `search` adalah mengembalikan semua baris dalam
`contents` yang berisi `query`. Mirip dengan contoh `filter` pada Daftar 13-16,
kode ini menggunakan adaptor `filter` untuk hanya menyimpan baris-baris yang
membuat `line.contains(query)` mengembalikan `true`. Kita kemudian mengumpulkan
baris-baris yang cocok ke dalam vector lain dengan `collect`. Jauh lebih
sederhana! Jangan ragu untuk membuat perubahan yang sama guna menggunakan
method iterator pada fungsi `search_case_insensitive` juga.

### Memilih Antara Loop atau Iterator

Pertanyaan logis berikutnya adalah gaya mana yang harus Anda pilih dalam kode
Anda sendiri dan mengapa: implementasi asli di Daftar 13-21 atau versi yang
menggunakan iterator di Daftar 13-22. Sebagian besar pemrogram Rust lebih
memilih menggunakan gaya iterator. Awalnya memang sedikit lebih sulit untuk
dikuasai, tetapi begitu Anda memahami berbagai iterator adaptor dan apa yang
mereka lakukan, iterator bisa lebih mudah dipahami. Alih-alih berkutat dengan
berbagai detail perulangan dan pembuatan vector baru, kode berfokus pada tujuan
tingkat tinggi dari loop tersebut. Hal ini mengabstraksi beberapa kode umum
sehingga lebih mudah melihat konsep-konsep yang unik untuk kode ini, seperti
kondisi penyaringan (*filtering condition*) yang harus dilewati setiap elemen
dalam iterator.

Namun, apakah kedua implementasi tersebut benar-benar setara? Asumsi
intuitifnya mungkin adalah bahwa loop tingkat rendah akan lebih cepat. Mari
kita bahas tentang performa.

[impl-trait]: ch10-02-traits.html#trait-sebagai-parameter
