# Renamer Kode Style Yamaha (STY)

Aplikasi **satu file HTML** (`index.html`) untuk mengganti kode `SN.S801` (4 karakter) di nama file style keyboard Yamaha — sekaligus di semua subfolder. Kode ini yang dipakai keyboard untuk menentukan tampilan/ikon style.

Tanpa install, tanpa internet, tanpa server. Bisa dikirim lewat WhatsApp dan langsung dibuka di PC maupun HP.

## Cara pakai

1. Buka `index.html` di browser.
2. Isi **Kode baru** (mis. `S802`).
3. Pilih folder:
   - **PC (Chrome/Edge):** tombol *Pilih Folder — rename langsung* → pilih folder style → tombol *Rename … file sekarang*. File di folder asli langsung berubah nama (tidak disalin). Ada tombol **Batalkan rename terakhir**.
   - **HP / browser lain:** tombol *Pilih Folder — hasil jadi ZIP* → pilih folder → unduh `Style-<KODE>.zip` → ekstrak → salin ke flashdisk keyboard.
4. Selesai.

## Aturan penggantian nama

- Hanya file dengan ekstensi di kotak **Ekstensi** (default `sty`, tidak peka huruf besar/kecil).
- **Kode ikon = 4 karakter di ekor nama file** (sebelum ekstensi). Yang diganti hanya 4 karakter itu; `SN.` atau teks lain tidak diubah.
- Bentuk yang dikenali:
  - `… V23 SN.S801` (boleh spasi: `SN .S801`) — `SN.` hanya dipertahankan apa adanya
  - `… V23.S801`
  - `… NAMA S801`, `… NAMA.S801`, `… NAMA-S801`
  - Kode harus berbentuk 1–2 huruf + 2–3 angka (mis. `S801`, `AB12`) supaya kata biasa seperti `KODE` atau tahun `2024` tidak ikut dianggap kode — kecuali berada persis setelah `SN.` / `V23.`
- **Kalau file belum punya kode ikon**: dengan centang default (*"tetap di-rename dengan menambahkan kode"*) nama file ditambah `.<KODE>` di belakang (pakai titik, tanpa spasi) → `LAGU BARU.sty` → `LAGU BARU.S802.sty`; `… V23 SN.STY` → `… V23 SN.S802.STY` (diletakkan sebelum akhiran `(1)`). Tanpa prefiks apa pun. Hilangkan centang kalau file seperti itu mau dilewati.
- Prefiks `SN.` yang ada di nama file lama hanyalah bagian nama dari kreator (Saffa Nada) — aplikasi tidak menambahkannya, hanya mempertahankan teks asli saat mengganti kode.
- Nama baru yang bentrok dengan file yang sudah ada **dilewati** (ditandai BENTROK).
- File tersembunyi (diawali `.`) dan file sementara (`~$…`) dilewati.
- Ekstensi tidak diubah (`SN.S801.sty` → `SN.S802.sty`).

## Batasan

- Daftar pratinjau dibatasi **20 baris** (perubahan di atas) supaya tombol Rename selalu kelihatan walau file ratusan; total dan jumlah yang berubah tetap ditampilkan di ringkasan.

- Rename langsung butuh Chrome/Edge desktop (File System Access API). Browser HP memakai jalur ZIP.
- Folder yang dipilih lewat ZIP: struktur subfolder dipertahankan.
- Di iPhone/iPad, pemilih folder dibatasi Safari — kalau tidak muncul, pakai Chrome Android/desktop.
- File style tidak disertakan di repo ini (hanya aplikasinya). Kode "icon" Yamaha tidak kami miliki dokumentasinya; aplikasi ini murni mengganti teks kode di nama file.

## Lisensi

MIT — bebas dipakai, dimodifikasi, dan dibagikan.
