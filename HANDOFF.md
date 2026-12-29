# 📋 Pedigree Drawing App — Handoff Özeti

> **Önemli:** Bu dosya her session sonunda güncellenir. Yeni session'a başlarken **önce bunu oku**, sonra `git log --oneline -15` ile son commit'leri gözden geçir.

## 1. Proje Amacı ve Kapsamı

**Pedigri Çizim Uygulaması** — genetik soyağacı çizmek için interaktif web uygulaması. Klinik genetik standartlarına uygun (ISCN-benzeri) sembollerle pedigri diyagramları üretir.

**Hedef kullanıcılar:** Genetik danışmanlar, tıp öğrencileri, klinisyen, aile hastalık takibi yapan bireyler. (Geliştiren: tıp doktoru.)

**İki ana mod:** 🧬 Nadir Hastalık (Mendel) · 🩸 Kanser Pedigresi (onkogenetik).

**Ana özellikler:** 3 şablon · tıkla-yerleştir semboller · çizgi-çek bağlantı · multi-select + grup taşıma · adaptive fenotip segmentleri · Save/Load JSON · paylaşılabilir link · Export (SVG/PNG/PDF/CSV) · TR/EN · dark tema · undo/redo · klinik validation + olasılık/Bayes motoru (penetrans·recurrence·overlay WIP) · **100 otomatik test**.

---

## 2. Teknik Kararlar

| Konu | Karar |
|------|-------|
| **Stack** | Vanilla HTML/CSS/JS (framework yok) |
| **Tek dosya** | Tüm kod `index.html` içinde (~11.000 satır) |
| **Bağımlılıklar** | jsPDF (CDN, PDF export). **Harici API çağrısı YOK** — AI yardımcısı kopyala/yapıştır modeliyle çalışır (2026-11-21'de doğrudan Anthropic API/BYOK yolu kaldırıldı) |
| **Render** | SVG (viewBox + 1:1 mapping) |
| **Single source of truth** | `familyData = {members[], partnerships[], parentChildLinks[], diseases(Set), nextId, mode, title}` |
| **Persistence** | localStorage (autosave, theme, lang, tourSeen, **`pedigreeApp_kvkkAck_v1`** ...), JSON file, URL hash. Eski `pedigreeApp_anthropicKey` / `pedigreeApp_aiPrivacyAck` açılışta **silinir** |
| **i18n** | `data-i18n*` + `t()`; `applyTranslations()` `textContent` yazar (⚠️ ikon+metin butonlarda metin AYRI `<span>`'de olmalı, yoksa SVG silinir) |
| **Robustness** | `safeRender()` try/catch'le render hatalarını yutar |
| **Deploy** | GitHub Pages — https://farmakeus.github.io/pedigree-app/ |
| **Git** | `main` branch, direct push (single dev) |
| **Preview** | `.claude/launch.json` → "Pedigree App", port 5175, python3 http.server |

**Çalışma deseni (bu oturumda kullanıldı):** Her büyük özellik için **keşif workflow → ben implement → adversarial review workflow (3 lens) → gerçek bulguları süz/düzelt → preview'da doğrula → 38/38 test → commit → push → Pages doğrula**. Ultracode açık; Workflow tool ile çalışıldı.

---

## 3. Bu Session'da Yapılanlar (commit `f44198a` ÜZERİNE)

### 🧭 Yeni yerleşim motoru (2026-12-29, CANLIDA)
- **Sorun:** ~20 kişiden sonra aile çizgileri birleşiyor, sembollerin içinden geçiyor, eşler ayrı düşüyordu; semboller 10 kişide bile üst üste binebiliyordu. Eski 98 test bunu görmüyordu.
- **Çözüm:** `computeLayout` ve `renderPedigree` bağlantı kısmı yeniden yazıldı: `buildFamilyGraph` (temiz graf) → `orderRows` (soldan sağa sıra, kesişme azaltma) → `placeRows` (x koordinatları) → `routeConnectors` (çakışan çizgilere ayrı yükseklik). Sıralama `layoutOrderCache` ile önbelleklenir; `lastLayout.routes` çizgi geometrisini, `shiftX/shiftY` kenar kaydırmasını taşır.
- **Ölçüm (59 deneme ailesi, önce → sonra):** üst üste sembol 97 → 0, birleşen çizgi 405 → 0, sembolden geçen çizgi 212 → 0, kesişme 2845 → 0, ayrı eş 354 → 4 (yalnız 3. eşler).
- **Sürükleme/yerleştirme:** tıklanan kişi imlecin altına düşer; başlık varken düğüm aşağı kaymaz; 1 px dokunuş çizimi sıçratmaz (`syncCustomPositions`, `moveOffsetX`).
- **`customX` artık istek, kesin konum değil:** çizimi bozacaksa esner. Çok çocuklu kardeşler ortalanır, sürükleme yalnız sıralarını değiştirir; çocukları yerinden oynayamayan kurucu da imleci tam izlemez.
- **+2 test → 100/100:** "Large pedigrees stay readable", "Clicks and drags land where the user points" (ikisi de eski kodda başarısız).
- **Bilinen sınırlar:** iki veya daha fazla kuşak aralıklı eşlerin çizgisi aradaki sembollerden geçebilir; çok yoğun akraba evliliği ağlarında kesişme kalır; birden çok eşi olan ikizlerin arasına eş girebilir.

### 🔒 KVKK katmanı + AI kopyala/yapıştır (`5903a34`, CANLIDA) · dark-tema modaller (`50e6724`) · 6 auto-layout bug fix (`e25d4eb`)
- **Tetikleyen:** genetik uzmanı arkadaş geri bildirimi (isim + varyant birlikte → KVKK özel nitelikli veri) ve OPX (Open Pedigree X) karşılaştırması.
- **İlk açılış KVKK bildirimi** (`#kvkkModalOverlay`, `openKvkkNotice/ackKvkkNotice`, `KVKK_KEY`): tarayıcı başına 1 kez, turdan ÖNCE; "Anladım" sonrası tur başlar. Aynı metin Yardım'da "Veri Güvenliği ve KVKK" bölümü (aynı `kvkk.*` i18n anahtarları).
- **Ad alanı:** yer tutucu artık gerçek isim önermiyor ("Ör: Proband, Anne, A.Y."), altında KVKK uyarısı (`hint.name.kvkk`); hızlı düzenleme ad alanı da aynı anahtara bağlandı.
- **Paylaşım linki:** isim/başlık varsa **varsayılan olarak isimsiz** (`encodeStateToHash({anonymize})`, familyData değişmez), kutucukla geri açılabilir; iki dilli net şifresizlik uyarısı; link `textarea.value` ile yazılıyor (innerHTML yok).
- **AI:** doğrudan Anthropic API yolu + API anahtarı alanı kaldırıldı. "AI talimatını kopyala" → kullanıcı kendi AI'ına yapıştırır → dönen satırlar `fhCleanPastedLines` ile temizlenip (kod çiti, madde/numara, JSON tırnağı, "...:" giriş satırı) parser'a gider. Pano engelliyse elle-kopyala penceresi.
- **+7 test → 98/98.** Önizlemede ilk açılış akışı, kopyalama (yedek dahil), yapıştır→kur, isimsiz paylaşım, koyu tema + EN doğrulandı.

> **En güncel canlı sürüm: yeni yerleşim motoru** ("Rewrite pedigree layout…" commit'i, 100/100 test). Ondan önceki: `5903a34` (KVKK + AI kopyala-yapıştır, 98/98 test). `8f3b522` = penetrans/fenokopi + recurrence + overlay + 5 review bulgusu + döngüsel-ata DoS hardening (artık canlı geçmişin bir parçası).

### ✅ #6 Eksik penetrans + fenokopi + recurrence + canvas overlay (CANLIDA)
- **Eksik penetrans `f` + fenokopi `c`** (kontrol çubuğunda %, varsayılan 100/0): `penetrance(g,sex,pattern,f,c)` = risk-altı→`f`, değilse→`c`. "Etkilenmiş" artık **yumuşak kanıt** (genotip pin'i DEĞİL); "taşıyıcı" sabit pin kalır. **Geri uyumluluk:** affected hard-pin yalnızca `fullPen=(f===1&&c===0)` dalında korunur (q=0 köşe durumları için). `priorDistribution`/`fullJointClamped`→`buildDomains`→`pinnedDomain` zincirine `fullPen` threaded.
- **Recurrence (`analyzeRecurrence`)**: çifte **fantom çocuk** ekle (id=maxId+1000001), tüm gerçek fenotiplere koşulla, fantomu marjinalleştir (makeFactor `id!==phantomId` ile fantoma kanıt uygulamaz). X-bağlıda cinsiyete göre ayrı. Panelde "Sonraki çocuk riski" bölümü (`renderRecurrenceSection`, seçili bireyin eşi varsa).
- **Canvas overlay**: olasılık modunda her düğüm altında posterior P(taşıyıcı)% (resesif) / P(etkilenmiş)% (dominant). `probOverlay`/`probOverlayMetric` state; ≤30 üye guard'ı; `onProbControlChange` `renderPedigree` çağırır.
- **Doğrulama:** 2. tasarım+türetme workflow'u (penetrans/recurrence modeli + RP1–RP11 oracle'ları, arbitrajlı) → motor **Node'da** doğrulandı → **14 yeni RP testi eklendi, tüm paket 73/73** → tarayıcıda teyit (Huntington Aa=1/6, recurrence 1/4&1/2, overlay).
- **Yeni motor fonksiyonları:** `analyzeRecurrence`, `penetrance(...,f,c)`, `pinnedDomain(...,fullPen)`. UI: `probF/probC/probOverlay/probOverlayMetric`, `renderRecurrenceSection`, `probFindPartner`.

### ✅ #5 Genotip Olasılık Hesaplayıcı — prior + Bayesçi posterior (`10b8efa`/`38c0321`, CANLIDA)
- Header'da **"Olasılık" modu** (Lucide ikon) → `toolMode='probability'` → **tıkla-panel-aç**: bir bireye tıkla, sağda kontrol çubuğu (kalıtım AR/AD/XLR/XLD + allel frekansı `q`) + **prior** (genotip dağılımı, P(etkilenmiş), P(taşıyıcı)) + **denetlenebilir posterior tablosu** (`prior × koşullu = ortak → posterior`).
- **Motor: `PedigreeProb` IIFE — saf, `familyData`'yı ASLA değiştirmez.** Pedigri Bayes ağı üzerinde **tam ortak dağılım enumerasyonu**. Prior = atalardan aşağı segregasyon (hedefin kendi fenotipini yok sayar). Posterior = tüm fenotipleri koşullayan tam Bayes. Bilinmeyen founder → HWE(q); `q=0` deterministik textbook. X-bağlı hemizigot doğru (baba X→kız, Y→oğul). **Konsanguinite döngüleri TAM** (ortak ata bir kez, 1/16 doğrulandı) + tespit/uyarı. Büyük pedigri için boyut guard'ı.
- **Geliştirme deseni:** çok-ajanlı **tasarım+türetme workflow** (3 bağımsız türetme → oracle çapraz-kontrol) → motoru **standalone Node'da** oracle'lara karşı doğrula → entegre et → **adversarial review workflow (8 bulgu, hepsi düzeltildi)**.
- **Review'da bulunan KRİTİK bug (düzeltildi):** founder-hedef posterior'u popülasyon prior'unu atıyordu (singleton clamp → factor 1.0) → düz 0.5/0.5; artık prior-ağırlıklı. Ayrıca: hedefin kendi carrier/affected pin'i posterior'u kısıtlar · panel her veri değişiminde yenilenir (`renderPedigree` hook) · X-bağlı aynı-cinsiyet ebeveyn uyarısı · mod açıkken araç paleti gizlenir · q clamp geri yazılır.
- **15 olasılık testi** (O1–O10 + founder-posterior + carrier-pin). **Tüm paket 59/59.** TR/EN, dark tema, isimler `fhEscapeHtml`'li. Salt-okunur (şemaya dokunmaz).

### 🔒 Güvenlik sertleştirme — cross-user XSS / API anahtar hırsızlığı kapatıldı (`d3f8a53`)
- **Çok-ajanlı adversarial denetim** (6 yüzey × doğrulama; 18 teyit / 9 red) ile **gerçek, ulaşılabilir stored-XSS kümesi** bulundu: saldırganın hazırladığı pedigri (paylaşım linki `#data=` veya JSON dosyası) **başka bir klinisyende açılınca** onun origin'inde JS çalıştırıp **localStorage'daki Anthropic API anahtarını** çalabiliyordu. Güvenilmeyen isim/hastalık/not birçok panelde ham `innerHTML`'e gidiyordu; sayısal alanlar coerce edilmiyordu.
- **İki katmanlı düzeltme:**
  1. **Trust boundary — `loadFamilyData()` artık `sanitizeImportedFamily()` çağırıyor** (dosya · link · autosave hepsi buradan geçiyor). Üye/eş/bağ alanları **allowlist + tip coercion** ile yeniden kuruluyor: id/yaş/kuşak→sayı, customX/customY→sonlu sayı (±100000 clamp; SVG koordinat-attribute injection + viewBox DoS kapanır), string'ler uzunluk-capli, diziler boyut-capli (`Math.max(...ids)` RangeError DoS düzeldi), kopuk referanslar atılıyor, bilinmeyen/`__proto__` anahtarlar düşürülüyor (prototype pollution yok).
  2. **Çıktı escaping (`fhEscapeHtml`)** kalan tüm sink'lere eklendi: üye listesi (isim/hastalık), `getMemberLabel` (`<select>`), eş `<option>`, ilişkiler listesi, değişiklik geçmişi, hastalık-tag editörü, metin-import toast'ları.
- **CSV formül enjeksiyonu** nötralize edildi (baş `= + - @ / TAB / CR` → `'` öneki). **jsPDF CDN'i SRI (sha512) + crossorigin ile pinlendi** (CDN ele geçse bile keyfi JS çalışamaz).
- Tarayıcıda **gerçek payload ile doğrulandı**: hiçbir script çalışmıyor, canlı handler elementi oluşmuyor, prototype kirlenmiyor, her şey inert escaped metin olarak render. Normal pedigriler / `&`'li isimler / PDF export bozulmadı. **+1 regresyon testi**, **44/44 geçiyor**.

### 🆕 #2 Validation / Klinik Muhakeme Motoru (`6d4a0ff`, canlıda)
- Eski **Türkçe-sabit** `validatePedigree()` → **yapısal, iki dilli `computeValidation()`** ile değiştirildi. Bulgular `{errors, warnings, observations}` olarak gruplanır; her bulguda dile bağımsız `code` (test için) + `currentLang`'a göre yerelleştirilmiş `text` var. Mevcut `#validationPanel` render eder.
- **Obligat taşıyıcı tespiti** (klinik çıkarım): iki **sağlam biyolojik ebeveynin etkilenmiş çocuğu** → otozomal resesif varsayımıyla her iki ebeveyn obligat taşıyıcı. **Dikey geçiş (etkilenmiş ebeveyn) ve evlatlık (adopted='in') çocuk çıkarımı bastırır** (yanlış pozitif önleme). Mavi, **bloklamayan** gözlem olarak gösterilir + tek tık **"Taşıyıcı işaretle"** (`applyObligateCarriers`): tek undo adımı, **klinisyen başlatır — asla otomatik değiştirmez** (zaten taşıyıcı/etkilenmiş olanları atlar).
- **Yeni tutarsızlık kontrolleri**: aynı bireyde `carrier`+`affected` çelişkisi · **izole/kopuk düğüm** (hiç eş/ebeveyn-çocuk yok). Mevcut kuşak-sırası, yaş, çoklu-proband, eksik-referans kontrolleri korundu ve artık **II-1/III-2 kodlu, TR/EN yerel**.
- **Panel durumu**: yalnız gözlem varsa **mavi (`info-only`)**, uyarı varsa amber, temizse yeşil. Tüm kullanıcı verisi **`fhEscapeHtml`** ile escape. Başlık "Pedigri Uyarıları" → **"Pedigri Kontrolleri / Pedigree Checks"**.
- **+5 regresyon testi** (obligat tespit · dikey-geçiş bastırma · çelişki · izole düğüm · apply). **43/43 geçiyor**, JS syntax OK. Preview'da TR+EN, açık+dark, apply butonu doğrulandı.

### Önceki özellikler (önceki session'lar, canlıda `f7d1c53`)

### `f44198a` — (önceki session'dan kalan, push'landı)
Visual polish + multi-select + bağlantı sağ-tık menüsü + fenotip/ikiz/kardeş simetri düzeltmeleri. Bu oturumun başında push edildi (local 1 commit öndeydi).

### 🆕 #1 Aile Öyküsü Özeti (`d4e0829` + review `3b628c6`)
- Header'da **📄 Özet** butonu → modal → pedigreeden klinik metin üretir (TR/EN) → **Panoya Kopyala**.
- `generateFamilyHistory()`: genel · proband · etkilenen bireyler (kuşağa göre, II-1/III-2 kodlu) · akrabalık · üreme öyküsü · genetik bulgular · kalıtım paterni gözlemi + disclaimer.
- `fhInheritancePattern()`: **temkinli** kalıtım modu çıkarımı (dikey geçiş→OD, tek-kuşak+konsanguinite→OR, allMale→X-linked ipucu) — her dalda alternatifleri ve "tek başına tanı koydurmaz" uyarısını içerir.
- Review düzeltmeleri: **evlatlık bireyler kalıtım çıkarımından çıkarılır**; "affected ama fenotip yok" ayrımı; güçlü disclaimer; bozuk-veri guard'ları (Array.isArray, Number coerce); modal açıkken dil değişince metin yenilenir.

### 🆕 Metinden Oluştur — deterministik parser (`48866e8`)
- Header'da **📄 Metinden Oluştur** butonu → modal. **İngilizce, satır başına bir kişi** ("Mother, Jane, age 60, breast cancer age 45") → otomatik pedigree.
- `parseTextToFamily()`: proband-merkezli, **slot tabanlı graf** kurucu. İngilizce akrabalık terimleri (mother/maternal grandmother/paternal uncle/sister/son/spouse...), eksik ebeveyn/eş **placeholder ile tamamlanır**, **level→generation normalize** (en üst kuşak=1), rol→cinsiyet + cinsiyete-özgü kanserden cinsiyet çıkarımı (ovarian→female, prostate→male; meme HARİÇ).
- Çıktı düzenlenebilir textarea'ya yazılır → "Pedigri Oluştur" → `saveState()` (tek undo) → `loadFamilyData()`.

### ~~AI ile yapılandır — BYOK (`f7d1c53`)~~ → 2026-11-21: kopyala/yapıştır modeline çevrildi (aşağıda "KVKK katmanı")
- Aynı modalda **✨ AI ile yapılandır** butonu + "AI ayarları" (details): API anahtarı (password), anonimleştirme toggle, gizlilik uyarısı.
- `aiStructureText()` / `aiConvertToLines()`: kullanıcının **kendi** Anthropic API anahtarıyla (localStorage) serbest anamnez metnini (TR veya EN) tarayıcıdan **doğrudan** Anthropic API'ye gönderir (`anthropic-dangerous-direct-browser-access` header, **model `claude-opus-4-8`**, `output_config.format` JSON schema → `{lines:[...]}`), satır formatı döndürür → textarea → **mevcut deterministik parser** kurar (klinisyen onayı korunur).
- **AI sadece metni normalize eder; grafiği test edilmiş `parseTextToFamily` kurar.**
- Review sertleştirmeleri: anahtar DOM'a auto-populate edilmez · `sk-ant-` format kontrolü · "anahtarı sil" · oturum-başına onay (sessionStorage) · "anonim yalnızca ÇIKTIYI gizler" uyarısı · 45s timeout · max_tokens 4000.

### 🔒 Güvenlik — XSS sertleştirme (`f7d1c53` içinde)
- **Gerçek aktif XSS bulundu ve kapatıldı**: kanser tipi SVG label'ında (`<text>● ${shortName}`) `<svg onload=...>` çalışıyordu. Bu **AI'a özel değil, elle girişi de etkileyen önceden var olan açıktı.**
- `fhEscapeHtml()` (global helper) ile tüm kullanıcı-girişi alanları (**isim, not, variant, hastalık, kanser tipi**) SVG + tooltip innerHTML + advanced panel + silme toast'ında escape edilir.
- Doğrulandı: kötü-niyetli payload render'ında hiç `on*` attribute / enjekte element hayatta kalmıyor.

---

## 4. Devam Eden İş — Şu An Nerede Kaldık?

### ✅ Son durum — PROJE FİİLEN TAMAMLANMIŞ
Tüm planlanan işler bitti, test edildi, **canlıda** (`5903a34`, Pages build **built** + doğrulandı). Working tree **temiz**, local = origin/main. **98/98 test.**

Tamamlananlar (hepsi canlıda): #1 aile öyküsü özeti · metin→pedigri · #2 validation (obligat taşıyıcı) · #5 genotip olasılık hesaplayıcı (prior+Bayes) · #6 penetrans/fenokopi + recurrence riski + canvas overlay (5 review bulgusu + döngüsel-ata DoS hardening düzeltildi) · güvenlik sertleştirme (stored-XSS / DoS / proto-pollution / CSV enjeksiyonu kapatıldı, jsPDF SRI-pinned) · KVKK gizlilik katmanı + AI kopyala-yapıştır · dark-tema modaller · 6 auto-layout bug fix.

### 🎯 SIRADAKİ İŞ — kritik açık iş YOK; kullanıcı yönlendirsin
İsteğe bağlı iki iş kaldı (ikisi de "nice-to-have", kritik değil):
1. **CSP meta etiketi** (derinlemesine savunma): inline-script mimarisi `'unsafe-inline'` gerektirdiğinden tam CSP zor; ama `connect-src`/`img-src` kısıtı, olası sızıntı kanallarını kapatan ek katman olabilir — **export ve AI kopyala-yapıştır akışını bozmadan dikkatli denenmeli.**
2. **#2 opsiyonel genişletme** (kullanıcı isterse): X'e bağlı resesif obligat taşıyıcı · iki etkilenmiş ebeveynin sağlam çocuğu (AR'da beklenmez) · konsanguinite + tek-kuşak vurgusu. `fhInheritancePattern()` (Özet) ile `computeValidation()` ayrı duruyor.

Aksi halde yeni bir özellik/düzeltme isteği kullanıcıdan gelsin. Önceki review dökümleri: `tasks/wi0a6odk0.output`, `tasks/ww3ta1i01.output`.

### 🤔 İptal Edilen / İstenmeyenler
- **#3 Genetik test detay alanı (ACMG)** — kullanıcı istemedi.
- **#4 Print modu + anonimleştirme** — kullanıcı istemedi (not: gizlilik anonimleştirmesi AI özelliğinde kısmen ele alındı).
- **Yol 2 backend proxy** — şimdilik BYOK seçildi; çok-kullanıcı olursa backend düşünülebilir.

---

## 5. Bilinen Sorunlar / Limitasyonlar

1. **PDF export raster** (vector değil).
2. ~~Help/Özet/Import modalları dark temada beyaz kalır~~ → `50e6724` ile düzeltildi.
3. Mobile/tablet optimize değil.
4. ~~**AI özelliği gizlilik**~~ → ÇÖZÜLDÜ: uygulama hiçbir veri göndermez; kullanıcı talimatı kendi AI aracına yapıştırır (talimat "isim yazma" kuralı içerir).
5. **AI halüsinasyon riski**: AI çıktısı düzenlenebilir textarea'da gösterilir (klinisyen onayı zorunlu adım), doğrudan pedigree'ye dönüşmez. Sistem prompt "faithful, do not invent" diyor.
6. ~~CSV `c.type` escape~~ ve ~~stored-XSS / coordinate injection / proto pollution / DoS~~ → **`d3f8a53` ile KAPATILDI** (bkz. bölüm 3 güvenlik). Güvenilmeyen veri artık `sanitizeImportedFamily()` (loadFamilyData) + tüm sink'lerde `fhEscapeHtml` ile temizleniyor; CSV formül-enjeksiyonu nötr.
7. **Kalan güvenlik ürün kararı**: yalnızca CSP meta yok (bölüm 4).
7. Dosya boyutu ~9100 satır / ~440KB.

---

## 6. Önemli Dosya Yolları ve Yapı

### Dizin
```
/Users/ozanvural/claude code/pedigree-app/
├── index.html          ← TEK ANA DOSYA (~9100 satır)
├── HANDOFF.md          ← Bu dosya
├── .claude/launch.json ← Preview: "Pedigree App", port 5175
└── .git/
```

### Yeni eklenen JS fonksiyonları (bu oturum, script sonuna yakın)
```
# Aile öyküsü özeti
generateFamilyHistory, fhInheritancePattern, fhBuildIdMap, fhRomanGen,
fhSexWord, fhIsAffected, fhPhenotypeText, fhLabel,
openSummaryModal / closeSummaryModal / copySummary

# Metinden pedigri (deterministik)
parseTextToFamily, fhResolveRelationship, fhParseImportLine, fhApplyAttribute,
fhParseCancer, fhIsAttributePart, FH_CANCER_RE,
openImportModal / closeImportModal / buildFamilyFromText / loadImportExample / importShowStatus

# AI yardımcısı (kopyala/yapıştır — veri göndermez)
aiStructureText, aiConvertToLines,
copyAiPrompt, fhBuildAiPrompt(freeText), fhCleanPastedLines(text), fhCopyToClipboard (Clipboard API → execCommand yedeği), fhShowManualCopy
(eski aiStructureText/aiConvertToLines/fhGet|Save|ClearAnthropicKey KALDIRILDI)

# Güvenlik
fhEscapeHtml(s)  ← global; SVG/tooltip/panel/toast'ta kullanıcı verisi basmadan önce ÇAĞIR
sanitizeImportedFamily(data) → loadFamilyData içinde çağrılır; güvenilmeyen JSON'u
                               allowlist + tip coercion ile yeniden kurar (XSS/DoS/proto pollution kalkanı)
fhStr / fhNumOrNull / fhIntOrNull / fhSafeId / fhCoordOrNull → coercion yardımcıları
csvEscape(val) → CSV alanını formül-enjeksiyonuna karşı da nötralize eder

# Validation / Klinik muhakeme motoru (#2)
computeValidation()       → {errors, warnings, observations}; her bulgu {code, text, action?}
                            (code dile bağımsız/test için; text currentLang'a göre yerel)
updateValidationPanel()   → #validationPanel'i render eder (esc + sev-error/warn/info + info-only)
applyObligateCarriers(ids)→ verilen ebeveynleri carrier işaretler (tek undo, klinisyen tetikler)
```

### Programatik aile kurma (yeni özellikler bunu kullanır)
```
clearAllSilent()  → familyData sıfırla (mode korunur)
setMode('rare'|'cancer')
addMemberDirect(name,sex,gen,age,affected,carrier,deceased,proband,diseases[],twinType,twinPId,note,abort,customX,customY) → id döner
addMemberWithCancers(sex,gen,name,age,deceased,proband,cancers[],variant,note) → id döner
familyData.partnerships.push({partner1,partner2,consanguinity,divorced})
familyData.parentChildLinks.push({parent1,parent2,childId})
updateUI(); renderPedigree();
saveState(action,detail)  → DEĞİŞİKLİKTEN ÖNCE çağır (undo snapshot)
loadFamilyData(data)      → {members,partnerships,parentChildLinks,diseases(array),nextId,mode,title} alır; setMode+updateUI+render yapar; tek undo için saveState'i ÖNCE çağır
customX:null → auto-layout (computeLayout)
```

### LocalStorage / SessionStorage Anahtarları
```
pedigreeApp_data_v1, _theme, _lang, _tourSeen_v1, _labelMode,
_leftPanelCollapsed, _legendVisible, _textScale
pedigreeApp_kvkkAck_v1          → KVKK bildirimi görüldü (ilk açılışta 1 kez, turdan önce)
(pedigreeApp_anthropicKey / pedigreeApp_aiPrivacyAck → açılışta silinir)
```

### Repo
- **Owner:** Farmakeus · **Repo:** `Farmakeus/pedigree-app` · **Branch:** `main`
- **Live:** https://farmakeus.github.io/pedigree-app/
- **Son commit (canlı):** `5903a34` (KVKK gizlilik katmanı + AI kopyala-yapıştır). Öncekiler: `50e6724` (dark-tema modaller), `e25d4eb` (6 auto-layout bug fix), `8f3b522` (olasılık motoru sertleştirme + #6 review bulguları). **Hepsi PUSH EDİLDİ, Pages build built, canlı doğrulandı. Working tree temiz, local = origin/main.**

---

## 🎬 Yeni Session Başlangıcı İçin Hızlı Komut

```bash
cd "/Users/ozanvural/claude code/pedigree-app"
git log --oneline -10
/opt/homebrew/bin/node -e "
const fs=require('fs');const html=fs.readFileSync('index.html','utf8');
const m=[...html.matchAll(/<script>([\\s\\S]*?)<\\/script>/g)].pop();
try{new Function(m[1]);console.log('JS syntax OK');}catch(e){console.log('ERR:',e.message);}
"
```
Preview: `mcp__Claude_Preview__preview_start` "Pedigree App" → http://localhost:5175/
Console'da: `runAllTests().allPassed` → `true` olmalı (100 test).

**Önemli notlar:**
- Kullanıcı **Türkçe** konuşur. UI TR/EN tam çeviri.
- **Single source of truth: `familyData`** — yeni feature eklerken bu kuralı bozma.
- **safeRender()** kullan; **i18n tuzağı**: ikon+metin butonlarda metin AYRI `<span data-i18n>` içinde.
- **Kullanıcı tercihi**: emoji yerine **Lucide-style SVG ikon**; **basit/mevcut pattern'leri** tercih eder.
- **XSS**: SVG/innerHTML'e kullanıcı verisi basarken **`fhEscapeHtml()`** kullan.
- **git push iki tuzak:** (1) sandbox'ta DNS'e takılabilir → `dangerouslyDisableSandbox: true` ile çalıştır (bazen 15s arayla birkaç retry). (2) **Push YETKİSİ:** `gh` iki hesapla girişli olabilir (`ozanvural-md` aktif + `Farmakeus`); repo **Farmakeus**'a ait, `ozanvural-md` aktifken push **403** verir. Çözüm: `gh auth switch --user Farmakeus` → `git push origin main` → `gh auth switch --user ozanvural-md` (eski aktif hesabı geri koy). Pages build'i `gh api repos/Farmakeus/pedigree-app/pages/builds/latest` ile izle.
- Her commit `Co-Authored-By` satırıyla imzalanır — **mevcut model imzanı kullan** (bu oturum: Claude Opus 4.8).
- Değişiklik sonrası `runAllTests()` + JS syntax kontrolü; commit öncesi.
- Demo bağlamı: 8-15 üyeli pedigriler; 120 kişiye kadar yerleşim ölçüldü.
