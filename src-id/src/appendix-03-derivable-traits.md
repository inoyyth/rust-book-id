## Lampiran C: Derivable Trait

Di berbagai bagian buku ini, kita telah membahas atribut `derive`, yang dapat
Anda terapkan pada definisi struct atau enum. Atribut `derive` menghasilkan kode
yang akan mengimplementasikan trait dengan implementasi default-nya sendiri pada
tipe yang telah Anda beri anotasi dengan sintaks `derive`.

Dalam lampiran ini, kami menyediakan referensi dari semua trait di pustaka
standar yang dapat Anda gunakan dengan `derive`. Setiap bagian membahas:

* Operator dan method apa yang akan diaktifkan oleh penurunan (*deriving*) trait ini
* Apa yang dilakukan oleh implementasi trait yang disediakan oleh `derive`
* Apa makna mengimplementasikan trait tersebut bagi tipe
* Kondisi ketika Anda diizinkan atau tidak diizinkan mengimplementasikan trait tersebut
* Contoh operasi yang memerlukan trait tersebut

Jika Anda menginginkan perilaku yang berbeda dari yang disediakan oleh atribut
`derive`, lihat [dokumentasi pustaka standar](../std/index.html)<!-- ignore -->
untuk masing-masing trait guna mengetahui detail cara mengimplementasikannya
secara manual.

Trait-trait yang tercantum di sini adalah satu-satunya yang didefinisikan oleh
pustaka standar yang dapat diimplementasikan pada tipe Anda menggunakan
`derive`. Trait lain yang didefinisikan di pustaka standar tidak memiliki
perilaku default yang masuk akal, sehingga terserah Anda untuk
mengimplementasikannya dengan cara yang masuk akal bagi tujuan yang ingin Anda
capai.

Contoh trait yang tidak dapat di-derive adalah `Display`, yang menangani
pemformatan untuk pengguna akhir. Anda harus selalu mempertimbangkan cara yang
tepat untuk menampilkan suatu tipe kepada pengguna akhir. Bagian mana dari tipe
yang boleh dilihat pengguna akhir? Bagian mana yang menurut mereka relevan?
Format data mana yang paling relevan bagi mereka? Kompiler Rust tidak memiliki
wawasan ini, sehingga tidak dapat menyediakan perilaku default yang sesuai untuk
Anda.

Daftar derivable trait yang disediakan dalam lampiran ini tidak bersifat
menyeluruh: pustaka-pustaka dapat mengimplementasikan `derive` untuk trait mereka
sendiri, menjadikan daftar trait yang dapat Anda gunakan dengan `derive`
benar-benar terbuka. Mengimplementasikan `derive` melibatkan penggunaan makro
prosedural (*procedural macro*), yang dibahas di bagian
[“Makro”][macros]<!-- ignore --> pada Bab 19.

### `Debug` untuk Output Pemrogram

Trait `Debug` mengaktifkan pemformatan debug dalam string format, yang Anda
tandai dengan menambahkan `:?` di dalam placeholder `{}`.

Trait `Debug` memungkinkan Anda mencetak instans dari suatu tipe untuk tujuan
debugging, sehingga Anda dan pemrogram lain yang menggunakan tipe Anda dapat
memeriksa suatu instans pada titik tertentu dalam eksekusi program.

Trait `Debug` diperlukan, misalnya, dalam penggunaan makro `assert_eq!`. Makro
ini mencetak nilai instans yang diberikan sebagai argumen jika asersi kesetaraan
gagal sehingga pemrogram dapat melihat mengapa kedua instans tersebut tidak
sama.

### `PartialEq` dan `Eq` untuk Perbandingan Kesetaraan

Trait `PartialEq` memungkinkan Anda membandingkan instans dari suatu tipe untuk
memeriksa kesetaraan dan mengaktifkan penggunaan operator `==` dan `!=`.

Melakukan derive `PartialEq` akan mengimplementasikan method `eq`. Ketika
`PartialEq` di-derive pada struct, dua instans dianggap sama hanya jika *semua*
field sama, dan instans dianggap tidak sama jika ada field yang tidak sama.
Ketika di-derive pada enum, setiap varian sama dengan dirinya sendiri dan tidak
sama dengan varian lainnya.

Trait `PartialEq` diperlukan, misalnya, dalam penggunaan makro `assert_eq!`,
yang harus dapat membandingkan dua instans dari suatu tipe untuk kesetaraan.

Trait `Eq` tidak memiliki method. Tujuannya adalah untuk menandakan bahwa untuk
setiap nilai dari tipe yang diberi anotasi, nilai tersebut sama dengan dirinya
sendiri. Trait `Eq` hanya dapat diterapkan pada tipe yang juga
mengimplementasikan `PartialEq`, meskipun tidak semua tipe yang
mengimplementasikan `PartialEq` dapat mengimplementasikan `Eq`. Salah satu
contohnya adalah tipe bilangan floating point: implementasi bilangan floating
point menyatakan bahwa dua instans dari nilai bukan-angka (`NaN`) tidak sama
satu sama lain.

Contoh saat `Eq` diperlukan adalah untuk kunci (*key*) dalam `HashMap<K, V>`
agar `HashMap<K, V>` dapat mengetahui apakah dua kunci sama.

### `PartialOrd` dan `Ord` untuk Perbandingan Pengurutan

Trait `PartialOrd` memungkinkan Anda membandingkan instans dari suatu tipe
untuk tujuan pengurutan. Tipe yang mengimplementasikan `PartialOrd` dapat
digunakan dengan operator `<`, `>`, `<=`, dan `>=`. Anda hanya dapat menerapkan
trait `PartialOrd` pada tipe yang juga mengimplementasikan `PartialEq`.

Melakukan derive `PartialOrd` akan mengimplementasikan method `partial_cmp`,
yang mengembalikan `Option<Ordering>` yang akan bernilai `None` ketika nilai
yang diberikan tidak menghasilkan suatu urutan. Contoh nilai yang tidak
menghasilkan urutan, meskipun sebagian besar nilai dari tipe tersebut dapat
dibandingkan, adalah nilai floating point bukan-angka (`NaN`). Memanggil
`partial_cmp` dengan bilangan floating point apa pun dan nilai floating point
`NaN` akan mengembalikan `None`.

Ketika di-derive pada struct, `PartialOrd` membandingkan dua instans dengan
membandingkan nilai pada setiap field sesuai urutan kemunculan field dalam
definisi struct. Ketika di-derive pada enum, varian enum yang dideklarasikan
lebih awal dalam definisi enum dianggap lebih kecil daripada varian yang
tercantum kemudian.

Trait `PartialOrd` diperlukan, misalnya, untuk method `gen_range` dari crate
`rand` yang menghasilkan nilai acak dalam rentang yang ditentukan oleh ekspresi
rentang.

Trait `Ord` memungkinkan Anda mengetahui bahwa untuk sembarang dua nilai dari
tipe yang diberi anotasi, urutan yang valid akan selalu ada. Trait `Ord`
mengimplementasikan method `cmp`, yang mengembalikan `Ordering` alih-alih
`Option<Ordering>` karena urutan yang valid akan selalu dimungkinkan. Anda hanya
dapat menerapkan trait `Ord` pada tipe yang juga mengimplementasikan `PartialOrd`
dan `Eq` (dan `Eq` memerlukan `PartialEq`). Ketika di-derive pada struct dan
enum, `cmp` berperilaku sama seperti implementasi turunan untuk `partial_cmp`
pada `PartialOrd`.

Contoh saat `Ord` diperlukan adalah ketika menyimpan nilai dalam `BTreeSet<T>`,
sebuah struktur data yang menyimpan data berdasarkan urutan sortir dari
nilai-nilai tersebut.

### `Clone` dan `Copy` untuk Menggandakan Nilai

Trait `Clone` memungkinkan Anda membuat salinan dalam (*deep copy*) dari suatu
nilai secara eksplisit, dan proses duplikasi tersebut mungkin melibatkan
menjalankan kode sembarang dan menyalin data di heap. Lihat bagian [“Cara
Variabel dan Data Berinteraksi:
Clone”][ways-variables-and-data-interact-clone]<!-- ignore --> di Bab 4 untuk
informasi selengkapnya tentang `Clone`.

Melakukan derive `Clone` akan mengimplementasikan method `clone`, yang ketika
diimplementasikan untuk keseluruhan tipe, memanggil `clone` pada setiap bagian
dari tipe tersebut. Ini berarti semua field atau nilai dalam tipe harus juga
mengimplementasikan `Clone` agar dapat men-derive `Clone`.

Contoh saat `Clone` diperlukan adalah ketika memanggil method `to_vec` pada
sebuah slice. Slice tersebut tidak memiliki (*own*) instans tipe yang
dikandungnya, tetapi vector yang dikembalikan dari `to_vec` perlu memiliki
instansnya sendiri, sehingga `to_vec` memanggil `clone` pada setiap item. Oleh
karena itu, tipe yang disimpan dalam slice harus mengimplementasikan `Clone`.

Trait `Copy` memungkinkan Anda menggandakan nilai hanya dengan menyalin bit yang
tersimpan di stack; tidak ada kode sembarang yang diperlukan. Lihat bagian
[“Data Hanya-Stack: Copy”][stack-only-data-copy]<!-- ignore --> di Bab 4 untuk
informasi selengkapnya tentang `Copy`.

Trait `Copy` tidak mendefinisikan method apa pun guna mencegah pemrogram
meng-overload method tersebut dan melanggar asumsi bahwa tidak ada kode
sembarang yang dijalankan. Dengan begitu, semua pemrogram dapat berasumsi bahwa
menyalin suatu nilai akan berlangsung sangat cepat.

Anda dapat men-derive `Copy` pada tipe apa pun yang semua bagiannya
mengimplementasikan `Copy`. Tipe yang mengimplementasikan `Copy` juga harus
mengimplementasikan `Clone`, karena tipe yang mengimplementasikan `Copy`
memiliki implementasi `Clone` yang trivial yang melakukan tugas yang sama
seperti `Copy`.

Trait `Copy` jarang diperlukan; tipe yang mengimplementasikan `Copy` memiliki
optimasi yang tersedia, artinya Anda tidak perlu memanggil `clone`, sehingga
membuat kode lebih ringkas.

Segala hal yang mungkin dilakukan dengan `Copy` juga dapat Anda capai dengan
`Clone`, tetapi kodenya mungkin lebih lambat atau harus menggunakan `clone` di
beberapa tempat.

### `Hash` untuk Memetakan Nilai ke Nilai Berukuran Tetap

Trait `Hash` memungkinkan Anda mengambil instans dari suatu tipe berukuran
sembarang dan memetakan instans tersebut ke nilai berukuran tetap menggunakan
fungsi hash. Melakukan derive `Hash` akan mengimplementasikan method `hash`.
Implementasi turunan dari method `hash` menggabungkan hasil pemanggilan `hash`
pada setiap bagian tipe, yang berarti semua field atau nilai juga harus
mengimplementasikan `Hash` untuk men-derive `Hash`.

Contoh saat `Hash` diperlukan adalah dalam menyimpan kunci di `HashMap<K, V>`
untuk menyimpan data secara efisien.

### `Default` untuk Nilai Default

Trait `Default` memungkinkan Anda membuat nilai default untuk suatu tipe.
Melakukan derive `Default` akan mengimplementasikan fungsi `default`.
Implementasi turunan dari fungsi `default` memanggil fungsi `default` pada
setiap bagian tipe, yang berarti semua field atau nilai dalam tipe tersebut juga
harus mengimplementasikan `Default` untuk men-derive `Default`.

Fungsi `Default::default` umumnya digunakan bersama dengan sintaks pembaruan
struct yang dibahas di bagian [“Membuat Instans dari Instans Lain dengan Sintaks
Pembaruan
Struct”][creating-instances-from-other-instances-with-struct-update-syntax]<!-- ignore -->
pada Bab 5. Anda dapat menyesuaikan beberapa field dari sebuah struct lalu
mengatur dan menggunakan nilai default untuk sisa field lainnya dengan
menggunakan `..Default::default()`.

Trait `Default` diperlukan saat Anda menggunakan method `unwrap_or_default` pada
instans `Option<T>`, misalnya. Jika `Option<T>` bernilai `None`, method
`unwrap_or_default` akan mengembalikan hasil dari `Default::default` untuk tipe
`T` yang disimpan dalam `Option<T>`.

[creating-instances-from-other-instances-with-struct-update-syntax]:
ch05-01-defining-structs.html#membuat-instance-dari-instance-lain-dengan-sintaks-struct-update
[stack-only-data-copy]:
ch04-01-what-is-ownership.html#data-khusus-stack-copy
[ways-variables-and-data-interact-clone]:
ch04-01-what-is-ownership.html#ways-variables-and-data-interact-clone
[macros]: ch19-06-macros.html#makro
