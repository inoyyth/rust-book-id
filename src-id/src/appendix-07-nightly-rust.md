## Lampiran G - Bagaimana Rust Dibuat dan “Nightly Rust”

Lampiran ini membahas tentang bagaimana Rust dibuat dan bagaimana hal itu
memengaruhi Anda sebagai pengembang Rust.

### Stabilitas Tanpa Stagnasi

Sebagai sebuah bahasa, Rust *sangat* peduli terhadap stabilitas kode Anda. Kami
ingin Rust menjadi fondasi yang kokoh bagi Anda untuk membangun, dan jika segala
sesuatunya terus berubah, hal itu akan mustahil dilakukan. Pada saat yang sama,
jika kami tidak dapat bereksperimen dengan fitur-fitur baru, kami mungkin tidak
menemukan kelemahan penting hingga setelah fitur tersebut dirilis, saat kami
tidak lagi dapat mengubahnya.

Solusi kami terhadap masalah ini adalah apa yang kami sebut “stabilitas tanpa
stagnasi”, dan prinsip panduan kami adalah ini: Anda tidak perlu pernah takut
untuk memutakhirkan ke versi baru Rust stabil. Setiap pemutakhiran harus
berjalan mulus, tetapi juga harus memberi Anda fitur-fitur baru, lebih sedikit
bug, dan waktu kompilasi yang lebih cepat.

### Tut, Tut! Saluran Rilis dan Menaiki Kereta

Pengembangan Rust beroperasi pada *jadwal kereta*. Artinya, semua pengembangan
dilakukan pada cabang (*branch*) `master` dari repositori Rust. Rilis mengikuti
model kereta rilis perangkat lunak (*software release train*), yang telah
digunakan oleh Cisco IOS dan proyek perangkat lunak lainnya. Terdapat tiga
*saluran rilis* (*release channels*) untuk Rust:

* Nightly
* Beta
* Stable

Sebagian besar pengembang Rust terutama menggunakan saluran stable, tetapi mereka
yang ingin mencoba fitur baru yang eksperimental dapat menggunakan nightly atau
beta.

Berikut adalah contoh cara kerja proses pengembangan dan rilis: mari kita
asumsikan bahwa tim Rust sedang mengerjakan rilis Rust 1.5. Rilis itu terjadi
pada bulan Desember 2015, tetapi ini akan memberi kita nomor versi yang
realistis. Sebuah fitur baru ditambahkan ke Rust: commit baru masuk ke cabang
`master`. Setiap malam, versi nightly baru dari Rust diproduksi. Setiap hari
adalah hari rilis, dan rilis-rilis ini dibuat oleh infrastruktur rilis kami
secara otomatis. Jadi seiring berjalannya waktu, rilis kita terlihat seperti
ini, sekali setiap malam:

```text
nightly: * - - * - - *
```

Setiap enam minggu, tiba waktunya untuk menyiapkan rilis baru! Cabang `beta`
dari repositori Rust bercabang dari cabang `master` yang digunakan oleh nightly.
Sekarang, ada dua rilis:

```text
nightly: * - - * - - *
                     |
beta:                *
```

Sebagian besar pengguna Rust tidak menggunakan rilis beta secara aktif, tetapi
menguji terhadap beta di sistem CI mereka untuk membantu Rust menemukan
kemungkinan regresi. Sementara itu, masih ada rilis nightly setiap malam:

```text
nightly: * - - * - - * - - * - - *
                     |
beta:                *
```

Katakanlah sebuah regresi ditemukan. Untung kita punya waktu untuk menguji
rilis beta sebelum regresi tersebut menyelinap ke rilis stabil! Perbaikan
diterapkan ke `master`, sehingga nightly diperbaiki, lalu perbaikan tersebut
di-backport ke cabang `beta`, dan rilis beta baru diproduksi:

```text
nightly: * - - * - - * - - * - - * - - *
                     |
beta:                * - - - - - - - - *
```

Enam minggu setelah beta pertama dibuat, tiba waktunya untuk rilis stabil!
Cabang `stable` diproduksi dari cabang `beta`:

```text
nightly: * - - * - - * - - * - - * - - * - * - *
                     |
beta:                * - - - - - - - - *
                                       |
stable:                                *
```

Hore! Rust 1.5 selesai! Namun, kita melupakan satu hal: karena enam minggu telah
berlalu, kita juga memerlukan beta baru dari versi Rust *berikutnya*, yaitu 1.6.
Jadi setelah `stable` bercabang dari `beta`, versi `beta` berikutnya bercabang
dari `nightly` lagi:

```text
nightly: * - - * - - * - - * - - * - - * - * - *
                     |                         |
beta:                * - - - - - - - - *       *
                                       |
stable:                                *
```

Ini disebut “model kereta” karena setiap enam minggu, sebuah rilis “meninggalkan
stasiun”, tetapi masih harus menempuh perjalanan melalui saluran beta sebelum
tiba sebagai rilis stabil.

Rust merilis setiap enam minggu, tepat waktu seperti jam. Jika Anda mengetahui
tanggal satu rilis Rust, Anda dapat mengetahui tanggal rilis berikutnya: enam
minggu kemudian. Aspek yang menyenangkan dari penjadwalan rilis setiap enam
minggu adalah kereta berikutnya akan segera datang. Jika suatu fitur kebetulan
tertinggal dari rilis tertentu, tidak perlu khawatir: rilis lainnya akan terjadi
dalam waktu singkat! Ini membantu mengurangi tekanan untuk menyelundupkan fitur
yang mungkin belum matang mendekati tenggat waktu rilis.

Berkat proses ini, Anda selalu dapat memeriksa build Rust berikutnya dan
memverifikasi sendiri bahwa pemutakhirannya mudah dilakukan: jika rilis beta
tidak berfungsi seperti yang diharapkan, Anda dapat melaporkannya kepada tim dan
memperbaikinya sebelum rilis stabil berikutnya terjadi! Kerusakan dalam rilis
beta relatif jarang terjadi, tetapi `rustc` tetaplah sebuah perangkat lunak, dan
bug memang ada.

### Fitur Tidak Stabil

Ada satu catatan lagi dengan model rilis ini: fitur tidak stabil (*unstable
features*). Rust menggunakan teknik yang disebut “feature flags” untuk
menentukan fitur apa saja yang diaktifkan dalam rilis tertentu. Jika fitur baru
sedang dalam pengembangan aktif, fitur itu masuk ke `master`, dan oleh karena
itu, berada di nightly, tetapi di balik sebuah *feature flag*. Jika Anda,
sebagai pengguna, ingin mencoba fitur yang masih dalam pengerjaan tersebut,
Anda bisa melakukannya, tetapi Anda harus menggunakan rilis nightly Rust dan
memberi anotasi pada kode sumber Anda dengan flag yang sesuai untuk memilih
mengaktifkannya (*opt in*).

Jika Anda menggunakan rilis beta atau stable Rust, Anda tidak dapat menggunakan
feature flag apa pun. Ini adalah kunci yang memungkinkan kami mendapatkan
penggunaan praktis dengan fitur-fitur baru sebelum kami menyatakannya stabil
selamanya. Mereka yang ingin menggunakan teknologi mutakhir (*bleeding edge*)
dapat melakukannya, dan mereka yang menginginkan pengalaman yang sangat kokoh
dapat tetap menggunakan stable dan mengetahui bahwa kode mereka tidak akan
rusak. Stabilitas tanpa stagnasi.

Buku ini hanya berisi informasi tentang fitur-fitur stabil, karena fitur yang
masih dalam pengerjaan terus berubah, dan pastinya akan berbeda antara saat buku
ini ditulis dan saat fitur tersebut diaktifkan dalam build stable. Anda dapat
menemukan dokumentasi untuk fitur khusus nightly secara daring.

### Rustup dan Peran Rust Nightly

Rustup memudahkan pergantian antar saluran rilis Rust yang berbeda, baik secara
global maupun per proyek. Secara default, Anda akan menginstal Rust stable.
Untuk menginstal nightly, misalnya:

```console
$ rustup toolchain install nightly
```

Anda juga dapat melihat semua *toolchain* (rilis Rust dan komponen terkait) yang
telah Anda instal dengan `rustup`. Berikut adalah contoh di komputer Windows
salah satu penulis:

```powershell
> rustup toolchain list
stable-x86_64-pc-windows-msvc (default)
beta-x86_64-pc-windows-msvc
nightly-x86_64-pc-windows-msvc
```

Seperti yang Anda lihat, toolchain stable adalah default-nya. Sebagian besar
pengguna Rust menggunakan stable hampir sepanjang waktu. Anda mungkin ingin
menggunakan stable hampir sepanjang waktu, tetapi menggunakan nightly pada proyek
tertentu, karena Anda peduli dengan fitur mutakhir. Untuk melakukannya, Anda
dapat menggunakan `rustup override` di direktori proyek tersebut guna mengatur
toolchain nightly sebagai toolchain yang harus digunakan `rustup` saat Anda
berada di direktori tersebut:

```console
$ cd ~/projects/needs-nightly
$ rustup override set nightly
```

Sekarang, setiap kali Anda memanggil `rustc` atau `cargo` di dalam
*~/projects/needs-nightly*, `rustup` akan memastikan bahwa Anda menggunakan Rust
nightly, alih-alih default Rust stable Anda. Ini sangat berguna ketika Anda
memiliki banyak proyek Rust!

### Proses RFC dan Tim

Jadi bagaimana Anda mengetahui tentang fitur-fitur baru ini? Model pengembangan
Rust mengikuti proses *Request For Comments (RFC)*. Jika Anda menginginkan
peningkatan pada Rust, Anda dapat menulis proposal, yang disebut RFC.

Siapa saja dapat menulis RFC untuk meningkatkan Rust, dan proposal tersebut
ditinjau serta didiskusikan oleh tim Rust, yang terdiri dari banyak subtim
topik. Terdapat daftar lengkap tim [di situs web
Rust](https://www.rust-lang.org/governance), yang mencakup tim untuk setiap
bidang proyek: desain bahasa, implementasi kompiler, infrastruktur, dokumentasi,
dan lainnya. Tim yang sesuai membaca proposal dan komentarnya, menulis beberapa
komentar mereka sendiri, dan pada akhirnya, tercapai konsensus untuk menerima
atau menolak fitur tersebut.

Jika fitur diterima, sebuah issue dibuka di repositori Rust, dan seseorang dapat
mengimplementasikannya. Orang yang mengimplementasikannya sangat mungkin bukan
orang yang pertama kali mengusulkan fitur tersebut! Ketika implementasi sudah
siap, ia masuk ke cabang `master` di balik feature gate, seperti yang telah kita
bahas di bagian [“Fitur Tidak Stabil”](#fitur-tidak-stabil)<!-- ignore -->.

Setelah beberapa waktu, setelah pengembang Rust yang menggunakan rilis nightly
berkesempatan mencoba fitur baru tersebut, anggota tim akan mendiskusikan fitur
tersebut, bagaimana kinerjanya di nightly, dan memutuskan apakah fitur tersebut
layak masuk ke Rust stabil atau tidak. Jika keputusannya adalah untuk
melanjutkan, feature gate dihapus, dan fitur tersebut kini dianggap stabil!
Fitur itu menaiki kereta menuju rilis stabil Rust yang baru.
