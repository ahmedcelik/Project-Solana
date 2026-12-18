---
title: "Aranma Seviyesi & Polis Yapay Zekası"
status: "Taslak v1.6"
icon: developer
---

![HUD ve Aranma Seviyesi Mockup](../../assets/hud-wanted-mockup.svg)

Polis yapay zekası, eski tip "her yerde anında spawn olan devriye" yaklaşımı yerine **tanık ihbarı, kamera eşleşmesi ve bölge bazlı sevk (dispatch)** prensibiyle çalışır.

---

## 5 Yıldızlı Tırmanış Tablosu

| Seviye | Müdahale Birimi | Taktik Davranış | Kaçış Koşulu |
| :---: | :--- | :--- | :--- |
| **★☆☆☆☆ (1)** | Yerel Devriye | Sözlü uyarı, yaya takip, elektroşok/kelepçe girişimi | Görüş hattından çık + 20 sn soğuma |
| **★★☆☆☆ (2)** | Palma PD Devriye | Plaka kaydı, yan yana sıkıştırma (PIT manevrası), yol kesme | Araç veya kıyafet değiştir + 45 sn soğuma |
| **★★★☆☆ (3)** | Hızlı Müdahale & Helikopter | Çivili kapan, projektörlü helikopter, termal tarama | Kapalı garaj / tünel + araç değişimi |
| **★★★★☆ (4)** | Taktik SWAT (SERT) | Zırhlı SUV, sis bombası, bina içi koordineli baskın | Şehir dışına (Mangrove / Coral Strip) çıkış |
| **★★★★★ (5)** | Eyalet Özel Birimi | Ağır zırhlı konvoy, deniz devriyesi, çoklu helikopter kuşatması | Çok aşamalı kaçış + güvenli ev soğuması |

---

## Tanık, CCTV ve İz Kaybettirme

1. **İhbar Penceresi:** Suç anında yakındaki siviller 4–6 saniye içinde telefonla 911 arar; oyuncu bu pencerede sivili korkutup ihbarı geciktirebilir veya hızla uzaklaşabilir.
2. **Araç & Kıyafet Hafızası:** Polis yalnızca *gördüğü* aracı ve kıyafeti tanır. Görüş hattı dışındayken farklı bir araca geçmek arama çemberini daraltır ve kimlik eşleşmesini sıfırlar.
3. **Bölgesel Tepki Süresi:** Palma Bay merkezinde ilk ekip 18 saniyede gelirken, Mangrove Keys bataklıklarında hava/su desteği olmadan müdahale 55+ saniye sürer.
