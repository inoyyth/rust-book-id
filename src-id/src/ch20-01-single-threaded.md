## Membangun Server Web Single-Threaded

Kita akan mulai dengan membuat server web single-threaded bekerja terlebih
dahulu. Sebelum kita mulai, mari kita lihat gambaran singkat mengenai protokol
yang terlibat dalam membangun server web. Detail dari protokol-protokol ini di
luar cakupan buku ini, tetapi gambaran singkat akan memberi Anda informasi yang
Anda butuhkan.

Dua protokol utama yang terlibat dalam server web adalah _Hypertext Transfer
Protocol_ _(HTTP)_ dan _Transmission Control Protocol_ _(TCP)_. Kedua protokol
tersebut adalah protokol _request-response_, yang berarti _client_ memulai
permintaan (_request_) dan _server_ mendengarkan permintaan tersebut serta
memberikan respons (_response_) kepada client. Isi dari permintaan dan respons
tersebut didefinisikan oleh protokol.

TCP adalah protokol tingkat lebih rendah yang menjelaskan detail bagaimana
informasi berpindah dari satu server ke server lain, tetapi tidak menentukan apa
isi informasi tersebut. HTTP dibangun di atas TCP dengan mendefinisikan isi
permintaan dan respons. Secara teknis dimungkinkan untuk menggunakan HTTP
dengan protokol lain, tetapi dalam sebagian besar kasus, HTTP mengirimkan
datanya melalui TCP. Kita akan bekerja dengan byte mentah dari permintaan dan
respons TCP dan HTTP.

### Mendengarkan Koneksi TCP

Server web kita perlu mendengarkan koneksi TCP, jadi itulah bagian pertama yang
akan kita kerjakan. Pustaka standar menawarkan modul `std::net` yang
memungkinkan kita melakukan hal ini. Mari buat proyek baru seperti biasa:

```console
$ cargo new hello
     Created binary (application) `hello` project
$ cd hello
```

Sekarang masukkan kode pada Daftar 20-1 di _src/main.rs_ untuk memulai. Kode
ini akan mendengarkan di alamat lokal `127.0.0.1:7878` untuk aliran TCP yang
masuk. Ketika menerima aliran yang masuk, kode ini akan mencetak
`Connection established!`.

<span class="filename">Nama file: src/main.rs</span>

```rust,no_run
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-01/src/main.rs}}
```

<span class="caption">Daftar 20-1: Mendengarkan aliran yang masuk dan mencetak
pesan saat kita menerima sebuah aliran</span>

Dengan menggunakan `TcpListener`, kita dapat mendengarkan koneksi TCP di alamat
`127.0.0.1:7878`. Pada alamat tersebut, bagian sebelum titik dua adalah alamat
IP yang merepresentasikan komputer Anda (ini sama di setiap komputer dan tidak
merepresentasikan komputer penulis secara khusus), dan `7878` adalah portnya.
Kita memilih port ini karena dua alasan: HTTP biasanya tidak diterima pada port
ini sehingga server kita kecil kemungkinannya bentrok dengan server web lain
yang mungkin berjalan di mesin Anda, dan 7878 adalah _rust_ jika diketik pada
papan tombol telepon.

Fungsi `bind` dalam skenario ini bekerja seperti fungsi `new` karena akan
mengembalikan instance `TcpListener` yang baru. Fungsi ini disebut `bind`
karena, dalam jaringan, menghubungkan ke sebuah port untuk didengarkan
dikenal sebagai “binding to a port” (mengikat ke sebuah port).

Fungsi `bind` mengembalikan `Result<T, E>`, yang menunjukkan bahwa proses
pengikatan dapat gagal. Misalnya, menghubungkan ke port 80 memerlukan hak akses
administrator (non-administrator hanya dapat mendengarkan pada port di atas
1023), jadi jika kita mencoba menghubungkan ke port 80 tanpa menjadi
administrator, pengikatan tidak akan berhasil. Pengikatan juga tidak akan
berhasil, misalnya, jika kita menjalankan dua instance program kita sehingga
ada dua program yang mendengarkan pada port yang sama. Karena kita menulis
server dasar hanya untuk tujuan pembelajaran, kita tidak akan khawatir tentang
penanganan jenis kesalahan ini; sebagai gantinya, kita menggunakan `unwrap`
untuk menghentikan program jika terjadi kesalahan.

Method `incoming` pada `TcpListener` mengembalikan sebuah iterator yang memberi
kita urutan aliran (lebih tepatnya, aliran bertipe `TcpStream`). Satu _stream_
(aliran) merepresentasikan koneksi terbuka antara client dan server. Sebuah
_connection_ (koneksi) adalah nama untuk proses permintaan dan respons lengkap
di mana client terhubung ke server, server menghasilkan respons, dan server
menutup koneksi. Oleh karena itu, kita akan membaca dari `TcpStream` untuk
melihat apa yang dikirim oleh client dan kemudian menulis respons kita ke aliran
tersebut untuk mengirim data kembali ke client. Secara keseluruhan, loop `for`
ini akan memproses setiap koneksi secara bergiliran dan menghasilkan serangkaian
aliran untuk kita tangani.

Untuk saat ini, penanganan aliran kita terdiri dari memanggil `unwrap` untuk
menghentikan program kita jika aliran memiliki kesalahan; jika tidak ada
kesalahan, program mencetak sebuah pesan. Kita akan menambahkan lebih banyak
fungsionalitas untuk kasus berhasil pada daftar berikutnya. Alasan kita
mungkin menerima kesalahan dari method `incoming` ketika client terhubung ke
server adalah karena kita sebenarnya tidak melakukan iterasi atas koneksi.
Sebaliknya, kita melakukan iterasi atas _percobaan koneksi_. Koneksi mungkin
tidak berhasil karena sejumlah alasan, banyak di antaranya spesifik terhadap
sistem operasi. Misalnya, banyak sistem operasi memiliki batas jumlah koneksi
terbuka simultan yang dapat didukungnya; percobaan koneksi baru di luar jumlah
tersebut akan menghasilkan kesalahan hingga beberapa koneksi yang terbuka
ditutup.

Mari coba jalankan kode ini! Jalankan `cargo run` di terminal lalu muat
_127.0.0.1:7878_ di peramban web. Peramban seharusnya menampilkan pesan kesalahan
seperti “Connection reset,” karena server saat ini belum mengirimkan data apa
pun kembali. Namun saat Anda melihat terminal Anda, Anda seharusnya melihat
beberapa pesan yang dicetak ketika peramban terhubung ke server!

```text
     Running `target/debug/hello`
Connection established!
Connection established!
Connection established!
```

Terkadang, Anda akan melihat beberapa pesan dicetak untuk satu permintaan
peramban; alasannya mungkin karena peramban membuat permintaan untuk halaman
tersebut serta permintaan untuk sumber daya lain, seperti ikon _favicon.ico_
yang muncul di tab peramban.

Bisa juga karena peramban mencoba terhubung ke server beberapa kali sebab
server tidak merespons dengan data apa pun. Ketika `stream` keluar dari cakupan
dan di-drop di akhir loop, koneksi ditutup sebagai bagian dari implementasi
`drop`. Peramban terkadang menangani koneksi yang tertutup dengan mencoba ulang,
karena masalahnya mungkin bersifat sementara. Faktor pentingnya adalah kita
telah berhasil mendapatkan pegangan (_handle_) ke koneksi TCP!

Ingatlah untuk menghentikan program dengan menekan <span
class="keystroke">ctrl-c</span> setelah Anda selesai menjalankan versi kode
tertentu. Lalu jalankan ulang program dengan memanggil perintah `cargo run`
setelah Anda membuat setiap rangkaian perubahan kode untuk memastikan Anda
menjalankan kode terbaru.

### Membaca Permintaan

Mari kita implementasikan fungsionalitas untuk membaca permintaan dari peramban!
Untuk memisahkan tanggung jawab antara mendapatkan koneksi terlebih dahulu dan
kemudian mengambil tindakan terhadap koneksi tersebut, kita akan memulai fungsi
baru untuk memproses koneksi. Dalam fungsi `handle_connection` baru ini, kita
akan membaca data dari aliran TCP dan mencetaknya sehingga kita dapat melihat
data yang dikirim dari peramban. Ubah kode agar terlihat seperti Daftar 20-2.

<span class="filename">Nama file: src/main.rs</span>

```rust,no_run
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-02/src/main.rs}}
```

<span class="caption">Daftar 20-2: Membaca dari `TcpStream` dan mencetak
datanya</span>

Kita membawa `std::io::prelude` dan `std::io::BufReader` ke dalam cakupan untuk
mendapatkan akses ke trait dan tipe yang memungkinkan kita membaca dari dan
menulis ke aliran. Dalam loop `for` di fungsi `main`, alih-alih mencetak pesan
yang mengatakan kita membuat koneksi, kita sekarang memanggil fungsi
`handle_connection` yang baru dan meneruskan `stream` ke dalamnya.

Dalam fungsi `handle_connection`, kita membuat instance `BufReader` baru yang
membungkus reference yang dapat diubah (_mutable_) ke `stream`. `BufReader`
menambahkan buffering dengan mengelola pemanggilan ke method trait
`std::io::Read` untuk kita.

Kita membuat variabel bernama `http_request` untuk mengumpulkan baris-baris
permintaan yang dikirim peramban ke server kita. Kita menunjukkan bahwa kita
ingin mengumpulkan baris-baris ini ke dalam vector dengan menambahkan anotasi
tipe `Vec<_>`.

`BufReader` mengimplementasikan trait `std::io::BufRead`, yang menyediakan
method `lines`. Method `lines` mengembalikan sebuah iterator dari `Result<String,
std::io::Error>` dengan memisahkan aliran data setiap kali melihat byte baris
baru (_newline_). Untuk mendapatkan setiap `String`, kita memetakan (`map`) dan
memanggil `unwrap` pada setiap `Result`. `Result` mungkin berupa kesalahan jika
datanya bukan UTF-8 yang valid atau jika ada masalah saat membaca dari aliran.
Sekali lagi, program produksi harus menangani kesalahan ini dengan lebih anggun,
tetapi kita memilih menghentikan program pada kasus kesalahan demi
kesederhanaan.

Peramban menandakan akhir dari permintaan HTTP dengan mengirimkan dua karakter
baris baru secara berturut-turut, sehingga untuk mendapatkan satu permintaan
dari aliran, kita mengambil baris demi baris hingga mendapatkan baris berupa
string kosong. Setelah kita mengumpulkan baris-baris tersebut ke dalam vector,
kita mencetaknya menggunakan pemformatan debug yang rapi sehingga kita dapat
melihat instruksi yang dikirim peramban web ke server kita.

Mari coba kode ini! Mulai program dan buat permintaan di peramban web lagi.
Perhatikan bahwa kita masih akan mendapatkan halaman kesalahan di peramban,
tetapi keluaran program kita di terminal sekarang akan terlihat mirip seperti
ini:

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
    Finished dev [unoptimized + debuginfo] target(s) in 0.42s
     Running `target/debug/hello`
Request: [
    "GET / HTTP/1.1",
    "Host: 127.0.0.1:7878",
    "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:99.0) Gecko/20100101 Firefox/99.0",
    "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8",
    "Accept-Language: en-US,en;q=0.5",
    "Accept-Encoding: gzip, deflate, br",
    "DNT: 1",
    "Connection: keep-alive",
    "Upgrade-Insecure-Requests: 1",
    "Sec-Fetch-Dest: document",
    "Sec-Fetch-Mode: navigate",
    "Sec-Fetch-Site: none",
    "Sec-Fetch-User: ?1",
    "Cache-Control: max-age=0",
]
```

Bergantung pada peramban Anda, Anda mungkin mendapatkan keluaran yang sedikit
berbeda. Sekarang setelah kita mencetak data permintaan, kita dapat melihat
mengapa kita mendapatkan beberapa koneksi dari satu permintaan peramban dengan
melihat jalur setelah `GET` di baris pertama permintaan. Jika koneksi yang
berulang semuanya meminta _/_, kita tahu bahwa peramban mencoba mengambil _/_
berulang kali karena tidak mendapatkan respons dari program kita.

Mari kita uraikan data permintaan ini untuk memahami apa yang diminta peramban
dari program kita.

### Melihat Lebih Dekat Permintaan HTTP

HTTP adalah protokol berbasis teks, dan sebuah permintaan memiliki format ini:

```text
Method Request-URI HTTP-Version CRLF
headers CRLF
message-body
```

Baris pertama adalah _request line_ (baris permintaan) yang menyimpan informasi
tentang apa yang diminta client. Bagian pertama dari baris permintaan
menunjukkan _method_ yang digunakan, seperti `GET` atau `POST`, yang menjelaskan
bagaimana client membuat permintaan ini. Client kita menggunakan permintaan
`GET`, yang berarti ia meminta informasi.

Bagian selanjutnya dari baris permintaan adalah _/_, yang menunjukkan _Uniform
Resource Identifier_ _(URI)_ yang diminta client: URI hampir sama, tetapi tidak
sepenuhnya sama, dengan _Uniform Resource Locator_ _(URL)_. Perbedaan antara
URI dan URL tidak penting untuk tujuan kita di bab ini, tetapi spesifikasi HTTP
menggunakan istilah URI, jadi kita bisa membayangkan URL sebagai pengganti URI
di sini.

Bagian terakhir adalah versi HTTP yang digunakan client, dan kemudian baris
permintaan diakhiri dengan _urutan CRLF_. (CRLF adalah singkatan dari _carriage
return_ dan _line feed_, yang merupakan istilah dari era mesin ketik!) Urutan
CRLF juga dapat ditulis sebagai `\r\n`, di mana `\r` adalah carriage return dan
`\n` adalah line feed. Urutan CRLF memisahkan baris permintaan dari sisa data
permintaan. Perhatikan bahwa ketika CRLF dicetak, kita melihat baris baru
dimulai alih-alih `\r\n`.

Melihat data baris permintaan yang kita terima dari menjalankan program kita
sejauh ini, kita melihat bahwa `GET` adalah method-nya, _/_ adalah request URI,
dan `HTTP/1.1` adalah versinya.

Setelah baris permintaan, baris-baris yang tersisa mulai dari `Host:` dan
seterusnya adalah header. Permintaan `GET` tidak memiliki body.

Cobalah membuat permintaan dari peramban yang berbeda atau meminta alamat yang
berbeda, seperti _127.0.0.1:7878/test_, untuk melihat bagaimana data permintaan
berubah.

Sekarang setelah kita tahu apa yang diminta peramban, mari kita kirimkan
sejumlah data kembali!

### Menulis Respons

Kita akan mengimplementasikan pengiriman data sebagai respons terhadap permintaan
client. Respons memiliki format berikut:

```text
HTTP-Version Status-Code Reason-Phrase CRLF
headers CRLF
message-body
```

Baris pertama adalah _status line_ (baris status) yang berisi versi HTTP yang
digunakan dalam respons, kode status numerik yang merangkum hasil permintaan,
dan frasa alasan (_reason phrase_) yang memberikan deskripsi teks dari kode
status. Setelah urutan CRLF terdapat header apa pun, urutan CRLF lainnya, dan
body respons.

Berikut adalah contoh respons yang menggunakan HTTP versi 1.1, memiliki kode
status 200, frasa alasan OK, tanpa header, dan tanpa body:

```text
HTTP/1.1 200 OK\r\n\r\n
```

Kode status 200 adalah respons sukses standar. Teks tersebut adalah respons
HTTP sukses yang sangat kecil. Mari kita tulis ini ke aliran sebagai respons
kita terhadap permintaan yang berhasil! Dari fungsi `handle_connection`, hapus
`println!` yang mencetak data permintaan dan ganti dengan kode di Daftar 20-3.

<span class="filename">Nama file: src/main.rs</span>

```rust,no_run
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-03/src/main.rs:here}}
```

<span class="caption">Daftar 20-3: Menulis respons HTTP sukses yang sangat kecil
ke aliran</span>

Baris baru pertama mendefinisikan variabel `response` yang menyimpan data pesan
sukses. Kemudian kita memanggil `as_bytes` pada `response` kita untuk mengubah
data string menjadi byte. Method `write_all` pada `stream` menerima `&[u8]` dan
mengirimkan byte-byte tersebut langsung melalui koneksi. Karena operasi
`write_all` bisa gagal, kita menggunakan `unwrap` pada setiap hasil kesalahan
seperti sebelumnya. Sekali lagi, dalam aplikasi nyata Anda akan menambahkan
penanganan kesalahan di sini.

Dengan perubahan ini, mari kita jalankan kode kita dan buat sebuah permintaan.
Kita tidak lagi mencetak data apa pun ke terminal, sehingga kita tidak akan
melihat keluaran apa pun selain keluaran dari Cargo. Ketika Anda memuat
_127.0.0.1:7878_ di peramban web, Anda seharusnya mendapatkan halaman kosong
alih-alih kesalahan. Anda baru saja menulis kode secara manual untuk menerima
permintaan HTTP dan mengirimkan respons!

### Mengembalikan HTML yang Sebenarnya

Mari kita implementasikan fungsionalitas untuk mengembalikan lebih dari sekadar
halaman kosong. Buat file baru _hello.html_ di root direktori proyek Anda, bukan
di dalam direktori _src_. Anda dapat memasukkan HTML apa pun yang Anda
inginkan; Daftar 20-4 menunjukkan satu kemungkinan.

<span class="filename">Nama file: hello.html</span>

```html
{{#include ../../listings/ch20-web-server/listing-20-05/hello.html}}
```

<span class="caption">Daftar 20-4: Contoh file HTML untuk dikembalikan dalam
sebuah respons</span>

Ini adalah dokumen HTML5 minimal dengan judul dan beberapa teks. Untuk
mengembalikan ini dari server saat permintaan diterima, kita akan memodifikasi
`handle_connection` seperti yang ditunjukkan pada Daftar 20-5 untuk membaca
file HTML, menambahkannya ke respons sebagai body, dan mengirimkannya.

<span class="filename">Nama file: src/main.rs</span>

```rust,no_run
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-05/src/main.rs:here}}
```

<span class="caption">Daftar 20-5: Mengirim isi _hello.html_ sebagai body dari
respons</span>

Kita telah menambahkan `fs` ke pernyataan `use` untuk membawa modul sistem file
pustaka standar ke dalam cakupan. Kode untuk membaca isi file ke dalam string
seharusnya terlihat akrab; kita menggunakannya di Bab 12 saat membaca isi file
untuk proyek I/O kita di Daftar 12-4.

Selanjutnya, kita menggunakan `format!` untuk menambahkan isi file sebagai body
dari respons sukses. Untuk memastikan respons HTTP yang valid, kita menambahkan
header `Content-Length` yang diatur ke ukuran body respons kita, dalam hal ini
ukuran `hello.html`.

Jalankan kode ini dengan `cargo run` dan muat _127.0.0.1:7878_ di peramban
Anda; Anda seharusnya melihat HTML Anda dirender!

Saat ini, kita mengabaikan data permintaan di `http_request` dan hanya
mengirimkan kembali isi file HTML tanpa syarat. Artinya, jika Anda mencoba
meminta _127.0.0.1:7878/something-else_ di peramban Anda, Anda akan tetap
mendapatkan respons HTML yang sama. Saat ini, server kita sangat terbatas dan
tidak melakukan apa yang dilakukan kebanyakan server web. Kita ingin
menyesuaikan respons kita bergantung pada permintaan dan hanya mengirimkan
kembali file HTML untuk permintaan yang terbentuk dengan baik ke _/_.

### Memvalidasi Permintaan dan Merespons secara Selektif

Saat ini, server web kita akan mengembalikan HTML dalam file tidak peduli apa
yang diminta client. Mari kita tambahkan fungsionalitas untuk memeriksa bahwa
peramban meminta _/_ sebelum mengembalikan file HTML dan mengembalikan kesalahan
jika peramban meminta hal lain. Untuk ini kita perlu memodifikasi
`handle_connection`, seperti yang ditunjukkan pada Daftar 20-6. Kode baru ini
memeriksa isi permintaan yang diterima terhadap apa yang kita ketahui sebagai
tampilan permintaan untuk _/_ dan menambahkan blok `if` dan `else` untuk
memperlakukan permintaan secara berbeda.

<span class="filename">Nama file: src/main.rs</span>

```rust,no_run
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-06/src/main.rs:here}}
```

<span class="caption">Daftar 20-6: Menangani permintaan ke _/_ secara berbeda
dari permintaan lainnya</span>

Kita hanya akan melihat baris pertama dari permintaan HTTP, jadi daripada
membaca seluruh permintaan ke dalam vector, kita memanggil `next` untuk
mendapatkan item pertama dari iterator. `unwrap` pertama menangani `Option`
dan menghentikan program jika iterator tidak memiliki item. `unwrap` kedua
menangani `Result` dan memiliki efek yang sama dengan `unwrap` yang ada di
dalam `map` yang ditambahkan pada Daftar 20-2.

Selanjutnya, kita memeriksa `request_line` untuk melihat apakah sama dengan
baris permintaan dari permintaan GET ke jalur _/_. Jika ya, blok `if`
mengembalikan isi file HTML kita.

Jika `request_line` _tidak_ sama dengan permintaan GET ke jalur _/_, itu berarti
kita telah menerima permintaan lain. Kita akan menambahkan kode ke blok `else`
sebentar lagi untuk merespons semua permintaan lainnya.

Jalankan kode ini sekarang dan minta _127.0.0.1:7878_; Anda seharusnya
mendapatkan HTML di _hello.html_. Jika Anda membuat permintaan lain, seperti
_127.0.0.1:7878/something-else_, Anda akan mendapatkan kesalahan koneksi
seperti yang Anda lihat saat menjalankan kode pada Daftar 20-1 dan Daftar 20-2.

Sekarang mari kita tambahkan kode pada Daftar 20-7 ke blok `else` untuk
mengembalikan respons dengan kode status 404, yang menandakan bahwa konten untuk
permintaan tidak ditemukan. Kita juga akan mengembalikan beberapa HTML untuk
halaman yang dirender di peramban yang menunjukkan respons kepada pengguna
akhir.

<span class="filename">Nama file: src/main.rs</span>

```rust,no_run
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-07/src/main.rs:here}}
```

<span class="caption">Daftar 20-7: Merespons dengan kode status 404 dan
halaman kesalahan jika selain _/_ yang diminta</span>

Di sini, respons kita memiliki baris status dengan kode status 404 dan frasa
alasan `NOT FOUND`. Body dari respons akan berupa HTML dalam file _404.html_.
Anda perlu membuat file _404.html_ di sebelah _hello.html_ untuk halaman
kesalahan tersebut; sekali lagi silakan gunakan HTML apa pun yang Anda inginkan
atau gunakan contoh HTML pada Daftar 20-8.

<span class="filename">Nama file: 404.html</span>

```html
{{#include ../../listings/ch20-web-server/listing-20-07/404.html}}
```

<span class="caption">Daftar 20-8: Contoh isi untuk halaman yang dikirimkan
kembali dengan setiap respons 404</span>

Dengan perubahan ini, jalankan kembali server Anda. Meminta _127.0.0.1:7878_
seharusnya mengembalikan isi _hello.html_, dan permintaan lainnya, seperti
_127.0.0.1:7878/foo_, seharusnya mengembalikan HTML kesalahan dari _404.html_.

### Sedikit Refactoring

Saat ini blok `if` dan `else` memiliki banyak pengulangan: keduanya membaca
file dan menulis isi file ke aliran. Satu-satunya perbedaan adalah baris status
dan nama file. Mari kita buat kode lebih ringkas dengan memisahkan perbedaan
tersebut ke dalam baris `if` dan `else` terpisah yang akan menetapkan nilai
baris status dan nama file ke variabel; kita kemudian dapat menggunakan
variabel-variabel tersebut tanpa syarat dalam kode untuk membaca file dan
menulis respons. Daftar 20-9 menunjukkan kode yang dihasilkan setelah
mengganti blok `if` dan `else` yang besar.

<span class="filename">Nama file: src/main.rs</span>

```rust,no_run
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-09/src/main.rs:here}}
```

<span class="caption">Daftar 20-9: Melakukan refactoring pada blok `if` dan
`else` agar hanya berisi kode yang berbeda di antara kedua kasus</span>

Sekarang blok `if` dan `else` hanya mengembalikan nilai yang sesuai untuk baris
status dan nama file dalam sebuah tuple; kita kemudian menggunakan destrukturisasi
untuk menetapkan kedua nilai ini ke `status_line` dan `filename` menggunakan pola
dalam pernyataan `let`, seperti yang dibahas di Bab 18.

Kode yang sebelumnya terduplikasi kini berada di luar blok `if` dan `else` dan
menggunakan variabel `status_line` dan `filename`. Ini membuatnya lebih mudah
untuk melihat perbedaan di antara kedua kasus, dan berarti kita hanya memiliki
satu tempat untuk memperbarui kode jika kita ingin mengubah cara kerja
pembacaan file dan penulisan respons. Perilaku kode di Daftar 20-9 akan sama
dengan yang ada di Daftar 20-8.

Luar biasa! Sekarang kita memiliki server web sederhana dalam sekitar 40 baris
kode Rust yang merespons satu permintaan dengan halaman konten dan merespons
semua permintaan lainnya dengan respons 404.

Saat ini, server kita berjalan dalam satu thread, yang berarti hanya dapat
melayani satu permintaan dalam satu waktu. Mari kita periksa bagaimana hal itu
dapat menjadi masalah dengan menyimulasikan beberapa permintaan yang lambat.
Kemudian kita akan memperbaikinya agar server kita dapat menangani beberapa
permintaan sekaligus.
