## Tipe Lanjutan

Sistem tipe Rust memiliki beberapa fitur yang sejauh ini sudah pernah kita
sebutkan tetapi belum kita bahas. Kita akan mulai dengan membahas newtype secara
umum saat meneliti mengapa newtype berguna sebagai tipe. Lalu kita akan beralih
ke alias tipe (_type alias_), sebuah fitur yang mirip dengan newtype tetapi
dengan semantik yang sedikit berbeda. Kita juga akan membahas tipe `!` dan tipe
berukuran dinamis (_dynamically sized types_).

### Menggunakan Pola Newtype untuk Keamanan Tipe dan Abstraksi

> Catatan: Bagian ini mengasumsikan Anda sudah membaca bagian sebelumnya
> [“Menggunakan Pola Newtype untuk Mengimplementasikan Trait Eksternal pada Tipe
> Eksternal.”][using-the-newtype-pattern]<!-- ignore -->

Pola newtype juga berguna untuk tugas-tugas di luar yang telah kita bahas sejauh
ini, termasuk memastikan secara statis bahwa nilai-nilai tidak pernah tertukar
dan menunjukkan satuan dari suatu nilai. Anda telah melihat contoh penggunaan
newtype untuk menunjukkan satuan pada Daftar 19-15: ingat bahwa struct
`Millimeters` dan `Meters` membungkus nilai `u32` dalam sebuah newtype. Jika
kita menulis fungsi dengan parameter bertipe `Millimeters`, kita tidak dapat
mengompilasi program yang secara tidak sengaja mencoba memanggil fungsi tersebut
dengan nilai bertipe `Meters` atau `u32` biasa.

Kita juga dapat menggunakan pola newtype untuk mengabstraksikan beberapa detail
implementasi dari suatu tipe: tipe baru tersebut dapat mengekspos API publik
yang berbeda dari API tipe dalam yang bersifat privat.

Newtype juga dapat menyembunyikan implementasi internal. Misalnya, kita dapat
menyediakan tipe `People` untuk membungkus `HashMap<i32, String>` yang menyimpan
ID seseorang yang diasosiasikan dengan namanya. Kode yang menggunakan `People`
hanya akan berinteraksi dengan API publik yang kita sediakan, seperti method
untuk menambahkan string nama ke koleksi `People`; kode tersebut tidak perlu
tahu bahwa kita menetapkan ID `i32` ke nama-nama secara internal. Pola newtype
adalah cara yang ringan untuk mencapai enkapsulasi guna menyembunyikan detail
implementasi, yang telah kita bahas pada bagian [“Enkapsulasi yang
Menyembunyikan Detail
Implementasi”][encapsulation-that-hides-implementation-details]<!-- ignore -->
di Bab 17.

### Membuat Sinonim Tipe dengan Alias Tipe

Rust menyediakan kemampuan untuk mendeklarasikan _alias tipe_ (_type alias_)
untuk memberi nama lain pada tipe yang sudah ada. Untuk ini kita menggunakan
kata kunci `type`. Misalnya, kita dapat membuat alias `Kilometers` untuk `i32`
seperti ini:

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-04-kilometers-alias/src/main.rs:here}}
```

Sekarang, alias `Kilometers` adalah _sinonim_ untuk `i32`; tidak seperti tipe
`Millimeters` dan `Meters` yang kita buat pada Daftar 19-15, `Kilometers`
bukanlah tipe baru yang terpisah. Nilai yang memiliki tipe `Kilometers` akan
diperlakukan sama seperti nilai bertipe `i32`:

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-04-kilometers-alias/src/main.rs:there}}
```

Karena `Kilometers` dan `i32` adalah tipe yang sama, kita dapat menjumlahkan
nilai dari kedua tipe tersebut dan kita dapat meneruskan nilai `Kilometers` ke
fungsi yang menerima parameter `i32`. Namun, dengan menggunakan metode ini,
kita tidak mendapatkan manfaat pemeriksaan tipe yang kita dapatkan dari pola
newtype yang dibahas sebelumnya. Dengan kata lain, jika kita mencampuradukkan
nilai `Kilometers` dan `i32` di suatu tempat, kompiler tidak akan memberi kita
kesalahan.

Kasus penggunaan utama untuk sinonim tipe adalah mengurangi pengulangan.
Misalnya, kita mungkin memiliki tipe yang panjang seperti ini:

```rust,ignore
Box<dyn Fn() + Send + 'static>
```

Menulis tipe yang panjang ini dalam signature fungsi dan sebagai anotasi tipe
di seluruh kode bisa melelahkan dan rawan kesalahan. Bayangkan memiliki proyek
yang penuh dengan kode seperti pada Daftar 19-24.

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-24/src/main.rs:here}}
```

<span class="caption">Daftar 19-24: Menggunakan tipe yang panjang di banyak
tempat</span>

Alias tipe membuat kode ini lebih mudah dikelola dengan mengurangi pengulangan.
Pada Daftar 19-25, kita telah memperkenalkan alias bernama `Thunk` untuk tipe
yang panjang tersebut dan dapat mengganti semua penggunaan tipe tersebut dengan
alias `Thunk` yang lebih pendek.

```rust
{{#rustdoc_include ../../listings/ch19-advanced-features/listing-19-25/src/main.rs:here}}
```

<span class="caption">Daftar 19-25: Memperkenalkan alias tipe `Thunk` untuk
mengurangi pengulangan</span>

Kode ini jauh lebih mudah dibaca dan ditulis! Memilih nama yang bermakna untuk
alias tipe juga dapat membantu mengomunikasikan maksud Anda (_thunk_ adalah
istilah untuk kode yang akan dievaluasi di lain waktu, sehingga itu adalah nama
yang tepat untuk closure yang disimpan).

Alias tipe juga umum digunakan dengan tipe `Result<T, E>` untuk mengurangi
pengulangan. Perhatikan modul `std::io` di pustaka standar. Operasi I/O sering
mengembalikan `Result<T, E>` untuk menangani situasi ketika operasi gagal
bekerja. Pustaka ini memiliki struct `std::io::Error` yang merepresentasikan
semua kemungkinan kesalahan I/O. Banyak fungsi di `std::io` akan mengembalikan
`Result<T, E>` di mana `E` adalah `std::io::Error`, seperti fungsi-fungsi dalam
trait `Write` ini:

```rust,noplayground
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-05-write-trait/src/lib.rs}}
```

`Result<..., Error>` sering sekali diulang. Oleh karena itu, `std::io` memiliki
deklarasi alias tipe ini:

```rust,noplayground
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-06-result-alias/src/lib.rs:here}}
```

Karena deklarasi ini berada di dalam modul `std::io`, kita dapat menggunakan
alias terkualifikasi penuh `std::io::Result<T>`; yaitu, sebuah `Result<T, E>`
dengan `E` diisi sebagai `std::io::Error`. Signature fungsi trait `Write`
akhirnya terlihat seperti ini:

```rust,noplayground
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-06-result-alias/src/lib.rs:there}}
```

Alias tipe membantu dalam dua cara: membuat kode lebih mudah ditulis _dan_
memberi kita antarmuka yang konsisten di seluruh `std::io`. Karena ini adalah
sebuah alias, ia tetap merupakan `Result<T, E>` biasa, yang berarti kita dapat
menggunakan method apa pun yang bekerja pada `Result<T, E>` dengannya, serta
sintaks khusus seperti operator `?`.

### Never Type yang Tidak Pernah Kembali

Rust memiliki tipe khusus bernama `!` yang dalam istilah teori tipe dikenal
sebagai _empty type_ karena tidak memiliki nilai. Kami lebih suka menyebutnya
_never type_ karena ia menempati posisi tipe kembalian ketika suatu fungsi tidak
akan pernah kembali. Berikut adalah contohnya:

```rust,noplayground
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-07-never-type/src/lib.rs:here}}
```

Kode ini dibaca sebagai “fungsi `bar` mengembalikan never.” Fungsi yang
mengembalikan never disebut _diverging functions_. Kita tidak dapat membuat
nilai bertipe `!` sehingga `bar` tidak akan pernah bisa kembali.

Namun apa gunanya tipe yang tidak pernah bisa kita buat nilainya? Ingat kode
dari Daftar 2-5, bagian dari game tebak angka; kami telah mereproduksi sedikit
bagiannya di sini pada Daftar 19-26.

```rust,ignore
{{#rustdoc_include ../../listings/ch02-guessing-game-tutorial/listing-02-05/src/main.rs:ch19}}
```

<span class="caption">Daftar 19-26: Sebuah `match` dengan cabang yang diakhiri
dengan `continue`</span>

Pada waktu itu, kita melewatkan beberapa detail dalam kode ini. Di Bab 6 pada
bagian [“Operator Aliran Kontrol `match`”][the-match-control-flow-operator]<!--
ignore -->, kita membahas bahwa semua cabang `match` harus mengembalikan tipe
yang sama. Jadi, misalnya, kode berikut tidak berfungsi:

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-08-match-arms-different-types/src/main.rs:here}}
```

Tipe `guess` dalam kode ini harus berupa integer _dan_ string, dan Rust
mewajibkan `guess` hanya memiliki satu tipe. Jadi apa yang dikembalikan
`continue`? Bagaimana kita diizinkan mengembalikan `u32` dari satu cabang dan
memiliki cabang lain yang diakhiri dengan `continue` pada Daftar 19-26?

Seperti yang mungkin sudah Anda duga, `continue` memiliki nilai `!`. Artinya,
ketika Rust menghitung tipe `guess`, ia melihat kedua cabang match, yang pertama
dengan nilai `u32` dan yang kedua dengan nilai `!`. Karena `!` tidak pernah
bisa memiliki nilai, Rust memutuskan bahwa tipe `guess` adalah `u32`.

Cara formal untuk menggambarkan perilaku ini adalah bahwa ekspresi bertipe `!`
dapat dipaksa (_coerced_) menjadi tipe lain apa pun. Kita diizinkan mengakhiri
cabang `match` ini dengan `continue` karena `continue` tidak mengembalikan
nilai; alih-alih, ia memindahkan kontrol kembali ke bagian atas loop, sehingga
dalam kasus `Err`, kita tidak pernah menetapkan nilai apa pun ke `guess`.

Never type juga berguna bersama makro `panic!`. Ingat fungsi `unwrap` yang kita
panggil pada nilai `Option<T>` untuk menghasilkan nilai atau panik dengan
definisi ini:

```rust,ignore
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-09-unwrap-definition/src/lib.rs:here}}
```

Dalam kode ini, hal yang sama terjadi seperti pada `match` di Daftar 19-26: Rust
melihat bahwa `val` memiliki tipe `T` dan `panic!` memiliki tipe `!`, sehingga
hasil dari keseluruhan ekspresi `match` adalah `T`. Kode ini berfungsi karena
`panic!` tidak menghasilkan nilai; ia mengakhiri program. Dalam kasus `None`,
kita tidak akan mengembalikan nilai dari `unwrap`, sehingga kode ini valid.

Satu ekspresi terakhir yang memiliki tipe `!` adalah `loop`:

```rust,ignore
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-10-loop-returns-never/src/main.rs:here}}
```

Di sini, loop tidak pernah berakhir, jadi `!` adalah nilai dari ekspresi
tersebut. Namun, hal ini tidak akan berlaku jika kita menyertakan `break`,
karena loop akan berhenti ketika mencapai `break`.

### Tipe Berukuran Dinamis dan Trait `Sized`

Rust perlu mengetahui detail tertentu tentang tipe-tipenya, seperti berapa
banyak ruang yang harus dialokasikan untuk nilai dari tipe tertentu. Hal ini
menyisakan satu sudut sistem tipenya yang agak membingungkan pada awalnya:
konsep _tipe berukuran dinamis_ (_dynamically sized types_). Terkadang disebut
sebagai _DST_ atau _unsized types_, tipe-tipe ini memungkinkan kita menulis kode
menggunakan nilai yang ukurannya baru dapat kita ketahui pada waktu proses
(_runtime_).

Mari kita gali detail dari tipe berukuran dinamis bernama `str`, yang telah kita
gunakan sepanjang buku ini. Benar, bukan `&str`, melainkan `str` itu sendiri,
adalah sebuah DST. Kita tidak dapat mengetahui berapa panjang string sampai
waktu proses, yang berarti kita tidak dapat membuat variabel bertipe `str`, dan
kita juga tidak dapat menerima argumen bertipe `str`. Perhatikan kode berikut,
yang tidak berfungsi:

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-11-cant-create-str/src/main.rs:here}}
```

Rust perlu mengetahui berapa banyak memori yang harus dialokasikan untuk setiap
nilai dari tipe tertentu, dan semua nilai dari suatu tipe harus menggunakan
jumlah memori yang sama. Jika Rust mengizinkan kita menulis kode ini, kedua nilai
`str` ini harus memakan jumlah ruang yang sama. Namun keduanya memiliki panjang
yang berbeda: `s1` membutuhkan penyimpanan 12 byte dan `s2` membutuhkan 15 byte.
Inilah mengapa tidak mungkin membuat variabel yang menampung tipe berukuran
dinamis.

Jadi apa yang kita lakukan? Dalam kasus ini, Anda sudah tahu jawabannya: kita
menjadikan tipe `s1` dan `s2` sebagai `&str` alih-alih `str`. Ingat dari bagian
[“Slice String”][string-slices]<!-- ignore --> di Bab 4 bahwa struktur data
slice hanya menyimpan posisi awal dan panjang slice tersebut. Jadi meskipun
`&T` adalah nilai tunggal yang menyimpan alamat memori tempat `T` berada, `&str`
adalah _dua_ nilai: alamat dari `str` dan panjangnya. Dengan demikian, kita
dapat mengetahui ukuran nilai `&str` pada waktu kompilasi: ukurannya dua kali
panjang `usize`. Artinya, kita selalu mengetahui ukuran `&str`, tidak peduli
berapa panjang string yang dirujuknya. Secara umum, inilah cara tipe berukuran
dinamis digunakan di Rust: mereka memiliki sedikit metadata tambahan yang
menyimpan ukuran informasi dinamis tersebut. Aturan emas tipe berukuran dinamis
adalah bahwa kita harus selalu menempatkan nilai tipe berukuran dinamis di balik
semacam pointer.

Kita dapat menggabungkan `str` dengan segala jenis pointer: misalnya, `Box<str>`
atau `Rc<str>`. Faktanya, Anda pernah melihat ini sebelumnya tetapi dengan tipe
berukuran dinamis yang berbeda: trait. Setiap trait adalah tipe berukuran
dinamis yang dapat kita rujuk dengan menggunakan nama trait tersebut. Di Bab 17
pada bagian [“Menggunakan Objek Trait yang Memungkinkan Nilai dari Berbagai
Tipe”][using-trait-objects-that-allow-for-values-of-different-types]<!-- ignore
-->, kita menyebutkan bahwa untuk menggunakan trait sebagai objek trait, kita
harus meletakkannya di balik pointer, seperti `&dyn Trait` atau `Box<dyn
Trait>` (`Rc<dyn Trait>` juga bisa digunakan).

Untuk bekerja dengan DST, Rust menyediakan trait `Sized` guna menentukan apakah
ukuran suatu tipe diketahui pada waktu kompilasi atau tidak. Trait ini secara
otomatis diimplementasikan untuk segala sesuatu yang ukurannya diketahui pada
waktu kompilasi. Selain itu, Rust secara implisit menambahkan bound pada `Sized`
ke setiap fungsi generik. Artinya, definisi fungsi generik seperti ini:

```rust,ignore
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-12-generic-fn-definition/src/lib.rs}}
```

sebenarnya diperlakukan seolah-olah kita telah menulis ini:

```rust,ignore
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-13-generic-implicit-sized-bound/src/lib.rs}}
```

Secara default, fungsi generik hanya akan bekerja pada tipe yang ukurannya
diketahui pada waktu kompilasi. Namun, Anda dapat menggunakan sintaks khusus
berikut untuk melonggarkan batasan ini:

```rust,ignore
{{#rustdoc_include ../../listings/ch19-advanced-features/no-listing-14-generic-maybe-sized/src/lib.rs}}
```

Trait bound pada `?Sized` berarti “`T` mungkin `Sized` atau mungkin tidak” dan
notasi ini menimpa aturan default bahwa tipe generik harus memiliki ukuran yang
diketahui pada waktu kompilasi. Sintaks `?Trait` dengan arti ini hanya tersedia
untuk `Sized`, bukan untuk trait lainnya.

Perhatikan juga bahwa kita mengubah tipe parameter `t` dari `T` menjadi `&T`.
Karena tipenya mungkin bukan `Sized`, kita perlu menggunakannya di balik semacam
pointer. Dalam kasus ini, kita memilih sebuah reference.

Selanjutnya, kita akan membahas fungsi dan closure!

[encapsulation-that-hides-implementation-details]: ch17-01-what-is-oo.html#enkapsulasi-yang-menyembunyikan-detail-implementasi
[string-slices]: ch04-03-slices.html#string-slice
[the-match-control-flow-operator]: ch06-02-match.html#the-match-control-flow-operator
[using-trait-objects-that-allow-for-values-of-different-types]: ch17-02-trait-objects.html#menggunakan-objek-trait-yang-memungkinkan-nilai-dari-berbagai-tipe
[using-the-newtype-pattern]: ch19-03-advanced-traits.html#menggunakan-pola-newtype-untuk-mengimplementasikan-trait-eksternal-pada-tipe-eksternal
