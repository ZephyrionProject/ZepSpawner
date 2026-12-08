# ZepSpawner

![Minecraft](https://img.shields.io/badge/Minecraft-1.20%2B-2ea043?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Paper%20%2F%20Purpur-3b82f6?style=flat-square)
![Java](https://img.shields.io/badge/Java-21%2B-f59e0b?style=flat-square)
![Lisans](https://img.shields.io/badge/Lisans-T%C3%BCm%20Haklar%C4%B1%20Sakl%C4%B1d%C4%B1r-64748b?style=flat-square)

SuperiorSkyblock2 sunucuları için tasarlanmış ada bazlı spawner yönetim eklentisi. Sanal depo, seviye yükseltme, vergi sistemi, parça (fragment) tarifleri ve hologram desteğiyle lag oluşturmadan yüksek ölçekli üretim sağlar.

> Bu depo yalnızca tanıtım ve bilgilendirme amaçlıdır. Eklentinin kaynak kodları ve derlenmiş `.jar` dosyası bu depoda yer almaz.

## Özellikler

- **Ada Bazlı Spawner Limiti:** SuperiorSkyblock2 adalarına özel spawner sınırlandırması ve yönetici bypass desteği.
- **Sanal Depo ve Üretim:** Mob doğurmadan doğrudan sanal depoya üretim yapabilen performans dostu üretim döngüsü.
- **Yükseltme ve Parça (Fragment) Sistemi:** Kademeli spawner yükseltmeleri ve parça birleştirerek yeni spawner üretme menüsü.
- **Vergi ve Kilit Yönetimi:** Ekonomi dengesi için yapılandırılabilir vergi sistemi ve ada içi spawner yönetim menüleri.
- **Hologram ve WildStacker Uyumu:** Display tabanlı veya FancyHolograms entegrasyonlu bilgi hologramları; WildStacker uyumlu `/ws` komutu.
- **SQLite Depolama:** Verilerin güvenli ve düzenli saklanması için dahili SQLite veritabanı ve YAML geçiş desteği.

## Gereksinimler ve Uyumluluk

| Bileşen | Durum |
| :--- | :--- |
| Paper / Purpur 1.20+ | Zorunlu |
| Java 21+ | Zorunlu |
| SuperiorSkyblock2 | Zorunlu |
| Vault | Opsiyonel (ekonomi, yükseltme ve vergi işlemleri) |
| WildStacker | Opsiyonel (spawner entegrasyonu) |
| FancyHolograms | Opsiyonel (hologram sağlayıcısı) |

## Komutlar

| Komut | Kısaltmalar | Açıklama | Yetki |
| :--- | :--- | :--- | :--- |
| `/spawner` | `/spawnerlar`, `/zs` | Spawner ana menüsünü açar | `zepspawner.use` |
| `/ws give <oyuncu> <tür> <miktar>` | `/wildstacker` | WildStacker uyumlu spawner verir | `zepspawner.admin` |

## Yetkiler

| Yetki | Açıklama | Varsayılan |
| :--- | :--- | :--- |
| `zepspawner.use` | Spawner menülerini açma | Herkes |
| `zepspawner.admin` | Yönetici komutları | OP |
| `zepspawner.bypass` | Ada spawner limitini aşma | OP |
| `zepspawner.nosilk` | Silk Touch olmadan spawner düşürme | Kapalı |

## Satın Alma ve Destek

- **Web Sitesi:** [zephyrionproject.com](https://zephyrionproject.com)
- **GitHub:** [github.com/ZephyrionProject](https://github.com/ZephyrionProject)

---

© Zephyrion Project. Tüm hakları saklıdır. İzinsiz kopyalanamaz, dağıtılamaz veya yeniden paylaşılamaz.
