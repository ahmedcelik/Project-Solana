---
title: "Sürüş Fiziği & Araç Ekosistemi"
status: "Onaylı v1.5"
icon: developer
---

Project Solana'da sürüş deneyimi **"Ağırlığı Hissedilen Simcade"** prensibine dayanır: her araç sınıfının kütle transferi, süspansiyon esnemesi ve yol tutuş sınırı oyuncuya net ama erişilebilir bir kontrol sunar.

---

## Temel Fizik Parametreleri

- **Yüzey Tepkisi:** Kuru asfalt, yağmurda göllenmiş asfalt (*hydroplaning*), sahil kumu ve bataklık çamuru için ayrı sürtünme eğrileri kullanılır.
- **Hasar & Performans İlişkisi:** Jant yamulması, lastik patlaması ve radyatör hasarı yalnızca görsel değil, direksiyon çekmesi ve hızlanma kaybı olarak doğrudan sürüşe yansır.
- **Hava & Deniz Araçları:**
  - *Airboat:* Mangrove Keys'in 30 cm derinliğindeki sığ kanallarında yüksek çeviklikle drift yapabilir.
  - *Sürat Teknesi & Jet Ski:* Dinamik dalga yüksekliği (Beaufort ölçeği) zıplama ve pervane kavitasyonunu belirler.
  - *Deniz Uçağı:* Coral Strip köprüleri arasında alçak irtifa kaçışları için idealdir.

---

## Araç İçi İnteraksiyon & Modifikasyon

- Farları kapatarak gece polis devriyelerinden gizlenme (*Stealth Cruise*).
- Bagaj açma/kapama ile ağır ekipman değişimi.
- Mekanik garajlarda yalnızca kozmetik değil; süspansiyon sertliği, patlamayan lastik, plaka değiştirici ve ECU haritası gibi fonksiyonel yükseltmeler.
