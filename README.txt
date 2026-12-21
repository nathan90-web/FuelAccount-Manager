FUELACCOUNT MANAGER V3.0 — PWA ANDROID (FULL ADMIN CONTROL)

KANDUNGAN
- index.html: aplikasi FuelAccount Manager
- manifest.webmanifest: tetapan pemasangan PWA
- sw.js: cache app shell untuk offline selepas lawatan pertama
- icons/: ikon aplikasi

PENAMBAHBAIKAN V3.0
- Admin boleh mengedit dan memadam maklumat syarikat, tangki, transaksi jualan dan pergerakan stok.
- Edit transaksi mengira semula baki deposit dan stok tangki secara automatik.
- Admin boleh menyemak log aktiviti perubahan.
- Semua fungsi tambah sedia ada kekal tersedia melalui menu aplikasi.
- PIN admin demo kekal seperti versi terdahulu. Tukar PIN selepas ujian.

PENTING UNTUK DATA LAMA
- Kunci localStorage dikekalkan (fam_v21) supaya data versi terdahulu pada browser/peranti yang sama boleh dibaca.
- Sebelum kemas kini, eksport Sandaran JSON daripada versi semasa.
- Selepas GitHub Pages mengemas kini, buka semula laman dan refresh. Jika versi lama masih muncul, tutup PWA/Chrome sepenuhnya dan buka semula; service worker cache telah dinaik taraf kepada V3.0.
- Jika URL/peranti/browser berubah, import backup JSON. Data tidak berpindah secara automatik antara peranti.

PENERBITAN
Muat naik semua kandungan ZIP ke repository GitHub pada branch yang digunakan oleh GitHub Pages. Pastikan index.html, manifest.webmanifest, sw.js dan folder icons berada pada root. Tunggu GitHub Pages selesai deploy, kemudian buka URL HTTPS dengan Chrome Android. Pilih Pasang aplikasi atau menu Chrome (⋮) > Install app / Add to Home screen.

BATASAN DAN KESELAMATAN
Data disimpan dalam localStorage pada browser/peranti ini sahaja. Tiada cloud sync, akaun pekerja sebenar, encryption atau audit trail kalis ubah. PIN ialah kawalan asas pada antaramuka sahaja, bukan keselamatan produksi. Log aktiviti juga boleh diubah oleh sesiapa yang mempunyai akses kepada data browser. Gunakan data demo dahulu dan dapatkan kelulusan pengurusan sebelum rekod operasi sebenar. Aplikasi ini bukan pengganti POS atau rekod rasmi stesen.
