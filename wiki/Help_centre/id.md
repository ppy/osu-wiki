---
no_native_review: true
tags:
  - help
  - issue
  - problem
  - trouble
  - missing
  - bantuan
  - isu
  - masalah
  - permasalahan
  - kehilangan
---

# Pusat bantuan

Mengalami suatu masalah? Kami siap untuk membantu! Periksalah berbagai solusi untuk masalah-masalah yang umum dijumpai pada tabel bawah ini. Apabila masalahmu tidak tertera di sini, atau terus menjadi-jadi seiring waktunya, kirimkan email kepada kami pada alamat [support@ppy.sh](mailto:support@ppy.sh). Di samping itu, kamu juga dapat meminta bantuan kepada para pengguna lainnya melalui [forum Help](https://osu.ppy.sh/community/forums/5).

## Bagian {id=sections}

Silakan pilih bagian pusat bantuan yang paling menggambarkan masalahmu untuk menemukan solusi yang sesuai.

| Bagian | Area yang terlingkup |
| :-- | :-- |
| [Akun](/wiki/Help_centre/Account) | osu!supporter, entri masuk dan pemulihan akses, perubahan nama, data profil |
| [Pembatasan akun](/wiki/Help_centre/Account_restrictions) | Segala sesuatunya tentang pembatasan akun: garis besar, proses banding, alasan umum dan masa tenggang |
| [Pembuatan beatmap dan editor](/wiki/Help_centre/Beatmapping) | Pengelolaan beatmap, kepemilikan beatmap, sistem kuota beatmap (*beatmap slots*) |
| [Klien](/wiki/Help_centre/Client) | Bug dan crash, permainan, koneksi, kinerja |
| [Instalasi dan pendaftaran](/wiki/Help_centre/Installation_and_registration) | Mengunduh permainan, membuat akun |
| [Silence](/wiki/Help_centre/Silences) | Segala sesuatunya tentang silence: garis besar, proses banding, alasan umum |
| [osu!store](/wiki/Help_centre/Store) | Cendera mata |
| [Sanksi turnamen](/wiki/Help_centre/Tournament_sanctions) | Segala sesuatunya tentang sanksi turnamen: garis besar, alasan umum, masa tenggang |
| [Meningkatkan ke lazer](/wiki/Help_centre/Upgrading_to_lazer) | Migrasi menuju [versi osu! utama yang akan datang](/wiki/Client/Release_stream/Lazer) |
| [Situs web](/wiki/Help_centre/Website) | Memblokir pengguna, menghubungi layanan dukungan, tampilan situs |

## Bantu kami memahami masalahmu {id=diagnostics}

### Berkas log {id=log-files}

**Berkas log adalah berkas rekaman terperinci yang mencatat apa-apa saja yang dilakukan oleh klien permainan dari waktu ke waktu. Kami bisa menggunakan berkas ini untuk membantu menentukan apa penyebab dari masalahmu.**

Berkas ini sangat berguna untuk dimiliki dan bisa menyelesaikan masalah yang sangat rumit sekalipun dengan mudah.

Apabila anggota tim layanan dukungan kami memintamu untuk memberikan berkas ini, berikut adalah langkah-langkahnya:

1. Buka osu!.
2. Klik tombol `Options` yang ada pada menu utama atau tekan `CTRL` + `O`.
3. Ketik `release` pada kolom pencarian yang muncul. Kamu akan bisa melihat versi osu! yang sedang kamu gunakan.
4. Pastikan versi rilis ini sedang terpasang ke `Eksperimental (Cutting Edge)`.
5. Apabila pada langkah sebelumnya kamu mengganti versi osu! yang kamu gunakan, nyalakan ulang osu! melalui tombol yang muncul pada sisi bawah layar.
6. Klik kembali tombol `Options` dan pilih `Buka folder osu!`.
7. Pada jendela yang terbuka, tuju direktori `Logs`.
8. Pilih berkas log yang dibutuhkan (tim layanan dukungan kami akan memberitahukanmu berkas mana saja yang harus kamu ambil), dan lampirkan berkas ini pada tiket layanan dukungan atau postingan forum kamu.

### Event Viewer {id=event-viewer}

**Event Viewer adalah komponen bawaan Windows yang bisa digunakan untuk menelisik rekam kejadian suatu crash pada saat osu! tidak merekam data apa pun. Rekaman crash ini bisa digunakan untuk menentukan apa penyebab dari masalahmu.**

Pada saat osu! mengalami crash, terkadang osu! tidak memiliki cukup waktu untuk bisa merekam kejadian ini. Dalam situasi yang demikian, satu-satunya cara untuk memperoleh berkas rekaman crash ini adalah melalui Event Viewer.

Apabila anggota tim layanan dukungan kami memintamu untuk memberikan berkas log di Event Viewer, berikut adalah langkah-langkahnya:

1. Setelah osu! mengalami crash, tekan `Win` + `R` untuk membuka kotak dialog Run.
2. Pada kotak pencarian yang tertera, ketik `eventvwr` dan tekan `Enter`. Hal ini akan membuka Event Viewer.
3. Pada Event Viewer, tuju sisi kiri layar dan klik `Windows Logs` dan lalu `Application`.
4. Pada sisi kanan layar, klik `Filter current log`.
5. Pada jendela filter yang terbuka, pastikan pilihan `Error` sudah tercentang dan klik `OK`.
6. Klik bagian tengah jendela Event Viewer dan tekan `Ctrl` + `F` untuk membuka kotak pencarian.
7. Ketik `osu!` pada kotak pencarian ini dan tekan `Enter`. Event Viewer akan mencari berkas rekaman crash pertama yang berasal dari osu! 
8. Tutup kotak pencarian ini.
9. Tuju tab `Details` dan bentangkan panel `System` dan `Event Data` dengan mengeklik masing-masing panel.
10. Salin teks yang muncul dan tempelkan data ini pada tiket layanan dukungan atau postingan forum kamu.

### Frame Time Graph {id=frame-time-graph}

**Frame Time Graph adalah fitur osu! yang bisa membantu kami untuk memperoleh informasi lebih lanjut seputar masalah kinerja yang kamu hadapi.**

Pada saat kamu dihadapkan dengan masalah kinerja yang rumit, Frame Time Graph adalah alat yang ampuh bagi kami untuk mendiagnosa dan menemukan solusi atas masalahmu.

Apabila anggota tim layanan dukungan kami memintamu untuk mengambil tangkapan layar atau video dengan tampilan Frame Time Graph yang terbuka, berikut adalah langkah-langkahnya:

1. Buka osu!.
2. Tekan `Ctrl` + `F11` untuk mengakses Frame Time Graph.
3. Picu atau tunggu hingga masalah kinerja ini terjadi.
4. Ambil tangkapan layar dengan menekan `Shift` + `F12`. Hal ini akan secara otomatis mengunggah hasil tangkapan layar ini ke server osu! dan membukanya pada tab browser.
5. Salin dan tempel URL tangkapan layar ini pada tiket layanan dukungan atau postingan forum kamu.
6. Tutup kembali Frame Time Graph dengan cara yang sama seperti pada saat kamu membukanya, yaitu dengan menekan `Ctrl` + `F11`.
