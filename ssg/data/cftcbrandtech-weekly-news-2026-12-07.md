# CFTCbrandtech Haftalık Dijital Rapor
2026-12-07
30 Kasım–6 Aralık 2026 haftasında Search Console ölçüm kapsamı, Shopify ödeme ve teslimat seçenekleri, lokalizasyon, entegrasyonlar ve Cyber Monday sonuçları öne çıktı. Bu taramada Meta Ads ve GA4 için yüksek etkili yeni bir resmî duyuru, Türkiye ve İngiltere için bağımsız bir yerel güncelleme doğrulanamadı. Test planı, mağazaların kendi verileriyle uygulayabileceği kontrolleri içeriyor.
## Göstergeler
- **ABD Cyber Monday çevrim içi harcaması** — 15,6 milyar ABD doları, yıllık %9,5 artış. Adobe Analytics’in ABD çevrim içi perakende ölçümü. [Kaynak](https://news.adobe.com/news/downloads/pdfs/2026/12/adobe-cyber-week-recap.pdf)
- **ABD perakende sitelerine yapay zekâ yönlendirmeleri** — Yıllık %91 artış. Cyber Monday’de yapay zekâ araçlarından yapılan bağlantı tıklamaları. [Kaynak](https://news.adobe.com/news/downloads/pdfs/2026/12/adobe-cyber-week-recap.pdf)
- **Shopify küresel BFCM brüt ürün hacmi** — 18,1 milyar ABD doları, yıllık %24 artış. Dünya genelindeki Shopify mağazalarının Black Friday–Cyber Monday toplamı. [Kaynak](https://www.shopify.com/news/bfcm-data-2026)

## Search Console üretken yapay zekâ raporları — P1 (2026-12-01)

Google, üretken yapay zekâ performans raporlarını doğrulanmış YouTube, Instagram, TikTok ve X mülklerine genişletti. Insights güncellemesi kademeli olarak yapay zekâ sorgu gruplarını ve gösterim payını ekliyor.

İlgili mülkleri olan markalar, arama görünürlüğünü kanal bazında daha ayrıntılı izleyebilir. Türkiye, ABD, İngiltere ve AB’de erişimi olan mülkler için geçerlidir.

**Test** — Erişimi kontrol edin ve 28 günlük başlangıç verisi çıkarın. Ürün ve içerik sayfalarını ayrı inceleyin, web mülkünün verilerini GA4 organik satışlarıyla sayfa düzeyinde karşılaştırın.

**KPI** — Yapay zekâ gösterimleri, Tıklamalar, CTR, Organik gelir.

[Google Search Central — Search Console üretken yapay zekâ raporları](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights)

## Masaüstünde Apple Pay kapsamı — P1 (2026-12-04)

Apple Pay etkin olan Shopify mağazalarında uygun müşteriler Chrome, Edge ve Firefox gibi masaüstü tarayıcılarından iPhone ile QR kodu tarayarak ödeme yapabiliyor.

Ödeme seçeneğinin daha fazla tarayıcıda görünmesi, ödeme adımındaki kayıpları azaltabilir. Mağaza ve müşteri uygunluğunu pazar bazında kontrol edin.

**Test** — Her tarayıcıda Apple Pay görünürlüğünü ve QR koduyla test siparişini doğrulayın. Ödeme yöntemi ve cihaz bazında önceki dönemle karşılaştırın.

**KPI** — Ödeme başarı oranı, Ödeme adımı dönüşüm oranı, Ödeme süresi.

[Shopify Changelog — Masaüstünde Apple Pay](https://changelog.shopify.com/posts/apple-pay-available-in-checkout-on-non-safari-browsers)

## Almanya ve Fransa teslim alma noktaları — P2 (2026-12-01)

Shopify, Almanya’da DHL ve Fransa içi gönderilerde Chronopost teslim alma noktalarını ekledi. Mağazanın ilgili ülkede sipariş karşılama konumu olmalı.

Teslim alma noktaları, adrese teslim dışında bir seçenek sunarak teslimat tercihi kaynaklı kayıpları azaltabilir.

**Test** — Uygun posta kodlarında teslim alma noktasının görünürlüğünü, fiyatını ve sipariş akışını kontrol edin.

**KPI** — Teslim alma seçeneğinin kullanım oranı, Ödeme adımı dönüşüm oranı, Teslimat şikâyetleri.

[Shopify Changelog — DHL ve Chronopost teslimat noktaları](https://changelog.shopify.com/posts/offer-dhl-and-chronopost-pickup-points-in-germany-and-france)

## Otomatik çeviri kapsamı — P2 (2026-12-04)

Shopify Translate & Adapt, yeni ve güncellenen mağaza içeriğini haftalık olarak otomatik eşitleyebiliyor. Otomatik çeviri üst sınırı sekiz yayımlanmış dil.

Çok dilli Shopify mağazaları güncel ürün içeriğini farklı pazarlara daha az elle işlemle ulaştırabilir.

**Test** — Bir dilde pilot yapın. Ürün özellikleri, fiyat ve teslimat metinlerini o dili ana dili olarak konuşan bir editöre kontrol ettirin.

**KPI** — Çeviri hata oranı, Yerel dönüşüm oranı, Yayın süresi.

[Shopify Changelog — Translate & Adapt](https://changelog.shopify.com/posts/translate-adapt-auto-sync-translations-for-up-to-8-languages-1)

## Shopify entegrasyon uyumluluğu — P1 (2026-12-02 / 2026-12-03)

8 Aralık’tan itibaren Shopify, kapsam içindeki herkese açık mağaza uygulamalarının ve kuruluş dışında kurulan ilgili özel uygulamaların ağ erişimi beyanı olmadan sürüm yayımlamasını engelleyecek. 7 Aralık’tan itibaren Storefront API sepeti tüm sürümlerde teslim alma dahil birden çok teslimat grubu döndürebiliyor.

İlk değişiklik kapsamdaki uygulamaların yeni sürümlerini, ikincisi sepeti tek teslimat grubu varsayımıyla işleyen entegrasyonları etkiliyor.

**Test** — Ağ erişimi beyanı kapsamını 8 Aralık öncesi kontrol edin. Test mağazasında aynı sepette kargo ve teslim alma içeren bir sipariş deneyin.

**KPI** — Beyan durumu, API hata oranı, Ödeme adımı hata oranı.

[Shopify Developer Changelog — Uygulama güvenliği](https://shopify.dev/changelog/blog/app-security-updates-new-protections-on-the-way) · [Shopify Developer Changelog — Ağ erişimi beyanlarının kapsamı](https://shopify.dev/changelog/posts/network-access-declarations-are-now-required-for-apps-that-run-on-the-online-store) · [Shopify Developer Changelog — Sepet teslimat grupları](https://shopify.dev/changelog/posts/cart-delivery-groups-can-include-a-pickup-group)

## Cyber Monday ve yapay zekâ yönlendirmeleri — P1 (2026-12-01)

Adobe Analytics, ABD Cyber Monday çevrim içi harcamasını 15,6 milyar dolar ve yıllık artışı %9,5 olarak açıkladı. Yapay zekâ kaynaklarından ABD perakende sitelerine gelen bağlantı trafiği yıllık %91 arttı. Shopify, dünya genelindeki mağazaların Black Friday–Cyber Monday brüt ürün hacmini 18,1 milyar dolar ve yıllık artışı %24 olarak açıkladı.

Adobe ve Shopify farklı dönem ve mağaza kapsamlarını ölçüyor. Türkiye, İngiltere ve AB’de kampanya kararları için yerel sipariş ve reklam verilerini kullanın.

**Test** — Net katkı marjını, yeni müşteri edinme maliyetini ve yapay zekâ yönlendirmelerinin dönüşümünü inceleyin. İadeler netleştikçe sonuçları güncelleyin.

**KPI** — Net katkı marjı, Yeni müşteri edinme maliyeti, Tekrar satın alma oranı, Yapay zekâ yönlendirme dönüşüm oranı.

[Adobe Analytics — Cyber Monday](https://news.adobe.com/news/downloads/pdfs/2026/12/adobe-cyber-week-recap.pdf) · [Shopify — Black Friday–Cyber Monday satışları](https://www.shopify.com/news/bfcm-data-2026)

## Haftalık aksiyon planı

- **P1** — 7 Aralık — Kapsamdaki Shopify uygulamalarının ağ erişimi beyanını, karma teslimat sepetini ve uygun mağazalarda Apple Pay akışını kontrol edin. **KPI** — Beyan durumu, ödeme başarı oranı.
- **P1** — 8 Aralık — Search Console yapay zekâ raporlarının erişimini kontrol edin. GA4 satın alma kayıtlarını sipariş kayıtlarıyla mutabık hale getirin. **KPI** — Rapor erişimi, sipariş ve gelir farkı.
- **P1** — 9 Aralık — Cyber Week sipariş, iade ve reklam verilerini eşleştirip kampanya sonrası net katkı marjını hesaplayın. **KPI** — Net katkı marjı, yeni müşteri edinme maliyeti.
- **P2** — 10 Aralık — Uygun Almanya ve Fransa mağazalarında teslim alma noktalarını pilot olarak deneyin. **KPI** — Teslim alma kullanım oranı, ödeme adımı dönüşüm oranı.
- **P2** — 11 Aralık — Çeviri pilotunu ve mobil ödeme akışını kontrol edin. Örneklem yetersizse testi uzatın. **KPI** — Çeviri hata oranı, mobil ödeme adımı dönüşüm oranı.

Testlerde cihaz ve pazar kırılımını izleyin. Bir testte tek değişkeni değiştirin ve bütçe kararından önce yeterli örneklem toplayın.

## Kaynaklar ve telif

- 2026-12-01 — [Google Search Central — Search Console üretken yapay zekâ raporları](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights). Özgün Türkçe özet. Kaynak görselleri ve uzun alıntılar kullanılmadı.
- 2026-12-04 — [Shopify Changelog — Masaüstünde Apple Pay](https://changelog.shopify.com/posts/apple-pay-available-in-checkout-on-non-safari-browsers). Özgün Türkçe özet. Kaynak görselleri ve uzun alıntılar kullanılmadı.
- 2026-12-01 — [Shopify Changelog — DHL ve Chronopost teslimat noktaları](https://changelog.shopify.com/posts/offer-dhl-and-chronopost-pickup-points-in-germany-and-france). Özgün Türkçe özet. Kaynak görselleri ve uzun alıntılar kullanılmadı.
- 2026-12-04 — [Shopify Changelog — Translate & Adapt](https://changelog.shopify.com/posts/translate-adapt-auto-sync-translations-for-up-to-8-languages-1). Özgün Türkçe özet. Kaynak görselleri ve uzun alıntılar kullanılmadı.
- 2026-12-03 — [Shopify Developer Changelog — Uygulama güvenliği](https://shopify.dev/changelog/blog/app-security-updates-new-protections-on-the-way). Özgün Türkçe özet. Kaynak görselleri ve uzun alıntılar kullanılmadı.
- 2026-11-19 — [Shopify Developer Changelog — Ağ erişimi beyanlarının kapsamı](https://shopify.dev/changelog/posts/network-access-declarations-are-now-required-for-apps-that-run-on-the-online-store). Özgün Türkçe özet. Kaynak görselleri ve uzun alıntılar kullanılmadı.
- 2026-12-02 — [Shopify Developer Changelog — Sepet teslimat grupları](https://shopify.dev/changelog/posts/cart-delivery-groups-can-include-a-pickup-group). Özgün Türkçe özet. Kaynak görselleri ve uzun alıntılar kullanılmadı.
- 2026-12-01 — [Adobe Analytics — Cyber Monday](https://news.adobe.com/news/downloads/pdfs/2026/12/adobe-cyber-week-recap.pdf). Özgün Türkçe özet. Kaynak görselleri ve uzun alıntılar kullanılmadı.
- 2026-12-01 — [Shopify — Black Friday–Cyber Monday satışları](https://www.shopify.com/news/bfcm-data-2026). Özgün Türkçe özet. Kaynak görselleri ve uzun alıntılar kullanılmadı.

Kaynaklar özgün Türkçe ifadelerle özetlendi. Üçüncü taraf görselleri ve uzun alıntılar kullanılmadı.
