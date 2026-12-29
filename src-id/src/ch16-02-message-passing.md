## Menggunakan Message Passing untuk Mentransfer Data Antar Thread

Satu pendekatan yang semakin populer untuk memastikan konkurensi yang aman adalah
_message passing_, di mana thread atau aktor berkomunikasi dengan saling
mengirimkan pesan yang berisi data. Berikut idenya dalam sebuah slogan dari
[dokumentasi bahasa Go](https://golang.org/doc/effective_go.html#concurrency):
“Jangan berkomunikasi dengan berbagi memori; sebaliknya, bagilah memori dengan
berkomunikasi.”

Untuk mewujudkan konkurensi pengiriman pesan, pustaka standar Rust menyediakan
implementasi _channel_. Channel adalah konsep pemrograman umum yang digunakan
untuk mengirim data dari satu thread ke thread lain.

Anda dapat membayangkan channel dalam pemrograman seperti saluran air searah,
misalnya aliran sungai atau kali. Jika Anda meletakkan sesuatu seperti bebek
karet ke dalam sungai, benda itu akan mengalir ke hilir menuju ujung saluran
air.

Sebuah channel memiliki dua bagian: pengirim (_transmitter_) dan penerima
(_receiver_). Bagian pengirim adalah lokasi hulu tempat Anda meletakkan bebek
karet ke dalam sungai, dan bagian penerima adalah tempat bebek karet berakhir di
hilir. Satu bagian kode Anda memanggil method pada pengirim dengan data yang
ingin dikirim, dan bagian lain memeriksa sisi penerima untuk pesan yang masuk.
Sebuah channel dikatakan _tertutup_ (_closed_) jika salah satu bagian pengirim
atau penerimanya di-drop.

Di sini, kita akan membangun sebuah program secara bertahap yang memiliki satu
thread untuk menghasilkan nilai dan mengirimkannya melalui channel, serta thread
lain yang akan menerima nilai-nilai tersebut dan mencetaknya. Kita akan mengirim
nilai sederhana antar thread menggunakan channel untuk mengilustrasikan fitur
ini. Setelah Anda terbiasa dengan teknik ini, Anda dapat menggunakan channel
untuk thread mana pun yang perlu saling berkomunikasi, seperti sistem obrolan
(_chat_) atau sistem di mana banyak thread melakukan sebagian perhitungan dan
mengirim hasilnya ke satu thread yang menggabungkannya.

Pertama, pada Daftar 16-6, kita akan membuat channel tetapi belum melakukan apa
pun dengannya. Perhatikan bahwa kode ini belum dapat dikompilasi karena Rust
belum mengetahui tipe nilai apa yang ingin kita kirim melalui channel tersebut.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch16-fearless-concurrency/listing-16-06/src/main.rs}}
```

<span class="caption">Daftar 16-6: Membuat channel dan menetapkan kedua
bagiannya ke `tx` dan `rx`</span>

Kita membuat channel baru menggunakan fungsi `mpsc::channel`; `mpsc` adalah
singkatan dari _multiple producer, single consumer_ (banyak produsen, satu
konsumen). Singkatnya, cara pustaka standar Rust mengimplementasikan channel
berarti sebuah channel dapat memiliki banyak ujung _pengirim_ yang menghasilkan
nilai, tetapi hanya satu ujung _penerima_ yang mengonsumsi nilai-nilai tersebut.
Bayangkan beberapa anak sungai mengalir bersama menjadi satu sungai besar:
segala sesuatu yang dikirim melalui anak sungai mana pun akan berakhir di satu
sungai yang sama. Untuk saat ini kita akan mulai dengan satu produsen, tetapi
kita akan menambahkan banyak produsen setelah contoh ini berhasil berjalan.

Fungsi `mpsc::channel` mengembalikan sebuah tuple, dengan elemen pertamanya
adalah ujung pengirim—transmitter—dan elemen keduanya adalah ujung
penerima—receiver. Singkatan `tx` dan `rx` secara tradisional digunakan di banyak
bidang untuk _transmitter_ dan _receiver_ secara berturut-turut, sehingga kita
menamai variabel kita seperti itu untuk menunjukkan masing-masing ujung. Kita
menggunakan pernyataan `let` dengan pola yang mendestruktur tuple tersebut; kita
akan membahas penggunaan pola dalam pernyataan `let` dan destrukturisasi di Bab
18. Untuk saat ini, ketahuilah bahwa menggunakan pernyataan `let` dengan cara
ini merupakan pendekatan yang praktis untuk mengekstrak bagian-bagian dari tuple
yang dikembalikan oleh `mpsc::channel`.

Mari kita pindahkan ujung pengirim ke dalam thread yang di-spawn dan membuatnya
mengirim satu string sehingga thread yang di-spawn berkomunikasi dengan thread
utama, seperti yang ditunjukkan pada Daftar 16-7. Ini seperti meletakkan bebek
karet di hulu sungai atau mengirim pesan obrolan dari satu thread ke thread
lain.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch16-fearless-concurrency/listing-16-07/src/main.rs}}
```

<span class="caption">Daftar 16-7: Memindahkan `tx` ke thread yang di-spawn dan
mengirim “hi”</span>

Sekali lagi, kita menggunakan `thread::spawn` untuk membuat thread baru dan
kemudian menggunakan `move` untuk memindahkan `tx` ke dalam closure sehingga
thread yang di-spawn memiliki `tx`. Thread yang di-spawn harus memiliki
transmitter agar dapat mengirim pesan melalui channel. Transmitter memiliki
method `send` yang menerima nilai yang ingin kita kirim. Method `send`
mengembalikan tipe `Result<T, E>`, sehingga jika receiver sudah di-drop dan
tidak ada tujuan untuk mengirim nilai, operasi pengiriman akan mengembalikan
kesalahan. Dalam contoh ini, kita memanggil `unwrap` agar panik jika terjadi
kesalahan. Namun dalam aplikasi nyata, kita akan menanganinya dengan benar:
kembalilah ke Bab 9 untuk meninjau strategi penanganan kesalahan yang tepat.

Pada Daftar 16-8, kita akan mengambil nilai dari receiver di thread utama. Ini
seperti mengambil kembali bebek karet dari air di ujung sungai atau menerima
pesan obrolan.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch16-fearless-concurrency/listing-16-08/src/main.rs}}
```

<span class="caption">Daftar 16-8: Menerima nilai “hi” di thread utama dan
mencetaknya</span>

Receiver memiliki dua method yang berguna: `recv` dan `try_recv`. Kita
menggunakan `recv`, singkatan dari _receive_ (terima), yang akan memblokir
eksekusi thread utama dan menunggu hingga sebuah nilai dikirim melalui channel.
Begitu suatu nilai dikirim, `recv` akan mengembalikannya dalam `Result<T, E>`.
Ketika transmitter ditutup, `recv` akan mengembalikan kesalahan untuk memberi
sinyal bahwa tidak akan ada lagi nilai yang datang.

Method `try_recv` tidak memblokir, melainkan akan langsung mengembalikan
`Result<T, E>`: nilai `Ok` yang menyimpan pesan jika ada yang tersedia, dan
nilai `Err` jika tidak ada pesan saat itu. Menggunakan `try_recv` berguna jika
thread ini memiliki pekerjaan lain yang harus dilakukan sambil menunggu pesan:
kita dapat menulis loop yang memanggil `try_recv` sesekali, menangani pesan
jika tersedia, dan jika tidak, mengerjakan tugas lain sebentar hingga memeriksa
kembali.

Kami menggunakan `recv` dalam contoh ini demi kesederhanaan; kita tidak memiliki
pekerjaan lain untuk dilakukan oleh thread utama selain menunggu pesan, sehingga
memblokir thread utama sudah tepat.

Ketika kita menjalankan kode pada Daftar 16-8, kita akan melihat nilai dicetak
dari thread utama:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
```

Sempurna!

### Channel dan Pemindahan Ownership

Aturan ownership memainkan peran penting dalam pengiriman pesan karena membantu
Anda menulis kode konkuren yang aman. Mencegah kesalahan dalam pemrograman
konkuren adalah keuntungan dari memikirkan ownership di seluruh program Rust
Anda. Mari kita lakukan eksperimen untuk menunjukkan bagaimana channel dan
ownership bekerja sama untuk mencegah masalah: kita akan mencoba menggunakan
nilai `val` di dalam thread yang di-spawn _setelah_ kita mengirimkannya melalui
channel. Cobalah mengompilasi kode pada Daftar 16-9 untuk melihat mengapa kode
ini tidak diizinkan:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch16-fearless-concurrency/listing-16-09/src/main.rs}}
```

<span class="caption">Daftar 16-9: Mencoba menggunakan `val` setelah kita
mengirimkannya melalui channel</span>

Di sini, kita mencoba mencetak `val` setelah mengirimkannya melalui channel
lewat `tx.send`. Mengizinkan hal ini adalah ide yang buruk: begitu nilai
tersebut dikirim ke thread lain, thread tersebut dapat memodifikasi atau
melakukan drop terhadapnya sebelum kita mencoba menggunakan nilai itu lagi.
Berpotensi, modifikasi dari thread lain tersebut dapat menyebabkan kesalahan atau
hasil yang tidak terduga akibat data yang tidak konsisten atau sudah tidak ada.
Namun, Rust memberi kita kesalahan jika kita mencoba mengompilasi kode pada
Daftar 16-9:

```console
{{#include ../../listings/ch16-fearless-concurrency/listing-16-09/output.txt}}
```

Kesalahan konkurensi kita telah menyebabkan kesalahan waktu kompilasi. Fungsi
`send` mengambil ownership dari parameternya, dan ketika nilainya dipindahkan,
receiver mengambil ownership atas nilai tersebut. Hal ini mencegah kita
menggunakan nilai itu lagi secara tidak sengaja setelah mengirimkannya; sistem
ownership memeriksa bahwa semuanya aman.

### Mengirim Beberapa Nilai dan Melihat Receiver Menunggu

Kode pada Daftar 16-8 berhasil dikompilasi dan dijalankan, tetapi tidak
menunjukkan dengan jelas kepada kita bahwa dua thread terpisah saling berbicara
melalui channel. Pada Daftar 16-10 kami telah melakukan beberapa modifikasi yang
akan membuktikan bahwa kode pada Daftar 16-8 berjalan secara konkuren: thread
yang di-spawn sekarang akan mengirim beberapa pesan dan berhenti sejenak selama
satu detik di antara setiap pesan.

<span class="filename">Nama file: src/main.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch16-fearless-concurrency/listing-16-10/src/main.rs}}
```

<span class="caption">Daftar 16-10: Mengirim beberapa pesan dan berhenti sejenak
di antara setiap pesan</span>

Kali ini, thread yang di-spawn memiliki vector berisi string yang ingin kita
kirim ke thread utama. Kita melakukan iterasi terhadap elemen-elemennya,
mengirim masing-masing secara individual, dan berhenti sejenak di antara
masing-masing pesan dengan memanggil fungsi `thread::sleep` dengan nilai
`Duration` sebesar 1 detik.

Di thread utama, kita tidak memanggil fungsi `recv` secara eksplisit lagi:
sebagai gantinya, kita memperlakukan `rx` sebagai sebuah iterator. Untuk setiap
nilai yang diterima, kita mencetaknya. Ketika channel ditutup, iterasi akan
berakhir.

Saat menjalankan kode pada Daftar 16-10, Anda akan melihat output berikut dengan
jeda 1 detik di antara setiap baris:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
Got: from
Got: the
Got: thread
```

Karena kita tidak memiliki kode yang berhenti sejenak atau menunda di dalam loop
`for` pada thread utama, kita dapat mengetahui bahwa thread utama memang sedang
menunggu untuk menerima nilai dari thread yang di-spawn.

### Membuat Banyak Produsen dengan Mengkloning Transmitter

Sebelumnya kami menyebutkan bahwa `mpsc` adalah akronim dari _multiple
producer, single consumer_. Mari kita manfaatkan `mpsc` dan perluas kode pada
Daftar 16-10 untuk membuat beberapa thread yang semuanya mengirim nilai ke
receiver yang sama. Kita dapat melakukannya dengan mengkloning transmitter,
seperti yang ditunjukkan pada Daftar 16-11:

<span class="filename">Nama file: src/main.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch16-fearless-concurrency/listing-16-11/src/main.rs:here}}
```

<span class="caption">Daftar 16-11: Mengirim beberapa pesan dari banyak
produsen</span>

Kali ini, sebelum kita membuat thread pertama yang di-spawn, kita memanggil
`clone` pada transmitter. Ini akan memberi kita transmitter baru yang dapat kita
teruskan ke thread pertama yang di-spawn. Kita meneruskan transmitter asli ke
thread kedua yang di-spawn. Ini memberi kita dua thread, masing-masing mengirim
pesan yang berbeda ke satu receiver yang sama.

Saat Anda menjalankan kode tersebut, output Anda akan terlihat seperti ini:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
Got: more
Got: from
Got: messages
Got: for
Got: the
Got: thread
Got: you
```

Anda mungkin melihat nilai-nilai tersebut dalam urutan lain, bergantung pada
sistem Anda. Inilah yang membuat konkurensi menarik sekaligus sulit. Jika Anda
bereksperimen dengan `thread::sleep`, memberinya berbagai nilai di thread yang
berbeda, setiap eksekusi akan menjadi lebih nondeterministik dan menghasilkan
output yang berbeda setiap kali dijalankan.

Setelah melihat cara kerja channel, mari kita lihat metode konkurensi yang
berbeda.
