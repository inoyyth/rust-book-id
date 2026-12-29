## Karakteristik Bahasa Berorientasi Objek

Tidak ada konsensus dalam komunitas pemrograman tentang fitur apa yang harus
dimiliki suatu bahasa agar dianggap berorientasi objek. Rust dipengaruhi oleh
banyak paradigma pemrograman, termasuk OOP; misalnya, kita telah menjelajahi
fitur-fitur yang berasal dari pemrograman fungsional di Bab 13. Bisa dikatakan,
bahasa OOP berbagi karakteristik umum tertentu, yaitu objek, enkapsulasi, dan
pewarisan (*inheritance*). Mari kita lihat apa arti dari masing-masing
karakteristik tersebut dan apakah Rust mendukungnya.

### Objek Berisi Data dan Perilaku

Buku _Design Patterns: Elements of Reusable Object-Oriented Software_ oleh Erich
Gamma, Richard Helm, Ralph Johnson, dan John Vlissides (Addison-Wesley
Professional, 1994), yang dikenal luas sebagai buku _The Gang of Four_, adalah
katalog pola desain berorientasi objek. Buku tersebut mendefinisikan OOP dengan
cara ini:

> Program berorientasi objek tersusun dari objek-objek. Sebuah _objek_ mengemas
> data sekaligus prosedur yang beroperasi pada data tersebut. Prosedur-prosedur
> itu biasanya disebut _method_ atau _operasi_.

Menggunakan definisi ini, Rust bersifat berorientasi objek: struct dan enum
memiliki data, dan blok `impl` menyediakan method pada struct dan enum.
Meskipun struct dan enum dengan method tidak _disebut_ objek, keduanya
menyediakan fungsionalitas yang sama, menurut definisi objek dari Gang of
Four.

### Enkapsulasi yang Menyembunyikan Detail Implementasi

Aspek lain yang umumnya dikaitkan dengan OOP adalah gagasan _enkapsulasi_, yang
berarti bahwa detail implementasi suatu objek tidak dapat diakses oleh kode
yang menggunakan objek tersebut. Oleh karena itu, satu-satunya cara untuk
berinteraksi dengan suatu objek adalah melalui API publiknya; kode yang
menggunakan objek seharusnya tidak dapat menjangkau bagian dalam objek dan
mengubah data atau perilaku secara langsung. Hal ini memungkinkan pemrogram
untuk mengubah dan memfaktorkan ulang bagian dalam objek tanpa perlu mengubah
kode yang menggunakan objek tersebut.

Kita telah membahas cara mengontrol enkapsulasi di Bab 7: kita dapat
menggunakan kata kunci `pub` untuk memutuskan modul, tipe, fungsi, dan method
mana dalam kode kita yang harus bersifat publik, dan secara default semua hal
lainnya bersifat privat. Sebagai contoh, kita dapat mendefinisikan struct
`AveragedCollection` yang memiliki field berisi sebuah vector nilai `i32`.
Struct ini juga dapat memiliki field yang berisi rata-rata dari nilai-nilai di
dalam vector tersebut, artinya rata-rata tidak harus dihitung setiap kali
seseorang membutuhkannya. Dengan kata lain, `AveragedCollection` akan
menyinggahkan (*cache*) rata-rata yang telah dihitung untuk kita. Daftar 17-1
memiliki definisi dari struct `AveragedCollection`:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch17-oop/listing-17-01/src/lib.rs}}
```

<span class="caption">Daftar 17-1: Struct `AveragedCollection` yang mengelola
daftar bilangan bulat dan rata-rata dari item-item dalam koleksi tersebut</span>

Struct tersebut ditandai `pub` agar kode lain dapat menggunakannya, tetapi
field-field di dalam struct tetap bersifat privat. Hal ini penting dalam kasus
ini karena kita ingin memastikan bahwa setiap kali sebuah nilai ditambahkan atau
dihapus dari daftar, rata-ratanya juga diperbarui. Kita melakukan ini dengan
mengimplementasikan method `add`, `remove`, dan `average` pada struct tersebut,
seperti yang ditunjukkan pada Daftar 17-2:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch17-oop/listing-17-02/src/lib.rs:here}}
```

<span class="caption">Daftar 17-2: Implementasi method publik `add`, `remove`,
dan `average` pada `AveragedCollection`</span>

Method publik `add`, `remove`, dan `average` adalah satu-satunya cara untuk
mengakses atau memodifikasi data dalam sebuah instans `AveragedCollection`.
Ketika sebuah item ditambahkan ke `list` menggunakan method `add` atau dihapus
menggunakan method `remove`, implementasi masing-masing memanggil method privat
`update_average` yang menangani pembaruan field `average` juga.

Kita membiarkan field `list` dan `average` bersifat privat agar tidak ada cara
bagi kode eksternal untuk menambahkan atau menghapus item ke atau dari field
`list` secara langsung; jika tidak, field `average` bisa menjadi tidak sinkron
ketika `list` berubah. Method `average` mengembalikan nilai pada field
`average`, yang memungkinkan kode eksternal membaca `average` tetapi tidak
memodifikasinya.

Karena kita telah mengenkapsulasi detail implementasi struct
`AveragedCollection`, kita dapat dengan mudah mengubah beberapa aspek, seperti
struktur datanya, di masa mendatang. Misalnya, kita bisa menggunakan
`HashSet<i32>` alih-alih `Vec<i32>` untuk field `list`. Selama signature dari
method publik `add`, `remove`, dan `average` tetap sama, kode yang menggunakan
`AveragedCollection` tidak perlu diubah. Jika kita membuat `list` bersifat
publik, hal ini belum tentu berlaku: `HashSet<i32>` dan `Vec<i32>` memiliki
method yang berbeda untuk menambahkan dan menghapus item, sehingga kode
eksternal kemungkinan harus berubah jika memodifikasi `list` secara langsung.

Jika enkapsulasi merupakan aspek wajib agar suatu bahasa dianggap berorientasi
objek, maka Rust memenuhi persyaratan tersebut. Opsi untuk menggunakan `pub`
atau tidak untuk bagian kode yang berbeda memungkinkan enkapsulasi detail
implementasi.

### Pewarisan sebagai Sistem Tipe dan sebagai Berbagi Kode

_Pewarisan_ (*inheritance*) adalah mekanisme di mana suatu objek dapat mewarisi
elemen-elemen dari definisi objek lain, sehingga memperoleh data dan perilaku
objek induk tanpa Anda harus mendefinisikannya lagi.

Jika suatu bahasa harus memiliki pewarisan untuk menjadi bahasa berorientasi
objek, maka Rust bukan salah satunya. Tidak ada cara untuk mendefinisikan
struct yang mewarisi field dan implementasi method struct induk tanpa
menggunakan makro.

Namun, jika Anda terbiasa memiliki pewarisan di kotak perkakas pemrograman
Anda, Anda dapat menggunakan solusi lain di Rust, bergantung pada alasan Anda
menggunakan pewarisan sejak awal.

Anda biasanya memilih pewarisan karena dua alasan utama. Pertama adalah untuk
penggunaan ulang kode: Anda dapat mengimplementasikan perilaku tertentu untuk
satu tipe, dan pewarisan memungkinkan Anda menggunakan ulang implementasi
tersebut untuk tipe yang berbeda. Anda dapat melakukan ini secara terbatas
dalam kode Rust menggunakan implementasi method trait default, yang Anda lihat
pada Daftar 10-14 saat kita menambahkan implementasi default dari method
`summarize` pada trait `Summary`. Tipe apa pun yang mengimplementasikan trait
`Summary` akan memiliki method `summarize` yang tersedia padanya tanpa kode
tambahan apa pun. Ini mirip dengan kelas induk yang memiliki implementasi suatu
method dan kelas anak yang mewarisinya juga memiliki implementasi method
tersebut. Kita juga dapat menimpa (*override*) implementasi default method
`summarize` saat kita mengimplementasikan trait `Summary`, yang mirip dengan
kelas anak yang menimpa implementasi method yang diwarisi dari kelas induk.

Alasan kedua untuk menggunakan pewarisan berkaitan dengan sistem tipe: untuk
memungkinkan tipe anak digunakan di tempat yang sama dengan tipe induk. Ini
juga disebut _polimorfisme_, yang berarti Anda dapat mengganti beberapa objek
satu sama lain pada waktu berjalan (*runtime*) jika objek-objek tersebut
berbagi karakteristik tertentu.

> ### Polimorfisme
>
> Bagi banyak orang, polimorfisme identik dengan pewarisan. Namun, sebenarnya
> ini adalah konsep yang lebih umum yang merujuk pada kode yang dapat bekerja
> dengan data dari berbagai tipe. Untuk pewarisan, tipe-tipe tersebut umumnya
> adalah subkelas.
>
> Rust justru menggunakan generik untuk mengabstraksi berbagai tipe yang
> mungkin ada dan trait bound untuk memaksakan batasan pada apa yang harus
> disediakan oleh tipe-tipe tersebut. Ini terkadang disebut _polimorfisme
> parametrik terbatas_ (*bounded parametric polymorphism*).

Pewarisan belakangan ini kurang disukai sebagai solusi desain pemrograman di
banyak bahasa pemrograman karena sering kali berisiko berbagi lebih banyak kode
daripada yang diperlukan. Subkelas tidak selalu seharusnya berbagi semua
karakteristik kelas induknya, tetapi akan melakukannya dengan pewarisan. Hal
ini dapat membuat desain program menjadi kurang fleksibel. Pewarisan juga
memunculkan kemungkinan memanggil method pada subkelas yang tidak masuk akal
atau menyebabkan kesalahan karena method tersebut tidak berlaku untuk subkelas.
Selain itu, beberapa bahasa hanya mengizinkan pewarisan tunggal (artinya
subkelas hanya dapat mewarisi dari satu kelas), yang semakin membatasi
fleksibilitas desain program.

Karena alasan-alasan ini, Rust mengambil pendekatan berbeda dengan menggunakan
objek trait alih-alih pewarisan. Mari kita lihat bagaimana objek trait
memungkinkan polimorfisme di Rust.
