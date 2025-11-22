# Matematik Uzayı SVG Karakterler ve İkonlar

Bu proje, "Matematik Uzayı" (MATEMİK UZAYI) çocuk eğitim uygulaması için tasarlanmış SVG formatındaki tüm karakterleri ve ikonları içermektedir.

## Proje Yapısı

```
svgTemplate/
├── characters/         # Karakter SVG dosyaları
├── icons/             # Navigasyon ikonu SVG dosyaları
├── decorations/       # Dekoratif öğe SVG dosyaları
└── README.md          # Bu dosya
```

## SVG Dosyaları

### 📁 Characters (Karakterler)

#### Uzay Karakterleri
- `astronaut.svg` - Astronot karakteri (beyaz uzay elbisesi, mavi kask)
- `cat-space.svg` - Uzay kasklı mavi kedi
- `dog-star.svg` - Yıldız detaylı sarı köpek
- `monster-moon.svg` - Ay şeklinde mavi canavar

#### Buton Karakterleri
- `owl.svg` - Turuncu baykuş (DERSLER butonu için)
- `dice-game.svg` - Yeşil zar/oyun karakteri (OYUNLAR butonu için)
- `lion.svg` - Sarı aslan (PROFİL butonu için)
- `gear-character.svg` - Mor dişli karakter (AYARLAR butonu için)

### 📁 Icons (İkonlar)

#### Navigasyon İkonları
- `paw.svg` - Pati ikonu (ANA SAYFA)
- `book.svg` - Kitap ikonu (DERSLER)
- `gamepad.svg` - Oyun kolu ikonu (OYUN)
- `settings.svg` - Dişli ikonu (AYARLAR)

### 📁 Decorations (Dekorasyonlar)

#### Uzay Teması
- `star.svg` - Sevimli yıldız karakteri (gülen yüzlü)
- `planet.svg` - Turuncu gezegen (halkalı)
- `rocket.svg` - Mavi-kırmızı roket

#### UI Öğeleri
- `cloud.svg` - Beyaz bulut dekorasyonu
- `start-button.svg` - BAŞLA butonu şablonu
- `banner.svg` - Üst banner/tabela şablonu

## Özellikler

- ✅ Tüm SVG dosyaları vektör formatında (ölçeklenebilir)
- ✅ Temiz ve optimize edilmiş kod
- ✅ Çocuklara uygun sevimli tasarım
- ✅ Tutarlı renk paleti
- ✅ Kolay özelleştirilebilir
- ✅ Web ve mobil uyumlu

## Renk Paleti

| Renk Adı | Hex Kodu | Kullanım Alanı |
|----------|----------|----------------|
| Mavi (Ana) | #5DADE2, #7EC8E3 | Kedi, roket, canavar |
| Sarı | #F9D976, #FFCB6B | Yıldız, köpek, aslan |
| Turuncu | #E67E56, #F5A962 | Gezegen, baykuş, buton |
| Mor | #9B6FBC, #A77BCA | Dişli karakter |
| Yeşil | #7EC85C, #95D97C | Zar/oyun |
| Koyu Mavi | #4A5B7C | Banner, detaylar |
| Beyaz | #FFFFFF | Bulut, ikonlar |

## Kullanım

### HTML'de Kullanım

```html
<!-- Doğrudan img etiketi ile -->
<img src="characters/astronaut.svg" alt="Astronot" width="100">

<!-- SVG inline olarak -->
<object data="icons/paw.svg" type="image/svg+xml"></object>
```

### CSS'de Arka Plan Olarak

```css
.icon {
  background-image: url('icons/star.svg');
  background-size: contain;
  background-repeat: no-repeat;
}
```

### React/Vue'de

```jsx
// React
import AstronautIcon from './characters/astronaut.svg';

function MyComponent() {
  return <img src={AstronautIcon} alt="Astronot" />;
}
```

## Özelleştirme

SVG dosyaları metin editöründe açılabilir ve renkleri değiştirilebilir:

```xml
<!-- Renk değiştirme örneği -->
<circle cx="50" cy="50" r="20" fill="#5DADE2"/>
<!-- İstediğiniz renge değiştirin -->
<circle cx="50" cy="50" r="20" fill="#FF6B6B"/>
```

## Lisans

Bu SVG karakterleri "Matematik Uzayı" projesi için özel olarak tasarlanmıştır.

## Güncellemeler

### Versiyon 1.0
- ✅ 8 ana karakter
- ✅ 4 navigasyon ikonu
- ✅ 7 dekoratif öğe
- ✅ Toplam 19 SVG dosyası

## Teknik Detaylar

- **Format**: SVG (Scalable Vector Graphics)
- **Boyutlar**: Esnek (viewBox kullanımı)
- **Tarayıcı Desteği**: Tüm modern tarayıcılar
- **Dosya Boyutu**: Her dosya ~1-3 KB

## Katkıda Bulunma

Yeni karakter veya iyileştirme önerileri için lütfen issue açın veya pull request gönderin.

---

**Not**: Tüm karakterler çocuklara yönelik eğitim uygulaması için tasarlanmıştır ve sevimli, dostane görünüme sahiptir.
