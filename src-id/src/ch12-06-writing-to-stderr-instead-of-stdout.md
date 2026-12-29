## Menulis Pesan Kesalahan ke Standard Error Alih-alih Standard Output

Saat ini, kita menulis semua output kita ke terminal menggunakan makro
`println!`. Di sebagian besar terminal, ada dua jenis output: _standard output_
(`stdout`) untuk informasi umum dan _standard error_ (`stderr`) untuk pesan
kesalahan. Pembedaan ini memungkinkan pengguna memilih untuk mengarahkan output
program yang berhasil ke sebuah file namun tetap mencetak pesan kesalahan ke
layar.

Makro `println!` hanya mampu mencetak ke _standard output_, sehingga kita harus
menggunakan sesuatu yang lain untuk mencetak ke _standard error_.

### Memeriksa Tempat Kesalahan Ditulis

Pertama, mari kita amati bagaimana konten yang dicetak oleh `minigrep` saat ini
ditulis ke _standard output_, termasuk pesan kesalahan apa pun yang ingin kita
tulis ke _standard error_ sebagai gantinya. Kita akan melakukannya dengan
mengalihkan aliran _standard output_ ke sebuah file sambil sengaja memicu
kesalahan. Kita tidak akan mengalihkan aliran _standard error_, sehingga konten
apa pun yang dikirim ke _standard error_ akan tetap tampil di layar.

Program baris perintah diharapkan mengirim pesan kesalahan ke aliran _standard
error_ agar kita tetap dapat melihat pesan kesalahan di layar meskipun kita
mengalihkan aliran _standard output_ ke sebuah file. Program kita saat ini
belum berperilaku semestinya: kita akan segera melihat bahwa program kita justru
menyimpan output pesan kesalahan ke dalam file!

Untuk mendemonstrasikan perilaku ini, kita akan menjalankan program dengan `>`
dan jalur file, _output.txt_, tempat kita ingin mengalihkan aliran _standard
output_. Kita tidak akan mengirimkan argumen apa pun, yang seharusnya memicu
kesalahan:

```console
$ cargo run > output.txt
```

Sintaks `>` memberi tahu shell untuk menulis isi _standard output_ ke
_output.txt_ alih-alih ke layar. Kita tidak melihat pesan kesalahan yang kita
harapkan tercetak di layar, sehingga itu berarti pesan tersebut pasti berakhir
di dalam file. Inilah isi dari _output.txt_:

```text
Problem parsing arguments: not enough arguments
```

Ya, pesan kesalahan kita sedang dicetak ke _standard output_. Jauh lebih berguna
jika pesan kesalahan seperti ini dicetak ke _standard error_ agar hanya data
dari eksekusi yang berhasil yang masuk ke dalam file. Kita akan mengubahnya.

### Mencetak Kesalahan ke Standard Error

Kita akan menggunakan kode pada Daftar 12-24 untuk mengubah cara pesan kesalahan
dicetak. Berkat refactoring yang kita lakukan sebelumnya di bab ini, semua kode
yang mencetak pesan kesalahan berada di satu fungsi, yaitu `main`. Pustaka
standar menyediakan makro `eprintln!` yang mencetak ke aliran _standard error_,
jadi mari kita ubah dua tempat saat kita memanggil `println!` untuk mencetak
kesalahan agar menggunakan `eprintln!` sebagai gantinya.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-24/src/main.rs:here}}
```

<span class="caption">Daftar 12-24: Menulis pesan kesalahan ke standard error
alih-alih standard output menggunakan `eprintln!`</span>

Mari kita jalankan kembali program dengan cara yang sama, tanpa argumen apa pun
dan mengalihkan _standard output_ dengan `>`:

```console
$ cargo run > output.txt
Problem parsing arguments: not enough arguments
```

Sekarang kita melihat kesalahannya di layar dan _output.txt_ tidak berisi apa
pun, yang merupakan perilaku yang kita harapkan dari program baris perintah.

Mari kita jalankan program lagi dengan argumen yang tidak menyebabkan kesalahan
namun tetap mengalihkan _standard output_ ke file, seperti berikut:

```console
$ cargo run -- to poem.txt > output.txt
```

Kita tidak akan melihat output apa pun di terminal, dan _output.txt_ akan
berisi hasil kita:

<span class="filename">Nama file: output.txt</span>

```text
Are you nobody, too?
How dreary to be somebody!
```

Hal ini menunjukkan bahwa kita sekarang menggunakan _standard output_ untuk
output yang berhasil dan _standard error_ untuk output kesalahan sebagaimana
mestinya.

## Ringkasan

Bab ini merangkum beberapa konsep utama yang telah Anda pelajari sejauh ini dan
membahas cara melakukan operasi I/O umum di Rust. Dengan menggunakan argumen
baris perintah, file, _environment variable_, dan makro `eprintln!` untuk
mencetak kesalahan, Anda kini siap menulis aplikasi baris perintah. Dipadukan
dengan konsep-konsep di bab-bab sebelumnya, kode Anda akan terorganisasi dengan
baik, menyimpan data secara efektif dalam struktur data yang tepat, menangani
kesalahan dengan baik, dan teruji dengan baik.

Selanjutnya, kita akan mengeksplorasi beberapa fitur Rust yang dipengaruhi oleh
bahasa pemrograman fungsional: closure dan iterator.
