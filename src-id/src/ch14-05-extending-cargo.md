## Memperpanjang Cargo dengan Perintah Khusus

Cargo dirancang agar Anda dapat memperluasnya dengan subperintah baru tanpa
harus memodifikasi Cargo. Jika sebuah binari di `$PATH` Anda bernama
`cargo-something`, Anda dapat menjalankannya seolah-olah itu adalah subperintah
Cargo dengan menjalankan `cargo something`. Perintah khusus seperti ini juga
tercantum saat Anda menjalankan `cargo --list`. Dapat menggunakan `cargo
install` untuk menginstal ekstensi lalu menjalankannya sama seperti alat bawaan
Cargo adalah manfaat yang sangat praktis dari desain Cargo!

## Ringkasan

Berbagi kode dengan Cargo dan [crates.io](https://crates.io/)<!-- ignore -->
adalah bagian dari hal yang membuat ekosistem Rust berguna untuk berbagai tugas.
Pustaka standar Rust berukuran kecil dan stabil, tetapi crate mudah dibagikan,
digunakan, dan ditingkatkan pada lini masa yang berbeda dari bahasanya. Jangan
ragu untuk membagikan kode yang berguna bagi Anda di
[crates.io](https://crates.io/)<!-- ignore -->; kemungkinan besar kode tersebut
akan berguna bagi orang lain juga!
