# NyctoBridge

**Pemisah peran: pembuat bolu ≠ penghias bolu.**
Boundary / batas serah-terima / "oknum penerjemah netral" antara **producer** dan **decorator**.

Analogi yang disepakati:
- **Bolu** = artefak dasar yang benar & portabel (bukan sudah dihias).
- **Pembuat bolu** = producer (OpenCode): membuat kue, kartu resep; **tidak mendekorasi**.
- **Penghias bolu** = decorator (PhotoCraft / VectorCraft + kamu, atau agen penghias terpisah):
  customisasi, make up, menghias; menyimpan versi final terpisah; **tidak mengubah source kue tanpa izin**.
- **NyctoBridge** = meja serah-terima + penerjemah netral + penegak aturan + scoping.

---

## Struktur folder

```
NyctoBridge/
├── README.md            ← file ini: skema, peran, batas
├── inbox/               ← ARTEFAK DARI PEMBUAT BOLU (producer output; read-only untuk penghias)
│   ├── landing-page.pcraft       (PhotoCraft native berlapis, 1920x1080, layer Background Pixel)
│   ├── landing-viewport.png      (render hero 1920x1080)
│   └── landing-full.png          (render halaman penuh 1920x6000)
├── contract/            ← KONTRAK HANDOFF + template
│   ├── landing-page.handoff.md   (kontrak konkret landing page)
│   └── handoff.template.md       (template kosong)
├── assets/              ← aset terpisah milik producer (logo, font, gambar); jangan diubah penghias
├── tokens/              ← token desain (asik-tokens.css, DESIGN_TOKENS.md) untuk diterjemahkan penghias
└── outbox/              ← OUTPUT PENGHIAS (versi final; terpisah; jangan menimpa inbox)
```

---

## Alur paling logis (yang kita jalankan)

```
[A] PRODUCER (OpenCode = pembuat bolu)
    1. klarifikasi spesifikasi kue;
    2. buat artefak netral & portabel -> inbox/;
    3. salin aset -> assets/, token -> tokens/;
    4. tulis kartu resep -> contract/*.handoff.md;
    5. SERAHKAN. berhenti. tidak kirim perintah dekorasi.

    [B] NYCTOBRIDGE (boundary; oknum penerjemah netral opsional)
        - transport: file / `photocraft <file>` / app.open / MCP bridge;
        - kontrak: siapa boleh mengubah apa;
        - scoping: read root vs write root; inbox read-only; outbox write-only untuk penghias.

[C] DECORATOR (PhotoCraft/VectorCraft + kamu, atau agen penghias terpisah)
    1. baca contract; buka artefak dari inbox/;
    2. kerjakan customisasi/makeup/menghias;
    3. simpan versi final ke outbox/ (terpisah; jangan menimpa inbox/source).

[D] KEMBALIAN (opsional, tidak otomatis)
    - producer boleh MEMBACA outbox kalau diminta; tidak ada sinkronisasi otomatis.
```

---

## Cara menjalankan (konkret)

### Paling sederhana (tanpa oknum tambahan) — tidak ada penerjemah manusia
```sh
photocraft "/home/nycto_code/Documents/Project/World of Config/NyctoBridge/inbox/landing-page.pcraft"
```
PhotoCraft single-instance; kalau sudah jalan, file "dihanded" ke instance berjalan; kamu menghias manual; simpan final ke `outbox/`.

### Formal + pemisahan peran keras — penerjemah netral bawaan
```sh
# sisi PhotoCraft:
photocraft --control <port>

# bridge netral MCP dengan scoping (producer read-only; penghias hanya tulis outbox):
photocraft-cli mcp \
  --automation-read-root  "/home/nycto_code/Documents/Project/World of Config/NyctoBridge/inbox" \
  --automation-write-root "/home/nycto_code/Documents/Project/World of Config/NyctoBridge/outbox"
```
Catatan scoping PhotoCraft: `file.open/file.save/file.saveAs` ditolak di mode automation; `app.open/app.save` lewat root; `file.placeEmbedded` ambient path ditolak di MCP (`doc.place` di bawah read root); `layer.exportAs`, `filter.distort.displace`, preset import, `image.mode.*` dibatasi; `..`/keluar root ditolak; token HMAC untuk kanal kontrol. Kanal: `app.open`/`app.save`, `doc.open/doc.save`, `doc.place`, `file.placeEmbedded`, `file.placeLinked`, `file.new`, `layer.*`, `type.*`, `shape.*`, `layer.layerStyle.*`, `actions.*`.

### Agen penghias terpisah ("oknum penghias", opsional — BUKAN pembuat bolu)
- pakai `subagent` (mis. `general`); beri instruksi **hanya** menghias dari `inbox/` + `contract/`, output ke `outbox/`;
- **jangan** beri izin mengubah source producer; **jangan** biarkan menebak desain; kalau ambigu, hentikan & tanya;
- oknum **tidak menambah kreativitas**; hanya transport/terjemah (kalau itu saja) atau khususnya penghias terpisah dengan izin terbatas.

---

## Jawaban singkat "haruskah ada oknum penerjemah?"
- **Tidak wajib untuk transport.** Kue format standar + satu perintah kirim sudah cukup.
- **Penerjemah netral sudah ada**: `photocraft-cli`, `app.open/app.save`, `photocraft-cli mcp`, `photocraft-cli serve`, scoping roots. Ia tidak mendekorasi.
- **Oknum terpisah hanya kalau** ingin memisahkan producer vs decorator sebagai dua agen dengan izin berbeda. Kunci: oknum **tidak mengambil job penghias** & **tidak mengambil keputusan desain**.
- **NyctoBridge bukan penghias.** Ia batas + kontrak + (opsional) penerjemah netral.

---

## Sumber provenance artefak ini
- Source page: `Aplikasi SPJ/Website ASIK/index.html` (+ `css/style.css`, `js/script.js`); **tidak diubah**.
- Renderer: Google Chrome headless; converter: `photocraft-cli convert`; PhotoCraft 0.23.1 (45066c482, 2026-11-12).
- `landing-page.pcraft` = **screenshot raster bergaya**, bukan rekonstruksi layer HTML; teks tidak editable sebagai type; CSS/JS tidak dipertahankan; glass/blur di-render.
- Lihat `contract/landing-page.handoff.md` untuk status jujur + apa yang boleh/tidak boleh diubah penghias.
- Tokens disalin dari `administrasi-spj-bos/spj-frontend/src/css/tokens.css` + `DESIGN_TOKENS.md`.
