# Café Arc — Spesifikasi Reka Bentuk (Design #11 ★ SPESIAL)

Dokumen ini menerangkan reka bentuk **Café Arc** untuk app loyalti + order kafe: warna, fon, setiap skrin (termasuk **log masuk**), animasi, data dan cara ia dipasang dalam template.

- Pratonton dalam template: `index.html?tema=arc`
- Prototaip penuh (dengan log masuk, tab Ahli & admin demo): artifact "Konsep Café Arc"
- Ilham susun atur: menu di atas **arka hijau**, kategori di bibir arka, minuman di atas **karusel**, dan halaman butiran dengan **bulatan hijau** di belakang minuman.

> **Penting tentang jenama.** Gambar rujukan menggunakan logo, nama dan foto produk jenama kopi pihak ketiga. Template ini **tidak** menyalin logo, nama, foto atau aset jenama lain. Semua minuman dilukis sebagai SVG asal dengan huruf pertama nama kedai pada cawan, atau guna gambar yang dimuat naik sendiri oleh pemilik kedai.

---

## 1. Token reka bentuk

### Warna

| Token | Nilai | Guna |
|---|---|---|
| `--g` / brand | `#49A56F` | arka, butang utama, cip aktif, harga |
| `--g2` / brand-2 | `#5DB784` | gelang dalam arka (55% legap), gradien |
| `--g3` | `#3C915F` | teks pautan, ikon dalam kotak hijau muda |
| `--gl` | `#EAF5EE` | latar ikon pintasan, tab log masuk |
| `--ink` / brand-deep | `#1E2A24` | teks utama, bar troli |
| `--mut` / ink-2 | `#6E7A72` | teks kecil |
| `--car` (karamel) | `#C98A45` | aksen kecil (ikon troli, bar kemajuan) |
| surface | `#F3F6F2` | kad maklumat, latar pilihan kuantiti |
| bg | `#FFFFFF` | latar skrin |
| ralat | `#B4392F` teks · `#D0554A` sempadan · `#FDF0EE` latar | input tidak sah |
| status buka | `#2FA35F` · tutup `#C0392B` | titik status kedai |

### Fon
- **Outfit** (Google Fonts) — 800 untuk tajuk, 600–700 untuk butang/label, 400–500 untuk teks.
- Nombor point guna fon tajuk (bukan monospace) supaya nampak mesra.

### Bentuk & bayang
- Radius: butang & cip `999px` · kad `24–26px` · input `15–16px` · ikon kotak `13–16px` · sheet `32px 32px 0 0`.
- Bayang lembut berwarna gelap-hijau: `0 14px 28px -20px rgba(30,42,36,.5)`; butang hijau `0 14px 24px -12px rgba(60,145,95,.9)`.

### Gerakan (motion)
- Lengkung utama: `cubic-bezier(.22,1,.36,1)` (laju di awal, mendarat lembut), 0.6–0.7s.
- Lengkung "melantun" untuk ikon aktif: `cubic-bezier(.34,1.56,.64,1)`, 0.35s.
- Semua animasi dimatikan bila `prefers-reduced-motion: reduce`.

---

## 2. Struktur app

```
Log masuk ──► App (nav bawah)
               ├─ Utama   (Home: point, pintasan, promosi, maklumat kedai)
               ├─ Menu    (arka + karusel) ──► Butiran item (add-on) ──► Troli ──► Checkout
               ├─ Kod QR  (kod ahli, kad cap)
               ├─ Ganjaran
               └─ Profil / Ahli
Butang "Log masuk admin" di bawah halaman log masuk ──► admin.html (PIN)
```

Nav bawah: pil putih terapung, bayang lembut; tab aktif jadi pil hijau `#49A56F` dengan label putih.

---

## 3. Halaman Log Masuk (pengguna)

### 3.1 Susun atur (telefon 375 × 780)

| Lapisan | Kedudukan | Butiran |
|---|---|---|
| Arka hijau | atas, bulatan besar ±660px, gelang dalam `--g2` 50% | latar belakang separuh atas |
| Logo kedai | kiri atas (24px, 56px) | kotak putih 38px dengan huruf pertama + nama kedai putih |
| Lukisan minuman | tengah, top 78px, 160 × 192 | animasi terapung 4s (naik 8px, putar −2°) |
| Badan borang | left/right 24px, top ±278px | tajuk, penerangan, tab, borang |
| Butang admin | bawah tengah | "🔒 Log masuk admin · pemilik kedai" (garis luar, kecil) |

### 3.2 Kandungan

- **Tajuk:** "Selamat datang" (mod Log masuk) / "Jadi ahli" (mod Daftar). 28px, 800.
- **Penerangan:** "Log masuk dengan nombor telefon dan kata laluan." / "Daftar dengan nombor telefon dan kata laluan."
- **Tab bertukar:** `Log masuk | Daftar` — kotak `--gl`, penanda putih meluncur di belakang tab aktif (0.45s).

**Borang Log masuk**
1. Input telefon (ikon telefon) — placeholder `No. telefon, cth. 012-345 6789`, `type="tel"`, `autocomplete="username"`. Nombor diformat semasa menaip: `012-345 6789`.
2. Di bawah input: **Firebase ID** dipapar terus, cth. `0123456789@kafe.app` (kotak kod kecil hijau muda).
3. Input kata laluan (ikon mangga) + butang mata untuk tunjuk/sembunyi. `autocomplete="current-password"`.
4. Baris pautan: kiri **"Isi akaun demo"** (menaip nombor & kata laluan demo secara animasi), kanan **"Lupa kata laluan?"** (papar "Hubungi kedai (03-5555 0123) untuk reset.").
5. Mesej ralat (13px merah).
6. Butang **Log masuk** (hijau penuh, 54px).
7. Pautan **"Tengok-tengok dulu? Masuk sebagai tetamu"**.

**Borang Daftar**
1. Nama penuh · 2. No. telefon (+ Firebase ID) · 3. Kata laluan (+ meter kekuatan 3 bar) · 4. Ulang kata laluan
5. Butang **Daftar & masuk** · Nota: "Dengan mendaftar, anda terus jadi ahli dan dapat 50 point selamat datang."

### 3.3 Nombor telefon → emel Firebase

Firebase Auth (email/password) hanya terima emel, jadi nombor telefon ditukar jadi emel tetap:

```js
const toEmail = ph => {
  let d = String(ph).replace(/\D/g, "");        // buang selain digit
  if (d.startsWith("60")) d = "0" + d.slice(2);  // +60 12… → 012…
  if (!d.startsWith("0")) d = "0" + d;
  return d + "@kafe.app";                        // 0123456789@kafe.app
};
const validPhone = v => /^01\d{8,9}$/.test(v.replace(/\D/g, "").replace(/^60/, "0"));

// Firebase
signInWithEmailAndPassword(auth, toEmail(phone), password);
createUserWithEmailAndPassword(auth, toEmail(phone), password)
  .then(c => updateProfile(c.user, { displayName: name }));
```

Tukar domain `kafe.app` kepada domain kedai sendiri (tidak perlu wujud, hanya pengecam).

### 3.4 Pengesahan & mesej ralat

| Keadaan | Mesej | Sempadan merah pada |
|---|---|---|
| Nombor tidak sah | Nombor tidak sah, cth. 012-345 6789. | telefon |
| Kata laluan kosong | Masukkan kata laluan. | kata laluan |
| Nombor belum berdaftar (`auth/user-not-found`) | Nombor belum berdaftar. Tekan Daftar. | telefon |
| Kata laluan salah (`auth/wrong-password`, `invalid-credential`) | Kata laluan salah. | kata laluan |
| Nama kosong | Masukkan nama anda. | nama |
| Nombor sudah berdaftar (`auth/email-already-in-use`) | Nombor ini sudah berdaftar. Sila log masuk. | telefon |
| Kata laluan < 6 aksara | Kata laluan perlu sekurang-kurangnya 6 aksara. | kata laluan |
| Ulang kata laluan tidak sama | Kata laluan tidak sama. | ulang kata laluan |

Ralat hilang sebaik pengguna menaip semula dalam medan itu.

### 3.5 Animasi log masuk
- Tukar ke **Daftar**: arka naik 140px, lukisan minuman mengecil (scale .55) dan pudar, borang naik ke top 140px — 0.6s. Borang baru masuk dari kanan (30px → 0, 0.45s).
- **Berjaya**: lapisan putih 92% muncul, bulatan hijau 84px dengan tanda ✓ melantun (scale .4 → 1), teks "Selamat datang, {nama}!". Selepas 1s, halaman log masuk pudar dan app (tab Utama) muncul, nav bawah naik.
- Ralat: input bergoyang ringan (opsyenal) + sempadan merah.

### 3.6 Akaun demo
- Telefon `012-345 6789` → `0123456789@kafe.app`, kata laluan `kafe1234`.
- Admin demo: PIN `1234`.

### 3.7 Aksesibiliti
- Setiap input ada label/placeholder jelas dan `autocomplete` yang betul (pengurus kata laluan berfungsi).
- Butang mata ada `aria-label="Tunjuk kata laluan"`.
- Mesej ralat dalam kawasan `aria-live="polite"`.
- Saiz sasaran sentuh ≥ 44px.

---

## 4. Home (Utama)

Latar hijau melengkung di atas (±330px, hujung bawah membulat) dengan teks putih.

1. **Pengepala:** hari · nama kedai, "Hai, {nama}", butang palet (mod demo) dan logo.
2. **Panel point:** label "POINT ANDA", nombor besar (46px), cip tahap (👑 Gold), "KAD CAP 7/10" + 10 titik (putih = dapat). Di kanan: minuman popular terapung di atas bulatan putih 16%.
3. **Kad pintasan** (putih, bertindih tepi arka): **Kod QR · Order · Ganjaran · Kad cap** — ikon dalam kotak hijau muda 48px.
4. **Promosi:** tajuk + "Lihat ganjaran", karusel banner bergerak sendiri dengan bar kemajuan (guna promosi yang diurus admin).
5. **Maklumat kedai** (kad `surface`):
   - Status **Dibuka sekarang / Tutup sekarang** (titik hijau/merah), waktu pickup, "Pre-order dibuka" + butang **Pesan**.
   - Nama kedai + **alamat** (dari Tetapan admin).
   - **No. telefon** (disembunyikan jika kosong).
6. Kad "Pasang app di skrin utama".

---

## 5. Menu — arka & karusel

### 5.1 Geometri
- **Arka:** bulatan diameter `D = min(lebar × 1.72, 780px)`, tengah mendatar, mula di bawah tajuk Menu. Gelang dalam 72% saiz, `--g2` 55%.
- **Kategori di bibir arka:** setiap kategori diletak dengan `rotate(o × 27°) translateY(−(D/2 − 46px)) rotate(−o × 27°)` di mana `o` = jarak dari kategori aktif. Bulatan putih 54px + ikon, label huruf besar 10.5px di bawah. Aktif: scale 1.14 + gelang putih 35%. Jarak > 1 jadi pudar, > 2 hilang.
- **Karusel:** item tengah saiz penuh di atas cakera putih 16%; item tepi `translateX(o × min(lebar × .36, 170px))`, turun 34px, scale `1 − |o| × .42` (min .5), legap 45%.
- **Nama & harga:** tag kecil huruf besar, nama 20px, harga; anak panah ‹ › di kiri dan kanan nama.
- **Titik** (item aktif = gelang putih 16px) dan butang putih **"+ Pilih & tambah"**.

### 5.2 Muat skrin (penting untuk iPhone)
Ruang menegak antara atas arka dan nav bar diukur setiap kali dipapar / saiz berubah:

```
k = clamp( (ruang − 138) / 396 , 0.6 , 1.1 )
```

`k` menskala jarak atas arka, kedudukan & saiz karusel. Jarak nama → titik → butang kekal tetap supaya teks tidak bertindih. Hasilnya butang "Pilih & tambah" sentiasa di atas nav dan halaman tidak perlu diskrol.

### 5.3 Interaksi
| Tindakan | Hasil |
|---|---|
| Leret kiri/kanan pada karusel | item seterusnya/sebelum (ikut jari semasa diseret) |
| Ketik item tepi / titik / anak panah | pergi ke item itu |
| Ketik item tengah / "Pilih & tambah" | buka **Butiran item** |
| Leret pada bibir arka / ketik kategori | tukar kategori: arka berpusing 0.7s, item lama pudar turun, item baru naik |
| Kekunci ← → | item / kategori (bila fokus pada arka) |
| Leret menegak | dibiarkan untuk skrol (tidak dikira leret) |

Ambang leret: 8px untuk mula, 30px untuk tukar.

---

## 6. Butiran item

- Bar atas: **‹ Kembali** · nama item.
- **Hero:** bulatan hijau 178px (gelang dalam `--g2`) dengan minuman tersembul ke atas. Animasi masuk **sekali sahaja** semasa dibuka (bulatan scale .4 → 1, minuman naik 40px), **tidak berulang** bila memilih add-on.
- Nama (24px), penerangan, harga hijau.
- **Add-on** (diurus admin per item):
  - *Pilih satu* → **cip** (pil). Aktif = hijau penuh, teks putih; harga tambahan dipapar dalam cip (`+RM2.00`).
  - *Pilih banyak* → baris dengan kawalan kuantiti `− 0 +`, had per pilihan ("Maks 2") dan had kumpulan.
- Kaki melekat: "Harga item RM x · Add-on RM y" + butang **Tambah ke troli · RM jumlah**.
- Kedudukan skrol kekal semasa memilih.

---

## 7. Kod QR, Ganjaran & Profil
- **Kod QR / Kad cap:** kod ahli besar (berfungsi luar talian), kad cap 10 petak bulat (petak terakhir = hadiah, boleh ditebus bila penuh), sejarah point.
- **Ganjaran:** kad ganjaran dengan point diperlukan dan bar kemajuan; tebus → baucar kod 6 aksara dengan pemasa 10 minit.
- **Profil:** nama, ID ahli, tahap, jumlah tebusan, tetapan notifikasi, pilihan reka bentuk (mod demo), log keluar.

---

## 8. Admin (yang berkaitan dengan Café Arc)
- **Menu → Edit produk → Gambar item:** muat naik PNG/JPG/WebP (maks 8 MB), dikecilkan sendiri (≈520px, WebP). PNG berlatar lutsinar paling cantik di atas arka. Butang **Buang** kembali ke lukisan/ikon.
- **Kumpulan add-on per item:** pilih satu (wajib/tidak) atau pilih banyak dengan had kuantiti.
- **Tetapan:** waktu buka/tutup, masa penyediaan, pre-order, **alamat kedai**, **no. telefon kedai**, pilihan reka bentuk (`arc`).
- **Promosi:** banner untuk karusel Home.

---

## 9. Data

### Item menu (`menu.js` → `window.SHOP_MENU`)
```js
{ id:"sig", name:"Kopi Signature", desc:"Kopi susu gula hangus", price:9.90,
  cat:"Kopi", tag:"KOPI SUSU", popular:true, icon:"cup",
  art:["#E6BE8A","#5C3B22","#8A5428"],   // warna lukisan: atas, bawah, hiasan
  img:"data:image/webp;base64,…",          // pilihan: gambar dimuat naik admin
  active:true,
  groups:[
    { id:"sugar", name:"Tahap manis", type:"single", required:true,
      options:[{id:"n",name:"Biasa",price:0,active:true},{id:"k",name:"Kurang manis",price:0,active:true}] },
    { id:"top", name:"Tambahan", type:"multi", max:3,
      options:[{id:"shot",name:"Extra shot",price:2,max:2,active:true}] }
  ]}
```
- Kategori pada arka = nilai unik `cat` (ikut susunan menu). Ikon kategori: Kopi→cawan, Teh & Matcha→daun, Coklat→coklat, Snek→roti.
- Item `popular:true` (bukan snek) dipapar sebagai minuman terapung di Home.

### Tetapan (`window.SHOP_SETTINGS`)
```js
theme:"arc", open:"08:00", close:"22:00", prep:15, preorder:true,
address:"No. 12, Jalan Kafe 3, 47300 Petaling Jaya", phone:"03-5555 0123",
promoInterval:4
```

### Tema (`window.SHOP_THEMES`)
```js
{ id:"arc", name:"Café Arc", desc:"Arka hijau · karusel minuman",
  sw:["#FFFFFF","#49A56F","#1E2A24","#C98A45"], meta:"#49A56F",
  stamp:"cup", art:"drink", special:true }
```

---

## 10. Ringkasan animasi

| Elemen | Animasi | Masa |
|---|---|---|
| Lukisan minuman (log masuk, Home) | terapung naik-turun | 4s berulang |
| Tab Log masuk/Daftar | penanda meluncur + borang masuk dari kanan | 0.45s |
| Log masuk berjaya | ✓ melantun, kemudian app muncul | 0.5s + 1s |
| Pusing arka (tukar kategori) | putaran sepanjang bibir arka | 0.7s |
| Karusel | item meluncur, skala & legap | 0.6s |
| Tukar kategori | item lama pudar turun (60px, scale .8), item baru naik | 0.26s + 0.6s |
| Nama item | pudar & turun 8px, kemas kini, kembali | 0.18s |
| Butiran item | bulatan scale .4 → 1, minuman naik | 0.6–0.7s (sekali) |
| Cip add-on | warna latar/sempadan | 0.25s |
| Tukar skrin (nav) | skrin baru masuk dari arah tab | 0.45s |

---

## 11. Responsif & aksesibiliti
- Lebar app maks 460px (tengah di desktop). Tiada skrol mendatar pada 320–1440px.
- Menu menyesuaikan tinggi skrin (formula `k`), termasuk bila bar alamat Safari timbul/hilang.
- Sasaran sentuh ≥ 44px; anak panah karusel 36px dengan kawasan sentuh tambahan.
- Kategori ialah `role="tab"` dengan `aria-selected`; karusel `aria-roledescription="karusel"`; nama item `aria-live="polite"`.
- Kontras: teks putih atas `#49A56F` untuk tajuk/nama (≥ 18px tebal), teks badan atas latar putih.

---

## 12. Fail dalam template

| Fail | Isi |
|---|---|
| `index.html` | CSS `:root[data-theme="arc"]`, Home (`.ah-*`), Menu (`.am-*`), butiran item, JS `renderMenuArc`, `amLayout`, `renderArcHome` |
| `menu.js` | entri tema `arc`, medan `img`, `address`, `phone` |
| `admin.html` | muat naik gambar item, alamat & telefon kedai, warna aksen admin `arc` |
| `landing/index.html` | kad Café Arc dalam senarai 11 reka bentuk (`landing/img/arc.webp`) |
| `sw.js` | naikkan `VERSION` setiap kali kemas kini |

**Halaman log masuk** di atas sudah ada dalam prototaip. Untuk template sebenar dengan Firebase, sambungkan borang kepada `signInWithEmailAndPassword` / `createUserWithEmailAndPassword` guna `toEmail()` (bahagian 3.3) dan simpan profil ahli (nama, telefon, point, cap) dalam Firestore `members/{uid}`.

---

## 13. Senarai semak ujian
- [ ] `?tema=arc` memaparkan Home hijau, pintasan, promosi dan maklumat kedai.
- [ ] Menu: leret karusel, ketik item tepi, anak panah, titik; leret arka & ketik kategori.
- [ ] Butang "Pilih & tambah" kelihatan di atas nav pada 375×600, 390×664 dan 430×880.
- [ ] Butiran item: animasi hanya sekali; pilih add-on mengemas kini harga tanpa melompat.
- [ ] Gambar item yang dimuat naik admin muncul di karusel, butiran dan Home.
- [ ] Alamat & telefon dari Tetapan admin muncul di Home.
- [ ] Log masuk: format nombor, Firebase ID, semua mesej ralat, akaun demo, tetamu, daftar (+50 point), butang admin.
- [ ] `prefers-reduced-motion` mematikan animasi; tiada ralat konsol.
