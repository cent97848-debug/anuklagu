# Rencana: Simpan dan Buka Project (.mvx)

Status: rencana, belum ada kode yang diubah.
Disusun 2026-12-08. Direvisi 2026-12-09 setelah dicocokkan dengan kode repo `anuklagu` (hanya dibaca, belum dibangun atau dijalankan).

Tanda di dokumen ini: **[kode]** = sudah dicek di kode. **[usulan]** = belum diputuskan, boleh diubah. **[cek]** = belum diverifikasi, dicek di awal tahap terkait.

## Keputusan

| Hal | Pilihan |
|---|---|
| Format | `.mvx` = paket ZIP |
| Audio | Ikut dibungkus di dalam file |
| Lokasi | `Melvox V2 Library/Projects/`, folder pustaka yang sudah dipakai app (diputuskan 2026-12-09). Memakai ulang `BrowserState.root` di `BrowserPanel.kt`, jadi tanpa SAF dan tanpa izin baru [kode] |
| Cara kerja | Satu tahap per putaran, lanjut sesudah dikonfirmasi |
| JSON | Pembaca dan penulis ditulis sendiri, Kotlin murni tanpa dependensi, mengikuti gaya repo [usulan] |
| Sumber kebenaran mixer dan efek | View (Mixer, Effect, EQ), bukan salinan di `MainActivity` [usulan, lihat P0b] |

## Hasil pencocokan dengan kode

**Sudah cocok**
- Kolom clip audio di rencana sama dengan potret mesin `nativeSnapshot`: `id, track, sample, start, len, offset, gain, muted, pitch, ref (Auto), stretch` [kode].
- `nativeRestore` bisa dipakai untuk Buka. Ia menjaga nomor clip, menolak seluruh potret kalau ada satu baris tidak sah, dan mensyaratkan nomor clip naik urut serta sample sudah ada [kode].
- Pada clip yang di-stretch, `len` sudah berisi panjang akhir [kode].
- `EditSnap`, `PatSnap`, `NoteSnap` di `UndoHistory.kt` sudah memuat clip Pattern dan note. Model P1 memakai bentuk itu [kode].
- Batas kartu: 30 VocalSynth (slot mesin 0 dan 16..44), 8 Sampler (slot 1..15) [kode].
- Loop di aplikasi hanya satu kotak centang. Rentang loop dihitung ulang mesin, jadi tidak disimpan [kode].

**Perlu ditambahkan (dasar revisi ini)**
1. Tidak ada pemetaan nomor sample ke file. Mesin menyimpan path di dalam tapi tidak membukanya lewat JNI, dan layar hanya menyimpan judul sample.
2. Mixer dan efek tidak bisa dibaca dari mesin. Keadaannya ada di view privat, dan `MainActivity` punya salinan kedua.
3. Track Pattern punya nomor "Pattern N" dan warna di tabel statis global.
4. Clip Pattern punya nilai khusus (`inst` -1, note `v` -2) dan nomor clip khusus yang hanya ada di layar.
5. Urutan knob Sampler berbeda antara penyimpanan dan kartu.
6. Sample bisa ditolak mesin saat Buka (memori), padahal sesi lama sudah diganti.
7. Track kosong harus dibuat satu per satu lewat `nativeAddTrack`.
8. Batas jumlah track, clip audio, dan clip Pattern perlu dicek saat Buka.

## Isi file

```
lagu-baru.mvx
├── project.json
└── samples/
    ├── 0-vokal.wav
    └── 1-kick.mp3
```

Audio dibungkus sebagai file asli (WAV atau MP3), bukan hasil decode. Hasil render Auto dan stretch adalah cache, tidak ikut.

`project.json` memuat:

- `version`: nomor versi format, mulai dari 1
- `meta`: nama project, `createdAt`, `savedAt`, versi aplikasi
- `sampleRate`, `tempo`, `loop` (hanya on/off)
- `tracks`: jumlah baris termasuk track kosong. Tiap track: jenis (`audio` atau `pattern`), nomor Pattern (kalau jenis `pattern`), warna (hanya kalau diubah pengguna)
- `samples`: nomor di file, nama file di `samples/`, SHA-256, judul asli
- `clips`: id, track, sample, start, len, offset, gain, mute, pitch, Auto (tempo acuan), stretch
- `patterns`: clip Pattern (urutan, track, start, len, offset, mute, `inst`) beserta note (key, beat, len, vel, slide, `v`)
- `mixer`: volume, pan, mute, solo, arm, send per track; volume dan pan master; lama reverb
- `effects`: per track, urutan kartu efek beserta jenis, on/off, dan isi knob; EQ (on/off dan 5 band); compressor
- `plugins`: seluruh isi panel Plugin (lihat di bawah)

Catatan isi:
- Nama track dihitung dari nomor ("Track N", "Pattern N"), tidak ada nama kustom, jadi nama track tidak disimpan [kode].
- Nilai mixer dan efek disimpan dalam satuan yang dipakai view (mis. pan -50..50), supaya persis sama saat dibuka [usulan].
- Tempo, loop, nama project, dan semua angka lain disimpan apa adanya. Posisi playhead, zoom, gulir, dan track terpilih tidak disimpan [usulan].
- Nomor clip Pattern (mulai `1 shl 50`) tidak disimpan. Yang disimpan hanya urutan clip, nomor baru dibuat saat Buka [kode].
- Nilai khusus tidak boleh dijepit atau diubah: `inst` = -1 (yatim, kartunya dihapus) dan note `v` = -2 (ikut `inst` clip) [kode].
- Satuan: start, len, offset clip dalam frame. `beat` dan `len` note dalam beat (Float) [kode].

## Satu audio disimpan sekali

- Audio dikenali dari **isinya** (hash SHA-256), bukan dari nama atau lokasi file. Duplicate kartu membuat salinan file baru di HP, jadi nama file tidak bisa dipakai sebagai patokan. Mesin sendiri mengenali sample dari path, jadi di sisi mesin salinan tetap dianggap sample berbeda [kode].
- Berlaku untuk semuanya sekaligus: clip audio, kartu Sampler, dan kartu VocalSynth. Contoh: satu vokal dipakai 10 kartu hasil duplikat dan 3 clip, di `.mvx` tetap satu file.
- Setiap clip dan kartu hanya mencatat nomor sample di `samples`. Knob, titik start, dan pengaturan lain tetap milik masing-masing kartu.
- Nama asli tiap kartu tetap disimpan, walau file audionya berbagi.
- Dua file yang namanya sama tapi isinya beda tetap disimpan terpisah.
- Hash disimpan di `samples` dan dicek saat Buka. Beda hash berarti file rusak, Buka ditolak.
- Saat dibuka, tiap kartu mendapat salinannya sendiri di HP seperti perilaku sekarang, supaya menghapus satu kartu tidak merusak kartu lain.
- Nomor sample di mesin bisa berlubang karena sample turunan (Auto dan stretch) ikut memakai nomor [kode]. Daftar sample dibuat berbasis nomor, bukan urutan.
- Saat Simpan, sample yang file aslinya sudah hilang membatalkan penyimpanan dengan pesan yang menyebut nama sample [usulan].

## Isi panel Sample

Pengaturannya menempel di tiap clip, jadi dua clip dari audio yang sama boleh beda.

| Kontrol | Disimpan | Tahap |
|---|---|---|
| Pitch | ya | P3/P4 |
| Volume | ya | P3/P4 |
| Auto (ikut BPM) | ya | P3/P4 |
| BPM acuan clip | ya | P3/P4 |
| Stretch waktu | ya | P3/P4 |
| Fade In, Fade Out, Rev | belum, kontrolnya belum tersambung ke mesin | menyusul saat sudah berfungsi, dengan `version` dinaikkan |

## Isi panel Plugin

Untuk tiap kartu:

| Data | VocalSynth (maks. 30) | Sampler (maks. 8) |
|---|---|---|
| Urutan kartu | ya | ya |
| Tombol power (on/off) | ya | ya |
| Slot instrumen di mesin | ya (0 dan 16..44) | ya (1..15) |
| Nomor kartu ("VocalSynth 3") | ya | tidak ada |
| Sample dan nama aslinya | ya | ya |
| Knob | Speed, Volume | Pitch, Attack, Release, Sustain |
| Titik start di spectrogram | ya (dalam detik) | tidak ada |

Aturan:
- Knob Sampler disimpan dengan **nama**, bukan nomor urut. Urutan di penyimpanan (`samplerKnobs`: pitch, release, sustain, attack) berbeda dari urutan di kartu (pitch, attack, release, sustain) [kode].
- Kartu kosong (belum ada sample) tetap disimpan.
- Slot instrumen wajib sama sesudah dibuka, karena clip Pattern dan note menunjuk ke nomor slot itu. Slot Sampler sekarang diberikan malas (yang kosong pertama), jadi saat Buka slot harus diisi langsung dari file, bukan dibiarkan dihitung ulang [kode].
- Status power disimpan per slot (di playlist tercatat sebagai himpunan instrumen yang dimatikan) [kode].
- Zoom spectrogram tidak disimpan.

## Tidak disimpan

Riwayat undo, cache render (Auto, stretch, nada VocalSynth), tema, pengaturan aplikasi, posisi playhead, zoom, gulir, track terpilih, clipboard.

## Tahapan

### P0. Persiapan: akses ke data (tidak mengubah perilaku aplikasi)

Tahap ini membuka akses yang belum ada. Tanpa ini P3 dan P5 tidak bisa jalan.

- **P0a. Daftar sample di mesin.** Fungsi JNI baru yang mengembalikan nomor sample, path, dan panjang (frame), berbasis nomor karena nomor bisa berlubang.
  - **Selesai 2026-12-09.** `SampleStore::list` di `engine-core`, `engine::samples_text` dan `nativeSamples` di `engine-jni`, deklarasi di `NativeEngine.kt`.
  - Format: baris kepala `ok=1;n=<jumlah>;rate=<laju>`, lalu satu baris per sample, kolom dipisah tab: nomor, frame, jenis (`f` file, `s` clip sintetis mode uji yang tidak bisa disimpan), path (garis miring terbalik, tab, dan baris baru diamankan).
  - Tes: 1 tes baru di `engine-core`, 4 tes baru di `engine-jni`; seluruh 109 tes `engine-jni` lulus. Sisi Kotlin (deklarasi `external`) belum dikompilasi di sini; build GitHub yang membuktikan.
- **P0b. Ekspor dan impor state di view.**
  - **Ditulis 2026-12-09.** Kelas data dan pemeriksa di `MixState.kt` (Kotlin murni): `MixerState`, `EffectState`, `EqState`, dibungkus `MixSnapshot`; `MixCheck.check` menolak track di luar 0..255, nilai di luar rentang atau NaN, jenis efek tidak dikenal, lebih dari 4 Filter atau lebih dari 1 Reverb/Compressor/EQ per track, lebih dari satu Arm, dan band EQ yang bukan 5. `exportState`/`importState` di `MixerPanelView`, `EffectPanelView`, `EqPanelView`; `MainActivity.captureMixState()` dan `applyMixState()` (periksa dulu, tolak tanpa mengubah apa pun; urutan pasang EQ, efek, mixer).
  - Pemasangan lewat jalur callback yang sama dengan sentuhan (`onTrack`, `onMaster`, `onFilter`, `onSend`, `onDecay`, `onComp`, `onBand`, `onPower`), jadi tampilan dan suara ikut. Track yang tadinya punya efek atau EQ dan kini kosong dikirim ulang ke bawaan.
  - Salinan di `MainActivity`: `mixVol`, `mixPan`, `mixMute`, `mixSolo` sudah ikut lewat `onTrack` sejak N7c. Baru di P0b: `mixSend`, `reverbTenths`, `insKind`, `insCut`, `insRes` mengikuti `onSend`, `onDecay`, `onFilter` (slot 0). Salinan tidak dihapus karena panel uji lama masih memakainya; panel itu tetap bisa menimpa slot insert 0, itu sudah begitu sebelum P0b.
  - Tes: `tools/mixstate-test/MixStateTest.kt` lulus di komputer (kotlinc 2.0.21, 26 pemeriksaan, hanya `MixState.kt`). **Belum dikompilasi:** `exportState`/`importState` di tiga view dan perubahan `MainActivity` (tanpa Android SDK di sini); build GitHub yang membuktikan. **Belum dites di HP:** bahwa impor benar-benar mengubah suara dan tampilan, dan bahwa semua fitur lama tetap jalan. Belum ada yang memanggil `applyMixState`/`captureMixState`; itu baru di P3/P4.
  - `MixerPanelView` (vol, pan, on, solo, arm, master), `EffectPanelView` (rantai efek berurutan, lama reverb), `EqPanelView` (on dan 5 band per track).
  - Pemasangan lewat view, bukan `nativeSet*` langsung, supaya tampilan dan suara ikut berubah.
  - Salinan di `MainActivity` (`mixVol`, `mixPan`, `mixMute`, `mixSolo`, `mixSend`, `insKind`, `insCut`, `insRes`, `reverbTenths`) disinkronkan atau dihapus supaya hanya ada satu sumber kebenaran.
  - Kiriman reverb per track tersimpan di kartu Reverb, lama reverb berlaku global [kode].
- **P0c. Ekspor dan impor di playlist.** Tabel nomor Pattern dan warna track (statis global), daftar clip Pattern beserta note (memakai bentuk `PatSnap`), dan himpunan instrumen yang dimatikan.
  - **Ditulis 2026-12-09.** `PlaylistState.kt` (Kotlin murni): `PlaylistState` (`patternNos`, `patternCount`, `colors`, `patterns` sebagai `PatSnap`, `offInsts`) dan `PlaylistCheck.check`. Batas yang diperiksa: track 0..255, nomor Pattern unik dan pencacah tidak di bawahnya, maks. 2048 clip Pattern dengan id unik dan tidak di bawah `PATTERN_ID_BASE`, clip hanya di track Pattern, start/panjang dalam `MAX_VIEW_FRAMES`, inst -1..47, note nada 24..108, panjang minimal 1/32 beat, ujung note tidak lewat 496 beat, velocity 1..255, `v` -2 atau -1..47, maks. 200.000 note total [usulan], instrumen mati 0..47.
  - `PlaylistCanvasView.exportLayout()` dan `importLayout()`; `MainActivity.capturePlaylistState()` dan `applyPlaylistState()` (periksa dulu, tolak tanpa mengubah apa pun, lalu `patDirty` agar pattern dikirim ulang). Impor mengganti seluruh tabel Pattern, warna, instrumen mati, dan clip Pattern, lalu menyetel ulang `patNextId` ke id terbesar + 1 dan mengosongkan pilihan.
  - Yang sengaja tidak ditangani di sini (tugas P4): membuat track kosong lebih dulu, menutup piano roll, mereset riwayat undo, dan `lastOpen` di `MainActivity`. Impor mengandalkan track sudah ada.
  - Tes: `tools/playlist-test/PlaylistStateTest.kt` lulus di komputer (kotlinc 2.0.21, 32 pemeriksaan, hanya `PlaylistState.kt` + `UndoHistory.kt`). Konstanta batas disalin dari `PlaylistCanvasView`/`PianoRollGeometry` dan dicocokkan manual; belum ada tes yang menjaga kecocokannya. **Belum dikompilasi:** `exportLayout`/`importLayout` dan `MainActivity` (tanpa Android SDK di sini); build GitHub yang membuktikan. **Belum dites di HP**, dan belum ada yang memanggil fungsi barunya sampai P3/P4.
- **P0d. Ekspor dan impor kartu Plugin.** Kartu VocalSynth (`VocalCard`) dan Sampler (`samplerFiles`, `samplerSlot`, `samplerKnobs`), termasuk memasang slot tertentu.
  - **Ditulis 2026-12-09.** `PluginState.kt` (Kotlin murni): `CardState` (jenis, nomor, slot mesin, power, path, nama sample, titik start dalam detik, knob dengan NAMA), `PluginsState`, `PanelCard`, dan `PluginCheck.check`. Batas yang diperiksa: maks. 30 VocalSynth (slot 0 atau 16..44) dan 8 Sampler (slot 1..15), slot unik, nomor VocalSynth 1..30 unik, Sampler tanpa nomor dan tanpa titik start, nama knob tepat sama dan nilainya dalam rentang kartu, path tidak kosong dan tanpa NUL (maks. 4096), nama sample maks. 512. Urutan knob di kartu dicatat di `VOCAL_ORDER` dan `SAMPLER_ORDER` (harus sama dengan `VOCAL`/`SAMPLER` di `PluginPanelView`; dicocokkan manual).
  - `PluginPanelView.exportCards()`/`importCards()`; `MainActivity.capturePluginState()` dan `applyPluginState()`. Ekspor mengambil knob dari kartu di layar dan slot dari `vocalCards`/`samplerSlot`. Impor memeriksa dulu (tolak tanpa mengubah apa pun), membuang kartu lama, memasang kartu baru dengan slot persis dari potret dan nomor kartu 0, 1, 2, ... sesuai urutan, mengosongkan slot lama yang tidak dipakai lagi di mesin, lalu menyalakan `vsDirty` dan `samplerDirty` supaya sample dipasang lewat jalur biasa (mesin yang menolak tetap memunculkan peringatan di kartu).
  - Sengaja belum: memuat sample dari path (spectrogram kartu VocalSynth tetap kosong sampai P5), membersihkan file salinan lama di `filesDir/vsynth` dan `filesDir/sampler` (P4), dan status mati kartu (dipegang `offInsts` di playlist, P0c).
  - Tes: `tools/plugin-test/PluginStateTest.kt` lulus di komputer (kotlinc 2.0.21, 47 pemeriksaan, hanya `PluginState.kt`). **Belum dikompilasi:** perubahan di `PluginPanelView` dan `MainActivity` (tanpa Android SDK di sini); build GitHub yang membuktikan. **Belum dites di HP**, dan belum ada yang memanggil fungsi barunya sampai P3/P4. Tidak ada tes untuk pasangan `exportCards`/`importCards` maupun `capturePluginState`/`applyPluginState` (butuh Android).
- **Lulus jika:** tes di komputer untuk bagian Kotlin murni, dan di HP semua fitur lama tetap berjalan seperti sebelumnya.

### P1. Model data project
- Kelas data project dan tulis/baca `project.json`, Kotlin murni, pola tes seperti `tools/undo-test`.
- Model memakai bentuk `EditSnap`, `PatSnap`, `NoteSnap`, ditambah tabel track dan warna.
- Tolak versi yang tidak dikenal dan isi yang rusak.
- Tolak project yang melebihi batas mesin: 256 track, 4096 clip audio, 2048 clip Pattern, 30 kartu VocalSynth, 8 Sampler.
- **Lulus jika:** tes di komputer, hasil tulis lalu baca sama persis. Satu file contoh versi 1 disimpan di repo sebagai fixture migrasi.
  - **Ditulis 2026-12-09.** `MiniJson.kt`, `ProjectModel.kt` (`Project`, `ProjSample`, `ProjClip`, `ProjectCheck`), `ProjectJson.kt` (tulis/baca versi 1). Nomor sample di model adalah nomor di file; kartu Plugin menunjuk `samples/<file>`. Nomor clip Pattern dibuat ulang saat dibaca. Kunci tak dikenal diabaikan.
  - Batas tambahan [usulan]: 1023 sample, `project.json` maks. 32 juta karakter, tempo 40..240.
  - Slider volume master di layar utama dan master mixer menulis nilai yang sama (`nativeSetVolume`, lalu `syncMaster`), jadi cukup `mixer.masterVol`.
  - Untuk P3: warna dan nomor Pattern untuk track di luar jumlah baris harus disaring dulu, kalau tidak Simpan ditolak.
  - Tes: `tools/project-test/ProjectJsonTest.kt` lulus di komputer (kotlinc 2.0.21), fixture `tools/project-test/fixtures/project-v1.json`. Belum dibangun di Android; build GitHub yang membuktikan. Belum ada yang memanggilnya sampai P3/P4.

### P2. Paket .mvx
- Membungkus `project.json` + audio ke ZIP, dan membongkarnya.
- Audio dengan isi sama hanya dimasukkan sekali. Hash disimpan dan dicek saat membongkar.
- Tulis ke file sementara dulu, baru ganti file tujuan.
- Tolak nama file di dalam ZIP yang keluar dari folder tujuan.
- Batas keamanan: jumlah entri dan total ukuran hasil bongkar dibatasi [usulan angka: maks. 1024 entri, total tidak lebih dari ruang kosong dikurangi cadangan].
- Cek ruang kosong sebelum menyimpan dan sebelum membongkar.
- **Lulus jika:** tes di komputer, termasuk file rusak, hash tidak cocok, nama keluar folder, ZIP terlalu besar, penyimpanan gagal, dan audio kembar yang hanya masuk sekali.
  - **Ditulis 2026-12-09.** `MvxPackage.kt`: `save(draft, sources, target)` (hitung hash, gabung audio kembar, arahkan ulang clip dan kartu, file sementara lalu ganti) dan `open(mvx, dest)` (cek nama, jumlah entri, ukuran, hash; kalau ditolak `dest` dihapus).
  - Batas [usulan]: 1024 entri, cadangan ruang kosong 32 MB.
  - Untuk P3/P4: `draft.samples[].file` boleh nama sementara asal unik, `sha256` boleh kosong. Cek ruang untuk salinan per kartu masih tugas P4. Keduanya dijalankan di thread latar.
  - Tes: `tools/project-test/MvxPackageTest.kt` lulus di komputer (kotlinc 2.0.21), fixture `tools/project-test/fixtures/project-v1.mvx`. Belum dibangun di Android. Belum ada yang memanggilnya sampai P3/P4.

### P3. Simpan: susunan
- Kumpulkan tempo, track (termasuk kosong), daftar sample (dari P0a), clip audio, dan clip Pattern.
- Tombol Simpan sementara dengan isian nama.
- Aturan Simpan [usulan]:
  - Boleh saat lagu diputar (potret clip murah dan instan).
  - Ditolak saat ada proses memuat atau menambah sample, supaya tidak menyimpan susunan setengah jadi.
  - Render Auto, stretch, dan nada VocalSynth yang belum selesai tidak menghalangi karena itu cache.
  - Sample yang file aslinya hilang membatalkan penyimpanan.
- Lokasi: tambahkan `"Projects"` ke `LIB_FOLDERS` di `BrowserPanel.kt`, lalu simpan ke `BrowserState.root/Projects`. Pustaka itu sudah punya logika izin dan cadangan [kode]:
  - Kalau "Akses semua file" aktif (Android 11+) atau izin tulis ada (Android 8-10), root = `Melvox V2 Library` di penyimpanan utama.
  - Kalau tidak, root = `Melvox V2 Library` di folder khusus app (`getExternalFilesDir`, atau `filesDir` bila tidak ada). Tetap jalan tanpa izin.
- Karena root bisa berpindah saat izin baru diberikan, daftar project di P7 membaca root yang aktif sekarang. Project yang tersimpan di root lain tidak muncul sampai root itu aktif lagi [usulan: tampilkan catatan bila ada folder Projects di root lain].
- **Lulus jika:** di HP, file `.mvx` muncul di `Melvox V2 Library/Projects/` (lihat lewat file manager atau panel Browser).
  - **Ditulis 2026-12-09.** `ProjectCollect.kt` (Kotlin murni) menyusun draf; tombol "Simpan project" di panel pengaturan (di bawah "Muat clip"), isian nama, konfirmasi timpa, tulis di thread latar. `Projects` masuk `LIB_FOLDERS`, `.mvx` masuk `WANTED_RE`. Mixer, efek, dan kartu Plugin sudah ikut tersimpan (pemasangannya tetap P4..P6).
  - Aturan "clip audio di track Pattern ditolak" dari P1 dihapus: tidak ada di rencana dan belum dipastikan app mencegahnya.
  - Tes: `tools/project-test/ProjectCollectTest.kt` lulus di komputer. **Belum dikompilasi:** perubahan `MainActivity`, `BrowserPanel`, `PlaylistCanvasView`; build GitHub yang membuktikan. **Belum dites di HP.**

### P4. Buka: susunan

Urutan:

1. **Periksa dulu, belum mengubah apa pun:** ZIP sah, batas jumlah, `version`, `project.json`, hash semua sample, ruang kosong (bongkar ditambah salinan per kartu).
2. Bongkar ke folder sementara.
3. Hentikan pemutaran. Kosongkan kartu Plugin lama, reset layar (tabel Pattern dan warna track termasuk), mixer, efek, dan EQ.
4. `nativeNewSession` pada laju sampel HP.
5. Pasang tempo dan loop.
6. Tambah sample satu per satu di thread latar dengan progres. Catat pemetaan nomor lama ke nomor baru.
7. Tambah track: `nativeAddTrack` sampai jumlah baris sama (track kosong di ujung hanya terbentuk dengan cara ini). Pasang jenis dan nomor Pattern serta warna.
8. Pasang clip audio lewat `nativeRestore`, dengan nomor sample sudah dipetakan, nomor clip naik urut, dan start/len/offset dikonversi kalau laju sampel beda (offset dijepit di dalam sample).
9. Pasang kartu Plugin (P6), lalu clip Pattern dan note, karena note menunjuk slot instrumen [cek: apakah `nativeSetPatterns` butuh kartu terpasang lebih dulu].
10. Pasang mixer dan efek (P5), karena sesi baru mereset keduanya.
11. Reset undo dengan potret awal (`UndoHistory.reset`).
12. Hapus folder sementara, set nama project, tandai tidak ada perubahan.

Aturan kegagalan [usulan]:
- Sample ditolak mesin (memori penuh, ukuran terlalu besar): Buka lanjut, clip yang memakainya dilewati, lalu tampilkan daftar clip dan sample yang gagal.
- Kegagalan fatal sesudah sesi lama diganti: tampilkan sesi kosong dengan pesan jelas. File `.mvx` tidak pernah diubah oleh Buka.
- Karena sesi lama hilang begitu langkah 3 jalan, konfirmasi "ada perubahan belum disimpan" (P7) harus muncul sebelum langkah 3.

**Lulus jika:** di HP, susunan kembali sama sesudah aplikasi ditutup lalu dibuka.

**Ditulis 2026-12-09.** `ProjectRestore.kt` (Kotlin murni, konversi laju sampel) dan tombol "Buka project". Yang dipasang: tempo, loop, track, warna, sample, clip audio, clip Pattern dan note. **Mixer, efek, dan kartu Plugin belum** (P5, P6); kartu lama dikosongkan, dan menimpa file yang baru dibuka diberi peringatan. `nativeSetPatterns` di mesin tidak memeriksa kartu instrumen. Cek ruang untuk salinan per kartu menyusul di P6.

### P5. Mixer dan efek
- Simpan dan pasang volume, pan, mute, solo, arm, send, reverb (lama dan kiriman), memakai fungsi dari P0b.
- Simpan dan pasang rantai efek berurutan: filter (maks. 4), reverb, EQ (5 band), compressor.
- **Lulus jika:** di HP, tampilan dan suara sama seperti sebelum disimpan.

**Ditulis 2026-12-09 (bersama P6).** Buka memasang mixer dan efek lewat `applyMixState`. **Belum dites di HP.**

### P6. Panel Plugin
- **P6a. Sampler:** simpan dan pasang kartu, sample, 4 knob (dengan nama), power, slot.
- **P6b. VocalSynth:** simpan dan pasang kartu, sample, Speed, Volume, titik start, power, nomor, slot.
- Kartu lama dibersihkan dulu, lalu dipasang sesudah sesi baru, karena sesi baru mereset instrumen di mesin.
- Sample VocalSynth diproses ulang saat dibuka (Speed dirender ulang), jadi tampilkan progresnya.
- **Lulus jika:** di HP, kartu tampil sama dan note berbunyi sama seperti sebelum disimpan.

**Ditulis 2026-12-09.** Buka memasang kartu Plugin (`applyPluginState`), tiap kartu dengan salinan sample sendiri; spectrogram VocalSynth dihitung ulang berurutan. Sample yang hanya dipakai kartu tidak dimuat sebagai sample playlist. Peringatan timpa dari P4 dihapus. **Belum dites di HP.**

### P7. Tampilan project
- Menu Baru, Simpan, Simpan sebagai, Buka (daftar isi `Projects/` di root aktif, dengan nama, waktu simpan, ukuran).
- Nama project terlihat, peringatan kalau ada perubahan belum disimpan (sebelum Baru dan Buka).
- Konfirmasi sebelum menimpa file dengan nama sama.
- Opsional: buka `.mvx` langsung dari file manager atau Bagikan.
- **Lulus jika:** di HP, semua alur dicoba.

**Ditulis 2026-12-09.** Di panel pengaturan: nama project, tombol Baru, Buka, Simpan, Simpan sebagai. Peringatan perubahan belum disimpan sebelum Baru dan Buka (membandingkan isi sekarang dengan saat terakhir disimpan/dibuka). Daftar Buka menampilkan waktu dan ukuran. Baru dan Buka membersihkan salinan lama di `impor`, `vsynth`, `sampler`. Belum dikerjakan: buka `.mvx` dari file manager, catatan folder `Projects` di root lain. **Belum dites di HP.**

**Ditulis 2026-12-09 (p7b): buka otomatis project terakhir.** Aplikasi mengingat file `.mvx` yang terakhir disimpan atau dibuka, lalu membukanya saat masuk lagi. Perubahan yang belum disimpan tidak ikut. "Baru" menghapus ingatan itu. File hilang: tampil pesan. Kalau percobaan sebelumnya tidak selesai, tidak dicoba lagi. **Belum dikompilasi dan belum dites di HP.**

### P8. Autosave (opsional)
- Simpan cadangan otomatis, tawarkan pemulihan sesudah aplikasi tertutup mendadak.
- Dikerjakan hanya kalau diminta.

## Tes tambahan

- **Fixture versi 1:** satu `.mvx` contoh di repo, dibuka di setiap perubahan `version` supaya file lama tidak diam-diam rusak.
- **Bandingkan hasil:** kalau engine-core punya jalur render offline, render susunan sebelum simpan dan sesudah buka lalu bandingkan, untuk menangkap bug yang baru ketahuan di HP [cek: kemungkinan bisa memakai pelaksana segmen dan penulis WAV yang sudah ada].
- Di HP: tiap tahap diuji dengan project berisi clip audio, clip Pattern, track kosong, kartu kembar, dan efek di beberapa track.

## Risiko

| Risiko | Penanganan |
|---|---|
| File besar karena WAV panjang | Tampilkan progres, kerjakan di thread latar |
| Memori penuh saat menyimpan | Cek ruang kosong, file lama tetap utuh (tulis ke file sementara dulu) |
| Memori atau ruang penuh saat membuka | Cek ruang sebelum membongkar; sample ditolak mesin dilewati dan dilaporkan |
| Sample ditolak mesin di tengah Buka | Lihat aturan kegagalan P4 |
| File `.mvx` berukuran tidak wajar atau berbahaya | Batas entri dan total ukuran, tolak nama keluar folder, cek hash |
| Audio rusak di dalam ZIP | Hash dicek saat Buka |
| Laju sampel HP lain berbeda | Posisi clip (frame) dikonversi saat dibuka, offset dijepit |
| Fitur baru menambah data | Naikkan `version`, file lama tetap bisa dibuka, fixture versi 1 dites ulang |
| Tabel statis (nomor Pattern, warna) membawa sisa project lama | Direset penuh di langkah 3 P4 |
| Salinan file project lama menumpuk di folder app | [cek] apakah folder `impor` dan salinan kartu dibersihkan; kalau tidak, bersihkan saat Baru dan Buka |
| Dua sumber kebenaran mixer (view dan `MainActivity`) tidak sinkron | P0b: satu sumber saja |
| Root pustaka berpindah (izin diberikan atau dicabut) sehingga project lama tidak terlihat | Daftar project membaca root aktif; beri catatan bila ada `Projects` di root lain. Project di folder app ikut terhapus saat app di-uninstall, jadi sarankan salin ke penyimpanan utama |

## Belum diverifikasi (cek di awal tahap terkait)

- Apakah slider volume di layar utama (`nativeSetVolume`) dan master di mixer menulis ke nilai yang sama. Kalau beda, keduanya disimpan. (P0b)
- Cara track Pattern dibuat dan ditandai, untuk urutan langkah 7 di P4. (P0c)
- Apakah `nativeSetPatterns` mensyaratkan kartu instrumen sudah terpasang. (P4 langkah 9)
- Apakah file di folder `impor` dan salinan kartu dibersihkan saat project berganti. (P7)
- Apakah engine-core punya jalur render offline untuk tes bandingkan hasil. (tes tambahan)
