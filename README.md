# 🧩 Tugas 3 — Scope & Closure (setTimeout)

## 🎯 Tujuan
Memperbaiki fungsi `runTimers` agar callback mencetak angka **0, 1, 2, 3, 4** dengan jeda **100ms** antar angka saat `N = 5`.  
Masalah awal ada pada penggunaan `var` yang menyebabkan scope tidak terikat dengan benar di dalam `setTimeout`.

---

## 🧠 Penjelasan Konsep
### 🔹 Masalah Awal
Kode awal menggunakan `var`:
```js
for (var i = 0; i < N; i++) {
  setTimeout(function() {
    cb(i);
  }, i * 100);
}
```
Karena `var` **tidak memiliki block scope**, nilai `i` akan terus meningkat hingga `N`, dan semua callback akan membaca nilai `i` terakhir.  
Akibatnya, output-nya menjadi:
```
5
5
5
5
5
```

---

### 🔹 Solusi
Gunakan `let` agar setiap iterasi memiliki scope-nya sendiri:
```js
for (let i = 0; i < N; i++) {
  setTimeout(function() {
    cb(i);
  }, i * 100);
}
```

Dengan `let`, setiap loop membuat variabel `i` baru (berbeda dari iterasi lain), sehingga closure di dalam `setTimeout` akan menyimpan nilai `i` yang benar pada saat iterasi itu dibuat.

---

### 🔹 Alternatif (pakai IIFE)
Kalau tetap ingin memakai `var`, bisa juga menggunakan **IIFE (Immediately Invoked Function Expression)**:
```js
for (var i = 0; i < N; i++) {
  (function(x){
    setTimeout(function(){
      cb(x);
    }, x * 100);
  })(i);
}
```
Di sini, parameter `x` menampung nilai `i` pada tiap iterasi melalui closure.

---

## 💻 Kode Lengkap (Versi Jalan)
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tugas 3 — Scope & Closure (setTimeout)</title>
</head>
<body>
  <h2>Tugas 3 — Scope & Closure (setTimeout)</h2>

  <button onclick="runTimers(5, tampilkan)">Jalankan Timer</button>

  <div id="output"></div>

  <script>
    function runTimers(N, cb) {
      for (let i = 0; i < N; i++) { // let → block scope tiap iterasi
        setTimeout(function() {
          cb(i);
        }, i * 100);
      }
    }

    function tampilkan(i) {
      const out = document.getElementById("output");
      out.innerHTML += i + "<br>";
    }
  </script>
</body>
</html>
```

---

## 🧾 Hasil Output
Saat tombol **"Jalankan Timer"** ditekan, hasil di bawah tombol akan muncul seperti ini:
```
0
1
2
3
4
```
Dengan jeda waktu sekitar 100 milidetik antar angka.

---

## 🗣️ Penjelasan untuk Video
> - Tugas ini melatih pemahaman tentang **scope** dan **closure** pada JavaScript.  
> - Saat menggunakan `var`, semua callback membaca nilai `i` terakhir.  
> - Dengan `let`, setiap iterasi punya `i` sendiri, sehingga hasilnya benar.  
> - Closure di dalam `setTimeout` “mengunci” nilai `i` agar tidak berubah.  
> - Hasil akhirnya: angka 0–4 muncul satu per satu setiap 100 milidetik.

---

## ✅ Kesimpulan
- `var` → tidak punya block scope → menyebabkan semua callback membaca nilai akhir.  
- `let` → memiliki block scope → membuat nilai setiap iterasi tersimpan dengan benar.  
- Closure berperan penting agar fungsi callback tetap mengingat nilai variabel dari lingkup luar.

---

**🧠 Inti tugas:** memahami *perbedaan scope antara var dan let* serta bagaimana *closure bekerja di dalam asynchronous function seperti setTimeout()*.
