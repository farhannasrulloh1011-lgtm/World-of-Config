---
description: "NyctoBridge — kirim desain ke PhotoCraft sebagai kue (producer), berhenti di batas penghias. Pilihan target lewat $ARGUMENTS."
subagent: false
---

# NyctoBridge — proses otomatis (producer → boundary → penghias)

**Peran Anda = PEMBUAT BOLU (producer). JANGAN mengambil job penghias.** Anda **tidak** mendekorasi, tidak memberi makeup, tidak membangun final styling, tidak menyimpan output penghias. Batas serah-terima **NyctoBridge**.

NyctoBridge root: `/home/nycto_code/Documents/Project/World of Config/NyctoBridge`
(quote path karena ada spasi. Source `Aplikasi SPJ/Website ASIK` dkk. **jangan diubah**.)

**Target:** $ARGUMENTS
(Jika kosong: landing page **Website ASIK** `Aplikasi SPJ/Website ASIK/index.html`. Jika diisi: page lain / path / nama page / format yang diminta. Output default **PSD berlapis**; hormati argumen kalau minta `.pcraft`/SVG/PNG/dll.)

## Langkah (jalankan sekarang, jangan hanya menjelaskan)
1. **Klarifikasi** singkat kalau target ambigu; jangan menebak. 
2. **Jangan ubah source.** Baca kontrak: `NyctoBridge/contract/*.handoff.md`, `README.md`, `tokens/`. 
3. **Render referensi** dengan Google Chrome headless → PNG (mis. viewport 1920x1080 + halaman penuh) ke `NyctoBridge/inbox/`. PhotoCraft **tidak** merender HTML/CSS/JS. 
4. **Bangun kue berlapis** (producer, BUKAN dekorasi) → `NyctoBridge/inbox/<nama>.psd` (default **PSD berlapis**; alternatif `.pcraft`/SVG kalau diminta). 
   Minimal layer terpisah: `Background` (Fill `#f7f9fd` atau token halaman), `Badge`, `Title (editable)`, `Subtitle (editable)`, `CTA primary (editable)`, `CTA secondary (editable)`, **`Reference render`** (Smart Object screenshot, **hidden**), **`Edit Here`** (Pixel kosong on-top), + `Layer 1`. 
   **Teks belum diberi styling** (font/size/color/tracking default; glass/shadow tidak dibuat). **Tidak** rekonstruksi piksel-sempurna CSS/HTML. **Tidak** menambah makeup. 
   Perintah PhotoCraft terverifikasi: `photocraft-cli run --new ... --cmd layer.newFillLayer.solidColor --cmd layer.fill.solidColor.set --cmd type.create --cmd layer.setProps --cmd shape.create --cmd file.placeEmbedded --cmd layer.new.layer --out <...psd>`. 
5. **Verifikasi on-disk**: `photocraft-cli info <...psd>` (jumlah layer, kind, visible). 
6. **Serahkan** ke PhotoCraft: `photocraft "<...psd>"` → `handed 1 file(s) to the running PhotoCraft`. 
   Opsional formal + scoping (penerjemah netral): `photocraft --control <port>` + `photocraft-cli mcp --automation-read-root <inbox> --automation-write-root <outbox>`. **Tidak** kirim perintah dekorasi. 
7. **Update kontrak** `NyctoBridge/contract/*.handoff.md` (artefak, layer, status jujur, provenance, batas). 
8. **BERHENTI di batas.** Output penghias → `NyctoBridge/outbox/`. Producer tidak menyentuh `outbox`, tidak mengubah `inbox`/source/kontrak. Kembalian opsional (baca `outbox` kalau diminta); tidak ada sinkronisasi otomatis. 

## Catatan jujur
- Ini **prompt template**, bukan skrip deterministik; saya tetap menjalankan tool tunduk pada izin & approvals; output bisa sedikit berbeda. 
- Source page tidak diubah; `Reference render` tersembunyi untuk pembanding; `Edit Here` kosong; `Layer 1` kosong; teks editable belum distyle. 
- PhotoCraft single-instance; `photocraft <file>` meneruskan ke instance berjalan. 
