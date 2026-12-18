# Apex Velocity: Coastal & Touge — Premium Edition
Balapan mobil 3D arcade-sim browser HP landscape, visual jauh lebih mewah.
- Menu premium: logo gradien, panel kaca, kartu mobil dengan bar SPD/DRIFT/GRIP, thumbnail lintasan, tuning Mesin/Grip/Boost + 7 warna
- 3 kelas mobil (Street GT / Touge RX / Apex Hyper), 3 lintasan: Pesisir Emas (golden hour, laut, mercusuar, palem), Touge Mega Mendung (pegunungan, pinus), Pelabuhan Malam (hujan, neon, skyline kota, lampu jalan)
- Mobil detail: spoiler + endplate, kaca refleksi, LED taillight, diffuser, knalpot quad + api boost, velg berputar, plat APEX, underglow malam
- Jalan detail: rumble strip, garis tepi, marka lajur, guardrail, cone, billboard APEX, refleksi basah malam, kabut jarak, garis start kotak-kotak
- Efek kecepatan: FOV zoom saat boost, speed lines, vignette, shake tabrakan, asap drift, percikan tabrakan, semburan hujan, confetti finish, awan/bintang/bulan parallax
- Audio kaya: mesin 2 osilator, angin kecepatan, decit drift, whoosh boost/near-miss, thud tabrakan, musik bass+arpeggio synth
- Mode tetap: Quick Race, Career (poin tersimpan), Time Trial, Drift Challenge vs 5 AI; drift→Boost, slipstream, near-miss +250
- HUD takometer + redline, bar Apex Boost, minimap, posisi/lap/waktu/skor, pause + menu
- Loop: menu → countdown → balapan 2 lap → finish/skor → balapan lagi/menu (reset bersih)
Main: buka index.html / apex-velocity.html. APK: apex-velocity.apk (ikon artwork mobil APEX).
Screenshot: screenshots/menu-premium.png, pesisir-emas.png, pelabuhan-malam.png

## Audit Detail (mata pemain)
- Menu 2 kolom muat di HP landscape tanpa scroll: preview mobil hidup (warna ikut berubah), badge ✓ PILIH, thumbnail lintasan bergambar (sun/palem/laut, touge, kota hujan), label tuning Rendah/Standar/Tinggi, poin karier + skor/lap terbaik, tombol GAS selalu terlihat
- HUD: bar+label Apex Boost tidak lagi tertutup tombol GAS, takometer label tiap 50, minimap tetap tampil di HP, tombol PAUSE berlabel, waktu lap ini + lap terbaik, peringatan tikungan ◀◀/▶▶
- Feedback: countdown besar + petunjuk tahan GAS, combo x1–x5 near-miss dengan popup skor, peringatan keluar jalur, boost kosong diberi tahu, tombol BOOST berdenyut saat penuh, nama rival (Bima/Sari/Raka/Dewi/Fajar) di atas mobil AI
- Gameplay: drift bisa di mana saja (tikungan = boost lebih cepat), dorongan tikungan lebih lembut + auto-center, bekas ban saat drift, kamera miring di tikungan, skor tidak lagi hilang karena pembulatan frame
- Suara: bunyi perpindahan gigi, sorak penonton saat finish, pilihan suara tersimpan
- Finish: bintang ⭐, rekor skor baru, target Top 3 Career, tombol Ulang dari Awal di pause/finish
- Screenshot baru: menu-hp.png, touge.png

## Detailing Sirkuit, Mobil & Sinematik (18 Des 2026)
- 3 sirkuit beda nyata bentuknya: Pesisir Emas lurus panjang + S-curve landai (palem, payung pantai, warung pantai, perahu layar, mercusuar, papan selancar, camar, pasir); Touge Mega Mendung hairpin tajam naik-turun curam (pinus, tebing, gerbang Mega Mendung, lentera batu, papan chevron, kabut); Pelabuhan Malam datar tikungan 90° + chicane (kontainer warna-warni, derek, kapal kargo, gudang, tong, neon, hujan). Minimap tiap sirkuit beda bentuk.
- Awan diganti motif mega mendung khas Cirebon: lengkung berlapis bertumpuk + ujung melingkar, warna menyesuaikan sirkuit.
- 3 mobil beda nyata: Street GT (lip spoiler, lampu bulat, knalpot 2 besar, velg palang-5 silver, suspensi empuk body-roll besar), Touge RX (GT-wing tinggi, livery TOUGE, knalpot 4, velg palang-7 bronze, mudflap), Apex Hyper (active wing + fin, karbon + garis cyan, knalpot 3 tengah, velg aero-disc, suspensi keras ceper).
- Intro sinematik 3 babak + outro finish, letterbox, bisa di-skip (tap/Enter/tombol Lewati). Outro = replay finish 3 kamera (kejar/samping/depan) + sorak penonton (suara + siluet melambai) + confetti.
- Garasi 3D: mobil berputar pseudo-3D (belakang-samping-depan), geser untuk memutar, tombol Putar/Zoom, panggung + neon + rak ban.
- Cuaca berubah saat balapan: cerah→mendung→gerimis→hujan/badai petir/kabut bergantian per sirkuit, grip & rem terpengaruh, ikon cuaca di HUD.
- Jejak ban permanen di aspal (drift/rem keras/keluar jalur/AI di hairpin, bertahan antar-lap) + kerusakan visual mobil (goresan, penyok, lampu retak, asap, top-speed turun) dengan indikator 🔧 %.
- Pit stop: tombol 🔧 PIT / tombol B di pit zone dekat start saat pelan → 3,5 dtk, kerusakan 0%, boost penuh, ban baru (grip naik).
- Rival AI agresif: blocking jalur pemain, dive ke apex tikungan, rubber-banding, senggolan bernama.
- Audit tambahan: gantry start berlampu, split-time tengah lap, lampu rem AI, sorot lampu depan malam/hujan, menu HP diperbaiki (grid + tombol GAS terlihat).
- Uji: sintaks JS OK; loop headless intro→menu→race→outro→end→reset lolos; screenshot tiap sirkuit/mobil/intro/outro/garasi/cuaca/kerusakan dicek visual; APK terverifikasi tanda tangan v2/v3.

## Leaderboard, Foto Mode & Semua Upgrade Detail (18 Des 2026)
- Tombol ikon besar + label jelas di menu, HUD, pause, finish, dan foto mode; tombol setir berlabel KIRI/KANAN, PIT STOP ditulis penuh. Menu ditata ulang: GAS BALAPAN + Leaderboard/Foto/Pengaturan/Bantuan/Trofi/Suara di atas, tidak menimpa panel garasi/lintasan.
- Leaderboard lokal Top 10 (localStorage): nama pemain bisa diganti, skor finish masuk otomatis, peringkat + Top 5 tampil di layar finish, panel penuh dari menu/pause/finish, tombol reset. Skor terbaik lama dimigrasikan.
- Foto Mode: bekukan balapan dari HUD/menu/finish; sudut Belakang/Samping/Depan; filter Normal/Golden/Neon/Mono; zoom + geser pan; frame/watermark APEX PHOTO; SIMPAN FOTO mengunduh PNG di browser dan di APK menyimpan ke galeri Pictures/Apex Velocity (Android 10+ MediaStore).
- Pengaturan & aksesibilitas tersimpan: kualitas grafis Auto/Tinggi/Ringan (auto menyesuaikan FPS), volume musik/efek, sensitivitas setir, ukuran tombol, getar HP, guncangan kamera, kontrol kidal, kontras tinggi, tampilkan FPS.
- Bantuan/tutorial bernomor + kontrol keyboard; 12 trofi/achievement; level & total karier; tantangan harian (sirkuit/mode/target berganti tiap hari, bonus +1.000 sekali sehari).
- Kustomisasi mobil tersimpan: livery Polos/Garis Balap/Kotak-Kotak/Api, velg, spoiler, neon underglow, plat nomor sendiri — tampil di garasi, balapan, dan foto samping.
- Kesulitan Mudah/Normal/Sulit dan jumlah lap 1/2/3.
- Item di jalan: koin +150, pickup boost, pickup perbaikan, tumpahan oli licin.
- Klasemen langsung dengan gap waktu, delta lap vs lap terbaik, split delta, ghost lap terbaik di minimap.
- Ban aus memengaruhi grip/top speed (indikator HUD/pause/finish); pit stop mengganti ban + perbaiki kerusakan + isi boost, durasinya mengikuti tingkat kerusakan/keausan.
- Launch Boost bila GAS ditekan tepat di akhir countdown; start terlalu awal kehilangannya. Meter Drift Chain x1–x9.
- Statistik balapan: top speed, near-miss, waktu drift, koin, tabrakan, ban aus. Finish: podium 1-2-3, grid statistik, trofi baru, hasil tantangan harian, peringkat leaderboard, tombol Bagikan Hasil (share/copy).
- Pause lebih kaya: skor/lap/posisi/drift/near-miss/koin/kerusakan/ban aus.
- Ambience hidup: burung + sorot mercusuar + perahu bergerak (pesisir), daun jatuh (touge), jendela kota berkedip (pelabuhan); papan marker pengereman sebelum tikungan kuat.
- Detail mobil: helm pembalap, wiper saat hujan, cakram rem membara saat rem keras. AI kadang salah/spin dengan pesan.
- Replay finish: kamera Auto/Kejar/Samping/Depan + Slow-Mo. Getaran untuk launch, pickup, oli, tabrakan, near-miss (bisa dimatikan).
- Batas jujur: leaderboard online, multiplayer, dan mobil berlisensi tidak dibuat — tidak ada server/backend; leaderboard lokal di perangkat.
- Screenshot upgrade: screenshots/upgrade-leaderboard.png, upgrade-photo.png, upgrade-menu-buttons.png, upgrade-settings.png, upgrade-help.png, upgrade-trofi.png, upgrade-kustomisasi.png, upgrade-kesulitan-lap.png, upgrade-hud.png, upgrade-podium.png, upgrade-pause.png, upgrade-pelabuhan-detail.png, upgrade-touge-ambience.png, upgrade-replay.png, upgrade-loop.png.

## Pemilihan Karakter Pembalap (baru)
- 6 pembalap lucu & hidup: Raka (pria muda), Sari (wanita muda), Bima (pria dewasa), Tini (wanita dewasa), Fajar (remaja pria), Dewi (wanita muda) — rambut, kulit, outfit, dan helm khas masing-masing.
- Menu → tombol **Pembalap**: grid karakter, tap untuk preview besar + gelembung kalimat, tekan **PILIH** untuk selebrasi confetti + suara sesuai gender/umur (TTS bahasa Indonesia, pitch/rate per karakter).
- Outfit sesuai karakter + helm balap sesuai warna outfit, dan **bisa diubah-ubah**: warna outfit, warna helm, gaya outfit (Garis Apex/Mega Mendung/Api/Polos), gaya helm (Stripe/Mega Mendung/Bintang/Polos), reset.
- **Upload gambar/foto untuk outfit**: foto jadi motif di torso outfit, hanya lokal di perangkat (diperkecil & disimpan di localStorage, tidak diunggah ke server), bisa dihapus.
- Karakter terpilih tampil di garasi 3D (di samping mobil + papan nama), di podium finish (selebrasi), dan namanya di baris karier + tombol menu. Pilihan & kustomisasi tersimpan.

## Perbaikan Karakter, Outfit & Garasi (18 Des 2026)
- Rambut perempuan digambar ulang: Sari rambut panjang di sisi badan + jepit bunga, Tini sanggul besar + tusuk konde emas, Dewi kuncir ungu di sisi kanan — dagu/leher bersih, tidak lagi terbaca seperti jenggot. Bulu mata, bibir rose, pipi merona, anting emas; Bima tetap berjenggot (mulut terlihat), Raka rambut spiky, Fajar topi + freckles.
- Panel Outfit & Helm: preview karakter di kiri sekarang sticky — tetap terlihat saat scroll ke kontrol outfit/helm di HP landscape 844×390, dan berubah langsung saat warna/gaya outfit & helm diganti.
- Garasi 3D: mobil digeser ke kanan, pembalap terpilih tampil besar di depan di samping mobil dengan papan nama di atas kepala, tidak tertutup mobil dan tidak menimpa tombol Putar/Zoom.
- Uji: screenshot karakter/outfit/garasi 844×390 dicek visual (termasuk close-up 6 karakter); loop intro→menu→countdown→balapan→pause→lanjut→finish alami 1 lap→skor/podium→balapan lagi (reset bersih)→pause→kembali ke menu lolos tanpa page error; APK dibangun ulang, tanda tangan v2/v3 terverifikasi, assets/index.html di APK sama persis dengan index.html terbaru, ikon APK tidak berubah.
- Publish kit (belum dipublish): folder `publish/` berisi DESKRIPSI-ITCH.md, cover-630x500.jpg, dan draf caption TikTok/YouTube/Instagram dengan link placeholder.
