<!-- Old heading. Do not remove or links may break. -->

<a id="the-match-control-flow-operator"></a>

## Konstruk Aliran Kontrol `match`

Rust memiliki konstruk aliran kontrol yang sangat kuat bernama `match` yang
memungkinkan Anda membandingkan sebuah nilai dengan serangkaian pola lalu
mengeksekusi kode berdasarkan pola mana yang cocok. Pola dapat terdiri atas
nilai literal, nama variabel, wildcard, dan banyak hal lainnya; [Bab
18][ch18-00-patterns]<!-- ignore --> membahas berbagai jenis pola dan apa yang
dilakukannya. Kekuatan `match` berasal dari daya ungkap pola serta fakta bahwa
kompiler memastikan semua kemungkinan kasus telah ditangani.

Bayangkan ekspresi `match` seperti mesin penyortir koin: koin-koin meluncur
menuruni jalur dengan lubang-lubang berukuran berbeda di sepanjang jalurnya,
dan setiap koin jatuh melalui lubang pertama yang ditemuinya yang sesuai
dengan ukurannya. Dengan cara yang sama, nilai melewati setiap pola dalam
`match`, dan pada pola pertama di mana nilai tersebut “cocok,” nilai itu masuk
ke blok kode yang terkait untuk digunakan selama eksekusi.

Bicara soal koin, mari kita jadikan koin sebagai contoh penggunaan `match`!
Kita dapat menulis sebuah fungsi yang menerima koin AS yang tidak diketahui
dan, dengan cara yang mirip seperti mesin penghitung tersebut, menentukan koin
apakah itu serta mengembalikan nilainya dalam sen, seperti yang ditunjukkan
pada Daftar 6-3.

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/listing-06-03/src/main.rs:here}}
```

<span class="caption">Daftar 6-3: Sebuah enum dan ekspresi `match` yang
memiliki varian-varian enum tersebut sebagai polanya</span>

Mari kita uraikan `match` dalam fungsi `value_in_cents`. Pertama, kita
menuliskan kata kunci `match` diikuti oleh sebuah ekspresi, yang dalam kasus
ini adalah nilai `coin`. Ini terlihat sangat mirip dengan ekspresi kondisional
yang digunakan bersama `if`, tetapi ada perbedaan besar: pada `if`, kondisinya
harus mengevaluasi ke nilai Boolean, sedangkan di sini ekspresinya bisa
bertipe apa saja. Tipe `coin` dalam contoh ini adalah enum `Coin` yang kita
definisikan pada baris pertama.

Berikutnya adalah lengan-lengan (_arms_) `match`. Sebuah lengan memiliki dua
bagian: sebuah pola dan beberapa kode. Lengan pertama di sini memiliki pola
berupa nilai `Coin::Penny` dan kemudian operator `=>` yang memisahkan pola dari
kode yang akan dijalankan. Kode dalam kasus ini hanyalah nilai `1`. Setiap
lengan dipisahkan dari lengan berikutnya dengan koma.

Ketika ekspresi `match` dieksekusi, ia membandingkan nilai yang dihasilkan
dengan pola dari setiap lengan secara berurutan. Jika sebuah pola cocok dengan
nilai tersebut, kode yang terkait dengan pola itu dieksekusi. Jika pola itu
tidak cocok dengan nilainya, eksekusi berlanjut ke lengan berikutnya, persis
seperti dalam mesin penyortir koin. Kita dapat memiliki sebanyak mungkin lengan
yang kita butuhkan: pada Daftar 6-3, `match` kita memiliki empat lengan.

Kode yang terkait dengan setiap lengan adalah sebuah ekspresi, dan nilai hasil
dari ekspresi pada lengan yang cocok merupakan nilai yang dikembalikan untuk
keseluruhan ekspresi `match`.

Biasanya kita tidak menggunakan tanda kurung kurawal jika kode lengan match
singkat, seperti pada Daftar 6-3 di mana setiap lengan hanya mengembalikan
sebuah nilai. Jika Anda ingin menjalankan beberapa baris kode dalam sebuah
lengan match, Anda harus menggunakan tanda kurung kurawal, dan koma setelah
lengan tersebut menjadi opsional. Misalnya, kode berikut mencetak “Lucky penny!”
setiap kali method tersebut dipanggil dengan `Coin::Penny`, tetapi tetap
mengembalikan nilai terakhir dari blok tersebut, yaitu `1`:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-08-match-arm-multiple-lines/src/main.rs:here}}
```

### Pola yang Mengikat ke Nilai

Fitur lain yang berguna dari lengan match adalah bahwa lengan match dapat
mengikat ke bagian-bagian nilai yang cocok dengan pola. Inilah cara kita
mengekstrak nilai dari varian enum.

Sebagai contoh, mari kita ubah salah satu varian enum kita untuk menyimpan data
di dalamnya. Dari tahun 1999 hingga 2008, Amerika Serikat mencetak koin quarter
dengan desain berbeda untuk masing-masing dari 50 negara bagian di salah satu
sisinya. Tidak ada koin lain yang memiliki desain negara bagian, jadi hanya
quarter yang memiliki nilai tambahan ini. Kita dapat menambahkan informasi ini
ke `enum` kita dengan mengubah varian `Quarter` agar menyertakan nilai
`UsState` yang disimpan di dalamnya, seperti yang telah kita lakukan pada
Daftar 6-4.

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/listing-06-04/src/main.rs:here}}
```

<span class="caption">Daftar 6-4: Enum `Coin` di mana varian `Quarter` juga
menyimpan nilai `UsState`</span>

Mari kita bayangkan seorang teman sedang mencoba mengoleksi koin quarter dari
ke-50 negara bagian. Sambil menyortir uang receh berdasarkan jenis koinnya,
kita juga akan menyebutkan nama negara bagian yang terkait dengan setiap
quarter sehingga jika teman kita belum memilikinya, ia dapat menambahkannya ke
koleksinya.

Dalam ekspresi match untuk kode ini, kita menambahkan variabel bernama `state`
pada pola yang mencocokkan nilai varian `Coin::Quarter`. Ketika
`Coin::Quarter` cocok, variabel `state` akan terikat ke nilai negara bagian
dari quarter tersebut. Kemudian kita dapat menggunakan `state` dalam kode untuk
lengan tersebut, seperti ini:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-09-variable-in-pattern/src/main.rs:here}}
```

Jika kita memanggil `value_in_cents(Coin::Quarter(UsState::Alaska))`, `coin`
akan bernilai `Coin::Quarter(UsState::Alaska)`. Ketika kita membandingkan nilai
tersebut dengan setiap lengan match, tidak ada yang cocok sampai kita mencapai
`Coin::Quarter(state)`. Pada titik itu, pengikatan untuk `state` akan bernilai
`UsState::Alaska`. Kita kemudian dapat menggunakan pengikatan tersebut dalam
ekspresi `println!`, sehingga berhasil mendapatkan nilai negara bagian di dalam
varian enum `Coin` untuk `Quarter`.

### Mencocokkan dengan `Option<T>`

Pada bagian sebelumnya, kita ingin mengeluarkan nilai `T` di dalam kasus `Some`
saat menggunakan `Option<T>`; kita juga dapat menangani `Option<T>` menggunakan
`match`, seperti yang kita lakukan dengan enum `Coin`! Alih-alih membandingkan
koin, kita akan membandingkan varian-varian `Option<T>`, tetapi cara kerja
ekspresi `match` tetap sama.

Misalkan kita ingin menulis sebuah fungsi yang menerima `Option<i32>` dan, jika
ada nilai di dalamnya, menambahkan 1 ke nilai tersebut. Jika tidak ada nilai
di dalamnya, fungsi tersebut harus mengembalikan nilai `None` dan tidak mencoba
melakukan operasi apa pun.

Fungsi ini sangat mudah ditulis, berkat `match`, dan akan terlihat seperti
Daftar 6-5.

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:here}}
```

<span class="caption">Daftar 6-5: Fungsi yang menggunakan ekspresi `match` pada
sebuah `Option<i32>`</span>

Mari kita telaah eksekusi pertama dari `plus_one` secara lebih rinci. Ketika
kita memanggil `plus_one(five)`, variabel `x` di dalam badan `plus_one` akan
memiliki nilai `Some(5)`. Kita kemudian membandingkannya dengan setiap lengan
match:

```rust,ignore
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:first_arm}}
```

Nilai `Some(5)` tidak cocok dengan pola `None`, jadi kita lanjut ke lengan
berikutnya:

```rust,ignore
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:second_arm}}
```

Apakah `Some(5)` cocok dengan `Some(i)`? Cocok! Kita memiliki varian yang sama.
`i` terikat ke nilai yang terkandung dalam `Some`, sehingga `i` mengambil nilai
`5`. Kode di dalam lengan match tersebut kemudian dieksekusi, sehingga kita
menambahkan 1 ke nilai `i` dan membuat nilai `Some` baru dengan jumlah total
`6` di dalamnya.

Sekarang mari kita lihat pemanggilan kedua dari `plus_one` pada Daftar 6-5, di
mana `x` adalah `None`. Kita masuk ke `match` dan membandingkannya dengan lengan
pertama:

```rust,ignore
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:first_arm}}
```

Cocok! Tidak ada nilai yang bisa ditambahkan, sehingga program berhenti dan
mengembalikan nilai `None` di sisi kanan `=>`. Karena lengan pertama sudah
cocok, tidak ada lengan lain yang dibandingkan.

Menggabungkan `match` dan enum berguna dalam banyak situasi. Anda akan sering
melihat pola ini dalam kode Rust: melakukan `match` terhadap enum, mengikat
variabel ke data di dalamnya, lalu mengeksekusi kode berdasarkan data tersebut.
Awalnya mungkin terasa agak rumit, tetapi begitu terbiasa, Anda akan berharap
fitur ini ada di semua bahasa pemrograman. Ini secara konsisten menjadi
favorit pengguna.

### Match Bersifat Menyeluruh (_Exhaustive_)

Ada satu aspek lain dari `match` yang perlu kita bahas: pola pada lengan-lengan
harus mencakup semua kemungkinan. Pertimbangkan versi fungsi `plus_one` kita
berikut ini, yang memiliki bug dan tidak akan terkompilasi:

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-10-non-exhaustive-match/src/main.rs:here}}
```

Kita tidak menangani kasus `None`, sehingga kode ini akan menyebabkan bug.
Untungnya, ini adalah bug yang diketahui Rust cara menangkapnya. Jika kita
mencoba mengompilasi kode ini, kita akan mendapatkan kesalahan berikut:

```console
{{#include ../../listings/ch06-enums-and-pattern-matching/no-listing-10-non-exhaustive-match/output.txt}}
```

Rust mengetahui bahwa kita tidak mencakup setiap kasus yang mungkin, dan bahkan
mengetahui pola mana yang kita lupakan! Match di Rust bersifat menyeluruh
(_exhaustive_): kita harus menghabiskan setiap kemungkinan terakhir agar kode
menjadi valid. Khususnya dalam kasus `Option<T>`, ketika Rust mencegah kita
lupa menangani kasus `None` secara eksplisit, ia melindungi kita dari asumsi
bahwa kita memiliki nilai padahal mungkin saja kita memiliki null, sehingga
kesalahan bernilai satu miliar dolar yang dibahas sebelumnya menjadi mustahil
terjadi.

### Pola Penangkap Semua (_Catch-all_) dan Placeholder `_`

Dengan menggunakan enum, kita juga dapat mengambil tindakan khusus untuk
beberapa nilai tertentu, tetapi untuk semua nilai lainnya mengambil satu
tindakan default. Bayangkan kita sedang mengimplementasikan sebuah permainan di
mana, jika Anda melempar dadu dan mendapat angka 3, pemain Anda tidak bergerak,
melainkan mendapatkan topi mewah baru. Jika Anda mendapat angka 7, pemain Anda
kehilangan topi mewah. Untuk semua nilai lainnya, pemain Anda bergerak sebanyak
jumlah petak tersebut di papan permainan. Berikut adalah `match` yang
mengimplementasikan logika tersebut, dengan hasil lemparan dadu ditulis tetap
alih-alih nilai acak, dan semua logika lain direpresentasikan oleh fungsi tanpa
badan karena implementasi sebenarnya berada di luar cakupan contoh ini:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-15-binding-catchall/src/main.rs:here}}
```

Untuk dua lengan pertama, polanya adalah nilai literal `3` dan `7`. Untuk
lengan terakhir yang mencakup setiap nilai lain yang mungkin, polanya adalah
variabel yang kita pilih bernama `other`. Kode yang berjalan untuk lengan
`other` menggunakan variabel tersebut dengan meneruskannya ke fungsi
`move_player`.

Kode ini terkompilasi, meskipun kita belum mencantumkan semua kemungkinan
nilai yang dapat dimiliki `u8`, karena pola terakhir akan mencocokkan semua
nilai yang tidak tercantum secara spesifik. Pola penangkap semua (_catch-all_)
ini memenuhi persyaratan bahwa `match` harus bersifat menyeluruh. Perhatikan
bahwa kita harus menempatkan lengan catch-all di bagian terakhir karena pola
dievaluasi secara berurutan. Jika kita menempatkan lengan catch-all lebih awal,
lengan-lengan lainnya tidak akan pernah berjalan, sehingga Rust akan memberi
peringatan jika kita menambahkan lengan setelah catch-all!

Rust juga memiliki pola yang dapat kita gunakan ketika kita menginginkan
catch-all tetapi tidak ingin _menggunakan_ nilai dalam pola catch-all tersebut:
`_` adalah pola khusus yang cocok dengan nilai apa pun dan tidak mengikat ke
nilai tersebut. Ini memberi tahu Rust bahwa kita tidak akan menggunakan
nilainya, sehingga Rust tidak akan memberi peringatan tentang variabel yang
tidak digunakan.

Mari kita ubah aturan permainan: sekarang, jika Anda melempar apa pun selain 3
atau 7, Anda harus melempar dadu lagi. Kita tidak lagi perlu menggunakan nilai
catch-all tersebut, sehingga kita dapat mengubah kode kita untuk menggunakan
`_` alih-alih variabel bernama `other`:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-16-underscore-catchall/src/main.rs:here}}
```

Contoh ini juga memenuhi persyaratan menyeluruh karena kita secara eksplisit
mengabaikan semua nilai lainnya di lengan terakhir; kita tidak melupakan apa
pun.

Terakhir, kita akan mengubah aturan permainan sekali lagi sehingga tidak ada
hal lain yang terjadi pada giliran Anda jika Anda melempar apa pun selain 3
atau 7. Kita dapat menyatakannya dengan menggunakan nilai unit (tipe tuple
kosong yang kita sebutkan di bagian [“Tipe Tuple”][tuples]<!-- ignore -->)
sebagai kode yang menyertai lengan `_`:

```rust
{{#rustdoc_include ../../listings/ch06-enums-and-pattern-matching/no-listing-17-underscore-unit/src/main.rs:here}}
```

Di sini, kita memberi tahu Rust secara eksplisit bahwa kita tidak akan
menggunakan nilai lain apa pun yang tidak cocok dengan pola di lengan
sebelumnya, dan kita tidak ingin menjalankan kode apa pun dalam kasus ini.

Masih ada lagi tentang pola dan pencocokan yang akan kita bahas di [Bab
18][ch18-00-patterns]<!-- ignore -->. Untuk saat ini, kita akan beralih ke
sintaks `if let`, yang dapat berguna dalam situasi di mana ekspresi `match`
terasa agak terlalu panjang.

[tuples]: ch03-02-data-types.html#tipe-tuple
[ch18-00-patterns]: ch18-00-patterns.html
