## Menerapkan Pola Desain Berorientasi Objek

_Pola state_ (*state pattern*) adalah salah satu pola desain berorientasi
objek. Inti dari pola ini adalah kita mendefinisikan serangkaian status
(*state*) yang dapat dimiliki oleh suatu nilai secara internal. Status-status
tersebut direpresentasikan oleh sekumpulan _objek state_, dan perilaku nilai
tersebut berubah berdasarkan statusnya. Kita akan membahas contoh struct postingan
blog yang memiliki field untuk menampung statusnya, yang akan berupa objek
state dari himpunan "draft", "review", atau "published".

Objek-objek state tersebut berbagi fungsionalitas: di Rust, tentu saja, kita
menggunakan struct dan trait alih-alih objek dan pewarisan. Setiap objek state
bertanggung jawab atas perilakunya sendiri dan atas pengaturan kapan ia harus
berubah menjadi status lain. Nilai yang menampung objek state tidak mengetahui
apa pun tentang perbedaan perilaku tiap status atau kapan harus bertransisi
antarstatus.

Keuntungan menggunakan pola state adalah, ketika kebutuhan bisnis program
berubah, kita tidak perlu mengubah kode dari nilai yang menampung status maupun
kode yang menggunakan nilai tersebut. Kita hanya perlu memperbarui kode di dalam
salah satu objek state untuk mengubah aturannya atau mungkin menambahkan lebih
banyak objek state.

Pertama, kita akan mengimplementasikan pola state dengan cara berorientasi objek
yang lebih tradisional, lalu kita akan menggunakan pendekatan yang sedikit lebih
alami di Rust. Mari kita mulai mengimplementasikan alur kerja postingan blog
secara bertahap menggunakan pola state.

Fungsionalitas akhirnya akan terlihat seperti ini:

1. Sebuah postingan blog dimulai sebagai draf kosong (*draft*).
2. Ketika draf selesai, peninjauan (*review*) terhadap postingan diminta.
3. Ketika postingan disetujui, postingan tersebut diterbitkan (*published*).
4. Hanya postingan blog yang diterbitkan yang mengembalikan konten untuk dicetak,
   sehingga postingan yang belum disetujui tidak dapat diterbitkan secara tidak
   sengaja.

Perubahan lain apa pun yang dicoba pada postingan seharusnya tidak berpengaruh.
Sebagai contoh, jika kita mencoba menyetujui draf postingan blog sebelum kita
meminta peninjauan, postingan tersebut harus tetap menjadi draf yang belum
diterbitkan.

Daftar 17-11 menunjukkan alur kerja ini dalam bentuk kode: ini adalah contoh
penggunaan API yang akan kita implementasikan dalam library crate bernama
`blog`. Kode ini belum dapat dikompilasi karena kita belum mengimplementasikan
crate `blog`.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch17-oop/listing-17-11/src/main.rs:all}}
```

<span class="caption">Daftar 17-11: Kode yang mendemonstrasikan perilaku yang
kita inginkan agar dimiliki oleh crate `blog` kita</span>

Kita ingin mengizinkan pengguna membuat draf postingan blog baru dengan
`Post::new`. Kita ingin mengizinkan teks ditambahkan ke postingan blog tersebut.
Jika kita mencoba mendapatkan konten postingan segera, sebelum persetujuan, kita
seharusnya tidak mendapatkan teks apa pun karena postingan tersebut masih
berupa draf. Kita telah menambahkan `assert_eq!` dalam kode untuk tujuan
demonstrasi. Tes unit yang sangat baik untuk ini adalah memastikan bahwa draf
postingan blog mengembalikan string kosong dari method `content`, tetapi kita
tidak akan menulis tes untuk contoh ini.

Selanjutnya, kita ingin mengaktifkan permintaan peninjauan untuk postingan
tersebut, dan kita ingin `content` mengembalikan string kosong saat menunggu
peninjauan. Ketika postingan menerima persetujuan, postingan itu harus
diterbitkan, yang berarti teks postingan akan dikembalikan ketika `content`
dipanggil.

Perhatikan bahwa satu-satunya tipe yang berinteraksi dengan kita dari crate
tersebut adalah tipe `Post`. Tipe ini akan menggunakan pola state dan akan
menampung nilai yang berupa salah satu dari tiga objek state yang
merepresentasikan berbagai status yang dapat dimiliki postingan—draf, menunggu
peninjauan, atau diterbitkan. Perubahan dari satu status ke status lainnya akan
dikelola secara internal di dalam tipe `Post`. Status berubah sebagai respons
terhadap method yang dipanggil oleh pengguna pustaka kita pada instans `Post`,
tetapi mereka tidak harus mengelola perubahan status secara langsung. Selain
itu, pengguna tidak dapat melakukan kesalahan dengan status, seperti menerbitkan
postingan sebelum ditinjau.

### Mendefinisikan `Post` dan Membuat Instans Baru dalam Status Draf

Mari kita mulai implementasi pustaka ini! Kita tahu kita membutuhkan struct
publik `Post` yang menampung sejumlah konten, jadi kita akan memulai dengan
definisi struct tersebut dan fungsi publik terkait `new` untuk membuat instans
`Post`, seperti yang ditunjukkan pada Daftar 17-12. Kita juga akan membuat
trait privat `State` yang akan mendefinisikan perilaku yang harus dimiliki oleh
semua objek state untuk `Post`.

Kemudian `Post` akan menampung objek trait `Box<dyn State>` di dalam `Option<T>`
pada field privat bernama `state` untuk menyimpan objek state. Anda akan segera
melihat mengapa `Option<T>` diperlukan.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch17-oop/listing-17-12/src/lib.rs}}
```

<span class="caption">Daftar 17-12: Definisi struct `Post` dan fungsi `new` yang
membuat instans `Post` baru, trait `State`, dan struct `Draft`</span>

Trait `State` mendefinisikan perilaku yang dibagi oleh berbagai status
postingan. Objek-objek state tersebut adalah `Draft`, `PendingReview`, dan
`Published`, dan semuanya akan mengimplementasikan trait `State`. Untuk saat ini,
trait tersebut tidak memiliki method apa pun, dan kita akan mulai dengan
mendefinisikan status `Draft` saja karena itulah status awal yang kita inginkan
saat postingan dibuat.

Saat kita membuat `Post` baru, kita mengatur field `state`-nya ke nilai `Some`
yang menampung sebuah `Box`. `Box` ini menunjuk ke instans baru dari struct
`Draft`. Hal ini memastikan setiap kali kita membuat instans baru dari `Post`,
ia akan dimulai sebagai draf. Karena field `state` pada `Post` bersifat privat,
tidak ada cara untuk membuat `Post` dalam status lain mana pun! Dalam fungsi
`Post::new`, kita mengatur field `content` ke sebuah `String` baru yang kosong.

### Menyimpan Teks Konten Postingan

Kita melihat di Daftar 17-11 bahwa kita ingin dapat memanggil method bernama
`add_text` dan meneruskan `&str` yang kemudian ditambahkan sebagai konten teks
dari postingan blog tersebut. Kita mengimplementasikan ini sebagai method,
alih-alih mengekspos field `content` sebagai `pub`, agar nantinya kita dapat
mengimplementasikan method yang akan mengontrol bagaimana data field `content`
dibaca. Method `add_text` cukup sederhana, jadi mari kita tambahkan
implementasinya di Daftar 17-13 ke blok `impl Post`:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch17-oop/listing-17-13/src/lib.rs:here}}
```

<span class="caption">Daftar 17-13: Mengimplementasikan method `add_text` untuk
menambahkan teks ke `content` sebuah postingan</span>

Method `add_text` menerima reference yang dapat diubah (_mutable_) ke `self`,
karena kita mengubah instans `Post` yang padanya kita memanggil `add_text`. Kita
lalu memanggil `push_str` pada `String` di dalam `content` dan meneruskan
argumen `text` untuk ditambahkan ke `content` yang tersimpan. Perilaku ini
tidak bergantung pada status postingan saat itu, sehingga ini bukan bagian dari
pola state. Method `add_text` tidak berinteraksi dengan field `state` sama
sekali, tetapi ini adalah bagian dari perilaku yang ingin kita dukung.

### Memastikan Konten Postingan Draf Tetap Kosong

Bahkan setelah kita memanggil `add_text` dan menambahkan beberapa konten ke
postingan kita, kita tetap ingin method `content` mengembalikan string slice
kosong karena postingan masih dalam status draf, seperti yang ditunjukkan pada
baris ke-7 Daftar 17-11. Untuk saat ini, mari kita implementasikan method
`content` dengan hal paling sederhana yang memenuhi persyaratan ini: selalu
mengembalikan string slice kosong. Kita akan mengubahnya nanti setelah kita
mengimplementasikan kemampuan untuk mengubah status postingan agar dapat
diterbitkan. Sejauh ini, postingan hanya bisa berada dalam status draf, sehingga
konten postingan harus selalu kosong. Daftar 17-14 menunjukkan implementasi
sementara (*placeholder*) ini:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch17-oop/listing-17-14/src/lib.rs:here}}
```

<span class="caption">Daftar 17-14: Menambahkan implementasi sementara untuk
method `content` pada `Post` yang selalu mengembalikan string slice kosong</span>

Dengan ditambahkannya method `content` ini, semua kode di Daftar 17-11 hingga
baris ke-7 bekerja sebagaimana mestinya.

### Meminta Peninjauan Postingan Mengubah Statusnya

Selanjutnya, kita perlu menambahkan fungsionalitas untuk meminta peninjauan
suatu postingan, yang harus mengubah statusnya dari `Draft` menjadi
`PendingReview`. Daftar 17-15 menunjukkan kode ini:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch17-oop/listing-17-15/src/lib.rs:here}}
```

<span class="caption">Daftar 17-15: Mengimplementasikan method `request_review`
pada `Post` dan trait `State`</span>

Kita memberi `Post` sebuah method publik bernama `request_review` yang akan
menerima reference yang dapat diubah (_mutable_) ke `self`. Kemudian kita
memanggil method internal `request_review` pada status `Post` saat ini, dan
method `request_review` kedua ini mengonsumsi status saat ini dan mengembalikan
status baru.

Kita menambahkan method `request_review` ke trait `State`; semua tipe yang
mengimplementasikan trait tersebut sekarang perlu mengimplementasikan method
`request_review`. Perhatikan bahwa alih-alih memiliki `self`, `&self`, atau
`&mut self` sebagai parameter pertama method, kita menggunakan `self:
Box<Self>`. Sintaks ini berarti method tersebut hanya valid ketika dipanggil pada
sebuah `Box` yang menampung tipe tersebut. Sintaks ini mengambil ownership dari
`Box<Self>`, membatalkan validitas status lama sehingga nilai status dari `Post`
dapat bertransformasi menjadi status baru.

Untuk mengonsumsi status lama, method `request_review` perlu mengambil ownership
dari nilai status tersebut. Di sinilah peran `Option` pada field `state` milik
`Post`: kita memanggil method `take` untuk mengambil nilai `Some` keluar dari
field `state` dan meninggalkan `None` di tempatnya, karena Rust tidak
mengizinkan kita memiliki field yang tidak terisi di dalam struct. Hal ini
memungkinkan kita memindahkan nilai `state` keluar dari `Post` alih-alih
meminjamnya (*borrowing*). Kemudian kita akan mengatur nilai `state` postingan
tersebut ke hasil dari operasi ini.

Kita perlu mengatur `state` ke `None` untuk sementara alih-alih mengaturnya
secara langsung dengan kode seperti `self.state = self.state.request_review();`
agar mendapatkan ownership dari nilai `state`. Ini memastikan `Post` tidak dapat
menggunakan nilai `state` yang lama setelah kita mengubahnya menjadi status
baru.

Method `request_review` pada `Draft` mengembalikan instans baru yang dibungkus
`Box` dari struct baru `PendingReview`, yang merepresentasikan status saat
postingan sedang menunggu peninjauan. Struct `PendingReview` juga
mengimplementasikan method `request_review` tetapi tidak melakukan transformasi
apa pun. Sebaliknya, ia mengembalikan dirinya sendiri, karena ketika kita meminta
peninjauan pada postingan yang sudah berada dalam status `PendingReview`,
postingan tersebut harus tetap berada dalam status `PendingReview`.

Sekarang kita mulai dapat melihat keuntungan dari pola state: method
`request_review` pada `Post` tetap sama apa pun nilai `state`-nya. Setiap status
bertanggung jawab atas aturannya sendiri.

Kita akan membiarkan method `content` pada `Post` apa adanya, yakni
mengembalikan string slice kosong. Sekarang kita bisa memiliki `Post` dalam
status `PendingReview` maupun dalam status `Draft`, tetapi kita menginginkan
perilaku yang sama pada status `PendingReview`. Daftar 17-11 sekarang bekerja
hingga baris ke-10!

<!-- Old headings. Do not remove or links may break. -->

<a id="adding-the-approve-method-that-changes-the-behavior-of-content"></a>

### Menambahkan `approve` untuk Mengubah Perilaku `content`

Method `approve` akan mirip dengan method `request_review`: ia akan mengatur
`state` ke nilai yang menurut status saat ini harus dimilikinya ketika status
tersebut disetujui, seperti yang ditunjukkan pada Daftar 17-16:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch17-oop/listing-17-16/src/lib.rs:here}}
```

<span class="caption">Daftar 17-16: Mengimplementasikan method `approve` pada
`Post` dan trait `State`</span>

Kita menambahkan method `approve` ke trait `State` dan menambahkan struct baru
yang mengimplementasikan `State`, yaitu status `Published`.

Mirip dengan cara kerja `request_review` pada `PendingReview`, jika kita
memanggil method `approve` pada `Draft`, hal itu tidak akan berpengaruh karena
`approve` akan mengembalikan `self`. Ketika kita memanggil `approve` pada
`PendingReview`, ia mengembalikan instans baru yang dibungkus `Box` dari struct
`Published`. Struct `Published` mengimplementasikan trait `State`, dan untuk
method `request_review` maupun method `approve`, ia mengembalikan dirinya
sendiri, karena postingan harus tetap berada dalam status `Published` pada
kasus-kasus tersebut.

Sekarang kita perlu memperbarui method `content` pada `Post`. Kita ingin nilai
yang dikembalikan dari `content` bergantung pada status `Post` saat ini, jadi
kita akan membuat `Post` mendelegasikannya ke method `content` yang didefinisikan
pada `state`-nya, seperti yang ditunjukkan pada Daftar 17-17:

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch17-oop/listing-17-17/src/lib.rs:here}}
```

<span class="caption">Daftar 17-17: Memperbarui method `content` pada `Post`
untuk mendelegasikannya ke method `content` pada `State`</span>

Karena tujuannya adalah menjaga semua aturan ini di dalam struct yang
mengimplementasikan `State`, kita memanggil method `content` pada nilai di dalam
`state` dan meneruskan instans postingan (yaitu, `self`) sebagai argumen.
Kemudian kita mengembalikan nilai yang dikembalikan dari penggunaan method
`content` pada nilai `state`.

Kita memanggil method `as_ref` pada `Option` karena kita menginginkan reference
ke nilai di dalam `Option`, bukan ownership dari nilai tersebut. Karena `state`
bertipe `Option<Box<dyn State>>`, ketika kita memanggil `as_ref`, sebuah
`Option<&Box<dyn State>>` dikembalikan. Jika kita tidak memanggil `as_ref`, kita
akan mendapatkan kesalahan karena kita tidak dapat memindahkan `state` keluar
dari `&self` yang dipinjam oleh parameter fungsi.

Kita kemudian memanggil method `unwrap`, yang kita tahu tidak akan pernah panik,
karena kita tahu method-method pada `Post` memastikan bahwa `state` akan selalu
berisi nilai `Some` ketika method-method tersebut selesai. Ini adalah salah
satu kasus yang kita bahas di bagian [“Kasus Ketika Anda Memiliki Informasi
Lebih dari Kompiler”][more-info-than-rustc]<!-- ignore --> pada Bab 9 ketika
kita tahu bahwa nilai `None` tidak mungkin terjadi, meskipun kompiler tidak
mampu memahaminya.

Pada titik ini, ketika kita memanggil `content` pada `&Box<dyn State>`, *deref
coercion* akan berlaku pada `&` dan `Box` sehingga method `content` pada
akhirnya akan dipanggil pada tipe yang mengimplementasikan trait `State`. Itu
berarti kita perlu menambahkan `content` ke definisi trait `State`, dan di
sanalah kita akan meletakkan logika untuk konten apa yang harus dikembalikan
bergantung pada status mana yang kita miliki, seperti yang ditunjukkan pada
Daftar 17-18:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch17-oop/listing-17-18/src/lib.rs:here}}
```

<span class="caption">Daftar 17-18: Menambahkan method `content` ke trait
`State`</span>

Kita menambahkan implementasi default untuk method `content` yang mengembalikan
string slice kosong. Itu berarti kita tidak perlu mengimplementasikan `content`
pada struct `Draft` dan `PendingReview`. Struct `Published` akan menimpa
method `content` dan mengembalikan nilai di dalam `post.content`.

Perhatikan bahwa kita memerlukan anotasi lifetime pada method ini, seperti yang
kita bahas di Bab 10. Kita menerima reference ke sebuah `post` sebagai argumen
dan mengembalikan reference ke sebagian dari `post` tersebut, sehingga lifetime
dari reference yang dikembalikan berkaitan dengan lifetime dari argumen `post`.

Dan selesai—seluruh kode pada Daftar 17-11 sekarang berfungsi! Kita telah
mengimplementasikan pola state beserta aturan alur kerja postingan blog. Logika
yang terkait dengan aturan-aturan tersebut berada di dalam objek-objek state,
alih-alih tersebar di seluruh `Post`.

> #### Mengapa Tidak Menggunakan Enum?
>
> Anda mungkin bertanya-tanya mengapa kita tidak menggunakan `enum` dengan
> berbagai kemungkinan status postingan sebagai variannya. Itu tentu merupakan
> solusi yang mungkin; cobalah dan bandingkan hasil akhirnya untuk melihat mana
> yang lebih Anda sukai! Salah satu kekurangan menggunakan enum adalah setiap
> tempat yang memeriksa nilai enum tersebut akan memerlukan ekspresi `match`
> atau yang serupa untuk menangani setiap varian yang mungkin ada. Ini bisa
> menjadi lebih repetitif daripada solusi objek trait ini.

### Pertukaran (*Trade-off*) dari Pola State

Kita telah menunjukkan bahwa Rust mampu mengimplementasikan pola state
berorientasi objek untuk mengenkapsulasi berbagai jenis perilaku yang harus
dimiliki suatu postingan di setiap statusnya. Method-method pada `Post` tidak
mengetahui apa pun tentang berbagai perilaku tersebut. Dengan cara kita
mengorganisasi kode, kita hanya perlu melihat ke satu tempat untuk mengetahui
berbagai cara postingan yang sudah diterbitkan dapat berperilaku: implementasi
trait `State` pada struct `Published`.

Jika kita membuat implementasi alternatif yang tidak menggunakan pola state,
kita mungkin justru menggunakan ekspresi `match` di dalam method-method `Post`
atau bahkan di dalam kode `main` yang memeriksa status postingan dan mengubah
perilaku di tempat-tempat tersebut. Itu berarti kita harus melihat ke beberapa
tempat untuk memahami semua implikasi dari postingan yang berada dalam status
diterbitkan! Hal ini akan semakin bertambah seiring makin banyaknya status yang
kita tambahkan: masing-masing ekspresi `match` tersebut akan membutuhkan cabang
(*arm*) tambahan.

Dengan pola state, method-method `Post` dan tempat kita menggunakan `Post`
tidak memerlukan ekspresi `match`, dan untuk menambahkan status baru, kita hanya
perlu menambahkan struct baru dan mengimplementasikan method trait pada satu
struct tersebut.

Implementasi menggunakan pola state mudah diperluas untuk menambahkan lebih
banyak fungsionalitas. Untuk melihat kesederhanaan pemeliharaan kode yang
menggunakan pola state, cobalah beberapa saran berikut:

- Tambahkan method `reject` yang mengubah status postingan dari `PendingReview`
  kembali ke `Draft`.
- Wajibkan dua kali pemanggilan `approve` sebelum status dapat diubah menjadi
  `Published`.
- Izinkan pengguna menambahkan konten teks hanya ketika postingan berada dalam
  status `Draft`. Petunjuk: buat objek state bertanggung jawab atas apa yang
  mungkin berubah pada konten, tetapi tidak bertanggung jawab untuk
  memodifikasi `Post`.

Salah satu kekurangan dari pola state adalah, karena status-status tersebut
mengimplementasikan transisi antarstatus, beberapa status menjadi terikat satu
sama lain (*coupled*). Jika kita menambahkan status lain di antara
`PendingReview` dan `Published`, seperti `Scheduled`, kita harus mengubah kode
di dalam `PendingReview` agar bertransisi ke `Scheduled` sebagai gantinya. Akan
lebih sedikit pekerjaan jika `PendingReview` tidak perlu berubah dengan adanya
penambahan status baru, tetapi itu berarti harus beralih ke pola desain lain.

Kekurangan lainnya adalah kita telah menduplikasi beberapa logika. Untuk
menghilangkan sebagian duplikasi tersebut, kita mungkin mencoba membuat
implementasi default untuk method `request_review` dan `approve` pada trait
`State` yang mengembalikan `self`; namun, hal ini akan melanggar keamanan objek
(*object safety*), karena trait tidak mengetahui apa tipe konkret `self` secara
pasti. Kita ingin dapat menggunakan `State` sebagai objek trait, sehingga kita
memerlukan method-methodnya bersifat aman bagi objek (*object safe*).

Duplikasi lainnya mencakup implementasi yang mirip pada method `request_review`
dan `approve` di `Post`. Kedua method tersebut mendelegasikan ke implementasi
method yang sama pada nilai di dalam field `state` milik `Option` dan mengatur
nilai baru field `state` ke hasilnya. Jika kita memiliki banyak method pada `Post`
yang mengikuti pola ini, kita mungkin mempertimbangkan untuk mendefinisikan
makro guna menghilangkan pengulangan tersebut (lihat bagian [“Makro”][macros]<!-- ignore -->
di Bab 19).

Dengan mengimplementasikan pola state persis seperti yang didefinisikan untuk
bahasa berorientasi objek, kita belum memanfaatkan keunggulan Rust secara penuh
sebagaimana mestinya. Mari kita lihat beberapa perubahan yang dapat kita lakukan
pada crate `blog` yang dapat mengubah status dan transisi yang tidak valid
menjadi kesalahan pada waktu kompilasi.

#### Mengodekan Status dan Perilaku sebagai Tipe

Kami akan menunjukkan kepada Anda cara memikirkan ulang pola state untuk
mendapatkan serangkaian pertukaran (*trade-off*) yang berbeda. Alih-alih
mengenkapsulasi status dan transisi sepenuhnya sehingga kode luar tidak
mengetahui apa pun tentangnya, kita akan mengodekan status ke dalam tipe-tipe
yang berbeda. Akibatnya, sistem pemeriksaan tipe Rust akan mencegah upaya
penggunaan postingan draf di tempat yang hanya mengizinkan postingan
diterbitkan dengan mengeluarkan kesalahan kompiler.

Mari kita pertimbangkan bagian pertama dari `main` pada Daftar 17-11:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch17-oop/listing-17-11/src/main.rs:here}}
```

Kita tetap memungkinkan pembuatan postingan baru dalam status draf menggunakan
`Post::new` serta kemampuan menambahkan teks ke konten postingan. Namun,
alih-alih memiliki method `content` pada postingan draf yang mengembalikan
string kosong, kita akan membuatnya sedemikian rupa sehingga postingan draf tidak
memiliki method `content` sama sekali. Dengan cara itu, jika kita mencoba
mendapatkan konten postingan draf, kita akan mendapatkan kesalahan kompiler
yang memberi tahu kita bahwa method tersebut tidak ada. Akibatnya, mustahil bagi
kita untuk secara tidak sengaja menampilkan konten postingan draf di produksi,
karena kode tersebut bahkan tidak akan terkompilasi. Daftar 17-19 menunjukkan
definisi struct `Post` dan struct `DraftPost`, beserta method pada masing-masing
struct:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch17-oop/listing-17-19/src/lib.rs}}
```

<span class="caption">Daftar 17-19: `Post` dengan method `content` dan
`DraftPost` tanpa method `content`</span>

Baik struct `Post` maupun `DraftPost` memiliki field privat `content` yang
menyimpan teks postingan blog. Kedua struct tersebut tidak lagi memiliki field
`state` karena kita memindahkan pengodean status ke tipe dari struct-struct
itu. Struct `Post` akan merepresentasikan postingan yang sudah diterbitkan, dan
memiliki method `content` yang mengembalikan `content`.

Kita masih memiliki fungsi `Post::new`, tetapi alih-alih mengembalikan instans
`Post`, fungsi ini mengembalikan instans `DraftPost`. Karena `content` bersifat
privat dan tidak ada fungsi yang mengembalikan `Post`, tidak mungkin membuat
instans `Post` secara langsung saat ini.

Struct `DraftPost` memiliki method `add_text`, sehingga kita dapat menambahkan
teks ke `content` seperti sebelumnya, tetapi perhatikan bahwa `DraftPost` tidak
memiliki definisi method `content`! Jadi sekarang program memastikan semua
postingan dimulai sebagai postingan draf, dan postingan draf tidak menyediakan
kontennya untuk ditampilkan. Upaya apa pun untuk mengakali batasan ini akan
menghasilkan kesalahan kompiler.

#### Mengimplementasikan Transisi sebagai Transformasi Menjadi Tipe Berbeda

Lalu bagaimana cara kita mendapatkan postingan yang sudah diterbitkan? Kita
ingin menegakkan aturan bahwa postingan draf harus ditinjau dan disetujui
sebelum dapat diterbitkan. Postingan dalam status menunggu peninjauan tetap
tidak boleh menampilkan konten apa pun. Mari kita implementasikan batasan ini
dengan menambahkan struct lain, `PendingReviewPost`, mendefinisikan method
`request_review` pada `DraftPost` agar mengembalikan `PendingReviewPost`, dan
mendefinisikan method `approve` pada `PendingReviewPost` agar mengembalikan
`Post`, seperti yang ditunjukkan pada Daftar 17-20:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch17-oop/listing-17-20/src/lib.rs:here}}
```

<span class="caption">Daftar 17-20: `PendingReviewPost` yang dibuat dengan
memanggil `request_review` pada `DraftPost` dan method `approve` yang mengubah
`PendingReviewPost` menjadi `Post` yang diterbitkan</span>

Method `request_review` dan `approve` mengambil ownership dari `self`, sehingga
mengonsumsi instans `DraftPost` dan `PendingReviewPost` dan mengubahnya masing-masing
menjadi `PendingReviewPost` dan `Post` yang diterbitkan. Dengan cara ini, kita
tidak akan memiliki instans `DraftPost` yang tersisa setelah kita memanggil
`request_review` padanya, dan seterusnya. Struct `PendingReviewPost` tidak
memiliki method `content` yang didefinisikan padanya, sehingga mencoba membaca
kontennya akan menghasilkan kesalahan kompiler, sama seperti pada `DraftPost`.
Karena satu-satunya cara untuk mendapatkan instans `Post` terbit yang memang
memiliki method `content` adalah dengan memanggil method `approve` pada
`PendingReviewPost`, dan satu-satunya cara untuk mendapatkan
`PendingReviewPost` adalah dengan memanggil method `request_review` pada
`DraftPost`, kini kita telah mengodekan alur kerja postingan blog ke dalam
sistem tipe.

Namun, kita juga harus membuat beberapa perubahan kecil pada `main`. Method
`request_review` dan `approve` mengembalikan instans baru alih-alih memodifikasi
struct tempat keduanya dipanggil, jadi kita perlu menambahkan lebih banyak
penugasan pembayangan (*shadowing*) `let post =` untuk menyimpan instans yang
dikembalikan. Kita juga tidak bisa memiliki asersi bahwa konten postingan draf
dan menunggu peninjauan berupa string kosong, dan kita tidak lagi
memerlukannya: kita tidak lagi dapat mengompilasi kode yang mencoba menggunakan
konten postingan dalam status-status tersebut. Kode yang diperbarui di `main`
ditunjukkan pada Daftar 17-21:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch17-oop/listing-17-21/src/main.rs}}
```

<span class="caption">Daftar 17-21: Modifikasi pada `main` untuk menggunakan
implementasi baru dari alur kerja postingan blog</span>

Perubahan yang perlu kita buat pada `main` untuk menugaskan ulang `post` berarti
bahwa implementasi ini tidak lagi sepenuhnya mengikuti pola state berorientasi
objek: transformasi antarstatus tidak lagi dienkapsulasi seluruhnya di dalam
implementasi `Post`. Namun, keuntungan kita adalah status yang tidak valid kini
menjadi mustahil terjadi karena sistem tipe dan pemeriksaan tipe yang terjadi
pada waktu kompilasi! Hal ini memastikan bahwa bug tertentu, seperti
menampilkan konten postingan yang belum diterbitkan, akan ditemukan sebelum
sampai ke produksi.

Cobalah tugas-tugas yang disarankan di awal bagian ini pada crate `blog`
seperti keadaannya setelah Daftar 17-21 untuk melihat pendapat Anda mengenai
desain kode versi ini. Perhatikan bahwa sebagian tugas tersebut mungkin sudah
selesai dalam desain ini.

Kita telah melihat bahwa meskipun Rust mampu mengimplementasikan pola desain
berorientasi objek, pola lain, seperti mengodekan status ke dalam sistem tipe,
juga tersedia di Rust. Pola-pola ini memiliki pertukaran (*trade-off*) yang
berbeda. Meskipun Anda mungkin sudah sangat terbiasa dengan pola berorientasi
objek, memikirkan ulang masalah untuk memanfaatkan fitur-fitur Rust dapat
memberikan manfaat, seperti mencegah beberapa bug pada waktu kompilasi. Pola
berorientasi objek tidak selalu menjadi solusi terbaik di Rust karena fitur
tertentu, seperti ownership, yang tidak dimiliki oleh bahasa berorientasi objek.

## Ringkasan

Terlepas dari apakah Anda menganggap Rust sebagai bahasa berorientasi objek atau
tidak setelah membaca bab ini, kini Anda tahu bahwa Anda dapat menggunakan objek
trait untuk mendapatkan beberapa fitur berorientasi objek di Rust. *Dynamic
dispatch* dapat memberikan fleksibilitas pada kode Anda dengan imbalan sedikit
performa waktu berjalan. Anda dapat menggunakan fleksibilitas ini untuk
mengimplementasikan pola berorientasi objek yang dapat membantu pemeliharaan
kode Anda. Rust juga memiliki fitur lain, seperti ownership, yang tidak
dimiliki bahasa berorientasi objek. Pola berorientasi objek tidak selalu menjadi
cara terbaik untuk memanfaatkan kekuatan Rust, tetapi merupakan opsi yang
tersedia.

Berikutnya, kita akan melihat pola (*patterns*), yang merupakan fitur Rust
lainnya yang memungkinkan banyak fleksibilitas. Kita telah melihatnya secara
singkat di sepanjang buku ini, tetapi belum melihat kemampuan penuhnya. Mari
kita lanjutkan!

[more-info-than-rustc]: ch09-03-to-panic-or-not-to-panic.html#kasus-di-mana-anda-memiliki-informasi-lebih-banyak-daripada-kompiler
[macros]: ch19-06-macros.html#makro
