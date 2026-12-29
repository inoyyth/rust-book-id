# Penanganan Kesalahan

Kesalahan adalah kenyataan hidup dalam perangkat lunak, sehingga Rust memiliki
sejumlah fitur untuk menangani situasi ketika sesuatu berjalan tidak semestinya.
Dalam banyak kasus, Rust mengharuskan Anda mengakui kemungkinan adanya
kesalahan dan mengambil tindakan sebelum kode Anda dapat dikompilasi.
Persyaratan ini membuat program Anda lebih tangguh dengan memastikan bahwa Anda
akan menemukan kesalahan dan menanganinya secara tepat sebelum menerapkan kode
Anda ke produksi!

Rust mengelompokkan kesalahan ke dalam dua kategori utama: kesalahan *yang dapat
dipulihkan* (*recoverable*) dan kesalahan *yang tidak dapat dipulihkan*
(*unrecoverable*). Untuk kesalahan yang dapat dipulihkan, seperti kesalahan
*file tidak ditemukan*, kemungkinan besar kita hanya ingin melaporkan masalahnya
kepada pengguna dan mencoba lagi operasinya. Kesalahan yang tidak dapat
dipulihkan selalu merupakan gejala dari bug, seperti mencoba mengakses lokasi
di luar batas akhir sebuah array, sehingga kita ingin segera menghentikan
program.

Sebagian besar bahasa pemrograman tidak membedakan kedua jenis kesalahan ini dan
menangani keduanya dengan cara yang sama, menggunakan mekanisme seperti
eksepsi (*exception*). Rust tidak memiliki eksepsi. Sebagai gantinya, Rust
memiliki tipe `Result<T, E>` untuk kesalahan yang dapat dipulihkan dan makro
`panic!` yang menghentikan eksekusi ketika program menemui kesalahan yang tidak
dapat dipulihkan. Bab ini membahas pemanggilan `panic!` terlebih dahulu,
kemudian membahas pengembalian nilai `Result<T, E>`. Selain itu, kita akan
mengeksplorasi pertimbangan saat memutuskan apakah akan mencoba memulihkan diri
dari suatu kesalahan atau menghentikan eksekusi.
