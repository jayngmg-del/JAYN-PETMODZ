# PETMOD — repository build

Halaman utama adalah **`index.html` tunggal**. CSS dan JavaScript berada di dalam file itu; tidak ada `app.js` atau `style.css` terpisah.

## Isi repository

- `index.html` — halaman preview dan pemrosesan bundle.
- `pet-index.json` — katalog 24 pet, nama bundle skin/aksi, ukuran asli, varian, dan lokasi aset preview.
- `pet-bundles/skins/` — 24 bundle Unity skin asli.
- `pet-bundles/actions/` — 27 bundle Unity aksi asli.
- `pet-bundles/shared/` — 2 bundle aset bersama.
- `pet-assets/cat-ocelot/` dan `pet-assets/panther-captain/` — aset preview web hasil konversi Cat/Ocelot dan Panther/Captain.

Website tidak meminta pengunjung mengunggah bundle. Halaman mengambil katalog dan bundle dari folder repository yang sama. Bundle asli hanya digunakan oleh jalur pemrosesan mod; preview membaca GLB dan data efek yang sudah disiapkan.

## Preview yang sudah dikonversi

`Cat / Ocelot` dan `Panther / Captain` sudah tersedia sebagai aset preview 3D hasil ekstraksi sumber:

- 1.763 vertex dan 2.615 segitiga.
- UV channel 0 dan tekstur `Cat_Ocelot_D` 512×512.
- 43 joint, skin weights, serta inverse bind matrices.
- 13 animation clip dengan 1.121 animation channel.
- Parameter ParticleSystem dari prefab efek lobby dan dance dipakai untuk simulasi partikel web.

`Panther / Captain`:

- 5.375 vertex dan 6.456 segitiga.
- UV channel 0 dan tekstur `Panther_Captain_D` 512×512.
- 31 joint, skin weights, serta inverse bind matrices.
- 12 animation clip dengan 1.089 kanal yang dipetakan ke skeleton pet.
- Konfigurasi efek dari prefab diamond, eat, dan showoff dipakai oleh simulasi partikel web.

Model dan tekstur berasal dari aset sumber yang disediakan pengguna. Kedua file GLB diperiksa menggunakan pembaca glTF lokal dan parser mesh. Interpolasi animation curve disimpan sebagai LINEAR; itu belum tentu identik dengan evaluasi kurva Unity. Beberapa track tambahan di klip Panther merujuk objek di luar skeleton model utama dan tidak dimasukkan. Particle shader/sprite Unity juga belum direplikasi identik; preview memakai pendekatan partikel web dari parameter sumber.

**Pet lain tetap tersedia di katalog dan bundle repository, tetapi aset preview GLB-nya belum dikonversi.** Halaman menampilkan status preview belum tersedia untuk varian tersebut dan tidak mengganti modelnya dengan objek palsu.

## Menjalankan

1. Letakkan seluruh isi folder ini di root repository.
2. Aktifkan GitHub Pages dari branch utama dan folder root.
3. Buka URL Pages melalui HTTPS.

Three.js, OrbitControls, GLTFLoader, JSZip, SparkMD5, dan codec LZ4 dimuat melalui CDN. Browser memerlukan koneksi internet serta WebGL untuk preview. File harus disajikan melalui HTTP/HTTPS, bukan dibuka sebagai `file://`.

## Pemrosesan bundle

Saat tombol proses digunakan, halaman mengambil file dari `pet-bundles/skins/` melalui URL repository, lalu menjalankan jalur pemrosesan Unity yang sudah ada. Preview GLB tidak pernah digunakan sebagai input pengganti bundle. Exporter tetap memeriksa round-trip struktur dan ukuran byte; penerimaan file oleh game belum diuji.

## Batas verifikasi

- Pemeriksaan struktur GLB dan data mesh/animasi dilakukan secara lokal.
- Katalog dan ukuran seluruh file bundle dicocokkan kembali ke arsip sumber.
- Pengujian rendering di browser Android dan uji penerimaan di game belum dilakukan di lingkungan ini.
- Izin redistribusi aset game tidak tercantum dalam arsip sumber. Simpan repository sebagai privat sampai hak pemakaian/redistribusi aset dipastikan.
