## Lampiran B: Operator dan Simbol

Lampiran ini berisi glosarium sintaks Rust, termasuk operator dan simbol lain
yang muncul sendiri atau dalam konteks jalur (*path*), generik, batasan trait
(*trait bound*), makro, atribut, komentar, tuple, dan tanda kurung.

### Operator

Tabel B-1 berisi operator-operator di Rust, contoh bagaimana operator tersebut
muncul dalam konteks, penjelasan singkat, dan apakah operator tersebut dapat
di-overload (*overloadable*). Jika suatu operator dapat di-overload, trait yang
relevan untuk meng-overload operator tersebut dicantumkan.

<span class="caption">Tabel B-1: Operator</span>

| Operator | Contoh | Penjelasan | Dapat di-overload? |
|----------|--------|------------|--------------------|
| `!` | `ident!(...)`, `ident!{...}`, `ident![...]` | Ekspansi makro | |
| `!` | `!expr` | Komplemen bitwise atau logika | `Not` |
| `!=` | `expr != expr` | Perbandingan ketidaksamaan | `PartialEq` |
| `%` | `expr % expr` | Sisa pembagian aritmatika | `Rem` |
| `%=` | `var %= expr` | Sisa pembagian aritmatika dan penetapan (*assignment*) | `RemAssign` |
| `&` | `&expr`, `&mut expr` | Borrowing | |
| `&` | `&type`, `&mut type`, `&'a type`, `&'a mut type` | Tipe pointer hasil borrow | |
| `&` | `expr & expr` | Bitwise AND | `BitAnd` |
| `&=` | `var &= expr` | Bitwise AND dan penetapan | `BitAndAssign` |
| `&&` | `expr && expr` | Logika AND hubung singkat (*short-circuiting*) | |
| `*` | `expr * expr` | Perkalian aritmatika | `Mul` |
| `*=` | `var *= expr` | Perkalian aritmatika dan penetapan | `MulAssign` |
| `*` | `*expr` | Dereference | `Deref` |
| `*` | `*const type`, `*mut type` | Raw pointer | |
| `+` | `trait + trait`, `'a + trait` | Batasan tipe gabungan (*compound type constraint*) | |
| `+` | `expr + expr` | Penjumlahan aritmatika | `Add` |
| `+=` | `var += expr` | Penjumlahan aritmatika dan penetapan | `AddAssign` |
| `,` | `expr, expr` | Pemisah argumen dan elemen | |
| `-` | `- expr` | Negasi aritmatika | `Neg` |
| `-` | `expr - expr` | Pengurangan aritmatika | `Sub` |
| `-=` | `var -= expr` | Pengurangan aritmatika dan penetapan | `SubAssign` |
| `->` | `fn(...) -> type`, <code>&vert;...&vert; -> type</code> | Tipe kembalian fungsi dan closure | |
| `.` | `expr.ident` | Akses anggota | |
| `..` | `..`, `expr..`, `..expr`, `expr..expr` | Literal rentang eksklusif kanan | `PartialOrd` |
| `..=` | `..=expr`, `expr..=expr` | Literal rentang inklusif kanan | `PartialOrd` |
| `..` | `..expr` | Sintaks pembaruan literal struct | |
| `..` | `variant(x, ..)`, `struct_type { x, .. }` | Pengikatan pola “dan sisanya” | |
| `...` | `expr...expr` | (Usang, gunakan `..=` sebagai gantinya) Dalam pola: pola rentang inklusif | |
| `/` | `expr / expr` | Pembagian aritmatika | `Div` |
| `/=` | `var /= expr` | Pembagian aritmatika dan penetapan | `DivAssign` |
| `:` | `pat: type`, `ident: type` | Batasan (*constraint*) | |
| `:` | `ident: expr` | Penginisialisasi field struct | |
| `:` | `'a: loop {...}` | Label loop | |
| `;` | `expr;` | Pengakhir pernyataan dan item | |
| `;` | `[...; len]` | Bagian dari sintaks array berukuran tetap | |
| `<<` | `expr << expr` | Pergeseran kiri (*left-shift*) | `Shl` |
| `<<=` | `var <<= expr` | Pergeseran kiri dan penetapan | `ShlAssign` |
| `<` | `expr < expr` | Perbandingan kurang dari | `PartialOrd` |
| `<=` | `expr <= expr` | Perbandingan kurang dari atau sama dengan | `PartialOrd` |
| `=` | `var = expr`, `ident = type` | Penetapan/ekuivalensi | |
| `==` | `expr == expr` | Perbandingan kesetaraan | `PartialEq` |
| `=>` | `pat => expr` | Bagian dari sintaks lengan `match` | |
| `>` | `expr > expr` | Perbandingan lebih besar dari | `PartialOrd` |
| `>=` | `expr >= expr` | Perbandingan lebih besar dari atau sama dengan | `PartialOrd` |
| `>>` | `expr >> expr` | Pergeseran kanan (*right-shift*) | `Shr` |
| `>>=` | `var >>= expr` | Pergeseran kanan dan penetapan | `ShrAssign` |
| `@` | `ident @ pat` | Pengikatan pola (*pattern binding*) | |
| `^` | `expr ^ expr` | Bitwise exclusive OR | `BitXor` |
| `^=` | `var ^= expr` | Bitwise exclusive OR dan penetapan | `BitXorAssign` |
| <code>&vert;</code> | <code>pat &vert; pat</code> | Alternatif pola | |
| <code>&vert;</code> | <code>expr &vert; expr</code> | Bitwise OR | `BitOr` |
| <code>&vert;=</code> | <code>var &vert;= expr</code> | Bitwise OR dan penetapan | `BitOrAssign` |
| <code>&vert;&vert;</code> | <code>expr &vert;&vert; expr</code> | Logika OR hubung singkat (*short-circuiting*) | |
| `?` | `expr?` | Propagasi kesalahan (*error propagation*) | |

### Simbol Non-operator

Daftar berikut berisi semua simbol yang tidak berfungsi sebagai operator;
artinya, simbol-simbol tersebut tidak berperilaku seperti pemanggilan fungsi
atau method.

Tabel B-2 menunjukkan simbol yang muncul sendiri dan valid di berbagai lokasi.

<span class="caption">Tabel B-2: Sintaks Berdiri Sendiri</span>

| Simbol | Penjelasan |
|--------|------------|
| `'ident` | Lifetime bernama atau label loop |
| `...u8`, `...i32`, `...f64`, `...usize`, dll. | Literal numerik dengan tipe tertentu |
| `"..."` | Literal string |
| `r"..."`, `r#"..."#`, `r##"..."##`, dll. | Literal string mentah, karakter escape tidak diproses |
| `b"..."` | Literal byte string; membangun array byte alih-alih string |
| `br"..."`, `br#"..."#`, `br##"..."##`, dll. | Literal byte string mentah, gabungan literal string mentah dan byte string |
| `'...'` | Literal karakter |
| `b'...'` | Literal byte ASCII |
| <code>&vert;...&vert; expr</code> | Closure |
| `!` | Tipe bottom yang selalu kosong untuk fungsi divergen |
| `_` | Pengikatan pola “diabaikan”; juga digunakan agar literal integer lebih mudah dibaca |

Tabel B-3 menunjukkan simbol yang muncul dalam konteks jalur (*path*) melalui
hierarki modul ke suatu item.

<span class="caption">Tabel B-3: Sintaks Terkait Jalur</span>

| Simbol | Penjelasan |
|--------|------------|
| `ident::ident` | Jalur namespace |
| `::path` | Jalur relatif terhadap root crate (yaitu, jalur absolut secara eksplisit) |
| `self::path` | Jalur relatif terhadap modul saat ini (yaitu, jalur relatif secara eksplisit) |
| `super::path` | Jalur relatif terhadap induk dari modul saat ini |
| `type::ident`, `<type as trait>::ident` | Konstanta, fungsi, dan tipe terkait (*associated*) |
| `<type>::...` | Item terkait untuk tipe yang tidak dapat dinamai secara langsung (misalnya, `<&T>::...`, `<[T]>::...`, dll.) |
| `trait::method(...)` | Mendisambiguasi pemanggilan method dengan menyebutkan trait yang mendefinisikannya |
| `type::method(...)` | Mendisambiguasi pemanggilan method dengan menyebutkan tipe tempat method didefinisikan |
| `<type as trait>::method(...)` | Mendisambiguasi pemanggilan method dengan menyebutkan trait dan tipenya |

Tabel B-4 menunjukkan simbol yang muncul dalam konteks penggunaan parameter tipe
generik.

<span class="caption">Tabel B-4: Generik</span>

| Simbol | Penjelasan |
|--------|------------|
| `path<...>` | Menentukan parameter untuk tipe generik dalam sebuah tipe (misalnya, `Vec<u8>`) |
| `path::<...>`, `method::<...>` | Menentukan parameter untuk tipe, fungsi, atau method generik dalam sebuah ekspresi; sering disebut sebagai turbofish (misalnya, `"42".parse::<i32>()`) |
| `fn ident<...> ...` | Mendefinisikan fungsi generik |
| `struct ident<...> ...` | Mendefinisikan struct generik |
| `enum ident<...> ...` | Mendefinisikan enumerasi generik |
| `impl<...> ...` | Mendefinisikan implementasi generik |
| `for<...> type` | Batasan lifetime berperingkat lebih tinggi (*higher-ranked lifetime bounds*) |
| `type<ident=type>` | Tipe generik di mana satu atau beberapa tipe terkait memiliki penetapan tertentu (misalnya, `Iterator<Item=T>`) |

Tabel B-5 menunjukkan simbol yang muncul dalam konteks membatasi parameter tipe
generik dengan batasan trait.

<span class="caption">Tabel B-5: Batasan Trait Bound</span>

| Simbol | Penjelasan |
|--------|------------|
| `T: U` | Parameter generik `T` dibatasi pada tipe yang mengimplementasikan `U` |
| `T: 'a` | Tipe generik `T` harus bertahan lebih lama daripada lifetime `'a` (artinya tipe tersebut tidak dapat secara transitif berisi reference apa pun dengan lifetime yang lebih pendek daripada `'a`) |
| `T: 'static` | Tipe generik `T` tidak berisi reference pinjaman selain yang ber-lifetime `'static` |
| `'b: 'a` | Lifetime generik `'b` harus bertahan lebih lama daripada lifetime `'a` |
| `T: ?Sized` | Mengizinkan parameter tipe generik berupa tipe berukuran dinamis (*dynamically sized type*) |
| `'a + trait`, `trait + trait` | Batasan tipe gabungan (*compound type constraint*) |

Tabel B-6 menunjukkan simbol yang muncul dalam konteks pemanggilan atau
pendefinisian makro serta penetapan atribut pada suatu item.

<span class="caption">Tabel B-6: Makro dan Atribut</span>

| Simbol | Penjelasan |
|--------|------------|
| `#[meta]` | Atribut luar (*outer attribute*) |
| `#![meta]` | Atribut dalam (*inner attribute*) |
| `$ident` | Substitusi makro |
| `$ident:kind` | Penangkapan makro (*macro capture*) |
| `$(…)…` | Pengulangan makro (*macro repetition*) |
| `ident!(...)`, `ident!{...}`, `ident![...]` | Pemanggilan makro |

Tabel B-7 menunjukkan simbol yang membuat komentar.

<span class="caption">Tabel B-7: Komentar</span>

| Simbol | Penjelasan |
|--------|------------|
| `//` | Komentar baris |
| `//!` | Komentar dokumentasi baris dalam (*inner line doc comment*) |
| `///` | Komentar dokumentasi baris luar (*outer line doc comment*) |
| `/*...*/` | Komentar blok |
| `/*!...*/` | Komentar dokumentasi blok dalam (*inner block doc comment*) |
| `/**...*/` | Komentar dokumentasi blok luar (*outer block doc comment*) |

Tabel B-8 menunjukkan simbol yang muncul dalam konteks penggunaan tuple.

<span class="caption">Tabel B-8: Tuple</span>

| Simbol | Penjelasan |
|--------|------------|
| `()` | Tuple kosong (alias unit), baik literal maupun tipe |
| `(expr)` | Ekspresi berkurung |
| `(expr,)` | Ekspresi tuple elemen tunggal |
| `(type,)` | Tipe tuple elemen tunggal |
| `(expr, ...)` | Ekspresi tuple |
| `(type, ...)` | Tipe tuple |
| `expr(expr, ...)` | Ekspresi pemanggilan fungsi; juga digunakan untuk menginisialisasi tuple `struct` dan varian tuple `enum` |
| `expr.0`, `expr.1`, dll. | Pengindeksan tuple |

Tabel B-9 menunjukkan konteks tempat kurung kurawal digunakan.

<span class="caption">Tabel B-9: Kurung Kurawal</span>

| Konteks | Penjelasan |
|---------|------------|
| `{...}` | Ekspresi blok |
| `Type {...}` | Literal `struct` |

Tabel B-10 menunjukkan konteks tempat kurung siku digunakan.

<span class="caption">Tabel B-10: Kurung Siku</span>

| Konteks | Penjelasan |
|---------|------------|
| `[...]` | Literal array |
| `[expr; len]` | Literal array yang berisi `len` salinan `expr` |
| `[type; len]` | Tipe array yang berisi `len` instans `type` |
| `expr[expr]` | Pengindeksan koleksi. Dapat di-overload (`Index`, `IndexMut`) |
| `expr[..]`, `expr[a..]`, `expr[..b]`, `expr[a..b]` | Pengindeksan koleksi yang bertindak seperti slicing koleksi, menggunakan `Range`, `RangeFrom`, `RangeTo`, atau `RangeFull` sebagai “indeks” |
