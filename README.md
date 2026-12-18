# Project Solana — Game Design Document (GDD)

![Project Solana Key Art](assets/key-art-palma-bay.svg)

> **Codename:** `Project Solana`  
> **Tür:** Açık Dünya Aksiyon-Macera / Suç Draması  
> **Format:** [Reji](https://github.com/ahmedcelik/Reji) uyumlu, Git tabanlı Markdown + YAML GDD & Sprint deposu.

---

## Kısa Özet (Elevator Pitch)

**Project Solana**, güneşle kavrulan tropikal **Solana Eyaleti**'nde geçen, çift ana karakterli modern bir açık dünya suç destanıdır. Neon ışıklı **Palma Bay** sahil şeridinden, köprülerle bağlı **Coral Strip** adalarına ve bataklık labirenti **Mangrove Keys**'e uzanan yaşayan bir haritada; **Camila Reyes** ve **Diego Mercer** ikilisinin yüksek riskli soygunlarını, dinamik polis takibini ve yeraltı ekonomisini bir araya getirir.

---

## Depo Yapısı (Reji Şeması)

```text
Project-Solana/
├── project.yaml                            # Proje metaverisi, disiplinler, sütunlar ve ekip
├── README.md                               # Genel bakış ve dokümantasyon dizini
├── assets/                                 # Konsept görseller, dünya haritası ve HUD mockup'ları
│   ├── key-art-palma-bay.svg
│   ├── world-map-solana.jpg
│   ├── hud-wanted-mockup.svg
│   └── protagonist-duo-concept.svg
├── sprints/                                # Sprint tanımları (YAML)
│   ├── sprint-01.yaml
│   ├── sprint-02.yaml
│   └── sprint-03.yaml
├── gdd/                                    # Modüler GDD belgeleri (Markdown + YAML frontmatter)
│   ├── world/
│   │   ├── solana-state-overview.md
│   │   └── dual-protagonists.md
│   ├── systems/
│   │   ├── wanted-and-police-ai.md
│   │   ├── heist-and-economy.md
│   │   └── driving-and-physics.md
│   ├── presentation/
│   │   └── art-direction-and-hud.md
│   └── audio/
│       └── radio-and-soundscape.md
└── tasks/                                  # GDD belgelerine bağlı sprint görev kartları (T-XXXX-*.md)
```

---

## GDD Dizini

| Kategori | Belge | Durum |
| :--- | :--- | :--- |
| **Dünya** | [Solana Eyaleti & Bölgeler](gdd/world/solana-state-overview.md) | Onaylı v2.0 |
| **Dünya** | [Çift Protagonist: Camila & Diego](gdd/world/dual-protagonists.md) | Onaylı v1.8 |
| **Sistemler** | [Aranma Seviyesi & Polis Yapay Zekası](gdd/systems/wanted-and-police-ai.md) | Taslak v1.6 |
| **Sistemler** | [Soygun Planlama & Yeraltı Ekonomisi](gdd/systems/heist-and-economy.md) | Taslak v1.4 |
| **Sistemler** | [Sürüş Fiziği & Araç Ekosistemi](gdd/systems/driving-and-physics.md) | Onaylı v1.5 |
| **Sunum** | [Sanat Yönetimi, Işık & HUD Mockup](gdd/presentation/art-direction-and-hud.md) | Aktif Referans |
| **Ses** | [Radyo İstasyonları & Dinamik Ses Tasarımı](gdd/audio/radio-and-soundscape.md) | Taslak v1.2 |

---

## Reji ile Açma

1. **Reji** masaüstü uygulamasını açın.
2. **Config (`Ctrl + ,`)** veya ilk açılış klasör seçicisinden bu klasörü (`Project-Solana`) seçin.
3. Kanban panosunda görev kartlarına tıklayarak bağlı GDD belgelerine doğrudan geçiş yapabilir, Markdown içeriklerini canlı düzenleyebilirsiniz.
