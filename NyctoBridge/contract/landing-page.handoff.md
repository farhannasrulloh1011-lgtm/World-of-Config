# Handoff contract — "bolu" (base artifact) → "penghias" (decorator)

Location: `World of Config/NyctoBridge`. Boundary = NyctoBridge.

Role split (do not blur):
- **Producer (OpenCode / pembuat bolu):** makes a correct, clean, PORTABLE base artifact. Does NOT decorate.
- **Decorator (PhotoCraft / VectorCraft + user, or a separate decorator agent "oknum"):** opens the artifact, applies customization / makeup / styling, saves a FINAL version to `outbox/`. Does NOT rewrite the producer's source or `inbox/`.
- **Boundary:** this contract + transport. Producer hands off and STOPS. No decoration commands are sent on the decorator's behalf.
- **Translator (optional, neutral "oknum penerjemah"):** `photocraft-cli`, `app.open/app.save`, `photocraft-cli mcp`, `photocraft-cli serve`. Transport + translation + scope enforcement only; adds NO creativity; never changes the contract.

## Artifact handed off (inbox/)
- `inbox/landing-page.pcraft` — PhotoCraft-native, 1920x1080, one `Background` Pixel layer.
- `inbox/landing-viewport.png` — rendered hero 1920x1080 (Chrome headless render of the source page).
- `inbox/landing-full.png` — rendered full page 1920x6000.
- Source `Aplikasi SPJ/Website ASIK/index.html` + `css/style.css` + `js/script.js` left untouched.
- `contract/landing-page.handoff.md` — this contract. `contract/handoff.template.md` — blank template.

## Provenance
- Source page: `Aplikasi SPJ/Website ASIK/index.html` (ASIK landing page; title "ASIK — Administrasi Bukti Fisik"; `lang="id"`).
- Renderer: Google Chrome headless. Converter: `photocraft-cli convert`. PhotoCraft 0.23.1 (45066c482, 2026-11-12).
- Tokens: `tokens/asik-tokens.css`, `tokens/DESIGN_TOKENS.md`. 
- Project source NOT modified.

## Honest status of the base ("bolu")
- `inbox/landing-page.pcraft` currently contains a **raster screenshot** of an **already-styled** page (ASIK "glass" styling is baked into pixels).
- It is NOT a reconstruction of original layers; text is not an editable type layer; CSS/JS structure is not preserved; backdrop-filter/glass is rendered.
- It IS still manually editable in PhotoCraft (add layers, type, shapes, styles, crop, retouch, paint; export `.pcraft`/PSD/PNG).
- If you want a truly PLAIN "bolu" for the decorator to style from scratch, ask the producer to emit a neutral base + separate assets + tokens instead.

## What decorator MAY do
- Edit layers, add type/shape/vector layers, masks, adjustment layers, layer styles, filters; place extra assets; export final `.pcraft`/`.figcraft`/PSD/PNG to `outbox/`.
- Save output to a separate output location (`outbox/`), not overwriting `inbox/`.

## What decorator MAY NOT do (unless explicitly approved)
- Modify producer source (`Aplikasi SPJ/*`, etc.); overwrite `inbox/landing-page.*`; change this contract; claim the base was produced by them.

## Transport
- Simple: `photocraft ".../NyctoBridge/inbox/landing-page.pcraft"` (hands to running instance; single-instance; "handed 1 file(s) to the running PhotoCraft").
- Formal: `photocraft --control <port>` + JSON; `app.open {path}` / `app.save {path}` / `file.placeEmbedded`; 
- MCP: `photocraft-cli mcp --automation-read-root <inbox> --automation-write-root <outbox>`.
- Scoping notes: `file.open/file.save/file.saveAs` refused in automation; `file.placeEmbedded` ambient path refused in MCP (use `doc.place` under read root); `layer.exportAs`/`filter.distort.displace`/preset import restricted; `image.mode.*` refused; `..` and escaping paths refused; token HMAC for control channel.

## Output expected back (optional, not automatic)
- Decorator saves final to `outbox/`; producer may READ it on request. No automatic sync back to producer.

---

## Addendum — Pilihan B: PSD berlapis (`landing-page-layered.psd`)

Permintaan penghias memilih **B + PSD berlapis**. Producer membuat `inbox/landing-page-layered.psd`, 1920x1080, **layered PSD** (bukan screenshot tunggal), TANPA mendekorasi.

**9 layer** (urutan atas→bawah; verifikasi `photocraft-cli info`):
1. `Edit Here` — Pixel kosong transparan, visible (ruang kerja penghias).
2. `Reference render` — Smart Object screenshot `landing-viewport.png`, **visible: false** (referensi; bisa dinyalakan untuk membandingkan).
3. `CTA secondary (editable)` — **Type** "Lihat semua platform →".
4. `CTA primary (editable)` — **Type** "Download untuk Windows".
5. `Subtitle (editable)` — **Type**.
6. `Title (editable)` — **Type** "ASIK — Administrasi Bukti Fisik Jadi Cepat, Rapi, dan Siap Cetak.".
7. `Badge` — **Type** "Khusus desktop · Windows, macOS, Linux".
8. `Background` — **Fill** solid `#f7f9fd`.
9. `Layer 1` — Pixel kosong transparan (default, di bawah `Background`).

**Status jujur (bukan rekonstruksi penuh):**
- Ini **kerangka berlapis + teks editable + aset terpisah**, BUKAN rekonstruksi piksel-sempurna CSS/HTML. 
- Teks **belum diberi styling** (font/size/color/tracking/line-height default; glass/shadow/dsb. tidak dibuat). **Makeup/final styling = job penghias**, bukan producer.
- `Reference render` (screenshot bergaya) disimpan tersembunyi untuk pembanding; kue render tunggal `landing-page.pcraft` tetap tersedia.
- Sumber `Website ASIK` tidak diubah.

**Diserahkan:** `photocraft ".../NyctoBridge/inbox/landing-page-layered.psd"` → `handed 1 file(s) to the running PhotoCraft`. Output penghias → `outbox/`.

## Re-eksekusi via /nyctobridge (argumen `eksekusi`; target default Website ASIK)

- target: `Aplikasi SPJ/Website ASIK/index.html`; project root aktif `Aplikasi SPJ`.
- Re-render Chrome headless -> inbox/landing-viewport.png (1920x1080), inbox/landing-full.png (1920x6000).
- Rebuild inbox/landing-page-layered.psd 1920x1080, **9 layer** (Edit Here, Reference render hidden Smart Object, CTA secondary/CTA primary/Subtitle/Title/Badge Type, Background Fill #f7f9fd, Layer 1); verifikasi `photocraft-cli info`.
- Serahkan `photocraft ...psd` -> handed 1 file(s) to the running PhotoCraft.
- Source tidak diubah; producer berhenti di batas; output penghias -> outbox/.
