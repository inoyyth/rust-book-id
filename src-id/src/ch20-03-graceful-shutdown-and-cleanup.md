## Shutdown dan Pembersihan Anggun

Kode pada Daftar 20-20 merespons permintaan secara asinkron melalui penggunaan
thread pool, sesuai dengan yang kita inginkan. Kita mendapatkan beberapa
peringatan tentang field `workers`, `id`, dan `thread` yang tidak kita gunakan
secara langsung, yang mengingatkan kita bahwa kita belum membersihkan apa pun.
Ketika kita menggunakan metode <span class="keystroke">ctrl-c</span> yang kurang
elegan untuk menghentikan thread utama, semua thread lain juga langsung
dihentikan, meskipun mereka sedang berada di tengah-tengah melayani permintaan.

Selanjutnya, kita akan mengimplementasikan trait `Drop` untuk memanggil `join`
pada setiap thread di dalam pool sehingga mereka dapat menyelesaikan permintaan
yang sedang dikerjakan sebelum ditutup. Kemudian kita akan mengimplementasikan
cara untuk memberi tahu thread-thread tersebut bahwa mereka harus berhenti
menerima permintaan baru dan melakukan shutdown. Untuk melihat kode ini beraksi,
kita akan memodifikasi server kita agar hanya menerima dua permintaan sebelum
melakukan shutdown thread pool secara anggun.

### Mengimplementasikan Trait `Drop` pada `ThreadPool`

Mari kita mulai dengan mengimplementasikan `Drop` pada thread pool kita. Ketika
pool di-drop, semua thread kita harus bergabung (`join`) untuk memastikan
mereka menyelesaikan pekerjaannya. Daftar 20-22 menunjukkan upaya pertama pada
implementasi `Drop`; kode ini belum dapat bekerja sepenuhnya.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-22/src/lib.rs:here}}
```

<span class="caption">Daftar 20-22: Menggabungkan setiap thread ketika thread
pool keluar dari cakupan</span>

Pertama, kita melakukan loop melalui setiap `workers` thread pool. Kita
menggunakan `&mut` untuk ini karena `self` adalah reference yang dapat diubah
(_mutable_), dan kita juga perlu dapat mengubah `worker`. Untuk setiap worker,
kita mencetak pesan yang menyatakan bahwa worker tertentu ini sedang dimatikan
(_shutting down_), lalu kita memanggil `join` pada thread milik worker tersebut.
Jika pemanggilan `join` gagal, kita menggunakan `unwrap` untuk membuat Rust
panik dan masuk ke shutdown yang tidak anggun.

Berikut adalah kesalahan yang kita dapatkan ketika mengompilasi kode ini:

```console
{{#include ../../listings/ch20-web-server/listing-20-22/output.txt}}
```

Kesalahan tersebut memberi tahu kita bahwa kita tidak dapat memanggil `join`
karena kita hanya memiliki peminjaman yang dapat diubah (_mutable borrow_) dari
setiap `worker` dan `join` mengambil ownership argumennya. Untuk mengatasi
masalah ini, kita perlu memindahkan thread keluar dari instance `Worker` yang
memiliki `thread` agar `join` dapat mengonsumsi thread tersebut. Kita melakukan
ini pada Daftar 17-15: jika `Worker` menyimpan `Option<thread::JoinHandle<()>>`
sebagai gantinya, kita dapat memanggil method `take` pada `Option` untuk
memindahkan nilai keluar dari varian `Some` dan meninggalkan varian `None` di
tempatnya. Dengan kata lain, `Worker` yang sedang berjalan akan memiliki varian
`Some` di dalam `thread`, dan ketika kita ingin membersihkan sebuah `Worker`,
kita akan mengganti `Some` dengan `None` sehingga `Worker` tidak memiliki thread
untuk dijalankan.

Jadi kita tahu bahwa kita ingin memperbarui definisi `Worker` seperti ini:

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch20-web-server/no-listing-04-update-worker-definition/src/lib.rs:here}}
```

Sekarang mari kita mengandalkan kompiler untuk menemukan tempat lain yang perlu
diubah. Saat memeriksa kode ini, kita mendapatkan dua kesalahan:

```console
{{#include ../../listings/ch20-web-server/no-listing-04-update-worker-definition/output.txt}}
```

Mari kita atasi kesalahan kedua, yang menunjuk ke kode di akhir `Worker::new`;
kita perlu membungkus nilai `thread` dalam `Some` saat membuat `Worker` baru.
Buat perubahan berikut untuk memperbaiki kesalahan ini:

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch20-web-server/no-listing-05-fix-worker-new/src/lib.rs:here}}
```

Kesalahan pertama ada di implementasi `Drop` kita. Kami menyebutkan sebelumnya
bahwa kita bermaksud memanggil `take` pada nilai `Option` untuk memindahkan
`thread` keluar dari `worker`. Perubahan berikut akan melakukannya:

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../../listings/ch20-web-server/no-listing-06-fix-threadpool-drop/src/lib.rs:here}}
```

Seperti yang dibahas di Bab 17, method `take` pada `Option` mengambil varian
`Some` keluar dan meninggalkan `None` di tempatnya. Kita menggunakan `if let`
untuk mendestrukturisasi `Some` dan mendapatkan thread-nya; lalu kita memanggil
`join` pada thread tersebut. Jika thread milik worker sudah `None`, kita tahu
bahwa thread worker tersebut telah dibersihkan, sehingga tidak ada yang terjadi
dalam kasus tersebut.

### Memberi Sinyal kepada Thread untuk Berhenti Mendengarkan Pekerjaan

Dengan semua perubahan yang telah kita buat, kode kita terkompilasi tanpa
peringatan apa pun. Namun, kabar buruknya adalah kode ini belum berfungsi
sesuai dengan yang kita inginkan. Kuncinya terletak pada logika di dalam closure
yang dijalankan oleh thread milik instance `Worker`: saat ini, kita memanggil
`join`, tetapi itu tidak akan mematikan thread karena mereka melakukan `loop`
selamanya mencari pekerjaan. Jika kita mencoba men-drop `ThreadPool` dengan
implementasi `drop` kita saat ini, thread utama akan memblokir selamanya
menunggu thread pertama selesai.

Untuk memperbaiki masalah ini, kita memerlukan perubahan pada implementasi `drop`
`ThreadPool` dan kemudian perubahan pada loop `Worker`.

Pertama, kita akan mengubah implementasi `drop` `ThreadPool` untuk secara
eksplisit men-drop `sender` sebelum menunggu thread-thread selesai. Daftar 20-23
menunjukkan perubahan pada `ThreadPool` untuk secara eksplisit men-drop
`sender`. Kita menggunakan teknik `Option` dan `take` yang sama seperti yang
kita lakukan dengan thread agar dapat memindahkan `sender` keluar dari
`ThreadPool`:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground,not_desired_behavior
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-23/src/lib.rs:here}}
```

<span class="caption">Daftar 20-23: Secara eksplisit men-drop `sender` sebelum
menggabungkan thread worker</span>

Men-drop `sender` akan menutup channel, yang menandakan tidak ada lagi pesan
yang akan dikirim. Ketika itu terjadi, semua pemanggilan `recv` yang dilakukan
para worker dalam loop tak terbatas akan mengembalikan kesalahan. Pada Daftar
20-24, kita mengubah loop `Worker` agar keluar dari loop secara anggun dalam
kasus tersebut, yang berarti thread-thread akan selesai ketika implementasi
`drop` `ThreadPool` memanggil `join` pada mereka.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-24/src/lib.rs:here}}
```

<span class="caption">Daftar 20-24: Secara eksplisit keluar dari loop ketika
`recv` mengembalikan kesalahan</span>

Untuk melihat kode ini beraksi, mari kita modifikasi `main` agar hanya menerima
dua permintaan sebelum mematikan server secara anggun, seperti yang ditunjukkan
pada Daftar 20-25.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch20-web-server/listing-20-25/src/main.rs:here}}
```

<span class="caption">Daftar 20-25: Mematikan server setelah melayani dua
permintaan dengan keluar dari loop</span>

Anda tentu tidak ingin server web di dunia nyata mati setelah hanya melayani
dua permintaan. Kode ini hanya mendemonstrasikan bahwa shutdown dan pembersihan
anggun berjalan dengan baik.

Method `take` didefinisikan dalam trait `Iterator` dan membatasi iterasi hingga
paling banyak dua item pertama. `ThreadPool` akan keluar dari cakupan di akhir
`main`, dan implementasi `drop` akan berjalan.

Jalankan server dengan `cargo run`, dan buat tiga permintaan. Permintaan ketiga
seharusnya mengalami kesalahan, dan di terminal Anda seharusnya melihat keluaran
yang mirip dengan ini:

<!-- manual-regeneration
cd listings/ch20-web-server/listing-20-25
cargo run
curl http://127.0.0.1:7878
curl http://127.0.0.1:7878
curl http://127.0.0.1:7878
third request will error because server will have shut down
copy output below
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
    Finished dev [unoptimized + debuginfo] target(s) in 1.0s
     Running `target/debug/hello`
Worker 0 got a job; executing.
Shutting down.
Shutting down worker 0
Worker 3 got a job; executing.
Worker 1 disconnected; shutting down.
Worker 2 disconnected; shutting down.
Worker 3 disconnected; shutting down.
Worker 0 disconnected; shutting down.
Shutting down worker 1
Shutting down worker 2
Shutting down worker 3
```

Anda mungkin melihat urutan worker dan pesan yang dicetak berbeda. Kita dapat
melihat cara kerja kode ini dari pesan-pesan tersebut: worker 0 dan 3
mendapatkan dua permintaan pertama. Server berhenti menerima koneksi setelah
koneksi kedua, dan implementasi `Drop` pada `ThreadPool` mulai dieksekusi
bahkan sebelum worker 3 memulai pekerjaannya. Men-drop `sender` memutus
koneksi semua worker dan memberi tahu mereka untuk shutdown. Para worker
masing-masing mencetak pesan ketika koneksi mereka terputus, lalu thread pool
memanggil `join` untuk menunggu setiap thread worker selesai.

Perhatikan satu aspek menarik dari eksekusi khusus ini: `ThreadPool` men-drop
`sender`, dan sebelum ada worker yang menerima kesalahan, kita mencoba
menggabungkan (`join`) worker 0. Worker 0 belum mendapatkan kesalahan dari
`recv`, sehingga thread utama memblokir menunggu worker 0 selesai. Sementara
itu, worker 3 menerima pekerjaan dan kemudian semua thread menerima kesalahan.
Ketika worker 0 selesai, thread utama menunggu sisa worker selesai. Pada titik
tersebut, mereka semua telah keluar dari loop mereka dan berhenti.

Selamat! Kita sekarang telah menyelesaikan proyek kita; kita memiliki server web
dasar yang menggunakan thread pool untuk merespons secara asinkron. Kita dapat
melakukan shutdown server secara anggun, yang membersihkan semua thread di
dalam pool.

Berikut adalah kode lengkapnya sebagai referensi:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch20-web-server/no-listing-07-final-code/src/main.rs}}
```

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch20-web-server/no-listing-07-final-code/src/lib.rs}}
```

Kita masih bisa berbuat lebih banyak di sini! Jika Anda ingin terus
mengembangkan proyek ini, berikut adalah beberapa ide:

- Tambahkan lebih banyak dokumentasi pada `ThreadPool` dan method publiknya.
- Tambahkan pengujian untuk fungsionalitas pustaka tersebut.
- Ubah pemanggilan `unwrap` menjadi penanganan kesalahan yang lebih tangguh.
- Gunakan `ThreadPool` untuk melakukan tugas selain melayani permintaan web.
- Temukan crate thread pool di [crates.io](https://crates.io/) dan
  implementasikan server web serupa menggunakan crate tersebut sebagai gantinya.
  Kemudian bandingkan API dan ketangguhannya dengan thread pool yang kita
  implementasikan.

## Ringkasan

Kerja bagus! Anda telah berhasil mencapai akhir buku ini! Kami ingin berterima
kasih karena telah bergabung dengan kami dalam tur Rust ini. Anda sekarang siap
untuk mengimplementasikan proyek Rust Anda sendiri dan membantu proyek orang
lain. Ingatlah bahwa ada komunitas sesama Rustacean yang ramah yang dengan
senang hati akan membantu Anda mengatasi tantangan apa pun yang Anda temui
dalam perjalanan Rust Anda.
