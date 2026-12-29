## Semua Tempat Pola Dapat Digunakan

Pola muncul di sejumlah tempat di Rust, dan Anda telah banyak menggunakannya
tanpa menyadarinya! Bagian ini membahas semua tempat di mana pola valid
digunakan.

### Lengan `match`

Seperti yang dibahas di Bab 6, kita menggunakan pola pada lengan-lengan ekspresi
`match`. Secara formal, ekspresi `match` didefinisikan sebagai kata kunci
`match`, nilai yang akan dicocokkan, dan satu atau lebih lengan pencocokan yang
terdiri dari sebuah pola serta ekspresi yang dijalankan jika nilai cocok dengan
pola lengan tersebut, seperti ini:

```text
match VALUE {
    PATTERN => EXPRESSION,
    PATTERN => EXPRESSION,
    PATTERN => EXPRESSION,
}
```

Sebagai contoh, berikut adalah ekspresi `match` dari Daftar 6-5 yang
mencocokkan nilai `Option<i32>` dalam variabel `x`:

```rust,ignore
match x {
    None => None,
    Some(i) => Some(i + 1),
}
```

Pola dalam ekspresi `match` ini adalah `None` dan `Some(i)` di sebelah kiri
masing-masing tanda panah.

Salah satu syarat ekspresi `match` adalah sifatnya harus _exhaustive_
(menyeluruh), artinya semua kemungkinan nilai dalam ekspresi `match` harus
ditangani. Salah satu cara untuk memastikan Anda telah mencakup setiap
kemungkinan adalah dengan memiliki pola penampung (_catchall_) untuk lengan
terakhir: misalnya, nama variabel yang cocok dengan nilai apa pun tidak akan
pernah gagal sehingga mencakup setiap kasus yang tersisa.

Pola khusus `_` akan cocok dengan apa saja, tetapi tidak pernah mengikat ke
variabel mana pun, sehingga sering digunakan pada lengan `match` terakhir.
Pola `_` berguna ketika Anda ingin mengabaikan nilai apa pun yang tidak
ditentukan, misalnya. Kita akan membahas pola `_` secara lebih rinci di bagian
[“Mengabaikan Nilai dalam Pola”][ignoring-values-in-a-pattern]<!-- ignore -->
nanti di bab ini.

### Ekspresi Kondisional `if let`

Di Bab 6 kita membahas cara menggunakan ekspresi `if let` terutama sebagai cara
yang lebih singkat untuk menulis padanan `match` yang hanya mencocokkan satu
kasus. Secara opsional, `if let` dapat memiliki pasangan `else` yang berisi kode
untuk dijalankan jika pola dalam `if let` tidak cocok.

Daftar 18-1 menunjukkan bahwa Anda juga dapat menggabungkan ekspresi `if let`,
`else if`, dan `else if let`. Melakukan hal ini memberi kita lebih banyak
fleksibilitas dibandingkan ekspresi `match` yang hanya dapat mengekspresikan
satu nilai untuk dibandingkan dengan pola-pola. Selain itu, Rust tidak
mengharuskan kondisi dalam rangkaian lengan `if let`, `else if`, `else if let`
saling berhubungan satu sama lain.

Kode pada Daftar 18-1 menentukan warna latar belakang Anda berdasarkan
serangkaian pemeriksaan untuk beberapa kondisi. Untuk contoh ini, kami telah
membuat variabel dengan nilai yang di-*hardcode* yang pada program nyata
mungkin diterima dari input pengguna.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-01/src/main.rs}}
```

<span class="caption">Daftar 18-1: Menggabungkan `if let`, `else if`,
`else if let`, dan `else`</span>

Jika pengguna menentukan warna favorit, warna tersebut digunakan sebagai latar
belakang. Jika tidak ada warna favorit yang ditentukan dan hari ini adalah
Selasa, warna latar belakangnya adalah hijau. Jika tidak, apabila pengguna
menentukan usianya sebagai string dan kita berhasil mem-parsing-nya sebagai
angka, warnanya bisa ungu atau oranye bergantung pada nilai angka tersebut. Jika
tidak ada kondisi yang terpenuhi, warna latar belakangnya adalah biru.

Struktur kondisional ini memungkinkan kita mendukung kebutuhan yang kompleks.
Dengan nilai yang di-*hardcode* di sini, contoh ini akan mencetak `Using purple
as the background color`.

Anda dapat melihat bahwa `if let` juga dapat memperkenalkan variabel yang
di-*shadow* dengan cara yang sama seperti lengan `match`: baris `if let Ok(age)
= age` memperkenalkan variabel `age` baru yang membayangi (*shadow*) variabel
sebelumnya, yang berisi nilai di dalam varian `Ok`. Ini berarti kita perlu
menempatkan kondisi `if age > 30` di dalam blok tersebut: kita tidak dapat
menggabungkan kedua kondisi ini menjadi `if let Ok(age) = age && age > 30`.
Variabel `age` yang di-*shadow* yang ingin kita bandingkan dengan 30 belum
berlaku sampai cakupan baru dimulai dengan tanda kurung kurawal.

Kelemahan menggunakan ekspresi `if let` adalah kompiler tidak memeriksa
kelengkapan (*exhaustiveness*), sedangkan pada ekspresi `match` hal itu
diperiksa. Jika kita menghilangkan blok `else` terakhir dan karenanya melewatkan
penanganan beberapa kasus, kompiler tidak akan memperingatkan kita tentang
kemungkinan bug logika tersebut.

### Loop Kondisional `while let`

Mirip konstruksinya dengan `if let`, loop kondisional `while let` memungkinkan
loop `while` berjalan selama suatu pola terus cocok. Pada Daftar 18-2 kita
menulis loop `while let` yang menggunakan vector sebagai stack dan mencetak
nilai-nilai dalam vector dengan urutan terbalik dari urutan saat nilai tersebut
dimasukkan.

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-02/src/main.rs:here}}
```

<span class="caption">Daftar 18-2: Menggunakan loop `while let` untuk mencetak
nilai selama `stack.pop()` mengembalikan `Some`</span>

Contoh ini mencetak 3, 2, lalu 1. Method `pop` mengambil elemen terakhir dari
vector dan mengembalikan `Some(value)`. Jika vector kosong, `pop` mengembalikan
`None`. Loop `while` terus menjalankan kode di dalam bloknya selama `pop`
mengembalikan `Some`. Ketika `pop` mengembalikan `None`, loop berhenti. Kita
dapat menggunakan `while let` untuk mengeluarkan setiap elemen dari stack kita.

### Loop `for`

Dalam loop `for`, nilai yang langsung mengikuti kata kunci `for` adalah sebuah
pola. Misalnya, pada `for x in y`, `x` adalah polanya. Daftar 18-3 menunjukkan
cara menggunakan pola dalam loop `for` untuk mendestrukturisasi, atau memecah,
sebuah tuple sebagai bagian dari loop `for`.

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-03/src/main.rs:here}}
```

<span class="caption">Daftar 18-3: Menggunakan pola dalam loop `for` untuk
mendestrukturisasi tuple</span>

Kode pada Daftar 18-3 akan mencetak output berikut:

```console
{{#include ../../listings/ch18-patterns-and-matching/listing-18-03/output.txt}}
```

Kita mengadaptasi iterator menggunakan method `enumerate` sehingga menghasilkan
sebuah nilai beserta indeks untuk nilai tersebut, yang ditempatkan ke dalam
tuple. Nilai pertama yang dihasilkan adalah tuple `(0, 'a')`. Ketika nilai ini
dicocokkan dengan pola `(index, value)`, `index` akan bernilai `0` dan `value`
akan bernilai `'a'`, mencetak baris pertama dari output.

### Pernyataan `let`

Sebelum bab ini, kita hanya membahas secara eksplisit penggunaan pola dengan
`match` dan `if let`, namun faktanya kita telah menggunakan pola di tempat lain
juga, termasuk dalam pernyataan `let`. Sebagai contoh, perhatikan penetapan
variabel sederhana dengan `let` ini:

```rust
let x = 5;
```

Setiap kali Anda menggunakan pernyataan `let` seperti ini, Anda sebenarnya
telah menggunakan pola, meskipun Anda mungkin tidak menyadarinya! Secara lebih
formal, pernyataan `let` terlihat seperti ini:

```text
let PATTERN = EXPRESSION;
```

Dalam pernyataan seperti `let x = 5;` dengan nama variabel di posisi `PATTERN`,
nama variabel tersebut hanyalah bentuk pola yang sangat sederhana. Rust
membandingkan ekspresi dengan pola dan menetapkan nama apa pun yang
ditemukannya. Jadi dalam contoh `let x = 5;`, `x` adalah pola yang berarti
“ikat apa yang cocok di sini ke variabel `x`.” Karena nama `x` adalah
keseluruhan pola, pola ini secara efektif berarti “ikat semuanya ke variabel
`x`, apa pun nilainya.”

Untuk melihat aspek pencocokan pola dari `let` secara lebih jelas, perhatikan
Daftar 18-4, yang menggunakan pola dengan `let` untuk mendestrukturisasi
sebuah tuple.

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-04/src/main.rs:here}}
```

<span class="caption">Daftar 18-4: Menggunakan pola untuk mendestrukturisasi
tuple dan membuat tiga variabel sekaligus</span>

Di sini, kita mencocokkan tuple dengan sebuah pola. Rust membandingkan nilai
`(1, 2, 3)` dengan pola `(x, y, z)` dan melihat bahwa nilainya cocok dengan
pola, sehingga Rust mengikat `1` ke `x`, `2` ke `y`, dan `3` ke `z`. Anda dapat
membayangkan pola tuple ini sebagai penyarangan tiga pola variabel individual
di dalamnya.

Jika jumlah elemen dalam pola tidak cocok dengan jumlah elemen dalam tuple,
tipe keseluruhannya tidak akan cocok dan kita akan mendapatkan error kompiler.
Sebagai contoh, Daftar 18-5 menunjukkan upaya mendestrukturisasi tuple dengan
tiga elemen ke dalam dua variabel, yang tidak akan berhasil.

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-05/src/main.rs:here}}
```

<span class="caption">Daftar 18-5: Membangun pola secara keliru dengan jumlah
variabel yang tidak cocok dengan jumlah elemen dalam tuple</span>

Mencoba mengompilasi kode ini menghasilkan error tipe berikut:

```console
{{#include ../../listings/ch18-patterns-and-matching/listing-18-05/output.txt}}
```

Untuk memperbaiki error tersebut, kita dapat mengabaikan satu atau lebih nilai
dalam tuple menggunakan `_` atau `..`, seperti yang akan Anda lihat di bagian
[“Mengabaikan Nilai dalam Pola”][ignoring-values-in-a-pattern]<!-- ignore -->.
Jika masalahnya adalah kita memiliki terlalu banyak variabel dalam pola,
solusinya adalah mencocokkan tipenya dengan menghapus variabel sehingga jumlah
variabel sama dengan jumlah elemen dalam tuple.

### Parameter Fungsi

Parameter fungsi juga dapat berupa pola. Kode pada Daftar 18-6, yang
mendeklarasikan fungsi bernama `foo` yang menerima satu parameter bernama `x`
bertipe `i32`, seharusnya sekarang sudah terlihat familiar.

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-06/src/main.rs:here}}
```

<span class="caption">Daftar 18-6: Signature fungsi menggunakan pola pada
parameternya</span>

Bagian `x` adalah sebuah pola! Seperti yang kita lakukan dengan `let`, kita
dapat mencocokkan tuple pada argumen fungsi dengan pola tersebut. Daftar 18-7
memecah nilai-nilai dalam sebuah tuple saat kita meneruskannya ke sebuah
fungsi.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-07/src/main.rs}}
```

<span class="caption">Daftar 18-7: Fungsi dengan parameter yang
mendestrukturisasi sebuah tuple</span>

Kode ini mencetak `Current location: (3, 5)`. Nilai `&(3, 5)` cocok dengan
pola `&(x, y)`, sehingga `x` bernilai `3` dan `y` bernilai `5`.

Kita juga dapat menggunakan pola dalam daftar parameter closure dengan cara yang
sama seperti pada daftar parameter fungsi, karena closure mirip dengan fungsi,
seperti yang dibahas di Bab 13.

Sampai di sini, Anda telah melihat beberapa cara menggunakan pola, tetapi pola
tidak bekerja sama di setiap tempat kita dapat menggunakannya. Di beberapa
tempat, pola harus bersifat *irrefutable* (tidak dapat disanggah); dalam situasi
lain, pola dapat bersifat *refutable* (dapat disanggah). Kita akan membahas
kedua konsep ini selanjutnya.

[ignoring-values-in-a-pattern]: ch18-03-pattern-syntax.html#mengabaikan-nilai-dalam-pola
