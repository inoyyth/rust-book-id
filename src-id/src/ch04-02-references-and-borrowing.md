## Reference dan Borrowing

Masalah pada kode tuple di Daftar 4-5 adalah kita harus mengembalikan `String`
ke fungsi pemanggil agar kita masih dapat menggunakan `String` tersebut setelah
memanggil `calculate_length`, karena `String` telah di-move ke dalam
`calculate_length`. Sebagai gantinya, kita dapat memberikan sebuah reference ke
nilai `String` tersebut. Sebuah _reference_ mirip dengan pointer karena ia
adalah alamat yang dapat kita ikuti untuk mengakses data yang tersimpan di
alamat tersebut; data itu dimiliki oleh variabel lain. Tidak seperti pointer,
sebuah reference dijamin menunjuk ke nilai yang valid dari tipe tertentu selama
masa hidup reference tersebut.

Berikut adalah cara Anda mendefinisikan dan menggunakan fungsi
`calculate_length` yang memiliki reference ke suatu objek sebagai parameter,
alih-alih mengambil ownership dari nilai tersebut:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-07-reference/src/main.rs:all}}
```

Pertama, perhatikan bahwa semua kode tuple pada deklarasi variabel dan nilai
kembalian fungsi telah hilang. Kedua, perhatikan bahwa kita meneruskan `&s1` ke
dalam `calculate_length` dan, dalam definisinya, kita menerima `&String`
alih-alih `String`. Tanda ampersand ini merepresentasikan _reference_, dan
memungkinkan Anda merujuk ke suatu nilai tanpa mengambil ownership-nya. Gambar
4-5 menggambarkan konsep ini.

<img alt="Tiga tabel: tabel untuk s hanya berisi pointer ke tabel untuk s1.
Tabel untuk s1 berisi data stack untuk s1 dan menunjuk ke data string di
heap." src="img/trpl04-05.svg" class="center" />

<span class="caption">Gambar 4-5: Diagram `&String s` yang menunjuk ke `String
s1`</span>

> Catatan: Kebalikan dari referencing menggunakan `&` adalah _dereferencing_,
> yang dilakukan dengan operator dereference, `*`. Kita akan melihat beberapa
> penggunaan operator dereference di Bab 8 dan membahas detail dereferencing di
> Bab 15.

Mari kita lihat lebih dekat pemanggilan fungsi di sini:

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-07-reference/src/main.rs:here}}
```

Sintaks `&s1` memungkinkan kita membuat reference yang _merujuk_ ke nilai `s1`
tetapi tidak memilikinya. Karena tidak memilikinya, nilai yang ditunjuknya
tidak akan di-drop ketika reference tersebut berhenti digunakan.

Demikian pula, signature fungsi menggunakan `&` untuk menunjukkan bahwa tipe
parameter `s` adalah sebuah reference. Mari kita tambahkan beberapa anotasi
penjelasan:

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-08-reference-with-annotations/src/main.rs:here}}
```

Cakupan di mana variabel `s` valid sama dengan cakupan parameter fungsi mana
pun, tetapi nilai yang ditunjuk oleh reference tidak di-drop ketika `s` berhenti
digunakan, karena `s` tidak memiliki ownership. Ketika fungsi memiliki
reference sebagai parameter alih-alih nilai sebenarnya, kita tidak perlu
mengembalikan nilai tersebut untuk mengembalikan ownership, karena kita tidak
pernah memiliki ownership-nya sejak awal.

Kita menyebut tindakan membuat reference sebagai _borrowing_ (meminjam).
Seperti dalam kehidupan nyata, jika seseorang memiliki sesuatu, Anda dapat
meminjamnya dari mereka. Ketika Anda selesai, Anda harus mengembalikannya. Anda
tidak memilikinya.

Jadi, apa yang terjadi jika kita mencoba memodifikasi sesuatu yang sedang kita
pinjam? Coba kode di Daftar 4-6. Bocoran: kode itu tidak akan berhasil!

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch04-understanding-ownership/listing-04-06/src/main.rs}}
```

<span class="caption">Daftar 4-6: Mencoba memodifikasi nilai yang
dipinjam</span>

Berikut adalah kesalahannya:

```console
{{#include ../../listings/ch04-understanding-ownership/listing-04-06/output.txt}}
```

Sama seperti variabel yang tidak dapat diubah (_immutable_) secara default,
demikian pula dengan reference. Kita tidak diizinkan untuk memodifikasi sesuatu
yang kita miliki reference-nya.

### Mutable Reference

Kita dapat memperbaiki kode dari Daftar 4-6 agar memungkinkan kita memodifikasi
nilai yang dipinjam hanya dengan beberapa penyesuaian kecil yang menggunakan
_mutable reference_ (reference yang dapat diubah):

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-09-fixes-listing-04-06/src/main.rs}}
```

Pertama kita mengubah `s` menjadi `mut`. Kemudian kita membuat mutable
reference dengan `&mut s` di tempat kita memanggil fungsi `change`, dan
memperbarui signature fungsi untuk menerima mutable reference dengan
`some_string: &mut String`. Ini membuat sangat jelas bahwa fungsi `change` akan
mengubah nilai yang dipinjamnya.

Mutable reference memiliki satu batasan besar: jika Anda memiliki sebuah
mutable reference ke suatu nilai, Anda tidak boleh memiliki reference lain ke
nilai tersebut. Kode yang mencoba membuat dua mutable reference ke `s` ini
akan gagal:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-10-multiple-mut-not-allowed/src/main.rs:here}}
```

Berikut adalah kesalahannya:

```console
{{#include ../../listings/ch04-understanding-ownership/no-listing-10-multiple-mut-not-allowed/output.txt}}
```

Kesalahan ini mengatakan bahwa kode tersebut tidak valid karena kita tidak dapat
meminjam `s` sebagai mutable lebih dari satu kali pada saat yang bersamaan.
Peminjaman mutable pertama ada di `r1` dan harus bertahan hingga digunakan di
`println!`, tetapi di antara pembuatan mutable reference tersebut dan
penggunaannya, kita mencoba membuat mutable reference lain di `r2` yang meminjam
data yang sama dengan `r1`.

Batasan yang mencegah beberapa mutable reference ke data yang sama pada waktu
yang bersamaan memungkinkan terjadinya mutasi namun dengan cara yang sangat
terkontrol. Ini adalah sesuatu yang sering menyulitkan para Rustacean baru
karena sebagian besar bahasa memungkinkan Anda melakukan mutasi kapan pun Anda
mau. Manfaat dari memiliki batasan ini adalah Rust dapat mencegah _data race_
pada waktu kompilasi. Sebuah _data race_ mirip dengan race condition dan
terjadi ketika tiga perilaku berikut terjadi bersamaan:

- Dua atau lebih pointer mengakses data yang sama pada waktu yang sama.
- Setidaknya satu dari pointer tersebut digunakan untuk menulis ke data.
- Tidak ada mekanisme yang digunakan untuk menyinkronkan akses ke data.

Data race menyebabkan perilaku tak terdefinisi (_undefined behavior_) dan bisa
sulit didiagnosis serta diperbaiki ketika Anda mencoba melacaknya saat
runtime; Rust mencegah masalah ini dengan menolak mengompilasi kode yang
memiliki data race!

Seperti biasa, kita dapat menggunakan kurung kurawal untuk membuat cakupan baru,
yang memungkinkan beberapa mutable reference, hanya saja bukan yang
_bersamaan_ (_simultaneous_):

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-11-muts-in-separate-scopes/src/main.rs:here}}
```

Rust memberlakukan aturan serupa untuk menggabungkan mutable reference dan
immutable reference. Kode ini menghasilkan kesalahan:

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-12-immutable-and-mutable-not-allowed/src/main.rs:here}}
```

Berikut adalah kesalahannya:

```console
{{#include ../../listings/ch04-understanding-ownership/no-listing-12-immutable-and-mutable-not-allowed/output.txt}}
```

Wah! Kita _juga_ tidak dapat memiliki mutable reference sementara kita memiliki
immutable reference ke nilai yang sama.

Pengguna immutable reference tidak mengharapkan nilainya tiba-tiba berubah begitu
saja! Namun, beberapa immutable reference diperbolehkan karena tidak ada pihak
yang hanya membaca data yang memiliki kemampuan untuk memengaruhi pembacaan
data oleh pihak lain.

Perhatikan bahwa cakupan suatu reference dimulai dari tempat ia diperkenalkan
dan berlanjut hingga terakhir kali reference tersebut digunakan. Misalnya, kode
ini akan berhasil dikompilasi karena penggunaan terakhir immutable reference,
yaitu `println!`, terjadi sebelum mutable reference diperkenalkan:

```rust,edition2021
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-13-reference-scope-ends/src/main.rs:here}}
```

Cakupan immutable reference `r1` dan `r2` berakhir setelah `println!` tempat
keduanya terakhir digunakan, yaitu sebelum mutable reference `r3` dibuat.
Cakupan-cakupan ini tidak tumpang tindih, sehingga kode ini diperbolehkan:
kompiler dapat mengetahui bahwa reference tersebut tidak lagi digunakan pada
suatu titik sebelum akhir cakupan.

Meskipun kesalahan borrowing terkadang membuat frustrasi, ingatlah bahwa itu
adalah kompiler Rust yang menunjukkan potensi bug lebih awal (pada waktu
kompilasi alih-alih saat runtime) dan menunjukkan dengan tepat di mana
masalahnya berada. Dengan begitu Anda tidak perlu melacak mengapa data Anda
tidak sesuai dengan yang Anda kira.

### Dangling Reference

Dalam bahasa yang memiliki pointer, mudah untuk secara keliru membuat _dangling
pointer_—pointer yang merujuk ke lokasi memori yang mungkin telah diberikan
kepada pihak lain—dengan membebaskan sebagian memori sambil mempertahankan
pointer ke memori tersebut. Sebaliknya, di Rust, kompiler menjamin bahwa
reference tidak akan pernah menjadi dangling reference: jika Anda memiliki
reference ke suatu data, kompiler akan memastikan bahwa data tersebut tidak
akan keluar dari cakupan sebelum reference ke data tersebut keluar dari
cakupan.

Mari kita coba membuat dangling reference untuk melihat bagaimana Rust
mencegahnya dengan kesalahan waktu kompilasi:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-14-dangling-reference/src/main.rs}}
```

Berikut adalah kesalahannya:

```console
{{#include ../../listings/ch04-understanding-ownership/no-listing-14-dangling-reference/output.txt}}
```

Pesan kesalahan ini merujuk pada fitur yang belum kita bahas: lifetime. Kita
akan membahas lifetime secara rinci di Bab 10. Namun, jika Anda mengabaikan
bagian tentang lifetime, pesan tersebut memang berisi kunci mengapa kode ini
bermasalah:

```text
this function's return type contains a borrowed value, but there is no value
for it to be borrowed from
```

Mari kita lihat lebih dekat apa yang sebenarnya terjadi pada setiap tahap kode
`dangle` kita:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-15-dangling-reference-annotated/src/main.rs:here}}
```

Karena `s` dibuat di dalam `dangle`, ketika kode `dangle` selesai, alokasi `s`
akan dibebaskan. Namun kita mencoba mengembalikan reference ke variabel tersebut.
Itu berarti reference ini akan menunjuk ke `String` yang tidak valid. Itu tidak
baik! Rust tidak akan mengizinkan kita melakukan ini.

Solusinya di sini adalah mengembalikan `String` tersebut secara langsung:

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-16-no-dangle/src/main.rs:here}}
```

Ini bekerja tanpa masalah apa pun. Ownership dipindahkan keluar, dan tidak ada
yang dibebaskan alokasinya.

### Aturan Reference

Mari kita rangkum apa yang telah kita bahas tentang reference:

- Pada waktu tertentu, Anda dapat memiliki _salah satu dari_: satu mutable
  reference _atau_ sejumlah immutable reference.
- Reference harus selalu valid.

Selanjutnya, kita akan melihat jenis reference yang berbeda: slice.
