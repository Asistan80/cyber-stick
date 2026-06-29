# ⚔️ CYBER STICK

Neon siberpunk temalı, 10 bölümlük stick-figure dövüş/RPG macera oyunu. Sağa-sola hareket et, vur, dash yap, seviye atla ve Çekirdek Kalesi'ndeki mahkumu kurtar!

![Durum](https://img.shields.io/badge/durum-oynanabilir-39ff8f) ![Platform](https://img.shields.io/badge/platform-web%20%7C%20mobil-2fd8ff) ![Bölüm](https://img.shields.io/badge/b%C3%B6l%C3%BCm-10-ff3b6b)

---

## 🕹️ Oynanış

| Aksiyon | Kontrol |
|---|---|
| Hareket | Sol/sağ butonlar (basılı tut) veya ← → ok tuşları |
| Vuruş | Ekrana dokun/tıkla, veya VUR butonu, veya `J` tuşu |
| Zıplama | ZIPLA butonu veya boşluk/yukarı ok |
| **Dash (hamle)** | Bir yöne **hızlıca 2 kez** bas/tıkla — yoldan geçtiğin düşmanlara hasar verir ve seni geçici olarak yenilmez yapar |

Düşmanları yenerek XP topla, seviye atla, can/güç iksirleri topla ve her bölümün sonundaki mini-boss'u (ya da son bölümde final boss'u) yenerek ilerle.

## 🗺️ 10 Bölüm — Her Biri Farklı

| # | Bölge | Özel Mekanik |
|---|---|---|
| 1 | Çorak Arazi | Eğitim alanı, sade ve sakin |
| 2 | Neon Sokaklar | Hızlı düşman akınları |
| 3 | Zehirli Bataklık | 🐌 Çamur — yürüyüş hızın düşer |
| 4 | Kum Fırtınası | 🌫️ Periyodik kum sisi — görüş kısıtlanır |
| 5 | Buz Kulesi | 🗼 Kat kat tırmanma (kule mekaniği) |
| 6 | Karanlık Orman | 🌑 Karanlık — sadece yakın çevreni görürsün |
| 7 | Terk Edilmiş Fabrika | ⚠️ Yoğun diken tuzakları |
| 8 | Gökyüzü Kulesi | 🗼💨 Kule + rüzgar seni iter |
| 9 | Yeraltı Zindanı | 🌑⚠️ Karanlık + tuzaklar bir arada |
| 10 | Çekirdek Kalesi | 👑 Final boss (can yarıya düşünce öfkelenir!) + kurtarma sahnesi |

## ⚔️ Düşmanlar

Her düşman tipinin kendine özgü görünümü ve davranışı var:

- **Temel** — standart stick figure
- **Hızlı** — küçük kafa, antenler, hızlı hareket
- **Zırhlı** — köşeli kask, omuz zırhları, yüksek can
- **Elit** — elmas kafa, parlayan halka efekti (bölüm 7+)
- **Boss** — taç dikenleri, kırmızı parlayan gözler, %50 candan sonra **öfkelenir** (hız + hasar artar)

## ✨ Özellikler

- 🔥 **Combo sistemi** — art arda vurdukça hasar artar (x5'e kadar)
- 💎 **İtem/iksir sistemi** — düşmanlardan can ve güç iksirleri düşer
- 🏆 **8 başarım** — İlk Kan, Seri Katil, Dokunulmaz, Kahraman ve daha fazlası
- 📊 **İsimli skor tablosu** — seviye, bölüm ve **tamamlama süresi** ile kayıt
- ⏸️ **Duraklatma** — istediğin an oyunu durdurup ana menüye dönebilirsin
- 🔊 **Ses açma/kapama** — senkron sesler, tercih kalıcı
- 📈 **Kalıcı ilerleme** — seviyen, açtığın bölümler ve süren tarayıcıda saklanır
- 🎬 **Final cutscene** — son boss'u yenince zincirler kırılıyor, mahkum kurtuluyor
- 🎨 **Atmosferik efektler** — her bölgeye özgü dekorasyon, parallax, sis/karanlık/vinyet

## 🛠️ Teknik Detaylar

- **Tek dosyalık HTML/CSS/JS** — harici kütüphane yok, derleme adımı yok.
- Tüm oynanış ve render `<canvas>` 2D context üzerinde gerçek zamanlı.
- Ses efektleri Web Audio API ile sentezleniyor (ses dosyası yok).
- İlerleme, başarımlar ve skor tablosu `localStorage` ile cihazda saklanıyor.

### Dosya yapısı

```
cyber-stick/
├── index.html         # Oyunun tamamı (HTML + CSS + JS)
└── icons/
    ├── icon-192.png
    ├── icon-512.png
    ├── icon-512-maskable.png
    └── apple-touch-icon.png
```

## 🚀 Yerelde Çalıştırma

```bash
git clone https://github.com/asistan80/cyber-stick.git
cd cyber-stick
```

`index.html`'i bir tarayıcıda aç. Herhangi bir build aracı veya sunucu gerekmez (sesler için tarayıcının ilk tıklamayı beklemesi normaldir — bu tarayıcı politikasından kaynaklanır).

## 📝 Yol Haritası / Fikirler

- [ ] PWA desteği (Cyber Dash'teki gibi "Ana ekrana ekle")
- [ ] Ortak (global) skor tablosu için backend entegrasyonu
- [ ] Daha fazla silah/kostüm çeşidi
- [ ] Yeni bölümler / sonsuz mod

## 📄 Lisans

Bu proje kişisel/deneme amaçlı geliştirilmiştir.

---

*Claude (Anthropic) ile birlikte geliştirildi 🤖⚔️*
