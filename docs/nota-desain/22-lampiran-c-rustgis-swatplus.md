## Lampiran C  RustGIS-SwatPlus: model SWAT+ di GIS dan asisten AI

Lampiran ini mencatat pekerjaan di repositori `andriyanto/rustgis-swatplus` (RustGIS-SwatPlus), turunan RustGIS (`opengeos/RustGIS`) berlisensi Apache-2.0, fungsi demi fungsi seperti bab-bab sebelumnya. Isinya butir A1 dan F1(e) di `docs/roadmap.md`: model SWAT+ dibuka, disunting, dijalankan, dan hasilnya dibaca lewat perintah RustGIS dan asisten AI-nya. Lampiran ini diperbarui setiap kali satu langkah selesai; C.9 mencatat urutan langkahnya.

### C.1  Kedudukan terhadap engine

RustGIS bekerja lewat **perintah**: setiap aksi adalah `CommandSpec` di `crates/engine/src/cmd/*.rs`, dipanggil oleh pita menu, pencarian perintah, baris perintah, skrip, dan asisten AI. Asisten menjalankan perintah yang sama dengan pengguna, dan perintah yang menyentuh berkas, jaringan, atau plugin menunggu persetujuan pengguna. Menambah kemampuan SWAT+ berarti menambah perintah `swat.*` dan skill untuk asisten.

**Keputusan K11 tetap berlaku.** Engine berlisensi LGPL-2.1 (turunan SWAT+), RustGIS-SwatPlus Apache-2.0. Kode engine tidak digabung ke dalam program RustGIS. Untuk menjalankan model (`swat.run`, A1.1), RustGIS-SwatPlus memanggil program `swatplus-rust run --progress json` di desktop dan memuat modul `swat_wasm.wasm` di browser, lewat antarmuka yang dijelaskan di Bab 15 dan 16 (`docs/runner.md`). Butir A1.1 roadmap, yang semula menulis "engine sebagai pustaka", dikoreksi pada 24 November 2026.

Untuk membaca dan menyunting berkas TxtInOut, RustGIS-SwatPlus memakai dua crate miliknya sendiri, ditulis dari dokumentasi format, bukan dari kode SWAT+:

| Crate | Lapisan | Tugas |
| --- | --- | --- |
| `rustgis-swat-model` | L1 | Proyek SWAT+ sebagai teks berkasnya (`Project`, `TextFile`), tanpa I/O. Berkas yang dibaca lalu ditulis lagi sama byte demi byte; `TextFile::set_token` mengganti satu nilai dan menjaga kolom tetap sejajar |
| `rustgis-swat-txtinout` | L2 | Berkas dari dan ke byte (`decode`, `encode`, `read`, `write`), sehingga juga berjalan di browser; masukan `file.cio` (`cio::inputs`, `cio::missing`); tata letak setiap berkas (`view`: tabel, rekaman yang memiliki beberapa baris seperti lapisan tanah, jadwal pengelolaan, tabel keputusan) |

### C.2  Perintah `swat.*` (A1.2, sudah ada)

Berkas `crates/engine/src/cmd/swat.rs`. Proyek SWAT+ dibuka di samping peta (`Session::swat`, struct `SwatState`: `dir` folder asal, `original` proyek seperti dibaca, `project` proyek seperti disunting, `confidential`), bukan bagian proyek peta dan tidak ikut tersimpan bersamanya.

| Perintah | Fungsi | Efek (izin) | Isi |
| --- | --- | --- | --- |
| `swat.open` | `open`, `read_folder` | berkas | Membaca `file.cio`, lalu setiap berkas yang disebutnya, lalu yang disebut berkas-berkas itu (berkas cuaca, recall), sampai tidak ada yang baru. Nama dengan `..` atau jalur mutlak dilewati; paling banyak 20.000 berkas dan 4 GB. `confidential` membuka dalam mode rahasia. Di browser ditolak (proyek dibuka dari folder, di desktop) |
| `swat.close` | `close` | — | Menutup proyek; menyebut jumlah berkas yang belum disimpan |
| `swat.summary` | `summary` | — | Periode simulasi (`time.sim`), jumlah setiap jenis objek (`object.cnt`), berkas, dan berkas yang hilang |
| `swat.check` | `check` | — | Berkas yang disebut `file.cio` tetapi tidak ada (`cio::missing`), dan nilai parameter di luar rentang `cal_parms.cal`. Rentang itu batas kalibrasi, sehingga nilai di luarnya didaftar, tidak dianggap salah (nilai bawaan SWAT+ Editor bisa berada di luarnya) |
| `swat.find` | `find` | — | Berkas dan kolom yang namanya memuat teks yang dicari (`cn`, `esco`, `awc`), dengan jumlah rekaman, rentang nilainya, dan rentang `cal_parms.cal` |
| `swat.get` | `get` | — | Nilai satu kolom (paling banyak 500 rekaman didaftar) dan statistiknya (`stats`: jumlah, rentang, rata-rata, banyaknya nilai berbeda). Rekaman dipilih dengan `match` atas namanya dan `where` atas kolom lain, keduanya dengan `*` dan `?` (`glob`, `picked`) |
| `swat.set` | `set`, `format_like` | — | Mengubah nilai rekaman terpilih: `replace`, `add`, atau `multiply` (dengan 1 + nilai, seperti `r__` SWAT-CUP). Semua perubahan dihitung dulu; bila satu saja keluar dari rentang `cal_parms.cal`, tidak ada yang diubah, kecuali dengan `force`. Nilai baru ditulis dengan desimal sebanyak nilai lamanya, atau dalam bentuk eksponen bila nilai lama begitu. Hanya di memori sampai `swat.save` |
| `swat.diff` | `diff`, `changed_files` | — | Setiap nilai yang berubah sejak dibuka, per berkas dan kolom (dalam mode rahasia hanya jumlahnya) |
| `swat.revert` | `revert` | — | Membatalkan perubahan: semua, satu berkas, atau satu kolom satu berkas |
| `swat.save` | `save` | berkas | Menulis berkas yang berubah ke folder asalnya, atau seluruh proyek ke folder lain (`path`). Byte lain tetap |
| `swat.confidential` | `confidential` | khusus pengguna | Menyalakan atau mematikan mode rahasia. Hanya pengguna yang dapat mematikannya; asisten dan plugin tidak |

**Mode rahasia.** Proyek yang ditandai rahasia (seperti Batanghari dan Pessel) hanya menjawab dengan jumlah dan statistik, tidak pernah nama atau nilai rekaman, sehingga data itu tidak terkirim ke penyedia model AI. Pilihan lain adalah model lokal lewat Ollama.

**Skill asisten.** `swat-model` (berkas, objek, dan arti parameter) dan `swat-edit` (menyunting dengan aman: rentang, konfirmasi, selisih), di `crates/assistant/skills`.

### C.3  Hujan GSMaP dan geometri ber-Z/M (F1(e), T1.0, sudah ada)

| Bagian | Lokasi | Isi |
| --- | --- | --- |
| Pembaca GSMaP | `crates/data/src/raster/gsmap.rs`: `is_gsmap_name`, `read`, `label`, `gunzip`, `crc32` | Grid biner JAXA (GSMaP_NOW, Gauge_NOW, NRT, MVK, Gauge; per jam 0,1° dan harian 0,25°), dengan atau tanpa gzip, dibaca dalam Rust murni. Float 4 byte *little-endian* dari 60° LU sampai 60° LS, diputar agar mulai di 180° BB; nilai negatif (tak ada pengamatan) menjadi kosong. Satu pita, laju hujan mm/jam; nama lapisan dari produk dan waktu mulai |
| `rain.style` | `crates/engine/src/cmd/rain.rs`: `style`, `classes` | Menggambar grid hujan dalam kelas intensitas BMKG (per jam: ringan 1–5, sedang 5–10, lebat 10–20, sangat lebat > 20 mm/jam; harian: 0,5–20, 20–50, 50–100, 100–150, > 150 mm) |
| `rain.accumulate` | `accumulate`, `start_minutes`, `hours_in` | Menjumlah grid laju hujan per jam menjadi hujan selama periodenya (mm) |
| `rain.zonal` | `zonal`, `zone_mean` | Rata-rata hujan setiap zona (misalnya sub-DAS) dari setiap lapisan, dibobot bagian setiap sel yang tercakup zona, sebagai tabel |
| Z dan M | `crates/data`: `Dataset::zm`, `VertexZm`, `push_next_zm`, `zm_of`, `wkb::decode_zm`/`encode_zm` | Tinggi dan ukuran setiap verteks disimpan di samping geometri 2D, per id fitur; dibaca dan ditulis untuk Shapefile (PointZ, PolylineZ, …), GeoJSON (koordinat ketiga), dan WKB. Entri yang jumlah verteksnya tidak lagi cocok (diubah alat atau suntingan) diabaikan, sehingga tinggi tidak pernah jatuh ke verteks yang salah |

Data GSMaP tidak disimpan di repositori (ketentuan JAXA).

### C.4  A1.0: sinkronisasi dengan RustGIS asli

Pada 24 November 2026 repositori tertinggal 1.145 commit dari `opengeos/RustGIS`; sinkronisasi sebelumnya awal November. Penggabungan menyentuh 28 berkas yang juga diubah di sisi kita, 13 di antaranya berkonflik. Yang perlu dipikirkan, bukan sekadar disalin:

1. **Izin perintah.** RustGIS kini menyatakan efek setiap perintah (`CommandSpec::effects`: berkas, jaringan, plugin, khusus pengguna, dan lain-lain) dan perannya (`roles`); perintah tanpa pernyataan ditolak untuk asisten, dan uji `permission_policy_metadata_presence_and_unreviewed_default` mewajibkannya. Daftar lama di `cmd/plugins.rs` (`NEVER`, `WRITES_FILES`) dihapus di sana. Semua perintah `swat.*` dan `rain.*` kini menyatakannya: `swat.open` dan `swat.save` berkas, `swat.confidential` khusus pengguna (sebelumnya di `NEVER`), selebihnya tanpa efek di luar proyek.
2. **Z dan M.** RustGIS menambahkan `Dataset::zm_dropped`: tanda bahwa Z atau M dibuang saat dibaca, dengan catatan untuk pengguna. Repositori kita menyimpannya (`Dataset::zm`). Keduanya dipertahankan:
   - Shapefile dan GeoJSON yang dibaca utuh menyimpan Z/M dan tidak ditandai dibuang. Untuk GeoJSON, ukuran (M, nilai keempat; `geojson_has_m`) dan tinggi yang tidak cocok dengan geometrinya tetap dihitung dibuang dan diberitahukan.
   - TopoJSON, yang dibaca lewat GeoJSON, hanya menyimpan x dan y seperti di RustGIS (`read_geojson_flat`), karena tinggi di busur bersama tidak kita simpan.
   - Pembaca "di tempat" (berkas besar yang dibaca sebagian) dan format lain (FlatGeobuf, KML, GML, CityJSON, FileGDB) tetap seperti RustGIS: dibuang dan ditandai. Penulis Shapefile memakai penulis Z/M kita (`write_shp_feature`) dengan langkah kemajuan RustGIS. Penulis GeoJSON bertahap RustGIS (`GeoJsonWriter`), yang kini dipakai ekspor, diberi tinggi lewat `GeoJsonWriter::heights`, sehingga ekspor GeoJSON tetap menulis koordinat ketiga.
3. **Pembaca raster.** RustGIS menambahkan PDF dan beberapa format; GSMaP tetap dikenali di samping PDF (`is_raster_name` dan `read_path_placing` di `raster/mod.rs`).
4. **API yang berubah.** `imagery::name` kini mengembalikan `Result` (dua pemanggilan di `rain.rs`); pola destrukturisasi `Dataset` di `map` dan `engine` mendapat field `zm`.
5. **CI.** Langkah pengosongan disk dari repositori kita dipertahankan di `test-rust.yml`, dengan `actions/checkout` yang dipatok RustGIS; `ci-label.yml` tetap hanya berjalan di `opengeos/RustGIS`. Workflow baru `mobile.yml` menandatangani aplikasi Android dan iOS lalu mengunggahnya ke toko aplikasi dengan kunci dan akun RustGIS; job-job itu kini hanya berjalan di repositori asli.
6. **Lint dan uji.** RustGIS kini melarang `#[allow]` (`allow_attributes`): modul uji kita memakai cara RustGIS (`#[expect(…, reason = …)]`, atau tanpa atribut untuk `#[cfg(test)]`). Uji RustGIS yang mengharapkan tinggi GeoJSON dan Shapefile dibuang disesuaikan: kini memeriksa bahwa tinggi disimpan, dan uji pemberitahuan memakai ukuran (M) sebagai nilai yang dibuang. Snapshot daftar perintah (`command-surface.txt`) memuat `swat.*` dan `rain.*`.

**Hasil pemeriksaan lokal** (Linux, Rust 1.97, 2 inti): clippy `-D warnings` lulus pada crate yang tersentuh (data, engine, plugins, assistant, map, swat-model, swat-txtinout). Dua lint baru Rust 1.97 dikecualikan untuk pemeriksaan lokal ini saja, karena hanya muncul di dua baris kode RustGIS yang tidak kita ubah (`manual_option_zip`, `manual_range_contains`). Dari 5.290 uji, 4 gagal karena hal di luar penggabungan: uji izin folder (proses berjalan sebagai root), uji proyeksi yang lulus bila dijalankan sendiri, uji waktu WAL SQLite pada MBTiles (bagian yang tidak tersentuh), dan `never_silent_reading` yang kemudian disesuaikan dan lulus.

**CI di GitHub** menemukan tiga hal lagi, yang sudah diperbaiki: satu akses langsung ke baris lapisan melebihi batas yang hanya boleh turun (`xtask rows`; `rain.zonal` kini memakai `Features::rows`), nama berkas `time.sim` di `swat.rs` terbaca sebagai perintah oleh pemindai ID perintah karena RustGIS kini punya `time.*` (dikecualikan dengan alasannya), dan uji Python ekspor GeoJSON yang mengharapkan tinggi dibuang (kini memakai ukuran M). Sesudahnya semua pemeriksaan CI lulus.

### C.5  A1.1: menjalankan model (`swat.run`, tahap pertama)

Tahap pertama untuk desktop dan baris perintah: model dijalankan dari RustGIS-SwatPlus dengan program `swatplus-rust`, sesuai K11. Polanya sama dengan cara RustGIS menjalankan perangkat GeoLibre, yang juga program terpisah yang bisa diunduh (`crates/geolibre`).

**Crate `rustgis-swat-run`** (`crates/swat-run`, lapisan L3; bagian program hanya di desktop):

| Modul dan fungsi | Isi |
| --- | --- |
| `event::Event::parse` | Membaca satu baris kejadian JSON engine (`--progress json`, Bab 15–16): `start` (versi, jumlah hari, tanggal pertama dan terakhir), `progress`, `note`, `table` (berkas dan barisnya untuk Parquet), `done` (hari dan detik), `error`. Baris yang bukan kejadian dilewati, tidak ditolak |
| `runner::find`, `choose`, `version_of`, `check_supported` | Mencari program berurutan: pilihan pengguna, variabel lingkungan `SWATPLUS_RUST`, folder pemasangan, samping aplikasi, `PATH`. Program dipakai bila menjawab `--version` sebagai `swatplus-rust` versi 1.1.0 sampai sebelum 2.0.0 (1.1.0 punya `--threads`). Jawaban `--version` ditunggu paling lama 10 detik; program lain yang kebetulan bernama sama dihentikan |
| `runner::RELEASE` | Versi yang dipasang: 1.2.0, versi yang sudah divalidasi. Dimajukan lewat pull request |
| `install::install`, `find_asset`, `asset_name`, `uninstall` | Mengunduh arsip platform ini dari rilis GitHub swatplus-rust yang dipatok, memeriksa SHA-256 yang diterbitkan GitHub untuk arsip itu (`digest`), membongkarnya, mencobanya, lalu baru memasangnya di folder data aplikasi. Unduhan yang gagal di salah satu langkah membiarkan program yang terpasang apa adanya. Enam platform: Linux dan Windows x86-64 dan ARM64, macOS Apple silicon dan Intel |
| `run::Spec::args` | Argumen program: `run <input> --out <output> --progress json --format <parquet\|text\|both>`, ditambah `--fix-swat --threads N` untuk mode koreksi |
| `run::run` | Menjalankan program, membaca kejadiannya dari keluaran standar di thread tersendiri (sehingga permintaan berhenti tetap diperiksa setiap 50 ms walau engine diam), menguras keluaran galat di thread lain, dan menghentikan proses bila diminta. Hasilnya `Outcome`: versi, hari, tanggal, tabel, catatan, detik, galat (kejadian `error`, atau 4 KB terakhir keluaran galat bila engine diam), berhenti atau tidak, dan kode keluar |
| `run::digest` | Sidik masukan: SHA-256 atas nama, panjang, dan isi setiap berkas, terurut menurut nama. Dua run dengan sidik dan versi engine yang sama membaca masukan yang sama |

**Perintah baru** (`crates/engine/src/cmd/swat.rs`):

| Perintah | Efek (izin) | Isi |
| --- | --- | --- |
| `swat.engine` | — | Program yang dipakai (jalur, versi, terpasang lewat aplikasi atau tidak), atau cara mendapatkannya |
| `swat.setEngine` | khusus pengguna, berkas | Menunjuk program; kosong berarti mencari lagi di tempat biasa |
| `swat.installEngine` | khusus pengguna | Memasang rilis yang dipatok (`install::install`) |
| `swat.run` | berkas | Menjalankan proyek seperti disunting. Run diberi folder `run-NNNN` sendiri di `swat-runs/<nama folder proyek>` dalam folder data aplikasi, atau di folder yang diberikan (`folder`). Bila tidak ada yang berubah, engine membaca folder proyek sendiri (engine hanya membaca); bila ada, proyek seperti disunting ditulis ke `input` di folder run, dan berkas proyek asli tidak tersentuh. Tabel ditulis ke `output`. Catatan run (`run.json` di folder run) memuat nomor, folder, jalur dan versi engine, mode (asli atau `fix-swat`) dan jumlah thread, format, berkas dan kolom yang berubah (dalam mode rahasia hanya jumlahnya), sidik masukan, berhasil atau tidak, hari dan tanggal, detik, tabel, catatan, dan galat |
| `swat.runs` | — | Semua run sejak proyek dibuka |

Asisten AI boleh menjalankan model, tetapi setiap `swat.run` menunggu persetujuan pengguna karena menulis berkas dan menjalankan program. Memasang atau menunjuk engine hanya boleh dilakukan pengguna.

**Uji.** `rustgis-swat-run`: pembacaan kejadian sesuai `docs/runner.md`, versi dan rentangnya, aset dan SHA-256 dari informasi rilis, argumen program, galat dari kejadian atau dari keluaran galat, penghentian run, dan sidik masukan. `swat.rs`: dengan program tiruan yang menjawab seperti `swatplus-rust`, run tanpa perubahan membaca folder proyek, run dengan perubahan membaca salinan yang disunting sementara berkas asli tetap, mode `--fix-swat --threads 2` sampai ke argumen, catatan `run.json` sama dengan jawaban perintah, dan masukan yang salah ditolak.

Selain uji otomatis, `swat.run` dicoba sekali dengan program sungguhan `swatplus-rust 1.2.0` pada proyek Osu_1hru, tanpa perubahan dan sesudah `swat.set` `esco` 0,5 dalam mode `--fix-swat --threads 2`. Keduanya berhasil: 5.113 hari, 1 Januari 2010 sampai 31 Desember 2023. Uji ini tidak disimpan di repositori karena butuh program engine. Panduan pengguna RustGIS (`docs/user-guide/analysis.md`, bagian SWAT+ models) serta tabel crate di `README.md` dan `docs/architecture.md` ikut diperbarui.

#### Tahap kedua: run di latar, dengan kemajuan dan tombol Batal

Pada tahap pertama, `swat.run` menahan jendela aplikasi selama model berjalan. Untuk Batanghari, itu bisa berarti beberapa menit tanpa respons. RustGIS sudah punya jalur untuk pekerjaan panjang seperti itu: perintah yang terdaftar di `reads::IN_BACKGROUND` (Add Data, Run Model, dan lainnya) dikerjakan di thread tersendiri, dan baris status menampilkan kemajuan serta tombol Batal. `swat.run` kini masuk daftar itu dengan nama "Run SWAT+ Project", jadi tidak perlu mekanisme baru.

| Fungsi | Isi |
| --- | --- |
| `swat::prepare_run` | Bekerja di thread jendela. Memeriksa parameter, mengambil daftar berkas proyek, dan hanya meng-encode berkas yang diubah, sehingga ringan walau berkas cuaca proyek besar. Proyek tanpa folder meng-encode semua berkasnya |
| `Prepared::go` | Bekerja di thread sendiri. Mencari engine, membuat folder `run-NNNN`, menyusun masukan (berkas yang tidak berubah disalin dari folder proyek karena isinya sama dengan yang dibaca, berkas yang diubah ditulis dari suntingan), menghitung sidik masukan, menjalankan engine, lalu menulis `run.json` bagaimanapun run berakhir (berhasil, gagal, atau dihentikan) |
| kemajuan | Diambil dari kejadian engine: `start` memberi jumlah hari, dan setiap `progress` menambah hari yang sudah disimulasikan, dicatat pada kontrol thread (`rustgis_analysis::control`). Baris status menampilkannya sebagai persentase |
| Batal | Ditanyakan di antara berkas dan setiap 50 ms selama engine berjalan. Bila diminta, proses engine dihentikan, `run.json` mencatat `"stopped": true` dan sidik masukan kosong, dan run tidak masuk `swat.runs` karena perintahnya tidak mendarat. Run yang gagal tetap dicatat bersama galatnya |
| `swat::run_ahead`, `swat::run` | `run_ahead` menyerahkan pekerjaan ke antrean baca (`reads::prepare`). Saat mendarat, `run` mengambil hasilnya dan mencatatnya pada proyek yang dijalankan (`run.json` kini memuat `project`), bukan proyek lain yang dibuka sementara run berjalan. Tanpa antrean (baris perintah, skrip, asisten di aplikasi), `run` mengerjakan semuanya langsung seperti tahap pertama |
| `run::Fingerprint` | Sidik masukan dihitung berkas demi berkas, sehingga berkas proyek besar tidak perlu dimuat ke memori sekaligus. Hasilnya sama dengan `digest` |

**Jangkauan.** Di desktop (pita, pencarian perintah, Record Task), `swat.run` berjalan di latar. Agen yang tersambung lewat MCP juga mendapat jalur latar karena `swat.run` ditambahkan ke daftar baca bercakupan di `mcp.rs` dan `dispatch.rs`: jawabannya datang saat run mendarat, dan aplikasi tetap bisa dipakai sementara itu. Baris perintah, skrip, dan asisten di dalam aplikasi menunggu run selesai, sama seperti untuk semua perintah baca di RustGIS. Bila thread pekerja gagal dibuat, aplikasi menolak run dan meminta pengguna mencoba lagi, bukan menjalankannya langsung sehingga jendela tertahan. Browser belum menjalankan model; itu tahap berikutnya.

**Uji.**
- `cmd::swat`: run yang disiapkan di depan menghitung hari engine sebagai kemajuan dan mendarat sama seperti run langsung. Batal ketika engine berjalan (`Control::cancelled_at_look`, tanpa menunggu waktu) menghentikan engine, `run.json` mencatat `stopped`, dan tidak ada yang mendarat. Uji-uji yang menunjuk engine bergiliran karena pilihan engine berlaku untuk seluruh aplikasi.
- `long_commands` mengecualikan `swat.run`, dengan alasan bahwa perintah ini menjalankan program yang tidak ada di fikstur; Batal-nya diuji di `cmd::swat`.
- Di aplikasi, `readjob::a_swat_run_is_made_off_the_window_and_lands`.
- Dengan engine sungguhan pada Osu_1hru lewat `read_ahead`, `run`, dan `read_land`: kemajuan 5.113 dari 5.113 hari, berhasil.

Dua koreksi kecil ikut masuk: panduan pengguna sempat menulis `both` sebagai format bawaan, padahal bawaannya `parquet`; dan crate `rustgis-swat-run` kembali memuat blok `#![deny(clippy::unwrap_used, …)]` yang diwajibkan AGENTS.md.

### C.6  A1.2: membaca keluaran run (`swat.output.*`, `swat.balance`, `swat.compare`)

Setelah model bisa dijalankan dari RustGIS-SwatPlus, langkah berikutnya adalah membaca hasilnya. Tabel keluaran dibaca dari folder run (teks atau Parquet, keduanya ditulis engine) atau dari folder TxtInOut tempat SWAT+ Fortran menulis tabel teksnya. Karena itu, hasil SWAT+ asli dan hasil engine dapat dibaca dan dibandingkan dengan perintah yang sama.

**Pembaca tabel** (`rustgis_swat_run::output`):

| Fungsi | Isi |
| --- | --- |
| `table_of`, `list` | Mengenali berkas keluaran dari namanya, `<objek>_<day\|mon\|yr\|aa>.txt` atau `.parquet`, lalu mengelompokkan kedua format satu tabel. Bila keduanya ada, berkas Parquet yang dibaca karena bertipe dan lebih cepat |
| `header` | Mengambil kolom tabel: dari baris kedua untuk teks, atau dari metadata untuk Parquet (sekaligus jumlah barisnya). Nama kolom yang berulang diberi nomor (`null`, `null_2`, `null_3`), sama seperti di berkas Parquet engine |
| `scan` | Membaca baris satu per satu dan menyerahkannya ke pemanggil, sehingga tabel harian DAS besar (jutaan baris) tidak pernah dimuat utuh. Kolom kunci (`jday`, `mon`, `day`, `yr`, `unit`, `gis_id`, …) dibaca sebagai bilangan bulat, kolom nama sebagai teks, dan selebihnya sebagai bilangan. `NaN` dan tanda bintang dibaca sebagai nilai hilang. Baris teks yang jumlah nilainya tidak sama dengan jumlah kolom dihitung (`uneven`) dan dilaporkan sebagai pemberitahuan |
| `tidy` | Membulatkan nilai ke tujuh angka penting, presisi tabel SWAT+ dan float 32-bit Parquet engine. Contohnya 4,965, bukan 4,965000152587891 |

Teks dan Parquet dicocokkan pada 18 tabel Osu_1hru: kolom dan setiap nilai sama.

**Perintah** (`crates/engine/src/cmd/swat_output.rs`):

| Perintah | Isi |
| --- | --- |
| `swat.output.list` | Tabel-tabel sebuah run: objek, periode, format, dan kolom. `run` berisi nomor run di `swat.runs`, folder sebuah run, atau folder tabel apa pun. Bila tidak diisi, dipakai run terakhir yang berhasil, atau folder proyek bila belum ada run |
| `swat.output.read` | Memilih baris menurut nama objek (`match`, dengan `*` dan `?`), `unit`, dan tanggal (`from`, `to` dalam bentuk `yyyy`, `yyyy-mm`, atau `yyyy-mm-dd`). Hasilnya: jumlah, rerata, minimum, maksimum, dan total setiap kolom, ditambah baris-baris pertama (`limit`, bawaan 50, paling banyak 500) |
| `swat.balance` | Neraca air rerata tahunan DAS dalam mm dari `basin_wb_aa`, ditambah `basin_aqu_aa` bila dicetak. Juga rasionya terhadap hujan: ET, hasil air, limpasan permukaan, perkolasi, rembesan dalam, dan aliran sungai (hasil air ditambah aliran balik akuifer ke sungai), serta fraksi aliran dasar (aliran lateral dan aliran balik dibagi ketiganya). Tabelnya hanya satu baris, jadi dikerjakan di thread jendela |
| `swat.compare` | Tabel yang sama dari dua run: statistik setiap kolom di kedua run dan perubahan reratanya (selisih dan persen), untuk seluruh tabel dan per objek. Bila jumlah baris yang terpilih berbeda, misalnya karena periode atau pengaturan cetak berbeda, hal itu dicatat |

`swat.output.read` dan `swat.compare` dikerjakan di latar seperti `swat.run` (`reads::IN_BACKGROUND`). Kemajuannya adalah baris yang sudah dibaca (Parquet) atau byte (teks), dan Batal diperiksa di setiap baris. Agen MCP juga mendapat jalur latar ini. Untuk proyek rahasia, jawaban hanya berisi statistik, tanpa baris dan tanpa nama objek.

**Koreksi tahap pertama A1.1.** Saat diuji dengan engine sungguhan pada run yang disunting, folder `input` ternyata hanya berisi berkas yang dibaca `swat.open`, yaitu `file.cio` dan berkas yang disebutnya. Padahal SWAT+ juga membuka beberapa berkas dengan nama yang ditanam di kodenya sendiri, misalnya `puddle.ops`, `transplant.plt`, `treatment.trt`, dan `manure*.frt`. Pada Osu_1hru, akibatnya neraca air HRU tidak disimulasikan dan run teks tidak menulis tabel, walaupun run dilaporkan berhasil. Kini `input` berisi seluruh berkas di folder proyek: berkas yang disunting ditulis dari suntingan, dan tabel keluaran run sebelumnya (`*_day|mon|yr|aa.txt`/`.parquet`, `*.out`, dan tabel CSV) tidak disalin. Sidik masukan dihitung atas himpunan berkas yang sama, baik untuk proyek yang diubah maupun tidak. Uji `a_run_runs_the_project_as_edited_and_is_recorded` kini memeriksa bahwa `puddle.ops` ikut masuk `input` dan tabel run lama tidak.

**Uji.**
- `rustgis-swat-run`: pengenalan nama tabel; tabel teks dengan kolom berulang, notasi E, dan tanda bintang; tabel Parquet yang ditulis dengan pustaka `parquet`; `tidy`.
- `cmd::swat_output`: daftar tabel; pemilihan menurut nama, unit, dan tanggal; kolom yang tidak ada; neraca air dan rasionya, termasuk tanpa tabel akuifer; perbandingan dua run, per kolom dan per objek; jawaban proyek rahasia; pembacaan di latar yang menghitung kemajuan dan berhenti saat Batal.
- Dengan engine sungguhan pada Osu_1hru, membandingkan run asli dengan run `esco` 0,5: ET rerata tahunan turun dari 382,984 menjadi 382,861 mm dan evaporasi tanah dari 182,034 menjadi 181,911 mm, sedangkan fraksi aliran dasar 0,347 tidak berubah berarti. Pengaruhnya kecil karena proyek ini hanya satu HRU.

#### Bagian kedua: data pengamatan dan statistik kecocokan (`swat.observed`, `swat.metrics`)

Bagian ini menilai seberapa cocok hasil run dengan pengamatan, untuk debit maupun tinggi muka air (TMA). Ini jalur yang akan dipakai begitu data TMA dari Dinas SDA-BK/BWS tersedia.

**Statistik dan lengkung debit** (`rustgis_swat_run::metrics`): ditulis dari definisi yang diterbitkan, dengan konvensi alat kalibrasi `swatcal` (M3). Kode `swatcal` tidak disalin karena berada di repositori berlisensi LGPL, sedangkan RustGIS-SwatPlus berlisensi Apache-2.0. Nilainya dicocokkan dengan `swatcal` pada deret yang sama.

| Fungsi | Isi |
| --- | --- |
| `nse` | Nash dan Sutcliffe (1970): 1 sempurna, 0 tidak lebih baik daripada rerata pengamatan |
| `kge` | Gupta dkk. (2009): 1 dikurangi jarak (r, α, β) dari (1, 1, 1), yaitu korelasi, rasio simpangan baku, dan rasio rerata. Komponennya ikut dilaporkan |
| `pbias` | Persen bias, positif bila simulasi terlalu besar. Tandanya berlawanan dengan Moriasi dkk. (2007), sama seperti di `swatcal` |
| `rsr` | RMSE dibagi simpangan baku pengamatan (Moriasi dkk., 2007) |
| `spearman` | Korelasi peringkat; nilai kembar mendapat rerata peringkatnya. Tidak bergantung pada lengkung debit apa pun, jadi bisa menilai debit model terhadap TMA tanpa lengkung |
| `Rating` | Lengkung debit `Q = a (H − h0)^b` dua arah: dari debit ke TMA dan sebaliknya. Debit nol atau negatif berada di h0 |
| `fit_rating` | Lengkung yang paling baik mengubah debit sebuah run menjadi TMA pengamatan, dengan kuadrat terkecil pada TMA. Untuk setiap h0, a dan b dicari lewat regresi log lalu langkah Gauss-Newton. h0 dicari dengan pindaian 25 titik dan pencarian golden-section, mulai 2 m di bawah TMA terendah sampai tepat di bawahnya. Rentang b 1,2 sampai 3,0 |

Semua statistik hanya memakai hari yang kedua nilainya ada, dan simpangan baku dihitung untuk populasi (dibagi n), seperti `swatcal`. Hasilnya sama dengan `swatcal` sampai 1e-12, dan lengkung hasil penyesuaian sama sampai 1e-4: langkah kuadrat terkecilnya memakai persamaan normal 2 × 2, sedangkan `swatcal` memakai `numpy.linalg.lstsq`.

**Perintah:**

| Perintah | Isi |
| --- | --- |
| `swat.observed` | Memuat deret pengamatan dari CSV tanggal dan nilai, bertipe debit (m³/s, bawaan) atau TMA (m). Pemisah kolom ditentukan dari baris judul: koma, titik koma (dengan koma desimal), atau tab. Tanggal berbentuk `yyyy-mm-dd` atau `dd/mm/yyyy` (`dayFirst: false` untuk `mm/dd/yyyy`), dan jam di belakangnya diabaikan. Bacaan dalam satu hari dirata-ratakan, sehingga TMA per jam menjadi rerata harian. Baris tanpa tanggal, nilai yang tidak terbaca, dan nilai hilang (`missing`, misalnya -9999) tidak dipakai, dan jumlahnya diberitahukan per jenis. Tanpa `path`, perintah ini menampilkan daftar deret yang sudah dimuat |
| `swat.metrics` | Memasangkan deret harian satu objek dalam sebuah run (bawaan `channel_sd_day` kolom `flo_out`; objeknya dipilih dengan `match` atau `unit`) dengan deret pengamatan menurut tanggal, lalu menghitung NSE, KGE (r, α, β), PBIAS, RSR, dan Spearman. Dengan `step: month`, perhitungan memakai rerata bulanan hari-hari yang berpasangan, dan untuk debit bulanan ditambahkan penilaian Moriasi dkk. (2007): memuaskan bila NSE > 0,50, RSR ≤ 0,70, dan \|PBIAS\| ≤ 25 %. Untuk TMA, debit run diubah menjadi TMA lewat lengkung debit yang diberikan (`rating`) atau yang disesuaikan pada run itu, dan Spearman debit terhadap TMA dilaporkan juga. Perintah ditolak dengan alasannya bila baris yang terpilih mencakup lebih dari satu objek, atau bila kurang dari tiga hari berpasangan |

`swat.metrics` dikerjakan di latar seperti `swat.output.read`, karena membaca tabel harian yang panjang. Untuk proyek rahasia, nama objek tidak disebut dalam jawaban.

**Catatan penafsiran.** Jawaban untuk TMA dengan lengkung yang disesuaikan menyertakan catatan ini: lengkung yang disesuaikan pada setiap run menilai waktu dan bentuk aliran, bukan volumenya. Run yang kehilangan air ke akuifer dalam tetap cocok dengan TMA, karena a pada lengkungnya mengecil. Inilah masalah pokok penelitian M3: volume hanya terlihat dari pengukuran debit atau neraca air (`swat.balance`). Uji `a_run_s_flow_is_judged_against_stage_through_a_rating_curve` menunjukkannya: debit dua kali lipat (cha02) cocok dengan TMA sama baiknya dengan debit sebenarnya (cha01).

**Uji.**
- `metrics`: nilai `swatcal` untuk NSE, KGE, PBIAS, RSR, dan Spearman, termasuk nilai kembar dan NaN; lengkung debit dua arah; `fit_rating` menemukan kembali lengkung yang dipakai membuat TMA, menyerap kesalahan volume, dan sama dengan `swatcal` pada TMA yang diberi galat baca.
- `swat_output`:
  - Pembacaan CSV dengan titik koma, koma desimal, `dd/mm/yyyy`, bacaan per jam, nilai hilang, tanggal dan nilai yang tidak terbaca.
  - Pemberitahuan: berkas bersih tidak memicu pemberitahuan, berkas cacat memicunya sekali dengan jumlahnya.
  - Statistik debit: NSE 1 untuk deret yang sama; PBIAS −9,09 % untuk pengamatan 10 % lebih tinggi; tiga bulan dengan penilaian Moriasi.
  - Penolakan untuk dua objek, untuk hari yang tidak berpasangan, dan untuk lengkung pada deret debit.
  - TMA lewat lengkung yang disesuaikan dan yang diberikan.
  - Pengerjaan di latar yang mendarat dan berhenti saat Batal.

#### Bagian ketiga: peta dan hidrograf (`swat.map`, `swat.chart`)

Bagian ini menampilkan hasil run: sebagai peta, dengan angka run di setiap objek, dan sebagai grafik deret waktu. RustGIS belum punya grafik garis karena layout-nya hanya menggambar diagram batang, dan penggambar SVG-nya tidak menggambar teks. Karena itu, sesuai pilihan pengguna (26 November 2026), hidrograf ditulis sebagai berkas SVG dengan deretnya sebagai CSV. Panel hidrograf di dalam aplikasi bisa menyusul.

| Fungsi | Isi |
| --- | --- |
| `series_asked`, `read_series` | Dipakai bersama oleh `swat.metrics` dan `swat.chart`. Membaca deret harian satu objek dari tabel run (bawaan `channel_sd_day`, kolom `flo_out`), dipilih dengan `match` atau `unit`, baris demi baris. Ditolak bila baris yang terpilih mencakup lebih dari satu objek |
| `judge` | Dipisahkan dari `swat.metrics`: NSE, KGE, PBIAS, RSR, dan Spearman pada hari yang berpasangan, bulanan bila diminta, dan TMA lewat lengkung debit. Juga mengembalikan lengkung yang dipakai, sehingga hidrograf TMA menggambar seluruh hari run, bukan hanya hari berpasangan |
| `hydrograph` | SVG 1100 × 440 px. Deret simulasi digambar sebagai garis biru yang terputus di hari (atau bulan) yang hilang. Pengamatan digambar sebagai titik, atau garis tipis bila lebih dari 1.500 titik. Sumbu nilai memakai 1, 2, atau 5 kali pangkat sepuluh; sumbu tanggal memakai tahun, atau bulan bila rentangnya tiga tahun atau kurang. Judul berisi besaran dan objek; subjudul berisi run, tabel, NSE, KGE, PBIAS, dan jumlah hari berpasangan; legenda ada di pojok kanan atas plot. Teks di-escape sebagai XML |
| `ChartJob::go` | Menulis SVG dan CSV (`date,simulated[,observed]`) di folder `charts` run itu, atau di `path`. Untuk sumber berupa folder biasa, berkas ditulis di `swat-charts` dalam folder data aplikasi. Untuk proyek rahasia, objek disebut dengan nomor unitnya, bukan namanya |
| `MapJob::go` | Menghitung satu angka per objek: `mean`, `sum`, `min`, atau `max` dari `column` atas baris yang terpilih (`from`, `to`). Objek dibedakan menurut `gis_id` (bawaan), `unit`, atau `name` (`pick` kini bisa mengelompokkan menurut kolom mana pun, tanpa batas jumlah objek untuk peta) |
| `swat.map` (saat mendarat) | Menyalin lapisan, menambahkan kolom `<kolom>_<stat>` berisi angka setiap fitur yang `field`-nya cocok, lalu menambahkannya sebagai lapisan baru, seperti keluaran tool, dengan simbologi bergradasi. Lapisan asli tidak berubah, dan Undo menghapus lapisan baru. Fitur tanpa angka dan objek tanpa fitur diberitahukan beserta jumlahnya. Ditolak bila tidak satu pun fitur cocok, atau bila lapisan hanya terbaca sebagian (`layer.loadAll` dulu) |

Kedua perintah dikerjakan di latar, seperti pembacaan tabel lainnya. Salinan lapisan memang menggandakan lapisan sumber, sama seperti setiap keluaran tool. Untuk lapisan subDAS atau sungai (ratusan sampai beberapa ribu fitur) ukurannya kecil.

**Uji.**
- Hidrograf SVG dan CSV: 60 hari berpasangan, NSE 1, isi legenda, sumbu, dan baris CSV; bulanan tanpa pengamatan; TMA lewat lengkung; penolakan `path` yang bukan `.svg`.
- Peta: dua fitur cocok dan satu tidak (dengan pemberitahuannya); nilai rerata sama dengan rerata deret; lapisan asli tetap; Undo; `sum` dengan rentang tanggal; kunci yang tidak cocok; kolom yang tidak ada.
- Pengerjaan di latar yang mendarat dan berhenti saat Batal.
- Hidrograf contoh tiga tahun dirender dengan Chromium dan diperiksa secara visual. Pemeriksaan itu menemukan subjudul yang menabrak legenda; sudah diperbaiki.

### C.7  A1.3: skill asisten untuk menjalankan, membaca, dan mendiagnosis run

Asisten AI di RustGIS memilih skill dari nama dan deskripsinya, lalu memuat isinya bila perlu (`load_skill`). Skill bawaan diuji oleh `built_in_skills_name_only_real_commands_tools_and_parameters`: setiap perintah, parameter, atau halaman dokumentasi yang ditulis di antara tanda petik balik harus benar-benar ada. Karena itu, nama SWAT+ (nama berkas, kolom, baris *print.prt*) ditulis miring atau polos, sedangkan tanda petik balik hanya untuk perintah RustGIS dan kuncinya.

| Skill | Isi |
| --- | --- |
| `swat-run-results` (baru) | Delapan langkah, dari engine sampai grafik: memeriksa dan memasang engine; *print.prt* (baris objek, kolom harian sampai rerata tahunan, `nyskip`, cara menyalakan tabel dengan `swat.set`, dan bahaya baris yang terbaca menurut posisi); `swat.run` (dan kapan `fixSwat` dipakai); membaca tabel beserta satuannya (debit `channel_sd` dalam m³/s, tabel `*_wb` dalam mm); `swat.balance` yang dinilai terhadap pengetahuan tentang DAS itu, bukan terhadap rentang baku; `swat.compare`; `swat.map` (mencocokkan `field` lapisan QSWAT+ dengan `gis_id`); `swat.chart` |
| `swat-diagnose` (baru) | Memuat pengamatan; memilih saluran di pos ukur; membedakan periode kalibrasi dan validasi; membaca angka (tanda PBIAS di sini berlawanan dengan Moriasi; KGE dipecah menjadi beta = volume, alpha = variabilitas, r = waktu; NSE peka terhadap puncak); keterbatasan TMA (lengkung yang disesuaikan tidak melihat volume; volume hanya dari pengukuran debit atau neraca air); parameter yang lazim diubah untuk tiap gejala (Arnold dkk., 2012): ESCO/EPCO dan RCHG_DP untuk volume, CN2, PERCO, dan SURLAG untuk puncak dan aliran dasar, ALPHA_BF, FLO_MIN, dan REVAP untuk resesi; padanan nama *cal_parms.cal* dengan kolom berkas (alpha = ALPHA_BF, deep_seep = RCHG_DP, revap_co = REVAP, canmx = CAN_MAX); mengubah satu kelompok parameter tiap kali, mencatat setiap run, dan melaporkan periode validasi |
| `swat-model`, `swat-edit` | Salah ketik "the swat commands commands", sisa penggantian teks sewaktu penggabungan, diperbaiki |

**Temuan: baris *print.prt* yang terbaca sebagai objek lain.** Sewaktu memeriksa langkah-langkah skill dengan engine sungguhan, menyalakan `channel_sd` harian pada Osu_1hru ternyata menghasilkan `aquifer_day`, bukan `channel_sd_day`. Penyebabnya perilaku SWAT+ sendiri (`basin_print_codes_read`), yang ditiru engine secara setia (`crates/swat-io/src/print.rs`). Bila bendera kedua pada baris `csvout` (`dbout` pada berkas lama, `use_obj_lbls` pada berkas baru) bernilai `n`, baris objek dibaca menurut posisi dalam urutan SWAT+, apa pun namanya. Berkas SWAT+ Editor 2.2 milik Osu punya baris `hru_cb` yang tidak ada dalam urutan itu, sehingga setiap baris sesudahnya mendapat bendera objek berikutnya. Dengan bendera itu diubah ke `y`, baris dibaca menurut namanya: `channel_sd_day` tercetak, dan neraca air tetap sama (ET 382,984 mm). Proyek Batanghari dan Pessel (SWAT+ Editor 4.1) memakai `use_obj_lbls y` dan tidak punya baris `hru_cb`, jadi tidak terdampak.

Agar kesalahan ini tidak terulang tanpa disadari, `swat.check` kini melaporkannya (`print_rows_out_of_order`):

| Fungsi | Isi |
| --- | --- |
| `PRINT_ORDER` | Urutan 52 baris yang dibaca SWAT+ (revisi 60.5.4, sama dengan engine) bila tidak memakai nama |
| `print_order` | Bila bendera label bernilai `n` dan nama baris menyimpang dari urutan itu, laporannya berisi baris pertama yang menyimpang, objek yang seharusnya ada di posisi itu, setiap baris yang mencetak sesuatu tetapi terbaca sebagai objek lain, dan cara memperbaikinya. `ok` menjadi `false` |

Ujinya memakai *print.prt* bergaya Editor 2.x dengan baris `hru_cb`: baris itu sendiri terbaca sebagai `hru-lte_wb`, dan `channel_sd` terbaca sebagai `aquifer`. Dengan bendera `y`, tidak ada laporan. Panduan pengguna RustGIS (bagian *What a run prints*) dan tabel skill di `docs/user-guide/assistant.md` ikut diperbarui.

Uji ujung ke ujung dengan engine sungguhan pada Osu_1hru melewati semua langkah skill: bendera label diubah ke `y`, `channel_sd` dinyalakan untuk keluaran harian, model dijalankan, tabel dibaca, pengamatan dibuat dari run itu sendiri (setiap hari ketiga, 10 % lebih tinggi), lalu `swat.metrics` dan `swat.chart` dijalankan. Hasilnya PBIAS −9,09 %, beta 0,909, r 1, dan hidrograf tertulis di folder `charts` run itu. Ini juga pengujian pertama `swat.metrics` dan `swat.chart` dengan keluaran harian engine sungguhan.

#### Langkah berikutnya

| Langkah | Isi |
| --- | --- |
| A1.1 tahap ketiga | Modul WASM engine untuk browser (selesai, C.8) |
| Panel hidrograf | Grafik garis di dalam aplikasi (zoom, nilai saat kursor di atasnya), bila berkas SVG tidak lagi cukup |
| Data TMA | Begitu data TMA dari Dinas SDA-BK/BWS tersedia: `swat.observed` dengan `"kind": "stage"`, lalu `swat.metrics` dan `swat-diagnose` pada Batanghari dan Pessel |

### C.8  A1.1 tahap ketiga: model dijalankan di browser

Aplikasi web RustGIS-SwatPlus kini bisa membuka dan menjalankan proyek SWAT+ tanpa memasang apa pun. Engine yang dipakai adalah modul WebAssembly `swat_wasm.wasm` dari rilis swatplus-rust yang dipatok (1.2.0, Bab 15–16 dan `docs/runner.md`). Sesuai K11, modul itu diterbitkan di samping aplikasi lalu dimuat dan dijalankan oleh halaman saat run dimulai. Modul tidak digabung ke dalam program RustGIS. Pola kerjanya sama dengan cara browser menjalankan perangkat GeoLibre: perintah tidak pernah menahan halaman, tetapi berjalan secara asinkron lalu "mendarat" sebagai perintah biasa.

**Alur satu run di browser.**

1. Pengguna membuka proyek dari arsip ZIP folder TxtInOut, lewat Open SWAT+ Project atau dengan menjatuhkan berkas `.zip` ke peta.
2. Run SWAT+ Project menyusun proyek seperti disunting menjadi arsip tar (`web_start`).
3. Halaman mengambil modul dari `swat/swat_wasm.wasm`, memeriksa SHA-256-nya, lalu menjalankannya di Web Worker. Peta tetap bisa dipakai, dan baris status menampilkan hari yang sudah disimulasikan serta tombol Batal.
4. Bila run selesai, hasilnya diserahkan ke sesi (`web_complete`) dan dicatat oleh `swat.run {"landed": id}`, seperti run program di desktop.
5. Tabel run terakhir tetap di memori halaman. Download SWAT+ Tables menyimpannya sebagai arsip tar.

**Crate `rustgis-swat-run`** (kini sebagian juga dibangun untuk browser):

| Modul dan fungsi | Isi |
| --- | --- |
| `RELEASE` | Versi engine yang dipatok (1.2.0), dipindah ke akar crate agar dipakai bersama oleh program desktop dan modul browser. `runner::RELEASE` tetap ada sebagai alias |
| `fingerprint::Fingerprint`, `digest` | Sidik masukan, dipindah dari `run` (khusus desktop) agar run browser punya sidik yang sama untuk berkas yang sama |
| `web::MODULE`, `MODULE_SHA256` | Alamat modul relatif terhadap halaman (`swat/swat_wasm.wasm`) dan SHA-256 berkas `swat_wasm.wasm` di dalam arsip rilis 1.2.0. Arsipnya sendiri cocok dengan SHA-256 yang diterbitkan GitHub. Keduanya dimajukan bersama `RELEASE` |
| `web::flags` | Bendera modul: 1 tabel Parquet, 2 tabel teks, 4 `--fix-swat` |
| `web::input_tar` | Arsip tar (ustar) berkas proyek tanpa folder. Nama lebih dari 100 bita ditolak dengan pesan |
| `web::index` | Daftar berkas arsip tar beserta letak isinya, tanpa menyalin. Juga membaca nama panjang GNU, `path` pax, dan prefiks ustar |
| `web::Output::read`, `table` | Membaca jawaban modul: `run.json` (versi, berhasil atau tidak, galat, catatan) dan tabel-tabelnya, disimpan di dalam arsip asalnya. Tabel harian bisa ratusan megabita, jadi tidak disalin, dan `Debug` hanya mencetak ukurannya |

**Perintah dan fungsi engine** (`crates/engine/src/cmd/swat.rs`):

| Perintah atau fungsi | Isi |
| --- | --- |
| `swat.open` | Selain folder, kini menerima arsip ZIP: `path` ke berkas `.zip` (desktop) atau `data`, isi arsip dalam base64 (cara aplikasi web membuka proyek). Di browser, `path` ditolak dengan petunjuk |
| `read_scenario` | Penemuan berkas yang dulu ada di `read_folder`, dipisah agar dipakai bersama oleh folder dan ZIP: `file.cio`, berkas yang disebutnya, dan seterusnya sampai tidak ada nama baru. Nama dengan `..` atau jalur mutlak dilewati; batasnya 20.000 berkas dan 4 GB (1 GB di browser, karena ruang alamat WebAssembly paling besar 4 GB) |
| `read_zip` | `file.cio` dicari di akar arsip atau di satu folder (yang paling dangkal). Dua folder TxtInOut pada kedalaman yang sama ditolak dengan nama keduanya. Sesudah penemuan, berkas lain di folder itu ikut dibaca karena SWAT+ membuka beberapa berkas dengan nama sendiri (`puddle.ops`, `transplant.plt`, `treatment.trt`). Tabel keluaran run (`.txt`, `.csv`, `.parquet`, `.out`) dan *resource fork* macOS (`__MACOSX`, `._*`) dilewati. Ukuran yang dinyatakan arsip tidak dipercaya: setiap berkas dibaca paling banyak sebesar sisa jatah |
| `is_txtinout_zip` | Apakah sebuah ZIP berisi `file.cio`, agar ZIP yang dijatuhkan ke peta dibuka sebagai proyek SWAT+, bukan sebagai data (misalnya Shapefile terkompresi) |
| `web_start` | Memeriksa parameter `swat.run` (format bawaan `text`, karena browser membaca tabel teks; `folder` ditolak karena tabel tetap di halaman), menyusun arsip masukan dari proyek seperti disunting, menghitung sidiknya, dan mencatat run yang menunggu. Hanya satu run pada satu waktu. Nomor run berlaku untuk seluruh sesi, sehingga jawaban untuk proyek yang sudah ditutup tidak bisa mendarat di proyek lain |
| `web_complete` | Menyerahkan akhir run ke proyeknya: jawaban modul (beserta detik dan jumlah hari), dihentikan, atau galat. Proyek yang sudah ditutup atau dibuka ulang menolaknya |
| `swat.run {"landed": id}` → `land_web` | Mencatat run seperti run program: nomor, mesin (`module`, versi dari `run.json`, rilis, SHA-256 modul), mode, format, berkas dan nilai yang berubah, sidik masukan, hari, detik, tabel, catatan, galat. Run yang dihentikan tidak dicatat. Run yang gagal (engine menolak proyek, atau modul tidak bisa dimuat) dicatat lalu dilaporkan sebagai galat. Hanya tabel run terakhir yang berhasil yang disimpan |
| `web_tables` | Tabel run terakhir sebagai arsip tar dan nama berkasnya (`swat-run-0001.tar`) |
| `swat.engine` (browser) | Alamat modul, rilis, dan SHA-256-nya |

**Aplikasi** (`crates/ui-egui/src/swatweb.rs`, `apps/rustgis-web/src/swat.rs`):

| Bagian | Isi |
| --- | --- |
| `Services::swat_run` | Layanan baru yang hanya diisi oleh aplikasi web. Di desktop kosong, sehingga `swat.run` tetap dijalankan di thread sendiri seperti tahap kedua |
| `swatweb::start` | `swat.run` yang diminta di aplikasi (pita, pencarian perintah) diteruskan ke halaman, dan jawabannya menyatakan bahwa run sedang berjalan |
| `swatweb::poll`, `status` | Setiap bingkai: hari dan persentase di baris status dengan tombol Batal. Bila run berakhir, run didaratkan dan hasilnya diberitahukan ("SWAT+ run 1 finished in 6.5 s: 10 tables"). Run yang dibatalkan diberitahukan sebagai pemberitahuan biasa, bukan galat |
| `ui.swatTables` (Download SWAT+ Tables) | Mengunduh tabel run terakhir |
| `ui.openItem` `swatProject`, pencarian perintah | Di browser, Open SWAT+ Project membuka pemilih berkas `.zip` |
| `swat.rs` (halaman) | Skrip kecil tanpa pustaka: modul diambil dari situs, diperiksa SHA-256-nya dengan `crypto.subtle`, dikompilasi sekali per halaman (dikunci menurut alamat dan SHA-256), lalu dijalankan di Web Worker yang dibuat dari Blob. Kemajuan dikirim dari `env.swat_progress`, Batal diperiksa lima kali sedetik dan menghentikan worker seketika. Modul yang tidak ada atau berbeda SHA-256-nya menghasilkan pesan yang jelas |

**Penerbitan modul.** `apps/rustgis-web/fetch-swat-wasm.sh` mengunduh arsip modul rilis yang dipatok, memeriksa SHA-256 `swat_wasm.wasm`, lalu menulis `swat/swat_wasm.wasm` ke hasil build bersama `LICENSE`, `NOTICE`, dan `SOURCE.txt` yang menunjuk sumbernya (kewajiban LGPL-2.1). Sebuah uji di `rustgis-swat-run` memastikan rilis, SHA-256, dan alamat di skrip sama dengan yang dipatok di kode. Workflow baru `web-pages.yml` (hanya di repo fork) membangun aplikasi web dengan Trunk, menambahkan modul dan *service worker*, lalu menerbitkannya ke GitHub Pages repo ini. Workflow ini butuh GitHub Pages dinyalakan dengan sumber "GitHub Actions". Penerbitan web.rustgis.app milik RustGIS asli tidak berubah.

**Batas tahap ini.** Perintah yang membaca keluaran (`swat.output.*`, `swat.balance`, `swat.metrics`, `swat.chart`, `swat.map`) masih membaca folder run, jadi baru tersedia di desktop. Skrip dan asisten AI di browser belum bisa menunggu run. Hasil modul bisa berbeda dari program pada digit terakhir beberapa nilai, karena fungsi matematika WebAssembly adalah milik Rust, bukan glibc (`docs/runner.md`; toleransi K12).

**Uji.**

- `rustgis-swat-run`: bendera, arsip masukan dibaca kembali, checksum header, jawaban modul (berhasil dan gagal), nama panjang dan folder, serta kesamaan pin di skrip build.
- `cmd::swat::opens_from_a_zipped_folder`: ZIP dengan folder, berkas tambahan, tabel, dan *resource fork*; berkas `.zip` lewat `path`; dua folder; tanpa `file.cio`; bukan ZIP; base64 rusak.
- `cmd::swat::a_browser_run_is_started_finished_and_recorded`: masukan berisi nilai yang disunting, bendera, satu run pada satu waktu, mendarat, dihentikan, gagal di engine, modul tidak ada, serta proyek yang ditutup saat run berjalan.
- `swatweb`: dengan halaman tiruan, run dimulai, kemajuan, mendarat, unduhan tabel, dan Batal. Desktop tidak menjalankan run di halaman.
- Skrip halaman diuji di Chrome tanpa layar dengan modul 1.2.0 asli dan Ames_sub1 (46 tahun): 101 panggilan kemajuan, 210 MB tabel dalam 5,8 detik. Batal sesudah 1,5 detik menghentikan run pada hari ke-5.209 dari 16.802. SHA-256 yang salah ditolak.
- Aplikasi web lengkap (build Trunk) di Chrome tanpa layar: ZIP Ames_sub1 dijatuhkan ke peta, Run SWAT+ Project dari pencarian perintah, baris status 27 % dengan Batal sementara peta tetap digambar, lalu "SWAT+ run 1 finished in 6.5 s: 10 tables". Batal menghentikan run kedua, dan Download SWAT+ Tables menyimpan `swat-run-0001.tar` (210 MB).

#### Langkah berikutnya

| Langkah | Isi |
| --- | --- |
| Keluaran di browser | `swat.output.*`, `swat.balance`, `swat.metrics`, `swat.chart`, dan `swat.map` membaca tabel run yang ada di halaman, bukan folder run, sehingga hasil bisa dibaca dan dipetakan di browser |
| Proyek contoh lewat tautan | Membuka proyek contoh publik (misalnya Ames_sub1) dari alamat web, untuk demonstrasi dan pengajaran |
| Panel hidrograf | Grafik garis di dalam aplikasi |

### C.9  Catatan langkah kerja

| Tanggal | Langkah | Hasil dan tempatnya |
| --- | --- | --- |
| awal November 2026 | A1.0 sinkronisasi pertama; T1.0 Z/M; A1.2 perintah `swat.*` dan skill; F1(e) GSMaP dan `rain.*` | rustgis-swatplus, cabang `feat/swat-txtinout`, `sync-upstream`, `t1-zm`, `a1-swat-commands`, `f1e-gsmap`, `f1e-rain`, `ci-free-disk` |
| 24 November 2026 | Keputusan: K11 berlaku untuk RustGIS-SwatPlus (engine dijalankan sebagai program atau modul WASM, tidak digabung); pekerjaan dicatat di Lampiran C | `docs/roadmap.md` A1.1 dikoreksi; `CLAUDE.md` |
| 24 November 2026 | A1.0 sinkronisasi kedua: 1.145 commit RustGIS, 13 berkas berkonflik diselesaikan, izin perintah `swat.*`/`rain.*`, Z/M GeoJSON dan Shapefile tetap disimpan, job penandatanganan `mobile.yml` hanya di repo asli; 5.290 uji lokal, 4 gagal di luar penggabungan; CI lulus setelah tiga perbaikan (C.4) | rustgis-swatplus PR #10 |
| 24 November 2026 | A1.1 tahap pertama: crate `rustgis-swat-run` (mencari, memasang, dan menjalankan `swatplus-rust`), perintah `swat.engine`, `swat.setEngine`, `swat.installEngine`, `swat.run`, `swat.runs` (C.5) | rustgis-swatplus PR #11 |
| 24 November 2026 | A1.1 tahap kedua: `swat.run` di thread sendiri lewat `reads::IN_BACKGROUND`, dengan hari engine sebagai kemajuan dan tombol Batal yang menghentikan engine; `run.json` juga ditulis untuk run yang dihentikan; agen MCP ikut lewat jalur latar (C.5) | rustgis-swatplus PR #12 |
| 25 November 2026 | A1.2 keluaran: pembaca tabel teks dan Parquet baris demi baris (`rustgis_swat_run::output`), perintah `swat.output.list`, `swat.output.read`, `swat.balance`, `swat.compare` (dua yang membaca tabel panjang dikerjakan di latar); koreksi A1.1: `input` run yang disunting kini berisi seluruh berkas proyek (C.6) | rustgis-swatplus PR #13 |
| 25 November 2026 | A1.2 pengamatan: statistik NSE, KGE, PBIAS, RSR, Spearman dan lengkung debit (`rustgis_swat_run::metrics`, dicocokkan dengan `swatcal`), perintah `swat.observed` (CSV debit atau TMA, rerata harian) dan `swat.metrics` (di latar; TMA lewat lengkung yang disesuaikan atau diberikan) (C.6) | rustgis-swatplus PR #14 |
| 26 November 2026 | A1.2 peta dan grafik: `swat.map` (lapisan baru berisi angka run per objek, simbologi bergradasi) dan `swat.chart` (hidrograf SVG dan deret CSV, dengan pengamatan dan statistiknya); `swat.metrics` dipecah menjadi `read_series` dan `judge` yang dipakai bersama (C.6) | rustgis-swatplus PR #15 |
| 18 Desember 2026 | A1.3: skill `swat-run-results` dan `swat-diagnose`; `swat.check` melaporkan baris *print.prt* yang terbaca sebagai objek lain (ditemukan pada Osu_1hru); salah ketik di `swat-model` dan `swat-edit` (C.7) | rustgis-swatplus PR #16 |
| 25 Desember 2026 | A1.1 tahap ketiga: aplikasi web membuka proyek dari ZIP folder TxtInOut dan menjalankannya dengan modul `swat_wasm.wasm` 1.2.0 di Web Worker (kemajuan, Batal, pencatatan di `swat.runs`, unduhan tabel); `swat.open` membaca ZIP juga di desktop; skrip `fetch-swat-wasm.sh` dan workflow GitHub Pages untuk fork; diuji di Chrome tanpa layar dengan Ames_sub1 (C.8) | rustgis-swatplus PR #17 |
