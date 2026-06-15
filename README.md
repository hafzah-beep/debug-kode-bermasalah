# Praktikum Debugging JavaScript

## Deskripsi Proyek

Proyek ini dibuat untuk memenuhi tugas Praktikum JavaScript mengenai proses debugging kode yang bermasalah. Praktikum bertujuan untuk memahami berbagai jenis kesalahan dalam JavaScript, mempelajari teknik debugging, serta memperbaiki kode agar dapat berjalan sesuai dengan fungsi yang diharapkan.

Pada proyek ini dilakukan identifikasi kesalahan sintaksis, kesalahan saat eksekusi (runtime error), proses perbaikan kode, penggunaan console.log() sebagai alat debugging, serta pengujian akhir untuk memastikan program berjalan dengan benar.

---

## Tujuan Praktikum

1. Memahami konsep debugging pada JavaScript.
2. Mengidentifikasi kesalahan sintaksis (syntax error).
3. Mengidentifikasi kesalahan saat eksekusi (runtime error).
4. Memperbaiki kode yang mengandung kesalahan.
5. Menggunakan console.log() untuk melacak alur program.
6. Menguji program setelah dilakukan perbaikan.
7. Membersihkan kode dari log dan bagian yang tidak diperlukan.

---

## Struktur Folder

```text
debug-kode-bermasalah
│
├── index.html
├── script.js
└── README.md
```

---

## Teknologi yang Digunakan

* HTML5
* JavaScript (Vanilla JavaScript)
* Browser Developer Tools

---

## Langkah-Langkah Praktikum

### 1. Penyiapan Proyek

Membuat folder proyek dan file yang diperlukan:

* index.html
* script.js

### 2. Memahami Jenis Kesalahan

#### Kesalahan Sintaksis

Contoh:

```javascript
let nama = "Andi"
console.log(nama
```

Kesalahan:

* Kurang tanda kurung tutup.
* Penulisan sintaks tidak lengkap.

Perbaikan:

```javascript
let nama = "Andi";
console.log(nama);
```

#### Kesalahan Runtime

Contoh:

```javascript
let angka = 10;
console.log(nilai);
```

Kesalahan:

```text
ReferenceError: nilai is not defined
```

Perbaikan:

```javascript
let angka = 10;
console.log(angka);
```

---

### 3. Debugging Kode

Contoh kode yang bermasalah:

```javascript
function hitungLuas(panjang, lebar) {
    return panjang * ;
}
```

Perbaikan:

```javascript
function hitungLuas(panjang, lebar) {
    return panjang * lebar;
}
```

---

### 4. Penggunaan Console untuk Debugging

Contoh:

```javascript
let harga = 50000;
let jumlah = 3;

console.log("Harga:", harga);
console.log("Jumlah:", jumlah);

let total = harga * jumlah;

console.log("Total:", total);
```

Output:

```text
Harga: 50000
Jumlah: 3
Total: 150000
```

---

### 5. Pengujian Program

Beberapa pengujian dilakukan untuk memastikan fungsi berjalan dengan benar.

| Panjang | Lebar | Hasil |
| ------- | ----- | ----- |
| 5       | 4     | 20    |
| 10      | 2     | 20    |
| 7       | 3     | 21    |

Semua pengujian berhasil dijalankan tanpa error.

---

## Kode Program Final

### index.html

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Debugging JavaScript</title>
</head>
<body>
    <h1>Praktikum Debugging JavaScript</h1>

    <script src="script.js"></script>
</body>
</html>
```

### script.js

```javascript
function hitungLuas(panjang, lebar) {
    return panjang * lebar;
}

let hasil = hitungLuas(5, 4);

document.write("Luas = " + hasil);
```

---

## Hasil Program

Output yang ditampilkan pada browser:

```text
Luas = 20
```

---

## Kesimpulan

Melalui praktikum ini diperoleh pemahaman mengenai proses debugging dalam JavaScript. Kesalahan sintaksis dan runtime dapat diidentifikasi menggunakan pesan error serta bantuan Developer Tools pada browser. Penggunaan console.log() membantu melacak nilai variabel dan alur eksekusi program sehingga proses perbaikan kode menjadi lebih mudah. Setelah dilakukan debugging dan pengujian, program dapat berjalan sesuai dengan tujuan yang diharapkan.

---

## Cara Menjalankan Program

1. Download atau clone repository ini.
2. Buka folder proyek.
3. Jalankan file `index.html` menggunakan browser.
4. Hasil program akan tampil pada halaman browser.

---

## Author

Nama: [Hafizatun Hasanah]

Topik: Debugging Kode yang Bermasalah
