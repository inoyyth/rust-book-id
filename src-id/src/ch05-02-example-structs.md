## Contoh Program Menggunakan Struct

Untuk memahami kapan kita mungkin ingin menggunakan struct, mari kita tulis
sebuah program yang menghitung luas sebuah persegi panjang. Kita akan mulai
dengan menggunakan variabel tunggal, lalu melakukan refactoring pada program
tersebut hingga kita menggunakan struct sebagai gantinya.

Mari kita buat proyek biner baru dengan Cargo bernama _rectangles_ yang akan
menerima lebar (`width`) dan tinggi (`height`) persegi panjang dalam satuan
piksel dan menghitung luas persegi panjang tersebut. Daftar 5-8 menunjukkan
program singkat dengan salah satu cara untuk melakukan hal tersebut di file
_src/main.rs_ proyek kita.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-08/src/main.rs:all}}
```

<span class="caption">Daftar 5-8: Menghitung luas persegi panjang yang
ditentukan oleh variabel lebar dan tinggi secara terpisah</span>

Sekarang, jalankan program ini menggunakan `cargo run`:

```console
{{#include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-08/output.txt}}
```

Kode ini berhasil mencari tahu luas persegi panjang dengan memanggil fungsi
`area` menggunakan masing-masing dimensi, tetapi kita bisa berbuat lebih banyak
untuk membuat kode ini jelas dan mudah dibaca.

Masalah dengan kode ini terlihat jelas pada signature `area`:

```rust,ignore
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-08/src/main.rs:here}}
```

Fungsi `area` seharusnya menghitung luas dari satu persegi panjang, tetapi
fungsi yang kita tulis memiliki dua parameter, dan tidak jelas di mana pun
dalam program kita bahwa kedua parameter tersebut saling terkait. Akan lebih
mudah dibaca dan lebih mudah dikelola jika lebar dan tinggi dikelompokkan
bersama. Kita sudah membahas salah satu cara yang dapat kita lakukan di bagian
[“Tipe Tuple”][the-tuple-type]<!-- ignore --> di Bab 3: yaitu dengan menggunakan
tuple.

### Melakukan Refactoring dengan Tuple

Daftar 5-9 menunjukkan versi lain dari program kita yang menggunakan tuple.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-09/src/main.rs}}
```

<span class="caption">Daftar 5-9: Menentukan lebar dan tinggi persegi panjang
dengan sebuah tuple</span>

Di satu sisi, program ini lebih baik. Tuple memungkinkan kita menambahkan
sedikit struktur, dan sekarang kita hanya meneruskan satu argumen. Namun di
sisi lain, versi ini kurang jelas: tuple tidak menamai elemen-elemennya, sehingga
kita harus mengindeks bagian-bagian dari tuple tersebut, yang membuat
perhitungan kita menjadi kurang eksplisit.

Tertukarnya lebar dan tinggi tidak akan menjadi masalah untuk perhitungan luas,
tetapi jika kita ingin menggambar persegi panjang tersebut di layar, hal itu
akan menjadi masalah! Kita harus selalu mengingat bahwa `width` berada di
indeks tuple `0` dan `height` berada di indeks tuple `1`. Ini akan jauh lebih
sulit dipahami dan diingat oleh orang lain jika mereka menggunakan kode kita.
Karena kita tidak menyampaikan makna data kita di dalam kode, sekarang menjadi
lebih mudah untuk menimbulkan kesalahan.

### Melakukan Refactoring dengan Struct: Menambahkan Lebih Banyak Makna

Kita menggunakan struct untuk menambahkan makna dengan memberi label pada data.
Kita dapat mengubah tuple yang kita gunakan menjadi sebuah struct dengan nama
untuk keseluruhannya serta nama untuk bagian-bagiannya, seperti yang
ditunjukkan pada Daftar 5-10.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-10/src/main.rs}}
```

<span class="caption">Daftar 5-10: Mendefinisikan struct `Rectangle`</span>

Di sini kita telah mendefinisikan sebuah struct dan menamainya `Rectangle`. Di
dalam tanda kurung kurawal, kita mendefinisikan field-field sebagai `width` dan
`height`, yang keduanya bertipe `u32`. Kemudian, di dalam `main`, kita membuat
sebuah instance `Rectangle` tertentu yang memiliki lebar `30` dan tinggi `50`.

Fungsi `area` kita sekarang didefinisikan dengan satu parameter, yang kita beri
nama `rectangle`, yang tipenya adalah pinjaman tidak dapat diubah (_immutable
borrow_) dari sebuah instance struct `Rectangle`. Seperti yang disebutkan di Bab
4, kita ingin meminjam struct tersebut alih-alih mengambil ownership-nya. Dengan
cara ini, `main` mempertahankan ownership-nya dan dapat terus menggunakan
`rect1`, yang merupakan alasan mengapa kita menggunakan `&` pada signature fungsi
dan di tempat kita memanggil fungsi tersebut.

Fungsi `area` mengakses field `width` dan `height` dari instance `Rectangle`
(perhatikan bahwa mengakses field dari instance struct yang dipinjam tidak
memindahkan nilai field tersebut, itulah sebabnya Anda sering melihat
peminjaman struct). Signature fungsi kita untuk `area` sekarang menyatakan dengan
tepat apa yang kita maksud: hitung luas `Rectangle`, menggunakan field `width`
dan `height`-nya. Ini menyampaikan bahwa lebar dan tinggi saling berkaitan satu
sama lain, dan memberikan nama deskriptif pada nilai-nilai tersebut alih-alih
menggunakan nilai indeks tuple `0` dan `1`. Ini merupakan kemenangan besar bagi
kejelasan kode.

### Menambahkan Fungsionalitas Berguna dengan Derived Traits

Akan sangat berguna jika kita dapat mencetak instance `Rectangle` saat kita
sedang melakukan debugging program dan melihat nilai dari semua field-nya.
Daftar 5-11 mencoba menggunakan [makro `println!`][println]<!-- ignore -->
seperti yang telah kita gunakan di bab-bab sebelumnya. Namun, hal ini tidak
akan berhasil.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-11/src/main.rs}}
```

<span class="caption">Daftar 5-11: Mencoba mencetak instance
`Rectangle`</span>

Saat kita mengkompilasi kode ini, kita mendapatkan kesalahan dengan pesan utama
berikut:

```text
{{#include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-11/output.txt:3}}
```

Makro `println!` dapat melakukan berbagai jenis pemformatan, dan secara default,
tanda kurung kurawal memberi tahu `println!` untuk menggunakan pemformatan yang
dikenal sebagai `Display`: keluaran yang ditujukan untuk dikonsumsi langsung
oleh pengguna akhir. Tipe-tipe primitif yang telah kita lihat sejauh ini
mengimplementasikan `Display` secara default karena hanya ada satu cara Anda
ingin menampilkan angka `1` atau tipe primitif lainnya kepada pengguna. Namun
dengan struct, cara `println!` harus memformat keluaran menjadi kurang jelas
karena ada lebih banyak kemungkinan tampilan: Apakah Anda ingin memakai koma
atau tidak? Apakah Anda ingin mencetak tanda kurung kurawal? Haruskah semua
field ditampilkan? Karena ambiguitas ini, Rust tidak mencoba menebak apa yang
kita inginkan, dan struct tidak memiliki implementasi `Display` bawaan untuk
digunakan bersama `println!` dan placeholder `{}`.

Jika kita terus membaca pesan kesalahan tersebut, kita akan menemukan catatan
yang berguna ini:

```text
{{#include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-11/output.txt:9:10}}
```

Mari kita coba! Pemanggilan makro `println!` sekarang akan terlihat seperti
`println!("rect1 is {:?}", rect1);`. Menempatkan penentu `:?` di dalam tanda
kurung kurawal memberi tahu `println!` bahwa kita ingin menggunakan format
keluaran yang disebut `Debug`. Trait `Debug` memungkinkan kita mencetak struct
dengan cara yang berguna bagi pengembang sehingga kita dapat melihat nilainya
saat sedang melakukan debugging kode.

Kompilasi kode dengan perubahan ini. Waduh! Kita masih mendapatkan kesalahan:

```text
{{#include ../../listings/ch05-using-structs-to-structure-related-data/output-only-01-debug/output.txt:3}}
```

Namun sekali lagi, kompiler memberi kita catatan yang berguna:

```text
{{#include ../../listings/ch05-using-structs-to-structure-related-data/output-only-01-debug/output.txt:9:10}}
```

Rust _memang_ menyertakan fungsionalitas untuk mencetak informasi debugging,
tetapi kita harus memilih masuk (_opt in_) secara eksplisit agar fungsionalitas
tersebut tersedia bagi struct kita. Untuk melakukannya, kita menambahkan atribut
luar `#[derive(Debug)]` tepat sebelum definisi struct, seperti yang ditunjukkan
pada Daftar 5-12.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-12/src/main.rs}}
```

<span class="caption">Daftar 5-12: Menambahkan atribut untuk menurunkan
(_derive_) trait `Debug` dan mencetak instance `Rectangle` menggunakan
pemformatan debug</span>

Sekarang saat kita menjalankan program, kita tidak akan mendapatkan kesalahan
apa pun, dan kita akan melihat keluaran berikut:

```console
{{#include ../../listings/ch05-using-structs-to-structure-related-data/listing-05-12/output.txt}}
```

Bagus! Ini bukan keluaran yang paling cantik, tetapi menunjukkan nilai semua
field untuk instance ini, yang pasti akan membantu selama debugging. Ketika
kita memiliki struct yang lebih besar, akan berguna untuk memiliki keluaran
yang sedikit lebih mudah dibaca; dalam kasus tersebut, kita dapat menggunakan
`{:#?}` alih-alih `{:?}` di dalam string `println!`. Dalam contoh ini,
menggunakan gaya `{:#?}` akan menghasilkan keluaran berikut:

```console
{{#include ../../listings/ch05-using-structs-to-structure-related-data/output-only-02-pretty-debug/output.txt}}
```

Cara lain untuk mencetak nilai menggunakan format `Debug` adalah dengan
menggunakan [makro `dbg!`][dbg]<!-- ignore -->, yang mengambil ownership dari
sebuah ekspresi (berbeda dengan `println!`, yang mengambil reference), mencetak
nama file dan nomor baris tempat pemanggilan makro `dbg!` tersebut terjadi di
kode Anda beserta nilai hasil dari ekspresi tersebut, dan mengembalikan ownership
dari nilai tersebut.

> Catatan: Memanggil makro `dbg!` mencetak ke aliran konsol standard error
> (`stderr`), berbeda dengan `println!`, yang mencetak ke aliran konsol
> standard output (`stdout`). Kita akan membahas lebih lanjut tentang `stderr`
> dan `stdout` di [bagian “Menulis Pesan Kesalahan ke Standard Error Alih-alih
> Standard Output” di Bab 12][err]<!-- ignore -->.

Berikut adalah contoh di mana kita tertarik pada nilai yang diberikan ke field
`width`, serta nilai seluruh struct di `rect1`:

```rust
{{#rustdoc_include ../../listings/ch05-using-structs-to-structure-related-data/no-listing-05-dbg-macro/src/main.rs}}
```

Kita dapat meletakkan `dbg!` di sekitar ekspresi `30 * scale` dan, karena
`dbg!` mengembalikan ownership dari nilai ekspresi tersebut, field `width` akan
mendapatkan nilai yang sama seolah-olah kita tidak menaruh pemanggilan `dbg!` di
sana. Kita tidak ingin `dbg!` mengambil ownership `rect1`, jadi kita menggunakan
reference ke `rect1` pada pemanggilan berikutnya. Begini tampilan keluaran dari
contoh ini:

```console
{{#include ../../listings/ch05-using-structs-to-structure-related-data/no-listing-05-dbg-macro/output.txt}}
```

Kita dapat melihat bagian pertama keluaran berasal dari _src/main.rs_ baris 10
tempat kita melakukan debugging ekspresi `30 * scale`, dan nilai hasilnya
adalah `60` (pemformatan `Debug` yang diimplementasikan untuk integer hanya
mencetak nilainya saja). Pemanggilan `dbg!` pada baris 14 di _src/main.rs_
menghasilkan nilai `&rect1`, yang merupakan struct `Rectangle`. Keluaran ini
menggunakan pemformatan `Debug` yang rapi untuk tipe `Rectangle`. Makro `dbg!`
dapat sangat membantu saat Anda mencoba mencari tahu apa yang sedang dilakukan
kode Anda!

Selain trait `Debug`, Rust telah menyediakan sejumlah trait untuk kita gunakan
dengan atribut `derive` yang dapat menambahkan perilaku berguna pada tipe
kustom kita. Trait-trait tersebut beserta perilakunya tercantum dalam [Lampiran
C][app-c]<!-- ignore -->. Kita akan membahas cara mengimplementasikan
trait-trait ini dengan perilaku kustom serta cara membuat trait Anda sendiri di
Bab 10. Ada juga banyak atribut selain `derive`; untuk informasi lebih lanjut,
lihat [bagian “Attributes” di Referensi Rust][attributes].

Fungsi `area` kita sangat spesifik: fungsi ini hanya menghitung luas persegi
panjang. Akan sangat membantu jika kita mengikat perilaku ini lebih dekat ke
struct `Rectangle` kita karena fungsi ini tidak akan berfungsi dengan tipe lain
mana pun. Mari kita lihat bagaimana kita dapat terus melakukan refactoring kode
ini dengan mengubah fungsi `area` menjadi sebuah _method_ `area` yang
didefinisikan pada tipe `Rectangle`.

[the-tuple-type]: ch03-02-data-types.html#tipe-tuple
[app-c]: appendix-03-derivable-traits.md
[println]: ../std/macro.println.html
[dbg]: ../std/macro.dbg.html
[err]: ch12-06-writing-to-stderr-instead-of-stdout.html
[attributes]: ../reference/attributes.html
