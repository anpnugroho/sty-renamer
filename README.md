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
- Kode dicari pada pola:
  - `SN.S801` (boleh ada spasi: `SN .S801`)
  - `V23.S801` (kode setelah versi)
- Ekstensi tidak diubah (`SN.S801.sty` → `SN.S802.sty`).
- File yang belum punya kode bisa ditandai dengan centang *"tambahkan SN.KODE"* → nama menjadi `NAMA SN.S802.sty` (ditaruh sebelum akhiran `(1)`).
- Nama baru yang bentrok dengan file yang sudah ada **dilewati** (ditandai BENTROK).
- File tersembunyi (diawali `.`) dan file sementara (`~$…`) dilewati.

## Batasan

- Rename langsung butuh Chrome/Edge desktop (File System Access API). Browser HP memakai jalur ZIP.
- Folder yang dipilih lewat ZIP: struktur subfolder dipertahankan.
- Di iPhone/iPad, pemilih folder dibatasi Safari — kalau tidak muncul, pakai Chrome Android/desktop.
- File style tidak disertakan di repo ini (hanya aplikasinya). Kode "icon" Yamaha tidak kami miliki dokumentasinya; aplikasi ini murni mengganti teks kode di nama file.

## Lisensi

MIT — bebas dipakai, dimodifikasi, dan dibagikan.
