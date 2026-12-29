## Lampiran E - Edisi

Di Bab 1, Anda melihat bahwa `cargo new` menambahkan sedikit metadata ke file
*Cargo.toml* Anda tentang sebuah edisi (*edition*). Lampiran ini membahas apa
artinya!

Bahasa dan kompiler Rust memiliki siklus rilis enam minggu, yang berarti
pengguna mendapatkan aliran fitur baru yang konstan. Bahasa pemrograman lain
merilis perubahan yang lebih besar lebih jarang; Rust merilis pembaruan yang
lebih kecil lebih sering. Setelah beberapa waktu, semua perubahan kecil ini
terakumulasi. Namun dari rilis ke rilis, mungkin sulit untuk melihat kembali dan
berkata, “Wah, antara Rust 1.10 dan Rust 1.31, Rust telah banyak berubah!”

Setiap dua atau tiga tahun, tim Rust menghasilkan *edisi* Rust baru. Setiap
edisi menyatukan fitur-fitur yang telah masuk menjadi paket yang jelas dengan
dokumentasi dan perkakas yang diperbarui sepenuhnya. Edisi baru dikirimkan
sebagai bagian dari proses rilis enam minggu yang biasa.

Edisi melayani tujuan yang berbeda bagi orang yang berbeda:

* Bagi pengguna aktif Rust, edisi baru menyatukan perubahan-perubahan inkremental
  menjadi paket yang mudah dipahami.
* Bagi non-pengguna, edisi baru menandakan bahwa beberapa kemajuan besar telah
  hadir, yang mungkin membuat Rust layak untuk dilirik kembali.
* Bagi mereka yang mengembangkan Rust, edisi baru menyediakan titik temu
  (*rallying point*) bagi proyek secara keseluruhan.

Pada saat penulisan ini, tiga edisi Rust tersedia: Rust 2015, Rust 2018, dan
Rust 2021. Buku ini ditulis menggunakan idiom edisi Rust 2021.

Kunci `edition` di *Cargo.toml* menunjukkan edisi mana yang harus digunakan
kompiler untuk kode Anda. Jika kunci tersebut tidak ada, Rust menggunakan `2015`
sebagai nilai edisi demi alasan kompatibilitas mundur (*backward
compatibility*).

Setiap proyek dapat memilih masuk (*opt in*) ke edisi selain edisi default 2015.
Edisi dapat berisi perubahan yang tidak kompatibel, seperti menyertakan kata
kunci baru yang berkonflik dengan pengenal dalam kode. Namun, kecuali Anda
memilih untuk mengikuti perubahan tersebut, kode Anda akan terus dapat
dikompilasi bahkan saat Anda memutakhirkan versi kompiler Rust yang Anda
gunakan.

Semua versi kompiler Rust mendukung edisi apa pun yang ada sebelum rilis
kompiler tersebut, dan kompiler dapat menautkan crate dari edisi mana pun yang
didukung secara bersama-sama. Perubahan edisi hanya memengaruhi cara kompiler
mem-parse kode pada awalnya. Oleh karena itu, jika Anda menggunakan Rust 2015
dan salah satu dependensi Anda menggunakan Rust 2018, proyek Anda akan tetap
terkompilasi dan dapat menggunakan dependensi tersebut. Situasi sebaliknya, di
mana proyek Anda menggunakan Rust 2018 dan sebuah dependensi menggunakan Rust
2015, juga dapat berjalan dengan baik.

Agar jelas: sebagian besar fitur akan tersedia di semua edisi. Pengembang yang
menggunakan edisi Rust apa pun akan terus melihat peningkatan seiring dibuatnya
rilis stabil baru. Namun, dalam beberapa kasus, terutama saat kata kunci baru
ditambahkan, beberapa fitur baru mungkin hanya tersedia di edisi yang lebih
baru. Anda perlu beralih edisi jika ingin memanfaatkan fitur-fitur tersebut.

Untuk detail selengkapnya, [*Edition
Guide*](https://doc.rust-lang.org/stable/edition-guide/) adalah buku lengkap
tentang edisi yang merinci perbedaan antar edisi dan menjelaskan cara
memutakhirkan kode Anda secara otomatis ke edisi baru melalui `cargo fix`.
