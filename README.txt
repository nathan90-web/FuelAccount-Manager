FUELACCOUNT MANAGER V2.6 — PWA ANDROID

KANDUNGAN
- index.html: aplikasi
- manifest.webmanifest: tetapan pemasangan PWA
- sw.js: cache app shell untuk offline selepas lawatan pertama
- icons/: ikon aplikasi

PENERBITAN
Muat naik semua kandungan folder ke hosting statik HTTPS (contohnya GitHub Pages). Buka URL HTTPS dengan Chrome Android. Selepas aplikasi dimuatkan sekali, pilih butang Pasang aplikasi atau menu Chrome (⋮) > Install app / Add to Home screen.

DATA
Data disimpan dalam localStorage pada browser/peranti ini sahaja. Tiada cloud sync, login pekerja sebenar, encryption atau audit trail kalis ubah. Data tidak berkongsi automatik antara telefon. Apabila berpindah daripada versi browser/file lama ke URL PWA baharu, eksport backup JSON daripada aplikasi lama dan import melalui menu Sandaran. Jangan padam data lama sehingga restore berjaya disemak.

PWA install/service worker memerlukan HTTPS atau localhost. Offline berfungsi selepas app shell dicache sekurang-kurangnya sekali. Gunakan data demo dahulu dan dapatkan kebenaran pengurusan sebelum rekod operasi sebenar. Bukan pengganti POS atau rekod rasmi stesen.
