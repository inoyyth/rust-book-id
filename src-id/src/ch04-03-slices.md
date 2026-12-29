## Tipe Slice

_Slice_ memungkinkan Anda merujuk ke urutan elemen yang berdekatan dalam sebuah
koleksi alih-alih keseluruhan koleksi. Slice adalah sejenis reference, sehingga
ia tidak memiliki ownership.

Berikut adalah masalah pemrograman kecil: tulislah sebuah fungsi yang menerima
string berisi kata-kata yang dipisahkan oleh spasi dan mengembalikan kata
pertama yang ditemukannya dalam string tersebut. Jika fungsi tersebut tidak
menemukan spasi dalam string, seluruh string pasti terdiri dari satu kata,
sehingga keseluruhan string harus dikembalikan.

Mari kita telusuri bagaimana kita akan menulis signature fungsi ini tanpa
menggunakan slice, untuk memahami masalah yang akan diselesaikan oleh slice:

```rust,ignore
fn first_word(s: &String) -> ?
```

Fungsi `first_word` memiliki `&String` sebagai parameter. Kita tidak
menginginkan ownership, jadi ini tidak masalah. Namun apa yang harus kita
kembalikan? Kita belum benar-benar memiliki cara untuk membicarakan _bagian_
dari sebuah string. Akan tetapi, kita dapat mengembalikan indeks akhir dari kata
tersebut, yang ditandai dengan sebuah spasi. Mari kita coba cara itu, seperti
yang ditunjukkan pada Daftar 4-7.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:here}}
```

<span class="caption">Daftar 4-7: Fungsi `first_word` yang mengembalikan nilai
indeks byte ke dalam parameter `String`</span>

Karena kita perlu menelusuri `String` elemen demi elemen dan memeriksa apakah
suatu nilai adalah spasi, kita akan mengonversi `String` kita menjadi array
byte menggunakan method `as_bytes`.

```rust,ignore
{{#rustdoc_include ../../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:as_bytes}}
```

Selanjutnya, kita membuat iterator atas array byte tersebut menggunakan method
`iter`:

```rust,ignore
{{#rustdoc_include ../../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:iter}}
```

Kita akan membahas iterator secara lebih rinci di [Bab 13][ch13]<!-- ignore -->.
Untuk saat ini, ketahuilah bahwa `iter` adalah method yang mengembalikan setiap
elemen dalam sebuah koleksi dan `enumerate` membungkus hasil dari `iter` serta
mengembalikan setiap elemen sebagai bagian dari sebuah tuple. Elemen pertama
dari tuple yang dikembalikan oleh `enumerate` adalah indeksnya, dan elemen kedua
adalah reference ke elemen tersebut. Ini sedikit lebih praktis daripada
menghitung indeksnya sendiri.

Karena method `enumerate` mengembalikan sebuah tuple, kita dapat menggunakan pola
(_pattern_) untuk mendestrukturisasi tuple tersebut. Kita akan membahas pola
lebih lanjut di [Bab 6][ch6]<!-- ignore -->. Dalam loop `for`, kita menentukan
pola yang memiliki `i` untuk indeks dalam tuple dan `&item` untuk byte tunggal
dalam tuple tersebut. Karena kita mendapatkan reference ke elemen dari
`.iter().enumerate()`, kita menggunakan `&` dalam pola tersebut.

Di dalam loop `for`, kita mencari byte yang merepresentasikan spasi dengan
menggunakan sintaks literal byte. Jika kita menemukan spasi, kita mengembalikan
posisinya. Jika tidak, kita mengembalikan panjang string menggunakan `s.len()`.

```rust,ignore
{{#rustdoc_include ../../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:inside_for}}
```

Sekarang kita memiliki cara untuk mengetahui indeks akhir dari kata pertama
dalam string, tetapi ada masalah. Kita mengembalikan `usize` secara terpisah,
namun angka tersebut hanya bermakna dalam konteks `&String` tersebut. Dengan
kata lain, karena itu adalah nilai yang terpisah dari `String`, tidak ada
jaminan bahwa nilai tersebut akan tetap valid di masa mendatang. Perhatikan
program di Daftar 4-8 yang menggunakan fungsi `first_word` dari Daftar 4-7.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/listing-04-08/src/main.rs:here}}
```

<span class="caption">Daftar 4-8: Menyimpan hasil dari pemanggilan fungsi
`first_word` lalu mengubah isi `String`</span>

Program ini dikompilasi tanpa kesalahan apa pun dan juga akan tetap demikian
jika kita menggunakan `word` setelah memanggil `s.clear()`. Karena `word` tidak
terhubung sama sekali dengan keadaan `s`, `word` masih menyimpan nilai `5`.
Kita dapat menggunakan nilai `5` tersebut bersama variabel `s` untuk mencoba
mengekstrak kata pertama, tetapi ini akan menjadi bug karena isi `s` telah
berubah sejak kita menyimpan `5` di `word`.

Harus mengkhawatirkan indeks dalam `word` menjadi tidak sinkron dengan data
dalam `s` adalah hal yang melelahkan dan rentan kesalahan! Mengelola indeks-indeks
ini bahkan lebih rapuh jika kita menulis fungsi `second_word`. Signature-nya
harus terlihat seperti ini:

```rust,ignore
fn second_word(s: &String) -> (usize, usize) {
```

Sekarang kita melacak indeks awal _dan_ indeks akhir, dan kita memiliki lebih
banyak lagi nilai yang dihitung dari data pada keadaan tertentu tetapi tidak
terikat sama sekali dengan keadaan tersebut. Kita memiliki tiga variabel yang
tidak saling terkait berkeliaran dan harus dijaga agar tetap sinkron.

Untungnya, Rust memiliki solusi untuk masalah ini: string slice.

### String Slice

_String slice_ adalah reference ke sebagian dari sebuah `String`, dan bentuknya
seperti ini:

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-17-slice/src/main.rs:here}}
```

Alih-alih reference ke keseluruhan `String`, `hello` adalah reference ke
sebagian dari `String`, yang ditentukan dalam bagian tambahan `[0..5]`. Kita
membuat slice menggunakan rentang di dalam tanda kurung siku dengan menentukan
`[starting_index..ending_index]`, di mana `starting_index` adalah posisi
pertama dalam slice dan `ending_index` adalah satu lebih besar dari posisi
terakhir dalam slice. Secara internal, struktur data slice menyimpan posisi
awal dan panjang slice, yang sesuai dengan `ending_index` dikurangi
`starting_index`. Jadi, dalam kasus `let world = &s[6..11];`, `world` akan
menjadi slice yang berisi pointer ke byte pada indeks 6 dari `s` dengan nilai
panjang `5`.

Gambar 4-6 menunjukkan hal ini dalam sebuah diagram.

<img alt="Tiga tabel: tabel yang merepresentasikan data stack dari s, yang
menunjuk ke byte pada indeks 0 dalam tabel data string &quot;hello world&quot;
di heap. Tabel ketiga merepresentasikan data stack dari slice world, yang
memiliki nilai panjang 5 dan menunjuk ke byte 6 pada tabel data heap."
src="img/trpl04-06.svg" class="center" style="width: 50%;" />

<span class="caption">Gambar 4-6: String slice yang merujuk ke sebagian dari
`String`</span>

Dengan sintaks rentang `..` milik Rust, jika Anda ingin memulai dari indeks 0,
Anda dapat menghilangkan nilai sebelum dua titik tersebut. Dengan kata lain,
keduanya sama:

```rust
let s = String::from("hello");

let slice = &s[0..2];
let slice = &s[..2];
```

Dengan alasan yang sama, jika slice Anda menyertakan byte terakhir dari `String`,
Anda dapat menghilangkan angka di belakangnya. Artinya keduanya sama:

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[3..len];
let slice = &s[3..];
```

Anda juga dapat menghilangkan kedua nilai untuk mengambil slice dari keseluruhan
string. Jadi keduanya sama:

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[0..len];
let slice = &s[..];
```

> Catatan: Indeks rentang string slice harus berada pada batas karakter UTF-8
> yang valid. Jika Anda mencoba membuat string slice di tengah karakter
> multibyte, program Anda akan keluar dengan kesalahan. Untuk tujuan
> memperkenalkan string slice, kita mengasumsikan hanya ASCII di bagian ini;
> pembahasan yang lebih menyeluruh tentang penanganan UTF-8 ada di bagian
> [“Menyimpan Teks UTF-8 Encoded dengan String”][strings]<!-- ignore --> pada
> Bab 8.

Dengan semua informasi ini, mari kita tulis ulang `first_word` untuk
mengembalikan sebuah slice. Tipe yang menandakan “string slice” ditulis sebagai
`&str`:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-18-first-word-slice/src/main.rs:here}}
```

Kita mendapatkan indeks untuk akhir kata dengan cara yang sama seperti yang kita
lakukan di Daftar 4-7, yaitu dengan mencari kemunculan spasi pertama. Ketika
kita menemukan spasi, kita mengembalikan string slice menggunakan awal string
dan indeks spasi tersebut sebagai indeks awal dan indeks akhir.

Sekarang ketika kita memanggil `first_word`, kita mendapatkan kembali satu nilai
tunggal yang terikat pada data yang mendasarinya. Nilai tersebut terdiri dari
reference ke titik awal slice dan jumlah elemen dalam slice tersebut.

Mengembalikan sebuah slice juga akan berfungsi untuk fungsi `second_word`:

```rust,ignore
fn second_word(s: &String) -> &str {
```

Sekarang kita memiliki API yang lugas dan jauh lebih sulit untuk dikacaukan
karena kompiler akan memastikan reference ke dalam `String` tetap valid.
Ingatkah bug pada program di Daftar 4-8, ketika kita mendapatkan indeks ke akhir
kata pertama tetapi kemudian mengosongkan string sehingga indeks kita menjadi
tidak valid? Kode itu secara logika salah tetapi tidak langsung menunjukkan
kesalahan. Masalahnya baru akan muncul belakangan jika kita terus mencoba
menggunakan indeks kata pertama tersebut pada string yang sudah kosong. Slice
membuat bug ini mustahil terjadi dan memberi tahu kita bahwa ada masalah pada
kode kita jauh lebih cepat. Menggunakan `first_word` versi slice akan
memunculkan kesalahan waktu kompilasi:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-19-slice-error/src/main.rs:here}}
```

Berikut adalah kesalahan kompilernya:

```console
{{#include ../../listings/ch04-understanding-ownership/no-listing-19-slice-error/output.txt}}
```

Ingatlah dari aturan borrowing bahwa jika kita memiliki immutable reference ke
sesuatu, kita tidak dapat juga mengambil mutable reference. Karena `clear`
perlu memotong `String`, ia perlu mendapatkan mutable reference. `println!`
setelah pemanggilan `clear` menggunakan reference di `word`, sehingga immutable
reference tersebut harus masih aktif pada titik itu. Rust melarang mutable
reference di `clear` dan immutable reference di `word` ada pada waktu yang
bersamaan, dan kompilasi pun gagal. Rust tidak hanya membuat API kita lebih
mudah digunakan, tetapi juga menghilangkan seluruh kelas kesalahan pada waktu
kompilasi!

<!-- Old heading. Do not remove or links may break. -->

<a id="string-literals-are-slices"></a>

#### String Literal sebagai Slice

Ingatlah bahwa kita pernah membahas tentang string literal yang disimpan di
dalam biner. Sekarang setelah kita mengetahui tentang slice, kita dapat
memahami string literal dengan tepat:

```rust
let s = "Hello, world!";
```

Tipe `s` di sini adalah `&str`: ia adalah slice yang menunjuk ke titik tertentu
pada biner tersebut. Inilah juga alasan mengapa string literal tidak dapat
diubah (_immutable_); `&str` adalah immutable reference.

#### String Slice sebagai Parameter

Mengetahui bahwa Anda dapat mengambil slice dari literal dan nilai `String`
membawa kita pada satu peningkatan lagi untuk `first_word`, yaitu pada
signature-nya:

```rust,ignore
fn first_word(s: &String) -> &str {
```

Seorang Rustacean yang lebih berpengalaman akan menulis signature seperti yang
ditunjukkan pada Daftar 4-9 karena memungkinkan kita menggunakan fungsi yang
sama pada nilai `&String` maupun nilai `&str`.

```rust,ignore
{{#rustdoc_include ../../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:here}}
```

<span class="caption">Daftar 4-9: Meningkatkan fungsi `first_word` dengan
menggunakan string slice untuk tipe parameter `s`</span>

Jika kita memiliki string slice, kita dapat langsung meneruskannya. Jika kita
memiliki `String`, kita dapat meneruskan slice dari `String` tersebut atau
reference ke `String` tersebut. Fleksibilitas ini memanfaatkan _deref
coercion_, sebuah fitur yang akan kita bahas di bagian [“Koersi Deref Implisit
dengan Fungsi dan Method”][deref-coercions]<!--ignore--> pada Bab 15.

Mendefinisikan fungsi untuk menerima string slice alih-alih reference ke
`String` membuat API kita lebih umum dan berguna tanpa kehilangan fungsionalitas
apa pun:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:usage}}
```

### Slice Lainnya

String slice, seperti yang mungkin Anda bayangkan, bersifat khusus untuk
string. Namun ada juga tipe slice yang lebih umum. Perhatikan array ini:

```rust
let a = [1, 2, 3, 4, 5];
```

Sama seperti kita mungkin ingin merujuk ke sebagian dari string, kita mungkin
juga ingin merujuk ke sebagian dari array. Kita akan melakukannya seperti ini:

```rust
let a = [1, 2, 3, 4, 5];

let slice = &a[1..3];

assert_eq!(slice, &[2, 3]);
```

Slice ini memiliki tipe `&[i32]`. Cara kerjanya sama seperti string slice,
yaitu dengan menyimpan reference ke elemen pertama dan panjangnya. Anda akan
menggunakan slice jenis ini untuk berbagai macam koleksi lainnya. Kita akan
membahas koleksi-koleksi ini secara rinci saat membahas vector di Bab 8.

## Ringkasan

Konsep ownership, borrowing, dan slice memastikan keamanan memori dalam program
Rust pada waktu kompilasi. Bahasa Rust memberi Anda kendali atas penggunaan
memori dengan cara yang sama seperti bahasa pemrograman sistem lainnya, tetapi
dengan pemilik data yang secara otomatis membersihkan data tersebut ketika
pemilik keluar dari cakupan, Anda tidak perlu menulis dan men-debug kode
tambahan untuk mendapatkan kendali ini.

Ownership memengaruhi cara kerja banyak bagian Rust lainnya, sehingga kita akan
membahas konsep-konsep ini lebih jauh di seluruh sisa buku ini. Mari kita
lanjut ke Bab 5 dan melihat cara mengelompokkan potongan-potongan data bersama
dalam sebuah `struct`.

[ch13]: ch13-02-iterators.html
[ch6]: ch06-02-match.html#pola-yang-mengikat-ke-nilai
[strings]: ch08-02-strings.html#menyimpan-teks-utf-8-encoded-dengan-string
[deref-coercions]: ch15-02-deref.html#deref-coercion-implisit-dengan-fungsi-dan-method
