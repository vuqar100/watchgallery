# Watch.Gallery.Az — layihə qeydləri (Claude Code üçün)

Sahibi Azərbaycan dilində danışır; cavabları Azərbaycan dilində yaz.

## Nədir
Saat mağazası saytı. Tək fayl: `index.html` (HTML+CSS+JS, base64 şəkillər daxilində). Tünd-yaşıl fon, neon-sarı (#E4FF1A) vurğu.
Əlaqə: +994 55 664 60 02, WhatsApp `https://wa.me/994556646002`. Saytda ödəniş yoxdur, sifariş WhatsApp ilə.
Deploy: GitHub `vuqar100/watchgallery` (main) → Netlify (Publish dir ".", build command boş). Push edəndə Netlify özü yeniləyir.

## Qaydalar
- İstifadəçi "göndər" deməyincə GitHub-a push ETMƏ.
- Dəyişikliklərdən sonra 320/390/768/1280 enlərində üfüqi sürüşmə və konsol xətası yoxla.

## Funksiyalar (hamısı index.html-dədir)
- Hero: neon dairəvi saat (SVG, real vaxt, 3D əyilmə), başlıq "Üslubunuzu zamana yazın."
- Endirim: `html.disc-on` sinfi, TOXUN düyməsi (`#pxOpen`), `.pOld/.pNew` qiymətlər.
- Axtarış (`#srchIn`), filtr (Hamısı/Kişi/Qadın), çeşidləmə (`#sortSel`), səbət (localStorage `wgCart`).
- Endirim sayğacı: `window.WG_CONFIG.discountEnd` (indi `2026-12-31T23:59:59+04:00`). Yalnız endirim aktiv olanda görünür. Admin panel olanda bu dəyər oradan gələcək.
- Dil: AZ/RU/EN. Tərcümə lüğəti `DICT` (açar = Azərbaycan mətni). WhatsApp mətnləri həmişə AZ qalır. Model adları tərcümə olunmur.
- FAQ: ayrı tam ekran səhifə (`#faq`, "Suallar" düyməsi).
- Giriş ekranı `#gate`: Qadın/Kişi seçimi, sessiyada bir dəfə (`sessionStorage.wgGate`), "Tətbiqi quraşdır" düyməsi (Android prompt, iOS təlimat).
- PWA: `manifest.webmanifest`, `sw.js` (səhifə şəbəkə-birinci), `icons/`.
- Biləyində yoxla: kamera + MediaPipe (jsdelivr).

## Gözləyən işlər
- Əlaqə bölməsində `[ÜNVAN]` və `[İŞ SAATLARI]` boşdur (sahibindən məlumat gözlənilir).
- Model 2–6 şəkilləri illüstrasiyadır; real foto və marka adları istənilə bilər.
- TikTok keçidi (profil ünvanı gözlənilir). Admin panel (endirim tarixi üçün) gələcəkdə.
- Rus/ingilis tərcümələri yoxlanmalıdır (mən yazmışam).
- Real APK: pwabuilder.com ilə (domen lazımdır).
