## Lampiran A: Kata Kunci

Daftar berikut berisi kata kunci (*keyword*) yang dicadangkan untuk penggunaan
saat ini atau masa depan oleh bahasa Rust. Oleh karena itu, kata kunci ini tidak
dapat digunakan sebagai pengenal (*identifier*), kecuali sebagai pengenal mentah
(*raw identifier*) seperti yang akan kita bahas di bagian “[Raw
Identifier][raw-identifiers]<!-- ignore -->”. Pengenal adalah nama dari fungsi,
variabel, parameter, field struct, modul, crate, konstanta, makro, nilai
statis, atribut, tipe, trait, atau lifetime.

[raw-identifiers]: #raw-identifier

### Kata Kunci yang Sedang Digunakan

Berikut adalah daftar kata kunci yang saat ini digunakan, beserta penjelasan
fungsionalitasnya.

* `as` - melakukan casting primitif, mendisambiguasi trait tertentu yang berisi
  suatu item, atau mengganti nama item dalam pernyataan `use`
* `async` - mengembalikan sebuah `Future` alih-alih memblokir thread saat ini
* `await` - menangguhkan eksekusi hingga hasil dari sebuah `Future` siap
* `break` - segera keluar dari loop
* `const` - mendefinisikan item konstan atau raw pointer konstan
* `continue` - melanjutkan ke iterasi loop berikutnya
* `crate` - dalam jalur modul, merujuk ke root crate
* `dyn` - dynamic dispatch ke objek trait
* `else` - fallback untuk konstruk aliran kontrol `if` dan `if let`
* `enum` - mendefinisikan enumerasi
* `extern` - menautkan fungsi atau variabel eksternal
* `false` - literal Boolean salah (*false*)
* `fn` - mendefinisikan fungsi atau tipe pointer fungsi
* `for` - melakukan loop atas item dari iterator, mengimplementasikan trait, atau
  menentukan lifetime berperingkat lebih tinggi (*higher-ranked lifetime*)
* `if` - bercabang berdasarkan hasil ekspresi kondisional
* `impl` - mengimplementasikan fungsionalitas bawaan atau trait
* `in` - bagian dari sintaks loop `for`
* `let` - mengikat variabel
* `loop` - melakukan loop tanpa syarat
* `match` - mencocokkan nilai dengan pola
* `mod` - mendefinisikan modul
* `move` - membuat closure mengambil ownership atas semua tangkapannya
* `mut` - menandakan mutabilitas pada reference, raw pointer, atau pengikatan
  pola
* `pub` - menandakan visibilitas publik pada field struct, blok `impl`, atau
  modul
* `ref` - mengikat melalui reference
* `return` - kembali dari fungsi
* `Self` - alias tipe untuk tipe yang sedang kita definisikan atau
  implementasikan
* `self` - subjek method atau modul saat ini
* `static` - variabel global atau lifetime yang berlangsung sepanjang eksekusi
  program
* `struct` - mendefinisikan struktur (*struct*)
* `super` - modul induk dari modul saat ini
* `trait` - mendefinisikan trait
* `true` - literal Boolean benar (*true*)
* `type` - mendefinisikan alias tipe atau tipe terkait (*associated type*)
* `union` - mendefinisikan [union][union]<!-- ignore -->; hanya menjadi kata
  kunci saat digunakan dalam deklarasi union
* `unsafe` - menandakan kode, fungsi, trait, atau implementasi yang tidak aman
  (*unsafe*)
* `use` - membawa simbol ke dalam cakupan
* `where` - menandakan klausa yang membatasi tipe
* `while` - melakukan loop secara kondisional berdasarkan hasil ekspresi

[union]: ../reference/items/unions.html

### Kata Kunci yang Disediakan untuk Penggunaan Masa Depan

Kata kunci berikut belum memiliki fungsionalitas apa pun, tetapi dicadangkan
oleh Rust untuk potensi penggunaan di masa depan.

* `abstract`
* `become`
* `box`
* `do`
* `final`
* `macro`
* `override`
* `priv`
* `try`
* `typeof`
* `unsized`
* `virtual`
* `yield`

### Raw Identifier

*Raw identifier* (pengenal mentah) adalah sintaks yang memungkinkan Anda
menggunakan kata kunci di tempat yang biasanya tidak diizinkan. Anda menggunakan
raw identifier dengan memberi awalan `r#` pada kata kunci.

Sebagai contoh, `match` adalah sebuah kata kunci. Jika Anda mencoba mengompilasi
fungsi berikut yang menggunakan `match` sebagai namanya:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
fn match(needle: &str, haystack: &str) -> bool {
    haystack.contains(needle)
}
```

Anda akan mendapatkan error ini:

```text
error: expected identifier, found keyword `match`
 --> src/main.rs:4:4
  |
4 | fn match(needle: &str, haystack: &str) -> bool {
  |    ^^^^^ expected identifier, found keyword
```

Error tersebut menunjukkan bahwa Anda tidak dapat menggunakan kata kunci `match`
sebagai pengenal fungsi. Untuk menggunakan `match` sebagai nama fungsi, Anda
perlu menggunakan sintaks raw identifier, seperti ini:

<span class="filename">Nama file: src/main.rs</span>

```rust
fn r#match(needle: &str, haystack: &str) -> bool {
    haystack.contains(needle)
}

fn main() {
    assert!(r#match("foo", "foobar"));
}
```

Kode ini akan dikompilasi tanpa error apa pun. Perhatikan awalan `r#` pada nama
fungsi dalam definisinya serta saat fungsi tersebut dipanggil di `main`.

Raw identifier memungkinkan Anda menggunakan kata apa pun yang Anda pilih
sebagai pengenal, meskipun kata tersebut kebetulan merupakan kata kunci yang
dicadangkan. Ini memberi kita lebih banyak kebebasan untuk memilih nama
pengenal, serta memungkinkan kita berintegrasi dengan program yang ditulis dalam
bahasa di mana kata-kata tersebut bukan merupakan kata kunci. Selain itu, raw
identifier memungkinkan Anda menggunakan pustaka yang ditulis dalam edisi Rust
yang berbeda dari yang digunakan crate Anda. Misalnya, `try` bukan kata kunci
di edisi 2015, tetapi merupakan kata kunci di edisi 2018. Jika Anda bergantung
pada pustaka yang ditulis menggunakan edisi 2015 dan memiliki fungsi `try`,
Anda perlu menggunakan sintaks raw identifier, `r#try` dalam kasus ini, untuk
memanggil fungsi tersebut dari kode edisi 2018 Anda. Lihat [Lampiran
E][appendix-e]<!-- ignore --> untuk informasi selengkapnya tentang edisi.

[appendix-e]: appendix-05-editions.html
