## Menyimpan Teks UTF-8 Encoded dengan String

Kita telah membicarakan tentang string di Bab 4, tetapi sekarang kita akan
melihatnya lebih mendalam. Para Rustacean baru umumnya sering tersendat pada
string karena kombinasi tiga alasan: kecenderungan Rust untuk mengekspos
kemungkinan kesalahan, string yang merupakan struktur data lebih rumit daripada
yang disadari banyak programmer, dan UTF-8. Faktor-faktor ini bergabung dengan
cara yang mungkin tampak sulit ketika Anda berasal dari bahasa pemrograman lain.

Kita membahas string dalam konteks koleksi karena string diimplementasikan
sebagai kumpulan byte, ditambah beberapa method untuk menyediakan fungsionalitas
yang berguna ketika byte-byte tersebut ditafsirkan sebagai teks. Di bagian ini,
kita akan membicarakan operasi pada `String` yang dimiliki setiap tipe koleksi,
seperti membuat, memperbarui, dan membaca. Kita juga akan membahas cara `String`
berbeda dari koleksi lainnya, yakni bagaimana pengindeksan ke dalam `String`
menjadi rumit karena perbedaan antara cara manusia dan komputer menafsirkan
data `String`.

### Apa Itu String?

Pertama-tama kita akan mendefinisikan apa yang kita maksud dengan istilah
_string_. Rust hanya memiliki satu tipe string di dalam bahasa intinya, yaitu
*string slice* `str` yang biasanya terlihat dalam bentuk pinjamannya (*borrowed*)
`&str`. Di Bab 4, kita membahas tentang _string slice_, yang merupakan reference
ke beberapa data string berenkode UTF-8 yang disimpan di tempat lain. *String
literal*, misalnya, disimpan di dalam biner program sehingga merupakan string
slice.

Tipe `String`, yang disediakan oleh pustaka standar Rust alih-alih dikodekan ke
dalam bahasa inti, adalah tipe string berenkode UTF-8 yang dapat bertumbuh,
dapat diubah (*mutable*), dan dimiliki (*owned*). Ketika para Rustacean merujuk
pada “string” di Rust, mereka mungkin merujuk pada tipe `String` atau tipe
string slice `&str`, bukan hanya salah satu dari tipe tersebut. Meskipun bagian
ini sebagian besar membahas `String`, kedua tipe tersebut digunakan secara luas
di pustaka standar Rust, dan baik `String` maupun string slice sama-sama
berenkode UTF-8.

### Membuat String Baru

Banyak operasi yang tersedia pada `Vec<T>` juga tersedia pada `String`, karena
`String` sebenarnya diimplementasikan sebagai pembungkus (*wrapper*) di sekitar
vector byte dengan beberapa jaminan, batasan, dan kemampuan tambahan. Contoh
fungsi yang bekerja dengan cara yang sama pada `Vec<T>` dan `String` adalah
fungsi `new` untuk membuat instans, seperti yang ditunjukkan pada Daftar 8-11.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-11/src/main.rs:here}}
```

<span class="caption">Daftar 8-11: Membuat `String` baru yang kosong</span>

Baris ini membuat string kosong baru bernama `s`, yang kemudian dapat kita isi
dengan data. Sering kali, kita sudah memiliki beberapa data awal yang ingin
kita jadikan isi awal string tersebut. Untuk itu, kita menggunakan method
`to_string`, yang tersedia pada tipe apa pun yang mengimplementasikan trait
`Display`, sebagaimana halnya string literal. Daftar 8-12 menunjukkan dua contoh.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-12/src/main.rs:here}}
```

<span class="caption">Daftar 8-12: Menggunakan method `to_string` untuk membuat
`String` dari sebuah string literal</span>

Kode ini membuat string yang berisi `initial contents`.

Kita juga dapat menggunakan fungsi `String::from` untuk membuat `String` dari
string literal. Kode pada Daftar 8-13 setara dengan kode dari Daftar 8-12 yang
menggunakan `to_string`.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-13/src/main.rs:here}}
```

<span class="caption">Daftar 8-13: Menggunakan fungsi `String::from` untuk
membuat `String` dari sebuah string literal</span>

Karena string digunakan untuk begitu banyak hal, kita dapat menggunakan banyak
API generik yang berbeda untuk string, yang memberi kita banyak pilihan.
Beberapa di antaranya mungkin tampak berlebihan (*redundant*), tetapi semuanya
memiliki tempatnya masing-masing! Dalam kasus ini, `String::from` dan
`to_string` melakukan hal yang sama, jadi mana yang Anda pilih adalah soal gaya
dan keterbacaan.

Ingatlah bahwa string berenkode UTF-8, sehingga kita dapat menyertakan data apa
pun yang dienkode dengan benar di dalamnya, seperti yang ditunjukkan pada
Daftar 8-14.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-14/src/main.rs:here}}
```

<span class="caption">Daftar 8-14: Menyimpan salam dalam berbagai bahasa ke
dalam string</span>

Semua ini adalah nilai `String` yang valid.

### Memperbarui String

`String` dapat bertambah ukurannya dan isinya dapat berubah, persis seperti isi
`Vec<T>`, jika Anda mendorong lebih banyak data ke dalamnya. Selain itu, Anda
dapat dengan mudah menggunakan operator `+` atau makro `format!` untuk
menggabungkan nilai `String`.

#### Menambahkan ke String dengan `push_str` dan `push`

Kita dapat memperbesar `String` dengan menggunakan method `push_str` untuk
menambahkan string slice, seperti yang ditunjukkan pada Daftar 8-15.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-15/src/main.rs:here}}
```

<span class="caption">Daftar 8-15: Menambahkan string slice ke `String`
menggunakan method `push_str`</span>

Setelah dua baris ini, `s` akan berisi `foobar`. Method `push_str` menerima
string slice karena kita tidak selalu ingin mengambil ownership atas
parameternya. Misalnya, pada kode di Daftar 8-16, kita ingin tetap dapat
menggunakan `s2` setelah menambahkan isinya ke `s1`.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-16/src/main.rs:here}}
```

<span class="caption">Daftar 8-16: Menggunakan string slice setelah menambahkan
isinya ke sebuah `String`</span>

Jika method `push_str` mengambil ownership dari `s2`, kita tidak akan dapat
mencetak nilainya pada baris terakhir. Namun, kode ini bekerja sesuai harapan
kita!

Method `push` menerima satu karakter tunggal sebagai parameter dan
menambahkannya ke `String`. Daftar 8-17 menambahkan huruf “l” ke sebuah `String`
menggunakan method `push`.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-17/src/main.rs:here}}
```

<span class="caption">Daftar 8-17: Menambahkan satu karakter ke nilai `String`
menggunakan `push`</span>

Hasilnya, `s` akan berisi `lol`.

#### Penggabungan dengan Operator `+` atau Makro `format!`

Sering kali, Anda ingin menggabungkan dua string yang sudah ada. Salah satu
caranya adalah dengan menggunakan operator `+`, seperti yang ditunjukkan pada
Daftar 8-18.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-18/src/main.rs:here}}
```

<span class="caption">Daftar 8-18: Menggunakan operator `+` untuk menggabungkan
dua nilai `String` menjadi nilai `String` baru</span>

String `s3` akan berisi `Hello, world!`. Alasan `s1` tidak lagi valid setelah
penambahan tersebut, dan alasan kita menggunakan reference ke `s2`, berkaitan
dengan tanda tangan (*signature*) method yang dipanggil saat kita menggunakan
operator `+`. Operator `+` menggunakan method `add`, yang tanda tangannya
terlihat seperti ini:

```rust,ignore
fn add(self, s: &str) -> String {
```

Di pustaka standar, Anda akan melihat `add` didefinisikan menggunakan generik
dan tipe terkait (*associated types*). Di sini, kita telah menggantinya dengan
tipe konkret, yang merupakan hal yang terjadi saat kita memanggil method ini
dengan nilai `String`. Kita akan membahas generik di Bab 10. Tanda tangan ini
memberi kita petunjuk yang kita perlukan untuk memahami bagian-bagian rumit dari
operator `+`.

Pertama, `s2` memiliki `&`, yang berarti kita menambahkan _reference_ dari
string kedua ke string pertama. Ini karena parameter `s` dalam fungsi `add`:
kita hanya dapat menambahkan `&str` ke `String`; kita tidak dapat menambahkan
dua nilai `String` secara bersamaan. Namun tunggu—tipe dari `&s2` adalah
`&String`, bukan `&str`, seperti yang ditentukan pada parameter kedua `add`.
Jadi mengapa Daftar 8-18 dapat dikompilasi?

Alasan kita dapat menggunakan `&s2` dalam pemanggilan `add` adalah karena
kompiler dapat memaksa (_coerce_) argumen `&String` menjadi `&str`. Saat kita
memanggil method `add`, Rust menggunakan _deref coercion_, yang di sini mengubah
`&s2` menjadi `&s2[..]`. Kita akan membahas *deref coercion* lebih mendalam di
Bab 15. Karena `add` tidak mengambil ownership dari parameter `s`, `s2` akan
tetap menjadi `String` yang valid setelah operasi ini.

Kedua, kita dapat melihat pada tanda tangannya bahwa `add` mengambil ownership
dari `self`, karena `self` _tidak_ memiliki `&`. Ini berarti `s1` pada Daftar
8-18 akan dipindahkan (*moved*) ke dalam pemanggilan `add` dan tidak lagi
valid setelah itu. Jadi meskipun `let s3 = s1 + &s2;` terlihat seolah-olah akan
menyalin kedua string dan membuat yang baru, pernyataan ini sebenarnya
mengambil ownership dari `s1`, menambahkan salinan isi `s2`, lalu mengembalikan
ownership hasilnya. Dengan kata lain, ekspresi tersebut tampak membuat banyak
salinan padahal tidak; implementasinya lebih efisien daripada menyalin.

Jika kita perlu menggabungkan beberapa string, perilaku operator `+` menjadi
kurang praktis:

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/no-listing-01-concat-multiple-strings/src/main.rs:here}}
```

Pada titik ini, `s` akan bernilai `tic-tac-toe`. Dengan semua karakter `+` dan
`"`, sulit untuk melihat apa yang sedang terjadi. Untuk penggabungan string yang
lebih rumit, kita dapat menggunakan makro `format!` sebagai gantinya:

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/no-listing-02-format/src/main.rs:here}}
```

Kode ini juga menetapkan `s` menjadi `tic-tac-toe`. Makro `format!` bekerja
seperti `println!`, tetapi alih-alih mencetak keluaran ke layar, makro ini
mengembalikan `String` dengan isi tersebut. Versi kode yang menggunakan
`format!` jauh lebih mudah dibaca, dan kode yang dihasilkan oleh makro `format!`
menggunakan reference sehingga pemanggilan ini tidak mengambil ownership dari
parameter mana pun.

### Melakukan Pengindeksan pada String

Dalam banyak bahasa pemrograman lain, mengakses karakter individual dalam
string dengan merujuknya berdasarkan indeks adalah operasi yang valid dan umum.
Namun, jika Anda mencoba mengakses bagian dari `String` menggunakan sintaks
pengindeksan di Rust, Anda akan mendapatkan kesalahan. Perhatikan kode tidak
valid pada Daftar 8-19.

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-19/src/main.rs:here}}
```

<span class="caption">Daftar 8-19: Mencoba menggunakan sintaks pengindeksan pada
String</span>

Kode ini akan menghasilkan kesalahan berikut:

```console
{{#include ../../listings/ch08-common-collections/listing-08-19/output.txt}}
```

Kesalahan dan catatan tersebut menjelaskan semuanya: string Rust tidak
mendukung pengindeksan. Namun mengapa tidak? Untuk menjawab pertanyaan itu, kita
perlu membahas bagaimana Rust menyimpan string di memori.

#### Representasi Internal

`String` adalah pembungkus atas `Vec<u8>`. Mari kita lihat beberapa contoh
string berenkode UTF-8 yang benar dari Daftar 8-14. Pertama, yang ini:

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-14/src/main.rs:spanish}}
```

Dalam kasus ini, `len` akan bernilai 4, yang berarti vector yang menyimpan
string “Hola” memiliki panjang 4 byte. Masing-masing huruf ini memakan 1 byte
saat dienkode dalam UTF-8. Namun, baris berikut mungkin akan mengejutkan Anda.
(Perhatikan bahwa string ini dimulai dengan huruf kapital Sirilik Ze, bukan
angka Arab 3.)

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-14/src/main.rs:russian}}
```

Jika ditanya berapa panjang string ini, Anda mungkin menjawab 12. Faktanya,
jawaban Rust adalah 24: itulah jumlah byte yang dibutuhkan untuk mengenkode
“Здравствуйте” dalam UTF-8, karena setiap nilai skalar Unicode (*Unicode scalar
value*) dalam string tersebut memakan penyimpanan 2 byte. Oleh karena itu,
indeks ke dalam byte string tidak selalu berkorelasi dengan nilai skalar
Unicode yang valid. Untuk menunjukkannya, perhatikan kode Rust yang tidak
valid ini:

```rust,ignore,does_not_compile
let hello = "Здравствуйте";
let answer = &hello[0];
```

Anda sudah tahu bahwa `answer` bukanlah `З`, huruf pertama. Saat dienkode dalam
UTF-8, byte pertama dari `З` adalah `208` dan yang kedua adalah `151`, sehingga
seolah-olah `answer` seharusnya adalah `208`, tetapi `208` bukanlah karakter
yang valid jika berdiri sendiri. Mengembalikan `208` kemungkinan besar bukan
yang diinginkan pengguna jika mereka meminta huruf pertama dari string ini;
namun, hanya data itulah yang dimiliki Rust pada indeks byte 0. Pengguna
umumnya tidak menginginkan nilai byte yang dikembalikan, bahkan jika string
hanya berisi huruf Latin: jika `&"hello"[0]` merupakan kode valid yang
mengembalikan nilai byte, ia akan mengembalikan `104`, bukan `h`.

Jawabannya, kalau begitu, adalah untuk menghindari pengembalian nilai yang
tidak terduga dan menyebabkan bug yang mungkin tidak langsung ditemukan, Rust
tidak mengompilasi kode ini sama sekali dan mencegah kesalahpahaman sejak dini
dalam proses pengembangan.

#### Byte, Nilai Skalar, dan Klaster Grafem! Astaga!

Poin lain tentang UTF-8 adalah bahwa sebenarnya ada tiga cara yang relevan
untuk melihat string dari perspektif Rust: sebagai byte, nilai skalar, dan
klaster grafem (*grapheme cluster*, hal yang paling mendekati apa yang kita
sebut _huruf_).

Jika kita melihat kata bahasa Hindi “नमस्ते” yang ditulis dalam aksara
Devanagari, kata tersebut disimpan sebagai vector nilai `u8` yang terlihat
seperti ini:

```text
[224, 164, 168, 224, 164, 174, 224, 164, 184, 224, 165, 141, 224, 164, 164,
224, 165, 135]
```

Itu berjumlah 18 byte dan merupakan cara komputer pada akhirnya menyimpan data
ini. Jika kita melihatnya sebagai nilai skalar Unicode, yang merupakan tipe
`char` di Rust, byte-byte tersebut terlihat seperti ini:

```text
['न', 'म', 'स', '्', 'त', 'े']
```

Ada enam nilai `char` di sini, tetapi yang keempat dan keenam bukanlah huruf:
keduanya adalah tanda diakritik yang tidak masuk akal jika berdiri sendiri.
Terakhir, jika kita melihatnya sebagai klaster grafem, kita akan mendapatkan
apa yang disebut manusia sebagai empat huruf yang membentuk kata Hindi tersebut:

```text
["न", "म", "स्", "ते"]
```

Rust menyediakan berbagai cara untuk menafsirkan data string mentah yang
disimpan komputer sehingga setiap program dapat memilih penafsiran yang
dibutuhkannya, apa pun bahasa manusia yang digunakan dalam data tersebut.

Alasan terakhir mengapa Rust tidak mengizinkan kita melakukan pengindeksan ke
dalam `String` untuk mendapatkan sebuah karakter adalah bahwa operasi
pengindeksan diharapkan selalu memakan waktu konstan (O(1)). Namun tidak mungkin
menjamin performa tersebut pada `String`, karena Rust harus menelusuri isinya
dari awal hingga indeks tersebut untuk menentukan berapa banyak karakter valid
yang ada.

### Mengiris (Slicing) String

Melakukan pengindeksan ke dalam string sering kali merupakan ide yang buruk
karena tidak jelas apa tipe kembalian dari operasi pengindeksan string
seharusnya: nilai byte, karakter, klaster grafem, atau string slice. Oleh
karena itu, jika Anda benar-benar perlu menggunakan indeks untuk membuat string
slice, Rust meminta Anda untuk lebih spesifik.

Daripada mengindeks menggunakan `[]` dengan satu angka, Anda dapat menggunakan
`[]` dengan rentang (*range*) untuk membuat string slice yang berisi byte-byte
tertentu:

```rust
let hello = "Здравствуйте";

let s = &hello[0..4];
```

Di sini, `s` akan menjadi `&str` yang berisi 4 byte pertama dari string
tersebut. Sebelumnya, kita menyebutkan bahwa masing-masing karakter ini
berukuran 2 byte, yang berarti `s` akan bernilai `Зд`.

Jika kita mencoba mengiris hanya sebagian dari byte sebuah karakter dengan
sesuatu seperti `&hello[0..1]`, Rust akan mengalami panik pada waktu proses
(*runtime*) dengan cara yang sama seperti jika indeks yang tidak valid diakses
dalam sebuah vector:

```console
{{#include ../../listings/ch08-common-collections/output-only-01-not-char-boundary/output.txt}}
```

Anda harus menggunakan rentang untuk membuat string slice dengan hati-hati,
karena melakukannya dapat membuat program Anda crash.

### Method untuk Melakukan Iterasi pada String

Cara terbaik untuk beroperasi pada bagian-bagian string adalah dengan bersikap
eksplisit mengenai apakah Anda menginginkan karakter atau byte. Untuk nilai
skalar Unicode individual, gunakan method `chars`. Memanggil `chars` pada “Зд”
memisahkan dan mengembalikan dua nilai bertipe `char`, dan Anda dapat melakukan
iterasi pada hasilnya untuk mengakses setiap elemen:

```rust
for c in "Зд".chars() {
    println!("{c}");
}
```

Kode ini akan mencetak keluaran berikut:

```text
З
д
```

Sebagai alternatif, method `bytes` mengembalikan setiap byte mentah, yang
mungkin sesuai untuk domain Anda:

```rust
for b in "Зд".bytes() {
    println!("{b}");
}
```

Kode ini akan mencetak empat byte yang membentuk string ini:

```text
208
151
208
180
```

Namun pastikan untuk mengingat bahwa nilai skalar Unicode yang valid dapat
terdiri dari lebih dari 1 byte.

Mendapatkan klaster grafem dari string seperti pada aksara Devanagari bersifat
kompleks, sehingga fungsionalitas ini tidak disediakan oleh pustaka standar.
Crate tersedia di [crates.io](https://crates.io/)<!-- ignore --> jika ini
adalah fungsionalitas yang Anda butuhkan.

### String Tidak Sesederhana Itu

Singkatnya, string itu rumit. Bahasa pemrograman yang berbeda membuat pilihan
yang berbeda tentang cara menyajikan kerumitan ini kepada programmer. Rust
telah memilih untuk menjadikan penanganan data `String` yang benar sebagai
perilaku bawaan untuk semua program Rust, yang berarti programmer harus lebih
memikirkan penanganan data UTF-8 sejak awal. Pertukaran (*trade-off*) ini
mengekspos lebih banyak kerumitan string daripada yang tampak dalam bahasa
pemrograman lain, tetapi ini mencegah Anda harus menangani kesalahan yang
melibatkan karakter non-ASCII di kemudian hari dalam siklus hidup pengembangan
Anda.

Kabar baiknya adalah pustaka standar menawarkan banyak fungsionalitas yang
dibangun di atas tipe `String` dan `&str` untuk membantu menangani situasi rumit
ini dengan benar. Pastikan untuk memeriksa dokumentasi untuk method-method
berguna seperti `contains` untuk mencari di dalam string dan `replace` untuk
mengganti bagian string dengan string lain.

Mari kita beralih ke sesuatu yang sedikit kurang rumit: hash map!
