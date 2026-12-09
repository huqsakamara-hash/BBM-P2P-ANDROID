# FEDERASI BBM — Satu Relay, Banyak Aplikasi

**Status:** spek v1.1, 2026-12-09. Model yang dipakai: **relay HUQSAKAMARA menjadi
server untuk aplikasi BBM dev lain**. Bukan federasi antar-relay (tidak ada
protokol relay-ke-relay). Aplikasi lain cukup jadi **klien ketiga** di relay
yang sama — persis seperti BBM Android + BBM Java hari ini, dan BBM Windows
Phone nanti.

Relay: `http://103.89.2.86:3002` (WebSocket di `/bbm/ws`), TURN `103.89.2.86:3478`.
Alamat ini hanya untuk dokumen dev — **jangan pernah tampil di UI aplikasi**
(aturan tetap).

**Kedudukan:** relay HUQSAKAMARA adalah server utama dan patokan protokol —
3.569 akun terdaftar (9 Des 2026). Aplikasi yang ikut **tunduk pada aturan
relay ini, bukan sebaliknya**: protokol HUQSAKAMARA, segel HUQSAKAMARA,
gerbang HUQSAKAMARA.

**Misi:** semua aplikasi BBM dari dev yang sudah terdaftar resmi di relay
ini saling terhubung — satu jaringan, banyak aplikasi. User bebas memakai
BBM versi dev mana pun; PIN dari aplikasi mana pun dapat saling invite
dan chat dengan PIN dari aplikasi lain.

---

## 1. Prinsip keras (tidak bisa ditawar)

1. **Server bukan penampungan file/berkas.** Server hanya menyimpan:
   registry PIN (nama, status, kunci publik), presence, antrean undangan,
   dan **kotak surat amplop tersegel** (teks). Tidak ada endpoint upload
   file, tidak ada gudang media.
2. **Chat anti-delay = titip amplop tersegel.** Semua yang berbasis teks
   (chat 1:1, grup, lokasi, kartu kontak, status musik, indikator mengetik,
   SUKA) lewat kotak surat server. Amplop dihapus begitu penerima
   mengirim `terima` (= status D pengirim). Server tidak bisa membaca isi.
3. **File/berkas = P2P.** Foto, file, voice note, stiker, telepon/video
   call jalan lewat WebRTC DataChannel langsung antar HP (TURN relay
   HUQSAKAMARA kalau NAT susah). Berkas tidak pernah transit tersimpan di server,
   kecuali satu cadangan darurat yang sudah ada: foto ≤150 KB lewat
   jalur tersegel bila DataChannel macet >20 detik (fitur .n) — itu
   transit tersegel yang ikut terhapus saat diterima, bukan penyimpanan.
4. **SPLIT.** Kunci E2E hanya ada di HP. Server tidak pernah memegang
   kunci privat siapa pun, dan tidak boleh diusulkan desain yang
   menaruh kunci di server.
5. **Satu akun = satu HP, satu token aktif.** Login/pulih di HP lain
   mematikan token lama.
6. **Kapasitas server cukup untuk permulaan.** Bila pengguna klien lain
   tumbuh, upgrade (biaya, bukan redesign).

---

## 2. Identitas & registrasi (HTTP)

PIN = 8 karakter hex acak (contoh `B6EB8D39`). Token = rahasia pemilik,
dipakai untuk semua panggilan yang butuh auth. Satu frasa pemulihan
(seedHash, SHA-256 hex 64) hanya boleh terikat ke satu PIN.

| Endpoint | Body / query | Balasan |
|---|---|---|
| `POST /bbm/daftar` | `{nama, status?, kunci?, klien?, seedHash?, devTs?, devSig?, paket?, sidikJari?}` — `kunci` = base64 44 karakter kunci publik E2E; `klien` = penanda klien (lihat §8); penanda pihak ketiga wajib `devTs` + `devSig` (Kunci Dev, lihat §9); pendaftaran baru (kecuali Java) wajib `paket` + `sidikJari` yang cocok dengan identitas terdaftar | `{ok, pin, token, nama}` |
| `POST /bbm/profil` | `{pin, token, nama?, status?, kunci?, klien?}` | `{ok, pin, nama, status}` |
| `GET /bbm/profil?pin=` | tanpa auth (terbuka — ini yang bikin invite lintas aplikasi bisa jalan) | `{ok, pin, nama, status, kunci, klien}` atau 404 |
| `POST /bbm/masuk-seed` | `{seedHash}` | `{pin, token, ...}` (pulih akun) |
| `POST /bbm/ikat-seed` | `{pin, token, seedHash}` | `{ok, pin}` |
| `GET /bbm/versi` | — | `{vc, versi, md5, ukuran, catatan}` (slot pembaruan) |
| `GET /bbm/apk` | — | berkas APK rilis (GET saja) |
| `GET /bbm/turn?pin=&token=` | auth token | lihat §6 |

`kunci` hanya disimpan bila tepat 44 karakter base64. Foto profil **tidak**
pernah lewat server — full P2P antar-HP.

---

## 3. Sesi HMAC (tanda tangan announce)

1. `POST /bbm/sesi` dengan `{pin, token}` → `{secret (hex), expires, ttl: 86400}`.
   Secret berlaku 24 jam.
2. Announce: `sig = HMAC-SHA256(kunci = bytes dari secret hex, pesan = "<hash>.<ts>")`,
   `hash = SHA-256 hex (64) dari PIN`, `ts` = detik epoch. Toleransi jam ±5 menit.
3. Masuk ruang: pesan yang ditandatangani `"ruang.<pin>.<ts>"` (rumus sama).

Tanpa sesi yang valid, announce ditolak — hash PIN itu publik, jadi siapa pun
yang tahu PIN orang lain tidak bisa mengaku sebagai dia.

---

## 4. WebSocket — pintu masuk

`ws://103.89.2.86:3002/bbm/ws`. Frame JSON, **maks 16 KB**. Satu socket
per sesi; klaim ulang = last write wins (socket lama dimatikan server).

**Announce** — klien kirim:
```json
{"type":"announce","hash":"<sha256hex PIN>","ts":<detik>,"sig":"<hmac hex 64>","vc":<versionCode>,"paket":"<package aplikasi>","sidikJari":"<SHA-256 sertifikat penandatangan APK>","devSig":"<hmac Kunci Dev>"}
```
Klien pihak ketiga wajib mengirim `devSig` (§9). `paket` dan `sidikJari`
diperiksa bila dikirim; pendaftaran baru mewajibkannya (§2).
Server balas `{"type":"announceok","online":N}` lalu mengirim antrean
undangan + amplop kotak surat yang tertahan, lalu menyiarkan angka online.

**Presence & sapu** — sesi dicatat per hash + `lastSeen`. Sapuan tiap
10 detik mencabut sesi yang diam >45 detik. Socket yang terhubung
>30 detik tanpa announce yang berhasil dimatikan (sapu zombie, sejak
9 Des 2026); announce yang ditolak mematikan socket setelah ~300 ms.
Angka "Online" di header = jumlah sesi aktif.

**Reconnect (pelajaran banjir 8 Des 2026):** jangan announce tiap 1–2 detik
tanpa rem. 247 akun yang retry secepat itu menghasilkan 134 ribu announce
dalam 34 menit + 10.592 soket zombie dan relay melambat untuk semua orang.
Aturan klien: **backoff** saat announce gagal (tunggu makin lama tiap
gagal), dan **tutup socket lama sebelum membuka yang baru**. Server
juga menyapu socket yang 30 detik tidak announce (lihat Presence &
sapu di atas), sehingga socket zombie tidak menumpuk walau klien
retry tanpa rem.

---

## 5. Sinyal P2P (SDP/ICE + ChatWire)

```json
{"type":"signal","to":"<hash 64>","from":"<hash sendiri>","data":"<string JSON>"}
```
- `data` = string JSON (SDP offer/answer, kandidat ICE, atau frame ChatWire).
  Maks 16 KB per frame. Server **meneruskan apa adanya, tidak membaca isi**.
- Tanpa `from` = sealed sender (cara baru, disukai).
- Target offline → server balas `{"type":"dropped","to":...}` ke pengirim.
- `from` harus sama dengan hash socket pengirim (tidak bisa mengaku jadi orang lain).

---

## 6. Kotak surat — titip amplop tersegel (chat anti-delay)

**Kirim 1:1:**
```json
{"type":"kirim","to":"<hash>","from":"<hash sendiri>","id":"<id unik ≤64>","data":"<amplop, string ≤12000 karakter>"}
```
Server: simpan amplop → balas `{"type":"serverAck","id":...}` (status
terkirim) → teruskan ke penerima bila online sebagai
`{"type":"signal","to":...,"from":...,"data":...,"kid":"<id>"}`.

**Penerima** (setelah simpan lokal) balas `{"type":"terima","id":"<kid>"}` →
amplop dihapus dari server, pengirim dapat `{"type":"terkirim","id":...}`
(= status D). Bila penerima offline, amplop menanti di kotak sampai
announce berikutnya.

**Kirim grup:**
```json
{"type":"kirimGrup","grup":"<id grup 12-hex>","id":"...","data":"..."}
```
Server fan-out ke anggota yang tercatat di `anggota-grup.json`
(minus pengirim). `terkirim` baru dikirim setelah **semua** anggota
mengirim `terima`.

**Batasan kotak surat:** data ≤12.000 karakter, maks 500 amplop/PIN,
20.000 global, TTL 7 hari, dibersihkan berkala.

**Grup — masuk/keluar:**
- `{"type":"ruangMasuk","pin":"...","ts":...,"sig":"...","grup":"<12-hex>","nama":"..."}` → `{"type":"ruangOk","grup":...,"n":...,"anggota":[...]}`. Masuk grup = tercatat jadi anggota fan-out.
- `ruangPesan` dengan `info: "gabung" | "keluar" | "bubar"` = kabar
  keanggotaan. **Keluar permanen (`info:"keluar"`) membuat server
  menghapus PIN itu dari fan-out grup** (fix 2026-12-06) — jadi tidak
  ada lagi chat grup yang nyasar ke orang yang sudah keluar.
- Pesan teks grup biasa: maks 1.000 karakter per `ruangPesan` (teks grup
  lewat kotak surat sejak .m; `ruangPesan` dipakai untuk info/typing).
- Saluran suara (voice channel) dibatasi 10 orang per saluran.

---

## 7. Kripto E2E — wajib byte-kompatibel

Ini bagian yang **tidak boleh beda satu byte pun**, kalau tidak chat lintas
aplikasi tidak bisa dibaca lawan. Algoritma: **X25519 + HKDF-SHA256 +
AES-256-GCM** (tag 128-bit, nonce 12 byte acak). Kunci publik = base64
44 karakter dari 32 byte kunci X25519.

**Segel luar** (`segel`, per pesan):
- Kunci = HKDF(shared secret X25519, salt = `kunciEphemeralPublik || kunciPenerima`,
  info = `"bbm-segel-v1"`).
- Bytes = `kunciEphemeralPublik(32) || nonce(12) || ciphertext+tag`.

**Segel dalam** (`segelDari`, membuktikan pengirim):
- Shared secret statis-statik (kunci privat pengirim × kunci publik penerima).
- Kunci = HKDF(shared, salt = `kunciPengirim || kunciPenerima`, info = `"bbm-segel-dalam-v1"`).
- Plaintext = `kunciPengirim(32) || nonce(12) || ciphertext+tag`,
  lalu dibungkus segel luar.

**Isi (wire) teks** — di dalam segel: `{"t":"msg","id":"m<millis>","teks":"...","ts":<millis>}`.
Frame luar: `{"kind":"teks","payload":{"t":"segel","d":"<base64 segelDari>"}}`.

**Tanda terima:** `{"kind":"teksAck","id":...}` → D; `{"kind":"teksBaca","ids":[...]}` → R.
**Media:** potongan 6.000 byte mentah; `{"t":"media","id":"md<millis>","jenis":"vn"|"foto","dur":<detik>,...}`,
ack = `teksAck` dengan id transfer; foto profil `{"t":"fotoProfil","id":"fp<millis>",...}`;
minta foto `{"kind":"fotoMinta"}`. Batas terima Java: transfer >330.000 byte ditolak.

**Referensi implementasi:** `app/app/src/main/java/com/bbm/p2p/KunciE2E.kt`
(Android) dan `~/workspace/bbm-java/src/com/bbm/java/Kurva.java` +
`Segel.java` (Java, terbukti byte-kompatibel dua arah). Vektor uji RFC 7748
wajib lolos.

---

## 8. Gerbang versi & pendaftaran klien baru

`data/gerbang.json` berisi `{"minVc":124}` (saat ini). Aturan:
- Announce tanpa `vc`, atau `vc < minVc` → **ditolak** + socket dimatikan
  setelah ~300 ms, dengan pesan "Versi BBM kamu sudah tidak didukung."
- Pengecualian hanya untuk klien yang terdaftar di server (saat ini
  hanya `klien === 'java'`; `'wp'` direncanakan).

**Server saat ini hanya menyimpan penanda `klien` bila nilainya persis
`'java'`** (`server.js` baris 1456, 1472; gerbang baris 864). Jadi untuk
klien baru, langkahnya:

1. Dev sebelah memberi tahu **nama penanda klien**-nya (contoh: `bbm-<nama>`).
2. Operator relay menambah satu baris allowlist + pengecualian gerbang
   untuk penanda itu (patch kecil di `server.js`, deploy dari master
   lokal, verifikasi md5 lokal == live — prosedur deploy standar).
3. Alternatif tanpa patch server: aplikasi klien mengirim `vc` ≥ 124 di
   setiap announce (angka `vc` bebas, yang penting ≥ minVc).

Aplikasi klien juga wajib menampilkan pembaruan sendiri (slot `/bbm/apk`
milik BBM HUQSAKAMARA — **jangan** dipakai untuk aplikasi lain; tiap aplikasi
punya jalur update sendiri).

---

## 9. Kunci Dev — dev pihak ketiga wajib terdaftar

Tanpa kunci, aplikasi pihak ketiga tidak dapat memakai relay HUQSAKAMARA.
Kunci diterbitkan HUQSAKAMARA setelah Dev klien mengirim 9 item di §12.
**Satu kunci berlaku untuk SATU aplikasi (satu package) saja.** Dev yang
membuat tiga aplikasi BBM wajib memegang tiga kunci — satu per aplikasi.
Kunci aplikasi A tidak berlaku untuk aplikasi B, walau dev-nya sama.

**Penyimpanan.** `data/dev-keys.json` di relay:
`{"<klien>": {"kunci": "<64 karakter hex>", "nama": "<nama dev>", "paket": "<package aplikasi>", "sidikJari": "<SHA-256 sertifikat penandatangan APK>", "dibuat": <ms>, "aktif": true}}`.
`paket` dan `sidikJari` diambil dari APK yang dikirim di §12 item 9.
Perkakas operator (dijalankan di VPS, di direktori relay):
`node dev-key.js terbit <klien> [nama-dev]` (kunci dicetak sekali),
`node dev-key.js cabut <klien>`, `node dev-key.js aktifkan <klien>`,
`node dev-key.js daftar` (kunci tidak pernah dicetak di daftar).

**Pembuktian (kunci tidak pernah lewat jaringan).** Dev klien membuktikan
kepemilikan kunci dengan HMAC-SHA256, pola yang sama seperti tanda tangan
sesi (§3):
- Daftar: `devSig = HMAC-SHA256(kunciDev, "<klien>.<devTs>.<devNonce>")`,
  `devTs` = detik epoch, toleransi jam ±5 menit, `devNonce` = 16–32
  karakter hex acak yang dibuat baru di tiap percobaan. Dikirim di body
  `POST /bbm/daftar` sebagai `devTs` + `devNonce` + `devSig`.
- Announce: `devSig = HMAC-SHA256(kunciDev, "<hash>.<ts>")` dengan `ts`
  yang sama dengan announce. Dikirim di frame announce sebagai `devSig`.

**Kunci tertanam di APK, relay yang memverifikasi.** Kunci Dev ditanamkan
di dalam APK aplikasi klien; aplikasi membuktikan kepemilikan kunci di
tiap pendaftaran dan announce (di atas), dan relay memverifikasi bukti
tersebut terhadap kunci yang terdaftar untuk aplikasi itu. Aplikasi
juga mengirim package-nya di pendaftaran dan announce; bukti kunci yang
dipakai dari package yang berbeda dengan `paket` yang terdaftar
→ ditolak.

**Bukti sekali pakai.** Tiap bukti (devSig) hanya berlaku SATU kali —
tidak bisa dipakai ulang atau dipakai bersamaan. Server mencatat bukti
yang sudah lolos selama 10 menit; bukti yang sama datang lagi = ditolak.
Aplikasi klien WAJIB membuat bukti baru di tiap percobaan, termasuk
coba ulang sesudah gagal (coba ulang dengan bukti lama akan ditolak).
Nonce pada bukti daftar membuat dua pendaftaran sah di detik yang sama
tetap bisa lolos (nonce berbeda = bukti berbeda).

**Titik penegakan.**
- `POST /bbm/daftar`: penanda pihak ketiga tanpa bukti yang sah → 403,
  akun tidak dibuat.
- `POST /bbm/sesi`: akun pihak ketiga yang kuncinya dicabut/tidak dikenal
  → 403, sesi baru tidak diterbitkan.
- Announce: akun pihak ketiga tanpa bukti yang sah → ditolak + socket
  dimatikan (seperti penolakan gerbang versi).
- Paket tidak cocok: bukti kunci dipakai dari package yang berbeda dengan
  `paket` yang terdaftar untuk kunci tersebut → ditolak (daftar maupun
  announce).

**Pencabutan.** `node dev-key.js cabut <klien>` langsung mematikan
pendaftaran baru, sesi baru, dan announce semua akun dev tersebut.
Tidak perlu menghapus akun satu per satu.

**Pengecualian.** Klien resmi tidak butuh Kunci Dev: penanda kosong
(BBM Android) dan `'java'`. Klien pihak ketiga tetap wajib mengirim
`vc` ≥ minVc (§8) — Kunci Dev bukan pengganti gerbang versi.

**Batas yang diakui.** Penanda kosong tidak dapat dibedakan dari
BBM Android, sehingga sistem ini menutup pintu bagi dev yang menyatakan
diri sebagai klien pihak ketiga, bukan bagi peniru yang menyamar jadi
aplikasi resmi. Penutupan penuh terhadap peniru memerlukan bukti
klien resmi di aplikasi BBM sendiri (pekerjaan aplikasi, bukan server).
Ikatan kunci–APK bertumpu pada pemeriksaan APK saat penerbitan dan
catatan `paket` + `sidikJari`: package yang dikirim klien bersifat
pernyataan dari aplikasi itu sendiri. Pembuktian identitas APK yang
penuh secara kriptografis memerlukan aplikasi menandatangani bukti
dengan kunci penandatangan APK-nya — pengerasan lanjutan, bukan bagian
dari versi ini.

**Bukti uji (9 Des 2026, 10/10 lolos — sebelum pengetatan pendaftaran):** daftar klien asing tanpa bukti
→ 403; bukti salah → 403; bukti benar → 200; bukti yang sama dipakai
ulang → 403; detik sama + nonce baru → 200; daftar normal tanpa
penanda → 200; sesi akun uji → 200; announce + devSig → announceok;
announce tanpa devSig → ditolak; frame announce yang sama dikirim dua
kali → pertama lolos, kedua ditolak; sesudah kunci dicabut, sesi → 403
dan announce → ditolak. Akun + kunci uji sudah dihapus sesudah tes.
**Catatan:** sejak pengetatan pendaftaran (9 Des 2026), daftar tanpa
`paket` + `sidikJari` yang cocok → 403; butir "daftar normal tanpa
penanda → 200" di atas sudah tidak berlaku.

## 10. Media P2P & TURN

- WebRTC DataChannel antar HP; signaling lewat §5; media tidak lewat server.
- TURN: `GET /bbm/turn?pin=&token=` → `{username: "<expires>:<PIN>", password:
  HMAC-SHA1(secret TURN), ttl: 86400, expires, stun: "stun:stun.l.google.com:19302",
  urls: ["turn:103.89.2.86:3478", "turn:103.89.2.86:3478?transport=tcp"]}`.
  Kredensial per-sesi, tidak pernah statis.
- Foto Android→Java: maks 800 px, JPEG q75 turun sampai q35, **≤150 KB**;
  foto profil ≤48 KB. Voice note Java = AMR-NB; VN Android = .m4a/AAC —
  keduanya tidak bisa dicampur tanpa transcode, jadi tiap klien harus
  tahu format lawan (lihat `klien` di profil).
- Saluran suara (voice channel): mesh WebRTC, maks 10 orang per saluran.

---

## 11. Checklist uji interop (wajib lulus di HP nyata, bukan emulator saja)

1. Daftar di relay HUQSAKAMARA → dapat PIN + token.
2. `GET /bbm/profil?pin=` lintas aplikasi ketemu (nama + kunci tampil).
3. Sesi HMAC + announce → `announceok`.
4. Invite lintas aplikasi (PIN aplikasi klien → aplikasi BBM HUQSAKAMARA
   dan sebaliknya).
5. Teks 1:1 dua arah + tanda D lalu R.
6. Grup: buat, kirim, keluar permanen (pastikan tidak ada chat nyasar).
7. Foto P2P dua arah + voice note (format lawan benar).
8. Offline → online: amplop tertahan sampai, lalu terhapus dari server.
9. Announce gagal → backoff, bukan retry tiap detik.
10. Cek pembaruan aplikasi klien tidak menunjuk ke slot APK BBM HUQSAKAMARA.

---

## 12. Yang wajib dikirim Dev klien ke HUQSAKAMARA (sebelum go-live)

> Dev klien = pengembang aplikasi BBM lain yang memakai relay HUQSAKAMARA.
> Semua item di bawah ini wajib diterima HUQSAKAMARA sebelum go-live.
> Satu item belum ada = belum bisa go-live.

1. **Nama penanda klien** — string `klien` yang dikirim aplikasi klien
   saat daftar (contoh: `bbm-<nama>`). HUQSAKAMARA mendaftarkannya ke
   gerbang server (§8) dan menerbitkan Kunci Dev untuk penanda itu (§9);
   tanpa keduanya aplikasi klien ditolak.
2. **Bukti segel E2E cocok** — satu amplop tes tersegel dari PIN tes Dev
   klien yang dapat dibuka kode BBM, dan satu amplop tes balasan dari
   HUQSAKAMARA yang wajib dapat dibuka aplikasi klien. Dilampirkan:
   kunci publik Dev klien (base64 44 karakter) + konfirmasi info string
   `bbm-segel-v1` / `bbm-segel-dalam-v1` + AES-256-GCM. Segel yang berbeda
   membuat chat lintas aplikasi tidak dapat dibaca — item ini diperiksa pertama.
3. **Versi (`vc`) announce** — angka versionCode yang dikirim aplikasi
   klien saat announce, atau permohonan pengecualian gerbang seperti klien Java.
4. **Nama aplikasi + package** — identitas aplikasi klien, dan bukti bahwa
   jalur pembaruan aplikasi klien tidak menunjuk ke slot APK BBM HUQSAKAMARA.
5. **Format media** — voice note AMR atau .m4a/AAC, batas ukuran foto,
   dukungan grup dan saluran suara. Item ini menentukan fitur apa yang
   dapat berjalan lintas aplikasi.
6. **Perkiraan jumlah user** — angka kasar, untuk perencanaan kapasitas relay.
7. **Kontak Dev klien** — nama + cara menghubungi Dev klien apabila
   lintas-aplikasi bermasalah.
8. **Persetujuan atas aturan keras** (§1) — server bukan gudang file,
   reconnect memakai backoff, alamat relay tidak tampil di UI aplikasi klien,
   kunci tidak pernah dikirim ke server.
9. **APK yang sudah jadi + akun tes** — Dev klien wajib mengirim file APK
   BBM-nya yang sudah jadi saat ini sebagai bukti aplikasi sudah layak
   dan berjalan (bukan rencana atau demo). HUQSAKAMARA memeriksa APK
   tersebut sebelum Kunci Dev diterbitkan. Dilampirkan juga PIN tes yang
   sudah didaftarkan di relay HUQSAKAMARA, agar uji interop (§11) dapat
   dilakukan di HP nyata dua arah.

## 13. Yang TIDAK boleh

- Server menyimpan file/berkas apa pun (tidak ada endpoint upload).
- Kunci privat / seed / token keluar dari HP pemiliknya.
- Mengganti atau menghapus WebRTC untuk menyelesaikan masalah HP lama
  (alternatif warisan hanya tambahan, atas perintah user).
- Alamat relay tampil di UI aplikasi.
- Mengubah `server.js` langsung di VPS — selalu patch master lokal
  `~/workspace/bbm-clone/server/server.js` lalu deploy darinya
  (pelajaran 3 Des 2026: patch yang hanya hidup di VPS hilang saat
  deploy berikutnya).
