## Sanggahan: Apakah suatu Pola Mungkin Gagal Mencocokkan

Pola hadir dalam dua bentuk: *refutable* (dapat disanggah) dan *irrefutable*
(tidak dapat disanggah). Pola yang akan cocok untuk setiap nilai yang mungkin
diteruskan disebut _irrefutable_. Contohnya adalah `x` pada pernyataan
`let x = 5;` karena `x` cocok dengan apa saja sehingga tidak mungkin gagal
mencocokkan. Pola yang dapat gagal mencocokkan untuk beberapa nilai yang mungkin
ada disebut _refutable_. Contohnya adalah `Some(x)` dalam ekspresi
`if let Some(x) = a_value` karena jika nilai dalam variabel `a_value` adalah
`None` alih-alih `Some`, pola `Some(x)` tidak akan cocok.

Parameter fungsi, pernyataan `let`, dan loop `for` hanya dapat menerima pola
*irrefutable*, karena program tidak dapat melakukan sesuatu yang bermakna
ketika nilai tidak cocok. Ekspresi `if let` dan `while let` menerima pola
*refutable* maupun *irrefutable*, tetapi kompiler memberikan peringatan terhadap
pola *irrefutable* karena menurut definisinya ekspresi tersebut dimaksudkan
untuk menangani kemungkinan kegagalan: fungsionalitas sebuah kondisional terletak
pada kemampuannya bertindak berbeda bergantung pada keberhasilan atau kegagalan.

Secara umum, Anda seharusnya tidak perlu khawatir tentang perbedaan antara pola
*refutable* dan *irrefutable*; namun, Anda memang perlu memahami konsep
sanggahan (*refutability*) sehingga Anda dapat merespons ketika melihatnya
dalam pesan error. Dalam kasus tersebut, Anda perlu mengubah pola atau konstruk
tempat Anda menggunakan pola tersebut, bergantung pada perilaku kode yang
diinginkan.

Mari kita lihat contoh apa yang terjadi ketika kita mencoba menggunakan pola
*refutable* di tempat yang mewajibkan pola *irrefutable* oleh Rust dan
sebaliknya. Daftar 18-8 menunjukkan pernyataan `let`, tetapi untuk polanya kita
menentukan `Some(x)`, sebuah pola *refutable*. Seperti yang mungkin Anda duga,
kode ini tidak akan terkompilasi.

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-08/src/main.rs:here}}
```

<span class="caption">Daftar 18-8: Mencoba menggunakan pola *refutable* dengan
`let`</span>

Jika `some_option_value` bernilai `None`, nilai tersebut akan gagal cocok dengan
pola `Some(x)`, yang berarti polanya bersifat *refutable*. Namun, pernyataan
`let` hanya dapat menerima pola *irrefutable* karena tidak ada hal valid yang
dapat dilakukan kode dengan nilai `None`. Pada waktu kompilasi, Rust akan
mengeluh bahwa kita mencoba menggunakan pola *refutable* di tempat yang
mewajibkan pola *irrefutable*:

```console
{{#include ../../listings/ch18-patterns-and-matching/listing-18-08/output.txt}}
```

Karena kita tidak mencakup (dan tidak bisa mencakup!) setiap nilai yang valid
dengan pola `Some(x)`, Rust dengan tepat menghasilkan error kompiler.

Jika kita memiliki pola *refutable* di tempat yang membutuhkan pola
*irrefutable*, kita dapat memperbaikinya dengan mengubah kode yang menggunakan
pola tersebut: alih-alih menggunakan `let`, kita dapat menggunakan `if let`.
Dengan begitu jika pola tidak cocok, kode cukup melewati kode di dalam tanda
kurung kurawal, memberinya cara untuk melanjutkan secara valid. Daftar 18-9
menunjukkan cara memperbaiki kode pada Daftar 18-8.

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-09/src/main.rs:here}}
```

<span class="caption">Daftar 18-9: Menggunakan `if let` dan sebuah blok dengan
pola *refutable* alih-alih `let`</span>

Kita telah memberi jalan keluar pada kode! Kode ini sepenuhnya valid, meskipun
ini berarti kita tidak dapat menggunakan pola *irrefutable* tanpa menerima
kesalahan. Jika kita memberi `if let` sebuah pola yang akan selalu cocok,
seperti `x`, sebagaimana ditunjukkan pada Daftar 18-10, kompiler akan
memberikan peringatan.

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-10/src/main.rs:here}}
```

<span class="caption">Daftar 18-10: Mencoba menggunakan pola *irrefutable*
dengan `if let`</span>

Rust mengeluh bahwa tidak masuk akal menggunakan `if let` dengan pola
*irrefutable*:

```console
{{#include ../../listings/ch18-patterns-and-matching/listing-18-10/output.txt}}
```

Untuk alasan ini, lengan `match` harus menggunakan pola *refutable*, kecuali
untuk lengan terakhir, yang sebaiknya mencocokkan nilai apa pun yang tersisa
dengan pola *irrefutable*. Rust mengizinkan kita menggunakan pola *irrefutable*
dalam `match` yang hanya memiliki satu lengan, tetapi sintaks ini tidak
terlalu berguna dan dapat digantikan dengan pernyataan `let` yang lebih
sederhana.

Sekarang setelah Anda mengetahui tempat menggunakan pola serta perbedaan antara
pola *refutable* dan *irrefutable*, mari kita bahas semua sintaks yang dapat
kita gunakan untuk membuat pola.
