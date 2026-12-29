## Membandingkan Performa: Loop vs Iterator

Untuk menentukan apakah akan menggunakan loop atau iterator, Anda perlu
mengetahui implementasi mana yang lebih cepat: versi fungsi `search` dengan
loop `for` eksplisit atau versi dengan iterator.

Kami menjalankan tolok ukur (*benchmark*) dengan memuat seluruh isi *The
Adventures of Sherlock Holmes* karya Sir Arthur Conan Doyle ke dalam sebuah
`String` dan mencari kata *the* di dalam isinya. Berikut adalah hasil tolok ukur
pada versi `search` yang menggunakan loop `for` dan versi yang menggunakan
iterator:

```text
test bench_search_for  ... bench:  19,620,300 ns/iter (+/- 915,700)
test bench_search_iter ... bench:  19,234,900 ns/iter (+/- 657,200)
```

Versi iterator sedikit lebih cepat! Kami tidak akan menjelaskan kode tolok ukur
di sini, karena intinya bukanlah untuk membuktikan bahwa kedua versi tersebut
setara, melainkan untuk mendapatkan gambaran umum mengenai perbandingan performa
kedua implementasi tersebut.

Untuk tolok ukur yang lebih komprehensif, Anda sebaiknya memeriksa menggunakan
berbagai teks dengan berbagai ukuran sebagai `contents`, kata-kata yang berbeda
dan kata-kata dengan panjang berbeda sebagai `query`, serta berbagai jenis
variasi lainnya. Intinya adalah ini: iterator, meskipun merupakan abstraksi
tingkat tinggi, dikompilasi menjadi kode yang kurang lebih sama dengan seolah-olah
Anda menulis kode tingkat rendahnya sendiri. Iterator adalah salah satu
*zero-cost abstractions* milik Rust, yang berarti penggunaan abstraksi tersebut
tidak menimbulkan beban tambahan saat runtime (*runtime overhead*). Hal ini
analog dengan bagaimana Bjarne Stroustrup, perancang dan pengimplementasi asli
C++, mendefinisikan *zero-overhead* dalam “Foundations of C++” (2012):

> Secara umum, implementasi C++ mematuhi prinsip *zero-overhead*: Apa yang
> tidak Anda gunakan, tidak Anda bayar. Dan lebih jauh lagi: Apa yang Anda
> gunakan, tidak dapat Anda tulis kodenya secara manual dengan lebih baik.

Sebagai contoh lain, kode berikut diambil dari sebuah dekoder audio. Algoritma
pendekodean menggunakan operasi matematika prediksi linear untuk mengestimasi
nilai masa depan berdasarkan fungsi linear dari sampel-sampel sebelumnya. Kode
ini menggunakan rantai iterator (*iterator chain*) untuk melakukan perhitungan
pada tiga variabel dalam cakupan: sebuah slice data `buffer`, sebuah array
berisi 12 `coefficients`, dan jumlah pergeseran data dalam `qlp_shift`. Kami
telah mendeklarasikan variabel-variabel dalam contoh ini tetapi tidak
memberinya nilai apa pun; meskipun kode ini tidak memiliki banyak arti di luar
konteksnya, kode ini tetap merupakan contoh dunia nyata yang ringkas tentang
bagaimana Rust menerjemahkan ide-ide tingkat tinggi menjadi kode tingkat
rendah.

```rust,ignore
let buffer: &mut [i32];
let coefficients: [i64; 12];
let qlp_shift: i16;

for i in 12..buffer.len() {
    let prediction = coefficients.iter()
                                 .zip(&buffer[i - 12..i])
                                 .map(|(&c, &s)| c * s as i64)
                                 .sum::<i64>() >> qlp_shift;
    let delta = buffer[i];
    buffer[i] = prediction as i32 + delta;
}
```

Untuk menghitung nilai `prediction`, kode ini melakukan iterasi melalui setiap
dari 12 nilai dalam `coefficients` dan menggunakan method `zip` untuk
memasangkan nilai koefisien dengan 12 nilai sebelumnya di `buffer`. Kemudian,
untuk setiap pasangan, kita mengalikan nilainya bersama-sama, menjumlahkan
semua hasilnya, dan menggeser bit dalam hasil penjumlahan tersebut sebanyak
`qlp_shift` bit ke kanan.

Perhitungan dalam aplikasi seperti dekoder audio sering kali memprioritaskan
performa paling tinggi. Di sini, kita membuat iterator, menggunakan dua
adaptor, lalu mengonsumsi nilainya. Menjadi kode assembly seperti apakah kode
Rust ini akan dikompilasi? Nah, saat tulisan ini dibuat, kode ini dikompilasi
menjadi assembly yang sama dengan yang akan Anda tulis secara manual. Tidak ada
loop sama sekali yang berkaitan dengan iterasi atas nilai-nilai dalam
`coefficients`: Rust tahu bahwa ada 12 iterasi, sehingga ia melakukan
“unrolling” pada loop tersebut. *Unrolling* adalah optimasi yang menghilangkan
overhead kode pengendali loop dan sebagai gantinya menghasilkan kode berulang
untuk setiap iterasi loop.

Semua koefisien disimpan dalam register, yang berarti pengaksesan nilainya
sangat cepat. Tidak ada pemeriksaan batas (*bounds check*) pada akses array
saat runtime. Semua optimasi yang mampu diterapkan Rust ini membuat kode yang
dihasilkan sangat efisien. Sekarang setelah Anda mengetahuinya, Anda dapat
menggunakan iterator dan closure tanpa rasa takut! Keduanya membuat kode tampak
seperti tingkat yang lebih tinggi tetapi tidak membebankan penalti performa
saat runtime.

## Ringkasan

Closure dan iterator adalah fitur Rust yang terinspirasi oleh ide-ide bahasa
pemrograman fungsional. Keduanya berkontribusi pada kemampuan Rust untuk
mengekspresikan ide-ide tingkat tinggi secara jelas dengan performa tingkat
rendah. Implementasi closure dan iterator sedemikian rupa sehingga performa
runtime tidak terpengaruh. Ini adalah bagian dari tujuan Rust untuk berupaya
menyediakan *zero-cost abstractions*.

Sekarang setelah kita meningkatkan daya ekspresi proyek I/O kita, mari kita
lihat beberapa fitur `cargo` lainnya yang akan membantu kita membagikan proyek
tersebut kepada dunia.
