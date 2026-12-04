---
name: code-typing-lyric-video
description: Membuat lyric video vertikal 720x1280 di mana lirik "diketik" sebagai kode di jendela editor gelap (gaya VS Code), kata demi kata sesuai timestamp, dengan kamera 3D, partikel, dan hentakan di beat. Pakai saat user mengirim lagu (mp3/wav) plus lirik atau LRC dan meminta video lirik bergaya kode (TypeScript, Java, Rust, Python, dll).
---

# Code-typing lyric video

Output: MP4 vertikal 720x1280, 30 fps. Jendela editor kode (gaya VS Code gelap) tempat lirik/narasi "diketik" sebagai kode, kata demi kata tepat saat dinyanyikan. Kamera 3D bergerak (zoom sampai 5x, miring yaw/pitch/roll), teks neon per kata, partikel, flare, dan hentakan di tiap beat. Terminal di akhir menjalankan programnya, hasilnya muncul pas hentakan terakhir.

Dibuat dari satu halaman HTML yang punya fungsi `renderFrame(f)`. Playwright memotret tiap frame, ffmpeg meng-encode, lalu audio ditempel.

## Input yang dibutuhkan
1. Audio (mp3/wav) dan durasinya (`ffprobe`).
2. Lirik/teks beserta TIMESTAMP per baris, lebih baik per kata. Format `m:ss.s` atau LRC `[00:06.20]`. Kalau user hanya punya LRC per baris, kerjakan dulu dengan perkiraan lalu tawarkan LRC per kata (satu kata/frasa per baris LRC) untuk hasil yang presisi. LRC per kata dari user sudah cukup: tidak perlu ASR atau analisis audio untuk lirik.
## GATE WAJIB - TANYA BAHASA DULU (V2.1 - PALING PENTING, JANGAN DILANGGAR)

ATURAN KERAS: AI DILARANG MULAI KERJA APAPUN SEBELUM USER JAWAB BAHASA.

Langkah 1 - Jika user TIDAK menyebut bahasa di pesan pertamanya, AI WAJIB BERHENTI dan HANYA bertanya ini, JANGAN bikin HTML, JANGAN analisis audio, JANGAN render, JANGAN nebak:

> "Mau pake bahasa apa bro buat video ini?
> 1. TypeScript
> 2. Python
> 3. Rust
> 4. Java
> 5. Go
> 6. C#
> 7. PHP
> 8. Ruby
> 9. Swift
> 10. Lua
> 
> Pilih angka / namanya aja, gua langsung gas."

Langkah 2 - Tunggu jawaban user. Kalau user jawab "terserah / bebas / sama aja", TANYA LAGI SEKALI: "Oke gua pake TypeScript ya? Jawab OK dulu bro biar gua gas." JANGAN langsung gas.

Langkah 3 - Setelah user jawab OK / pilih bahasa, BARU boleh lanjut ke analisis audio + bikin data `P`.

DILARANG KERAS:
- DILARANG pake default TypeScript tanpa konfirmasi user.
- DILARANG nebak dari proyek sebelumnya ("kemarin pake Python, sekarang pasti Python juga").
- DILARANG nebak dari judul lagu / bahasa lagu.
- DILARANG nanya bahasa sambil langsung ngerjain (misal "Gua pake TS ya, sambil gua render..."). Nanya = BERHENTI TOTAL.
- DILARANG nanya bahasa di akhir pesan yang panjang. Pertanyaannya harus jadi SATU-SATUNYA isi pesan pertama.

Kenapa ini penting: Aturan per bahasa di TAMBAHAN B itu beda total (Python dilarang `;`, Rust wajib `!`, PHP wajib `$`). Kalau salah bahasa dari awal, seluruh video harus render ulang.
4. Judul/nama file (mis. `kumilikMu.ts`), warna dominan (opsional).
5. Bahasa teks UI (komentar, output terminal) mengikuti bahasa lagu atau bahasa user. Jangan campur.

## Sebelum mulai (BARU)
- Cek `nproc` dulu. Jumlah CPU berbeda tiap sesi (pernah 2, pernah 1). Pembagian render mengikuti `nproc`.
- Cek `ps -eo pid,etime,args | grep -E "shots|render|ffmpeg|playwright"` dan `ls` folder kerja. Folder kerja bisa dipakai bersama proses atau sesi lain. Kalau sudah ada job render berjalan, jangan jalankan job kedua dengan nama file yang sama, jangan hapus `progress.txt`/`*.tmp.mp4` yang bukan milikmu, dan jangan `kill` proses yang tidak kamu mulai. Pakai folder dan prefix unik (mis. `/home/claude/<lagu>_run1/`). Tunggu job lain selesai kalau CPU hanya 1, lalu pakai hasilnya hanya kalau memang dari HTML yang sama.
- Kalau ada hasil render lama di folder: pastikan itu dari versi HTML yang sekarang sebelum dipakai ulang.

## Kalau timestamp belum ada (PENTING)
Jangan menebak dari energi audio saja. Itu yang membuat lirik meleset di percobaan pertama. Urutan terbaik:
1. Minta user mengirim transkrip bertimestamp (waktu mulai tiap baris, plus kata yang nadanya ditahan, plus baris yang diulang atau tidak tertulis).
2. Kalau ada ASR (`whisper`, `faster_whisper`, `vosk`) pakai itu. Cek dulu `python3 -c "import whisper"`. Network Bash sering mati, jadi jangan berharap bisa `pip install`.
3. Kalau terpaksa menebak, lakukan analisis ini, lalu BILANG ke user bahwa timing itu perkiraan dan minta verifikasi:
   - Ubah ke wav mono 16 kHz, hitung spektrogram, simpan PNG per 17 detik, lalu LIHAT gambarnya. Vokal tampak sebagai harmonik melengkung. Instrumen tampak sebagai garis datar.
   - Frasa dipisahkan jeda energi. Jeda instrumental panjang dan lonjakan drum menandai bagian lagu (verse/build/drop).
   - Lirik yang lambat dan ditahan itu normal. Jangan menyebar teks rata di seluruh durasi.
4. Pasang semua angka timing di satu daftar data supaya mudah dikoreksi tanpa menyentuh kode engine.

## Analisis audio untuk beat (BARU, selalu dilakukan, bahkan kalau lirik sudah bertimestamp)
Lakukan satu skrip numpy/scipy (ada di sandbox): wav mono 22 kHz, STFT 2048 hop 256, `flux = sum(max(0, diff(log1p(10*|S|))))`, kurangi rata-rata bergerak, lalu:
- BPM: autokorelasi flux, skor tiap BPM 70–160 (langkah 0.5) sebagai jumlah `ac[lag*k]` untuk k=1,2,4. Contoh nyata: "One Thing" menghasilkan 127 BPM.
- Offset grid: cari offset 0..period yang memaksimalkan jumlah flux di titik `o + k*period`.
- Downbeat: pilih fase k%4 yang cocok dengan puncak flux terbesar (puncak kuat tiap 4 ketukan, mis. 55.09 dan 66.43 dengan k=116 dan 140).
- Drop dan chord akhir: `find_peaks` pada flux (tinggi di atas persentil 99.5, jarak 0.5 s) dan cocokkan dengan struktur lirik (awal chorus). Profil energi per 6 detik membantu menandai verse/chorus/outro.
- WAJIB cek hentakan terakhir: cari puncak flux di 6 detik terakhir audio dan pakai itu sebagai waktu hasil terminal. Jangan memakai angka tebakan (di proyek "One Thing" angkanya 196.4 hanya perkiraan dan tidak dicek).

## Model timing (inti sinkron)
Setiap baris kode = satu baris lirik. Tiap baris punya daftar chunk. Cara paling aman: tulis data sebagai `kata@detik` per baris, lalu engine yang membangun chunk dan waktu per huruf:

```js
L(8,"So@49.177 get@49.817 out@50.177 ... head@52.447")   // baris lirik, indent 8
R(4,44.35,[['kw','loop'],['pn',' {']])                    // baris struktur, diketik mulai 44.35
```
Bentuk lama (`C(cls,text,t,d,hold)`) tetap valid kalau ditulis tangan. Kelas: kw|fn|pr|id|pn|hl (+ str|num|cm bila perlu).

Aturan:
- Kata dinyanyikan = chunk dimulai di detik itu. Tanda baca/sintaks diketik sedikit SEBELUM kata berikutnya.
- KURSOR HARUS DI BELAKANG KATA. Ketik tiap kata CEPAT tepat di onset-nya. Setelah selesai, kursor diam (berkedip) di belakang kata, termasuk tanda kutip penutup, selama nada ditahan.
- Durasi ketik kata (DIPERBAIKI): `d = min(0.3, 0.07*jumlahHuruf, max(0.06, jarakKeKataBerikutnya - 0.2))`. Rumus lama tanpa suku ketiga membuat kata di lirik rapat (jarak < 0.35 s) menumpuk dengan sintaks penutup dan kata berikutnya terlambat.
- Penjadwalan sintaks (DIPERBAIKI):
  - Awalan baris (`me.sing([`) diketik 0.022 s per huruf, selesai 0.02 s sebelum onset kata pertama. Indent diketik sekaligus tepat sebelum awalan.
  - Pemisah (`, `) selesai 0.02 s sebelum onset kata berikutnya.
  - Penutup (`]);`) mulai di `onsetKataTerakhir + max(0.3, 0.8*tahan - 0.1)` dengan `tahan = awalItemBerikutnya - onsetKataTerakhir`, dipotong supaya selesai sebelum awalan item berikutnya, dan boleh dioverride per baris (`cs`) untuk nada panjang. Dengan ini kursor tetap menempel di belakang kata yang ditahan.
  - Setelah semua huruf dijadwalkan, lakukan dua lintasan global: (1) mundur, huruf bukan-kata dibatasi `<= huruf berikutnya - 12 ms`; (2) maju, semua huruf `>= huruf sebelumnya + 12 ms`. Ini menjaga urutan dan kata hanya bergeser puluhan ms di bagian padat.
- Timestamp bermasalah: kata ganda dengan waktu sama (mis. `it` dua kali di 184.573) dibuang satu. Jeda antar-kata di bawah 30 ms (mis. `So@173.585 get@173.604`) tetap dipakai, lintasan maju yang merapikan.
- Kata yang muncul < 0.3 s setelah kata terakhir baris sebelumnya (mis. `Woah` 0.16 s setelah `thing`) digabung ke baris yang sama sebagai kata terakhir yang ditahan, bukan baris baru. Baris sesudahnya (`woah` berikutnya) jadi baris sendiri dengan penutup lambat (`cs` besar).
- Struktur sintaks yang tidak dinyanyikan (`}`, `loop {`, komentar `// verse 2`) diketik di jeda instrumental dengan waktu `at` eksplisit. Antisipasi sebelum drop: ketik pembuka blok tepat sebelum lonjakan, kata pertama tepat setelahnya.
- Caret = baris dengan event terakhir. Caret berkedip hanya saat tidak mengetik (`t - evT > 0.16`, periode 0.45 s).
- Kata sorotan (`hl`) untuk kata kunci lirik (mis. `thing`, `kryptonite`, nama/Tuhan). Pill `hl` dibuat dengan `background` + `box-shadow`, JANGAN `padding` atau `border` (mengubah lebar dan merusak posisi kursor).
- Kata yang ditahan (jarak ke kata berikutnya >= 0.85 s) menyala putih dengan glow besar antara akhir ketik dan 0.15 s sebelum kata berikutnya.
- Terminal: ketik perintah run di ~1 detik terakhir, lalu keluaran sukses (`done — 0 errors`) tepat di hentakan/chord penutup (hasil analisis audio, bukan tebakan). Fade-out hanya 0.25–0.3 detik terakhir. Kalau kata terakhir dinyanyikan sangat dekat dengan akhir audio, padatkan `return`, `}`, dan perintah run (min. 12 ms per huruf) dan pastikan semua teks keluaran selesai diketik sebelum `DUR`.
- Beat: `BEATS=[[t,kekuatan,isDownbeat]]` dari grid hasil analisis; downbeat tiap 4 ketukan lebih kuat (x1.5 vs x0.8). Kekuatan dikali tabel bagian lagu `SEC=[[t,faktor],...]` (intro 0.4, verse 0.6–0.8, chorus 1.0–1.2, interlude 0.6). `pulseAt(t)=max(kekuatan*exp(-d/0.11))` selama 0.6 detik. Drop dan chord akhir kekuatan >2.

## Editor: scroll, bukan dunia panjang (BARU)
Jendela editor berukuran tetap (mis. 660x1020 di x=30,y=100, tinggi viewport kode 902). Isi kode bergeser di dalamnya, bukan jendela yang memanjang:
- `scrollY` menjaga baris caret sekitar 50% tinggi viewport. `scrollX = max(0, xCaret - 420)` untuk baris panjang (baris 80+ huruf lazim, mis. 9 kata dalam array). Keduanya dihaluskan dengan spring (w=6) di `TRAJ`.
- Gutter nomor baris hanya ikut `translateY`; teks ikut `translate(-sx,-sy)`. Gutter dan teks adalah dua kontainer `overflow:hidden` terpisah.
- Posisi caret di koordinat dunia: `WX+GW+PADL+col*CW-sx`, `WY+TOP+line*LH+LH/2-sy`.

## Kamera (zoom agresif, tidak statis)
Daftar shot `SH` dengan time `t`. Semua shot mengikuti caret (mode `fol`), kecuali shot terminal (`fix`) yang memakai titik dunia tetap. Lebar/wide dibuat dengan `s` kecil di mode `fol`, tidak perlu mode terpisah.
- Tiap shot punya `s` (zoom), `yaw,pit,roll` (derajat), anchor layar `ax,ay`. Target ditambah goyang halus: `yaw += 2.2*sin(0.9t)`, `pit += 1.1*sin(0.7t+1)`, `roll += 0.8*sin(0.6t)`.
- Shot dibangkitkan otomatis dari daftar baris lirik: satu shot per baris di `onsetPertama - 0.5` dengan siklus zoom 3.0/3.5/3.2/3.7, yaw ganti tanda tiap shot (±12–24°), `ay = 640 + (ganjil ? 190 : 90)` supaya ada kode di atas caret. Tambahan: kata ditahan > 1.3 s dapat shot s=4.8 di `onsetTerakhir + 0.12`; jeda > 3.2 s dapat shot wide (s=1.25, yaw ±22, roll ±5) di `akhirBaris + 0.9` dan push-in s=4.3 di `onsetBerikutnya - 1.1`; baris tepat di drop dapat shot lebar s=2.3, yaw 24, roll 6 lalu normal 1.3 s kemudian.
- Semua dihaluskan dengan spring kritis yang dihitung SEBELUM render (array `TRAJ`), 8 sub-step per frame: posisi dan scroll w=8/6, zoom w=6, sudut w=3.2, anchor w=5.
- STATE AWAL spring harus sama dengan shot pertama dan posisi caret awal (BARU). Kalau tidak, frame pertama menampilkan jendela kecil melayang dari posisi sembarang. Shot pembuka yang bagus: s=1.15, anchor di kiri atas (ax≈150, ay≈300) supaya header terlihat.
- Tilt: `#stage{perspective:1500px}`, `#tilt{translate rotateY rotateX rotateZ scale(k)}`, `#cam{translate scale(s)}` dengan `transform-origin:0 0`. Punch zoom `k=1+0.035*pulse` dipasang di `#tilt` (skala dari tengah layar), bukan di `#cam`, supaya caret tidak bergeser.
- Fungsi `proj(wx,wy,T,k)` mengubah koordinat dunia ke layar: `px=ax+s*(wx-cx)`, geser ke pusat (360,640), kali k, lalu rotZ, rotX, rotY (rumus matriks CSS: rotX `y'=y cos - z sin; z'=y sin + z cos`, rotY `x'=x cos + z sin; z'=-x sin + z cos`), lalu skala perspektif `1500/(1500-z)`. Pakai untuk posisi flare dan partikel.
- Depth-of-field per baris (blur dan opacity naik menurut jarak ke baris caret, hanya saat zoom > 2.4, blur maks 2.4 px), guncangan kecil dan chromatic aberration naik di beat. Motion blur dari kecepatan kamera sengaja dilewati kalau render lambat (mahal di screenshot).

## Warna dan efek
- Palet kata neon yang bergilir per chunk kata: `#ff5ea8 #ffd23f #3fe0e8 #8cff6b #c792ff #5eb0ff #ff6b6b #2ee6a6`. Keyword oranye `#ff8a3d`, tanda baca `#b9c2ff`, fungsi `#8ab4ff`, tipe `#3fe0e8`.
- Chunk baru muncul putih lalu mengendap ke warnanya dalam 0.6 detik. Kata ditahan menyala putih dengan glow besar. `hl` = pil gradasi `hsl` yang hue-nya bergeser tiap frame.
- Chromatic aberration (dua text-shadow merah/cyan ± `ab` px) HANYA dipasang saat pulse > 0.6. Glow warna kata hanya di chunk yang baru muncul atau sedang ditahan. JANGAN pasang text-shadow tiga lapis ke seluruh editor tiap frame (lihat bagian performa).
- Latar: 3 radial-gradient `hsla` yang hue-nya diinterpolasi per bagian lagu lewat tabel `HUES=[[t,h1,h2,h3],...]`, dengan interpolasi hue jalur terpendek (`d=((b-a+540)%360)-180`) supaya 330→15 tidak berputar lewat 180. Box-shadow jendela ikut hue dan berdenyut di beat (blur 30–60 px saja).
- Kata-kata lirik besar melayang di latar dengan parallax (digeser dari posisi kamera).
- Kanvas `#fx` (composite `lighter` di dalam kanvas; JANGAN tambah `mix-blend-mode` di CSS, tidak perlu dan menambah biaya): percikan per huruf (posisi dihitung dari `TRAJ` pada frame huruf diketik), cincin di downbeat kuat, ledakan 150 partikel di drop dan chord akhir, flash putih (0.42 di drop, 0.08 di downbeat, peluruhan pangkat 1.6), debu bokeh, flare radial dan streak horizontal di caret.
- Jendela: title bar, tab, breadcrumb, status bar kuning, nomor baris, panel terminal yang naik dari bawah saat akhir. Vignette dan overlay fade.
- Pakai hanya karakter ASCII dan tanda baca umum di editor dan terminal (`—` aman). Hindari simbol seperti ✔ yang bisa jatuh ke font cadangan dan merusak lebar.

## Ganti bahasa pemrograman
Engine tidak peduli bahasanya. Yang diganti hanya data berikut. Kelas token tetap: `kw` keyword, `fn` pemanggilan fungsi/metode, `pr` properti/tipe, `id` variabel, `pn` tanda baca, `hl` kata sorotan, `str`, `num`, `cm`.

| Bahasa | File | Cetakan baris | Blok | Run |
|---|---|---|---|---|
| TypeScript | `x.ts` | `kau.membuatku(sesuai, rencanaMu);` | `if (...) {` `}` | `bun run x.ts` |
| Python | `x.py` | `kau.membuatku(sesuai, rencana_mu)` | `if ...:` indentasi 4 spasi, tanpa `}` | `python x.py` |
| Rust | `x.rs` | `me.sing(["I've", "tried"]);` | `loop {` `}` | `cargo run --release` |
| Go | `x.go` | `kau.Membuatku(sesuai, rencanaMu)` | `if ... {` `}` | `go run x.go` |
| Java/Kotlin | `X.java` / `x.kt` | `kau.membuatku(sesuai, rencanaMu);` | `{` `}` | `java X` / `kotlinc` |
| C# | `X.cs` | `kau.Membuatku(sesuai, rencanaMu);` | `{` `}` | `dotnet run` |
| PHP | `x.php` | `$kau->membuatku($sesuai, $rencanaMu);` | `{` `}` | `php x.php` |
| Ruby | `x.rb` | `kau.membuatku(sesuai, rencana_mu)` | `... do` / `end` | `ruby x.rb` |
| Swift | `x.swift` | `kau.membuatku(sesuai, rencanaMu)` | `{` `}` | `swift x.swift` |
| Lua | `x.lua` | `kau:membuatku(sesuai, rencanaMu)` | `... then` / `end` | `lua x.lua` |

Yang perlu disesuaikan: (1) teks title bar, tab, breadcrumb, label bahasa di status bar, (2) perintah terminal dan keluarannya, (3) kata kunci struktur (`async function`, `if`, `while`, `loop`, `return`, atau `def`, `for`, `class`), (4) indentasi dan penutup blok (`}` atau `end` atau tidak ada). Dalam Python, hapus baris penutup `}`; jeda instrumental diisi baris kosong atau komentar `# ...`. Pertahankan prinsip "satu kata lirik = satu chunk (string literal)".

Pemetaan lirik ke kode: lirik bahasa Inggris tanpa makna aksi paling mudah sebagai satu pemanggilan per baris dengan kata-kata sebagai literal string (`me.sing(["I've", "tried"]);`), bait dalam blok fungsi/`main`, chorus dalam `loop {` (atau `while`), bagian ad-lib (woah) tetap di dalam loop. Untuk lagu berbahasa Indonesia/aksi: pemanggilan metode untuk kalimat aksi, `if` untuk "jika/kalau", `while`/`for` untuk "selama/karena", `return` untuk kesimpulan, lalu tutup dengan fungsi/blok dan menjalankan programnya. Perbaiki typo identifier yang tidak disengaja.

## Pengukuran posisi huruf (sumber bug kursor melenceng)
Gunakan satu font monospace untuk semua teks editor (`'DejaVu Sans Mono',monospace`, `font-variant-ligatures:none`). Lebar huruf `CW` diukur dari span `#meas` di DALAM `#win` (font sama persis): `CW = lebar('M'*100)/100`. Posisi caret = `col*CW`. Kalau `#meas` di luar `#win` atau font beda (terutama CJK/non-ASCII), kursor jatuh di tengah kata. Setelah menulis HTML, jalankan `measureCheck()`: render frame terakhir, nonaktifkan transform `#tilt`/`#cam`, bandingkan lebar tiap `.l` dengan `jumlahHuruf*CW`. Selisih harus < 1.5 px (hasil nyata: 0.28 px).

## Render
1. Siapkan folder kerja unik di scratchpad. Salin audio dan HTML. SNAPSHOT HTML yang dipakai render (`cp video.html video_render.html`) dan render dari salinan itu; HTML yang dikirim ke user harus salinan yang sama persis (pernah terkirim HTML yang lebih baru dari video). Tulis `shots.py` yang membuka halaman dengan Playwright (viewport 720x1280, scale 1), menunggu `window.READY===true`, memanggil `renderFrame(f)`, lalu screenshot JPEG q92.
2. Sebelum render penuh, potret 12–20 frame di momen paling padat (awal, kata ditahan, jeda wide, drop, tengah chorus, terminal, frame terakhir), tempel jadi contact sheet dengan PIL, lalu LIHAT. Periksa teks terpotong di tepi (terutama terminal), flash terlalu pucat, bagian bawah layar kosong, dan frame pertama (jendela jangan kecil/melayang). Sertakan 4–6 frame 0.3–1 dtk SETELAH onset kata dan crop area caret: kursor harus menempel di belakang kata yang ditahan. Ukur waktu per frame.
3. Performa (BARU): biaya hampir seluruhnya ada di `page.screenshot` (~0.45 s/frame), bukan di JS (~0.025 s). Hasil profil: text-shadow tiga lapis di seluruh teks ~0.15 s/frame, blur filter per baris ~0.08, box-shadow besar ~0.1, `mix-blend-mode` di kanvas tidak perlu. Setelah dipangkas ~0.25 s/frame; perkirakan `N*0.25` detik di 1 CPU (±25 menit untuk 3 menit lagu). Uji dengan `t2.py` (30 frame di bagian padat) sebelum memulai.
4. Render penuh di background: `nohup setsid python3 shots.py > render.log 2>&1 &`, tulis progres ke file unik, dan polling dengan `sleep` (jangan menunggu dalam satu panggilan panjang). Satu proses Playwright, dua bagian berurutan `[0,H)` dan `[H,N)`, `N=ceil(DUR*30)`, `H=N//2`; tiap bagian menyalurkan JPEG ke `ffmpeg -f image2pipe -c:v mjpeg -r 30 -i - -c:v libx264 -crf 18 -preset veryfast -pix_fmt yuv420p -r 30 -g 30 name.tmp.mp4`, lalu `rename` setelah exit 0, dan lewati bagian yang sudah ada saat dijalankan ulang. Kalau `nproc` >= 2, jalankan bagian paralel.
5. Gabung: `ffmpeg -f concat -safe 0 -i list.txt -c copy video.mp4`, lalu audio: `ffmpeg -i video.mp4 -i audio.mp3 -map 0:v -map 1:a -c:v copy -c:a aac -b:a 256k -shortest out.mp4`. Cek `ffprobe -count_frames` (720x1280, 30 fps, jumlah frame selisih <= 3 dari `N`, durasi sama dengan audio) dan potret 6–7 frame dari MP4 final untuk dilihat.
6. Kirim MP4 dan HTML sumbernya (supaya user bisa geser timing) dengan `present_files`.

## Yang harus disampaikan ke user di akhir
- Dari mana timing diturunkan (transkrip user, ASR, atau analisis audio). Kalau perkiraan, sebut bagian mana yang paling meragukan (termasuk waktu hentakan akhir kalau tidak terdeteksi).
- Cara mengoreksi: ubah angka di daftar `P` (`kata@detik`, `R(indent, waktu, token)`) dan render ulang.
- Efek yang sengaja dilewati demi kecepatan (mis. motion blur).
- Kalau ada proses lain di folder kerja, sebutkan bahwa kamu tidak menyentuhnya.

## Jebakan yang sudah pernah terjadi
• Menebak timing dari energi audio saja: lirik jadi terlalu cepat atau terlambat. Minta transkrip.
• Lirik di kode selesai jauh sebelum audio selesai: bagian lagu yang tidak ada liriknya (build, interlude) harus tetap diisi gerakan kamera lebar, bukan ketikan.
• Kamera akhir terlalu dekat: teks terminal terpotong di kiri. Pusatkan di x≈275–300 dan zoom 1.5–2, dan pakai font terminal lebih kecil (19 px).
• Skala punch-zoom di #cam menggeser caret. Taruh di #tilt.
• pip install biasanya diblokir. Pakai paket yang ada (numpy, scipy, playwright, PIL, ffmpeg).
• Kursor di tengah kata: (1) kata diketik sepanjang durasi nada, atau (2) #meas memakai font beda dari teks sehingga CW salah. Perbaiki keduanya.
• Kata di lirik rapat menumpuk dengan penutup baris dan awalan baris berikutnya: pakai rumus d baru dan dua lintasan monoton.
• Baris panjang (80+ huruf) terpotong di tepi jendela: gunakan scroll horizontal berpegas.
• Shot pertama tampak aneh karena state spring awal tidak cocok dengan shot pembuka.
• Pill sorotan memakai padding: lebar berubah dan kursor melenceng. Pakai background + box-shadow.
• Text-shadow berlapis di seluruh editor dan blur per baris membuat render 2x lebih lambat.
• Menjalankan job render kedua di folder yang sama dengan job lain: file progress.txt/p1.mp4 bertabrakan dan CPU terbagi. Cek ps dan pakai folder unik.
• Mengirim HTML yang sudah diedit setelah render dimulai: video dan sumber tidak cocok. Snapshot HTML sebelum render.
• Waktu hasil terminal dipasang dari tebakan tanpa mengecek chord akhir.
• Jumlah frame hasil gabungan bisa 1–3 lebih sedikit dari N (dua bagian pipe). Selisih <= 3 frame aman karena -shortest memotong mengikuti audio.

TAMBAHAN V2.0 - JANGAN HAPUS BAGIAN DI ATAS, INI PELENGKAP =

TAMBAHAN A: Pemetaan Lirik -> Kode Harus Jadi Logika, Bukan Print

Aturan ini MENAMBAH, bukan mengganti, aturan pemetaan lama di atas.

DILARANG: 3 baris berturut-turut yang semuanya me.sing([...]) / print(...) / console.log(...).
Setiap 2 baris lirik, WAJIB diselingi 1 baris struktur asli: if, for, while, return, const, // komentar, } / end.

Pemetaan makna:
AKSI -> function call: kau.membuatku(sesuai, rencanaMu);
KONDISI ("jika/kalau/if") -> if (kau.pergi) { aku.menunggu(); }
PENGULANGAN / RINDU ("selama/selalu/while") -> while (rindu) { aku.mengingatmu(); } / for (let i=0; i<rindu; i++)
PERTANYAAN -> const jawaban = await kau.jawab("kenapa?");
NAMA / TEMPAT / TUHAN -> const Tuhan = "tempatku pulang"; / let pulang = "rumah";
PERASAAN -> let hati = "hancur"; hati = "sembuh";
KESIMPULAN -> return "sembuh";

Contoh yang SALAH (jangan dipakai):
Ts code
me.sing(["I've", "tried"]);
me.sing(["to", "forget"]);
me.sing(["you"]);

Contoh Yang benar
const memory = ["I've", "tried"];
if (memory.includes("you")) {
  while (hati.masihIngat) {
    aku.mencoba("forget", you);
  }
}
return "sembuh";

TAMBAHAN B: Aturan Per Bahasa - Cara Ngetik Harus Beda Tiap Bahasa

Engine WAJIB ganti 5 hal ini sesuai bahasa yang dipilih user. Jangan samaratakan.

B1. TypeScript / JavaScript
Penutup: WAJIB ; di akhir tiap statement. Kalau lupa, muncul squiggle merah, lalu diperbaiki.
String: " " / ' ' / ` ` ` untuk template literal.
Function: const sing = async () => { atau function sing() {
Komentar: //
Auto-close: ( -> (), { -> {}, [ -> [], " -> ""
IntelliSense khas: con -> const, console.log, constructor. . -> .map, .filter, .includes

B2. Python
Penutup: DILARANG ; dan DILARANG }. Kalau muncul, itu error.
Indentasi: WAJIB 4 spasi. Enter setelah : auto-indent +4.
String: " " / ' ', f-string f"...".
Function: def sing():
Komentar: # (bukan //)
Auto-close: ( -> (), [ -> [], " -> "". JANGAN auto-close { jadi {}.
IntelliSense khas: pri -> print(), . -> .append, .split. for -> snippet for i in range():

B3. Rust
Penutup: WAJIB ; dan WAJIB ! untuk macro. println!("...");
String: WAJIB " " double quote. ' ' itu char.
Function: fn sing() {, let mut hati = ...;
Komentar: //
Auto-close: Paling agresif. fn + spasi -> fn name() {}
IntelliSense khas: let -> let mut, println! -> auto ! + (), . -> .iter(), .collect(), .unwrap()

B4. Java / Kotlin
Penutup: WAJIB ; + WAJIB public class X { di awal file.
String: WAJIB " ".
Function: public void sing() {
Komentar: //
Auto-close: ( -> (), { -> {}, " -> ""
IntelliSense khas: Sys -> System.out.println(), pub -> public

B5. Go
Penutup: TANPA ;. Variable pakai :=.
Function: func sing() {
Komentar: //
IntelliSense khas: fmt. -> fmt.Println(), fun -> func

B6. C#
Penutup: WAJIB ;. Header using System;
Function: void Sing() {
String: " "
IntelliSense khas: Con -> Console.WriteLine("...");

B7. PHP
Penutup: WAJIB ;, WAJIB $ di depan variable $kau, WAJIB ->, file mulai <?php
Function: function sing() {
IntelliSense khas: $ -> daftar variable, -> -> method list

B8. Ruby
Penutup: TANPA ;, TANPA {}. Tutup pakai end.
Function: def sing + Enter -> auto muncul end
Komentar: #
IntelliSense khas: puts, def ... end

B9. Swift
Penutup: TANPA ;. let / var, print("...")
Function: func sing() {
IntelliSense khas: pri -> print()

B10. Lua
Penutup: TANPA ;. Method pakai :, tutup pakai end, print("...")
Function: function sing() ... end
IntelliSense khas: pri -> print()

TAMBAHAN C: Human Typing + IntelliSense (Biar Gak Kayak Printer)

C1. Auto-close Bracket (WAJIB)
Saat ketik ( / [ / { / " / ' / ` ` `, pasangan penutupnya muncul OTOMATIS 0ms, kursor di tengah. Contoh: ketik ( -> layar jadi () kursor di tengah. Ini dihitung sebagai 1 event, bukan 2 huruf yang diketik manual.
Aturan auto-close mengikuti bahasa di TAMBAHAN B (mis. Python jangan auto-close {).

C2. Auto-indent (WAJIB)
Setelah Enter di dalam { / : / do / then, baris baru indent otomatis +2 / +4 sesuai bahasa. Setelah ketik } / end, indent kembali.

C3. Typo + Backspace (WAJIB, 1 dari 12 kata)
1 dari 12 kata, sengaja salah ketik 1 huruf, diam 80ms, lalu backspace, lalu ketik huruf yang benar. Jangan terlalu sering, jangan di kata sorotan hl.

C4. IntelliSense Popup - Rekomendasi Code (WAJIB, INI CIRI KHAS VS CODE)
Sisipkan 1 popup tiap 3-4 baris. Jangan di tiap kata (terlalu ramai).

Cara kerja di engine:
User ngetik 3 huruf pertama, contoh: ketik con
STOP ngetik 0.35 detik (kayak lagi mikir)
Muncul POPUP di bawah kursor (kotak gelap):
> const  - keyword
  console - object
  continue - keyword

Baris pertama highlight biru (yang kepilih).
Tekan Enter / Tab -> kata lengkapnya keisi otomatis, popup hilang.
Lanjut ngetik.

Trigger WAJIB:
Ketik . (titik) -> WAJIB popup method sesuai bahasa. Contoh TS: .map, .filter. Python: .append, .split. Rust: .unwrap(), .clone(). Java: .length(), .println()
Ketik ( -> Muncul parameter hint kecil di atas kursor: sing(arg1: string, arg2: string) selama 0.5 detik.
Ketik import / from / use / require -> Popup nama file: ./songs, ./memory
Ketik " di dalam [] -> Popup string yang pernah dipakai sebelumnya.
Ketik 3 huruf awal keyword -> Popup keyword + snippet (contoh: for -> for loop, if -> if statement).

Visual popup (WAJIB):
Background #1e1e1e, border #3a3a3a, font 18px monospace, lebar max 320px.
Icon kecil di kiri: ƒ buat function (ungu), ◈ buat keyword (biru), "" buat string (oranye), ▣ buat snippet (hijau).
Popup muncul di bawah kursor, geser ke atas kalau mau mentok tepi bawah jendela.
Durasi popup: 0.4 - 0.7 detik, lalu auto-pilih dengan Enter.
Popup TIDAK boleh mengubah posisi kursor atau lebar baris. Popup adalah layer absolute, bukan bagian dari teks.

C5. Komentar Nyelip + Error Merah (WAJIB)
Komentar nyelip: Di jeda instrumental, ketik // verse 2 - ini bagian paling sakit (atau # untuk Python/Ruby) atau // TODO: move on.
Error merah: 1x per video, ketik baris tanpa ; (untuk bahasa yang wajib ;), muncul squiggle merah di bawahnya 1 detik, lalu ketik ; dan error hilang. Untuk Python, errornya indentasi salah, lalu diperbaiki.

TAMBAHAN D: VS Code Chrome - Biar Keliatan Asli (MELENGKAPI Bagian Warna dan Efek)

Jendela editor WAJIB punya (tambahan dari yang sudah ada):
Sidebar kiri (lebar 48px): icon Explorer, Search, Git (ada badge angka 3), Extensions, Run.
Minimap kanan: miniatur kode blur yang ikut scroll, dengan highlight baris caret.
Tab atas: kumilikMu.ts + dot putih (unsaved) yang hilang jadi x setelah baris selesai. Tab kedua package.json / README.md yang tidak aktif (abu-abu).
Breadcrumb: src > songs > kumilikMu.ts > chorus
Status bar bawah: main* | TypeScript | Ln 24, Col 18 | UTF-8 | Prettier - label bahasa mengikuti bahasa yang dipilih di TAMBAHAN B.
Hover tooltip: Saat kamera zoom ke kata hl, muncul tooltip kecil string: "thing" di atas kata.
Terminal: Bukan cuma di akhir. Di awal video, terminal sudah ada di bawah dengan > bun run kumilikMu.ts (atau perintah run sesuai bahasa di TAMBAHAN B) yang berkedip, lalu output muncul di akhir.
Dot unsaved: Selama mengetik, tab ada dot putih. Setelah baris selesai + 0.5 detik, dot hilang (auto-save).