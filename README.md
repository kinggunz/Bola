# FOOTBALL 26
Upload semua file ke repo GitHub (branch main) -> tab Actions -> Build APK -> download artifact `football26-apk`.

Aset sendiri (opsional, otomatis dipakai kalau ada):
- `www/logos/ball.png` = logo bola di layar loading
- `www/logos/<id>.png` = logo tim (id ada di daftar TEAMS pada index.html, mis. `idn`, `rma`)
- `www/faces/f0.png` ... `f21.png` = foto wajah 22 pemain (f0-f10 tim kamu, f11-f21 lawan)
Tambah tim baru: tambah satu baris di array TEAMS: [id, nama, grup/liga, warnaBaju, warnaCelana].

- `www/music/m1.mp3` = lagu sendiri untuk menu & pertandingan (kalau tidak ada, dipakai musik bawaan)
