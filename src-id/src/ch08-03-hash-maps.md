## Menyimpan Kunci dengan Nilai Terkait di Hash Map

Koleksi umum terakhir kita adalah _hash map_. Tipe `HashMap<K, V>` menyimpan
pemetaan kunci bertipe `K` ke nilai bertipe `V` menggunakan _fungsi hashing_,
yang menentukan bagaimana ia menempatkan kunci dan nilai tersebut ke dalam
memori. Banyak bahasa pemrograman mendukung struktur data semacam ini, tetapi
mereka sering menggunakan nama yang berbeda, seperti hash, map, object, hash
table, dictionary, atau associative array, untuk menyebutkan beberapa di
antaranya.

Hash map berguna ketika Anda ingin mencari data bukan dengan menggunakan
indeks, seperti yang dapat Anda lakukan pada vector, melainkan dengan
menggunakan kunci yang dapat bertipe apa saja. Misalnya, dalam sebuah game, Anda
dapat melacak skor masing-masing tim dalam hash map di mana setiap kunci adalah
nama tim dan nilainya adalah skor masing-masing tim. Dengan memberikan nama tim,
Anda dapat mengambil skornya.

Kita akan membahas API dasar hash map di bagian ini, tetapi masih banyak hal
berguna lainnya yang tersembunyi dalam fungsi-fungsi yang didefinisikan pada
`HashMap<K, V>` oleh pustaka standar. Seperti biasa, periksa dokumentasi
pustaka standar untuk informasi lebih lanjut.

### Membuat Hash Map Baru

Salah satu cara untuk membuat hash map kosong adalah menggunakan `new` dan
menambahkan elemen dengan `insert`. Pada Daftar 8-20, kita melacak skor dua
tim yang bernama _Blue_ dan _Yellow_. Tim Blue dimulai dengan 10 poin, dan tim
Yellow dimulai dengan 50 poin.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-20/src/main.rs:here}}
```

<span class="caption">Daftar 8-20: Membuat hash map baru dan menyisipkan
beberapa kunci dan nilai</span>

Perhatikan bahwa pertama-tama kita perlu meng-`use` `HashMap` dari bagian
koleksi pada pustaka standar. Dari ketiga koleksi umum kita, yang satu ini
paling jarang digunakan, sehingga tidak disertakan dalam fitur yang dibawa ke
cakupan secara otomatis di dalam prelude. Hash map juga memiliki dukungan yang
lebih sedikit dari pustaka standar; misalnya, tidak ada makro bawaan untuk
membangunnya.

Persis seperti vector, hash map menyimpan datanya di heap. `HashMap` ini
memiliki kunci bertipe `String` dan nilai bertipe `i32`. Seperti vector, hash
map bersifat homogen: semua kunci harus memiliki tipe yang sama satu sama lain,
dan semua nilai harus memiliki tipe yang sama.

### Mengakses Nilai di dalam Hash Map

Kita dapat mengambil nilai dari hash map dengan memberikan kuncinya ke method
`get`, seperti yang ditunjukkan pada Daftar 8-21.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-21/src/main.rs:here}}
```

<span class="caption">Daftar 8-21: Mengakses skor untuk tim Blue yang disimpan
di dalam hash map</span>

Di sini, `score` akan memiliki nilai yang terkait dengan tim Blue, dan hasilnya
adalah `10`. Method `get` mengembalikan `Option<&V>`; jika tidak ada nilai untuk
kunci tersebut di dalam hash map, `get` akan mengembalikan `None`. Program ini
menangani `Option` tersebut dengan memanggil `copied` untuk mendapatkan
`Option<i32>` alih-alih `Option<&i32>`, lalu `unwrap_or` untuk menetapkan
`score` menjadi nol jika `scores` tidak memiliki entri untuk kunci tersebut.

Kita dapat melakukan iterasi pada setiap pasangan kunci/nilai dalam hash map
dengan cara yang mirip seperti yang kita lakukan pada vector, menggunakan loop
`for`:

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/no-listing-03-iterate-over-hashmap/src/main.rs:here}}
```

Kode ini akan mencetak setiap pasangan dalam urutan acak:

```text
Yellow: 50
Blue: 10
```

### Hash Map dan Ownership

Untuk tipe yang mengimplementasikan trait `Copy`, seperti `i32`, nilai-nilainya
disalin ke dalam hash map. Untuk nilai yang dimiliki (*owned*) seperti `String`,
nilai-nilainya akan dipindahkan (*moved*) dan hash map akan menjadi pemilik
nilai-nilai tersebut, seperti yang ditunjukkan pada Daftar 8-22.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-22/src/main.rs:here}}
```

<span class="caption">Daftar 8-22: Menunjukkan bahwa kunci dan nilai dimiliki
oleh hash map setelah disisipkan</span>

Kita tidak dapat menggunakan variabel `field_name` dan `field_value` setelah
keduanya dipindahkan ke dalam hash map melalui pemanggilan `insert`.

Jika kita menyisipkan reference ke nilai-nilai ke dalam hash map, nilai-nilai
tersebut tidak akan dipindahkan ke dalam hash map. Nilai yang ditunjuk oleh
reference harus valid setidaknya selama hash map tersebut valid. Kita akan
membahas masalah ini lebih lanjut di bagian [“Memvalidasi Reference dengan
Lifetime”][validating-references-with-lifetimes]<!-- ignore --> pada Bab 10.

### Memperbarui Hash Map

Meskipun jumlah pasangan kunci dan nilai dapat bertambah, setiap kunci unik
hanya dapat memiliki satu nilai yang terkait dengannya pada satu waktu (tetapi
tidak sebaliknya: misalnya, baik tim Blue maupun tim Yellow dapat memiliki
nilai 10 yang disimpan di hash map `scores`).

Saat Anda ingin mengubah data dalam hash map, Anda harus memutuskan cara
menangani kasus ketika sebuah kunci sudah memiliki nilai yang ditetapkan. Anda
dapat mengganti nilai lama dengan nilai baru, sepenuhnya mengabaikan nilai
lama. Anda dapat mempertahankan nilai lama dan mengabaikan nilai baru, hanya
menambahkan nilai baru jika kunci _belum_ memiliki nilai. Atau Anda dapat
menggabungkan nilai lama dan nilai baru. Mari kita lihat cara melakukan
masing-masingnya!

#### Menimpa Nilai

Jika kita menyisipkan kunci dan nilai ke dalam hash map lalu menyisipkan kunci
yang sama dengan nilai yang berbeda, nilai yang terkait dengan kunci tersebut
akan diganti. Meskipun kode pada Daftar 8-23 memanggil `insert` dua kali, hash
map tersebut hanya akan berisi satu pasangan kunci/nilai karena kita
menyisipkan nilai untuk kunci tim Blue pada kedua kalinya.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-23/src/main.rs:here}}
```

<span class="caption">Daftar 8-23: Mengganti nilai yang disimpan dengan kunci
tertentu</span>

Kode ini akan mencetak `{"Blue": 25}`. Nilai asli `10` telah ditimpa.

<!-- Old headings. Do not remove or links may break. -->

<a id="only-inserting-a-value-if-the-key-has-no-value"></a>

#### Menambahkan Kunci dan Nilai Hanya Jika Kunci Belum Ada

Merupakan hal yang umum untuk memeriksa apakah kunci tertentu sudah ada di
dalam hash map dengan suatu nilai lalu mengambil tindakan berikut: jika kunci
memang sudah ada di hash map, nilai yang ada harus tetap seperti apa adanya.
Jika kunci belum ada, sisipkan kunci tersebut beserta nilainya.

Hash map memiliki API khusus untuk ini yang disebut `entry` yang menerima kunci
yang ingin Anda periksa sebagai parameter. Nilai kembalian dari method `entry`
adalah enum bernama `Entry` yang merepresentasikan nilai yang mungkin ada atau
mungkin tidak ada. Katakanlah kita ingin memeriksa apakah kunci untuk tim
Yellow memiliki nilai yang terkait dengannya. Jika tidak, kita ingin menyisipkan
nilai 50, dan hal yang sama untuk tim Blue. Menggunakan API `entry`, kodenya
terlihat seperti Daftar 8-24.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-24/src/main.rs:here}}
```

<span class="caption">Daftar 8-24: Menggunakan method `entry` untuk hanya
menyisipkan jika kunci belum memiliki nilai</span>

Method `or_insert` pada `Entry` didefinisikan untuk mengembalikan reference
mutable ke nilai bagi kunci `Entry` yang bersangkutan jika kunci tersebut ada,
dan jika tidak, menyisipkan parameter sebagai nilai baru untuk kunci ini serta
mengembalikan reference mutable ke nilai baru tersebut. Teknik ini jauh lebih
bersih daripada menulis logikanya sendiri dan, sebagai tambahan, bekerja lebih
selaras dengan borrow checker.

Menjalankan kode pada Daftar 8-24 akan mencetak `{"Yellow": 50, "Blue": 10}`.
Pemanggilan pertama ke `entry` akan menyisipkan kunci untuk tim Yellow dengan
nilai 50 karena tim Yellow belum memiliki nilai. Pemanggilan kedua ke `entry`
tidak akan mengubah hash map karena tim Blue sudah memiliki nilai 10.

#### Memperbarui Nilai Berdasarkan Nilai Lama

Kasus penggunaan umum lainnya untuk hash map adalah mencari nilai sebuah kunci
lalu memperbaruinya berdasarkan nilai lama tersebut. Sebagai contoh, Daftar 8-25
menunjukkan kode yang menghitung berapa kali setiap kata muncul dalam suatu
teks. Kita menggunakan hash map dengan kata-kata sebagai kunci dan menaikkan
nilainya untuk melacak berapa kali kita telah melihat kata tersebut. Jika itu
adalah pertama kalinya kita melihat suatu kata, pertama-tama kita akan
menyisipkan nilai 0.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-25/src/main.rs:here}}
```

<span class="caption">Daftar 8-25: Menghitung kemunculan kata menggunakan hash
map yang menyimpan kata dan jumlah kemunculannya</span>

Kode ini akan mencetak `{"world": 2, "hello": 1, "wonderful": 1}`. Anda mungkin
melihat pasangan kunci/nilai yang sama dicetak dalam urutan yang berbeda: ingat
dari bagian [“Mengakses Nilai di dalam Hash Map”][access]<!-- ignore --> bahwa
melakukan iterasi pada hash map terjadi dalam urutan acak.

Method `split_whitespace` mengembalikan iterator atas sub-slice, yang dipisahkan
oleh spasi putih (*whitespace*), dari nilai di dalam `text`. Method `or_insert`
mengembalikan reference mutable (`&mut V`) ke nilai untuk kunci yang
ditentukan. Di sini kita menyimpan reference mutable tersebut di variabel
`count`, jadi untuk menetapkan nilai ke sana, pertama-tama kita harus melakukan
dereference terhadap `count` menggunakan tanda bintang (`*`). Reference mutable
tersebut keluar dari cakupan di akhir loop `for`, sehingga semua perubahan ini
aman dan diizinkan oleh aturan borrowing.

### Fungsi Hashing

Secara bawaan, `HashMap` menggunakan fungsi hashing yang disebut _SipHash_ yang
dapat memberikan ketahanan terhadap serangan Denial of Service (DoS) yang
melibatkan tabel hash[^siphash]<!-- ignore -->. Ini bukanlah algoritma hashing
tercepat yang tersedia, tetapi pertukaran (*trade-off*) untuk keamanan yang
lebih baik sebanding dengan penurunan performanya. Jika Anda memprofilkan kode
Anda dan mendapati bahwa fungsi hash bawaan terlalu lambat untuk keperluan
Anda, Anda dapat beralih ke fungsi lain dengan menentukan hasher yang berbeda.
_Hasher_ adalah tipe yang mengimplementasikan trait `BuildHasher`. Kita akan
membahas trait dan cara mengimplementasikannya di Bab 10. Anda tidak harus
mengimplementasikan hasher Anda sendiri dari awal;
[crates.io](https://crates.io/)<!-- ignore --> memiliki library yang dibagikan
oleh pengguna Rust lain yang menyediakan hasher untuk mengimplementasikan
banyak algoritma hashing umum.

[^siphash]: [https://en.wikipedia.org/wiki/SipHash](https://en.wikipedia.org/wiki/SipHash)

## Ringkasan

Vector, string, dan hash map akan menyediakan banyak sekali fungsionalitas yang
diperlukan dalam program saat Anda perlu menyimpan, mengakses, dan memodifikasi
data. Berikut adalah beberapa latihan yang kini seharusnya sudah dapat Anda
selesaikan:

- Diberikan daftar integer, gunakan vector dan kembalikan nilai median (saat
  diurutkan, nilai di posisi tengah) dan modus (nilai yang paling sering muncul;
  hash map akan berguna di sini) dari daftar tersebut.
- Konversikan string ke pig latin. Konsonan pertama dari setiap kata dipindahkan
  ke akhir kata dan ditambahkan “ay”, sehingga “first” menjadi “irst-fay”. Kata
  yang diawali huruf vokal ditambahkan “hay” di akhirnya (“apple” menjadi
  “apple-hay”). Ingatlah detail tentang enkoding UTF-8!
- Menggunakan hash map dan vector, buat antarmuka teks untuk memungkinkan
  pengguna menambahkan nama karyawan ke sebuah departemen di perusahaan.
  Misalnya, “Tambahkan Sally ke Engineering” atau “Tambahkan Amir ke Sales.”
  Kemudian izinkan pengguna mengambil daftar semua orang di suatu departemen
  atau semua orang di perusahaan berdasarkan departemen, yang diurutkan secara
  alfabetis.

Dokumentasi API pustaka standar menjelaskan method yang dimiliki vector,
string, dan hash map yang akan sangat membantu untuk latihan-latihan ini!

Kita mulai memasuki program yang lebih kompleks di mana operasi dapat gagal,
jadi ini adalah waktu yang tepat untuk membahas penanganan kesalahan. Kita akan
membahasnya selanjutnya!

[validating-references-with-lifetimes]: ch10-03-lifetime-syntax.html#memvalidasi-reference-dengan-lifetime
[access]: #mengakses-nilai-di-dalam-hash-map
