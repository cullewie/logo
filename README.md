<p align="center"><img src="img/banner.webp" width="840" alt="cullewie"></p>

cullewie logosu ve bu logoyla hazırlanmış duvar kağıtları, kilit ekranları ve profil resimleri. [cullewie's apps](https://github.com/cullewie/cullewie-s-apps) temaları bu resimleri kullanır.

## Duvar kağıtları

<p align="center"><img src="img/masaustu.webp" width="824" alt="Beş duvar kağıdı, dört renkte"></p>

Soldan sağa: `ucgen`, `ufak-doseme`, `altin-dikdortgen`, `buyuk-logo`, `buyuklu-kucuklu`. Hepsi 1920 × 1080, [`masaustu/`](masaustu) klasöründe.

## Kilit ekranı ve profil resmi

<p align="center"><img src="img/kilit-profil.webp" width="532" alt="Kilit ekranları ve profil resimleri, dört renkte"></p>

Kilit ekranları 1920 × 1080, [`kilit/`](kilit) klasöründe. Profil resimleri 1080 × 1080, [`profil/`](profil) klasöründe.

## Renkler

Zemin siyahtır: `#000000`. Her renk koyudan açığa dört tonla geçer.

| Renk | Koyu | Orta koyu | Ana | Açık |
|---|---|---|---|---|
| Turuncu | `#1C0C00` | `#7A3300` | `#FE6B00` | `#FE6B00` |
| Turkuaz | `#02181B` | `#07525C` | `#12B5C4` | `#3FDDE4` |
| Su yeşili | `#0A1F1A` | `#2F6F5C` | `#6FCBAB` | `#9BE6CA` |
| Koyu yeşil | `#03120B` | `#08351F` | `#0F5C38` | `#1C7A4B` |

`ucgen-turuncu.png` ara tonlarda daha koyudur: `#5E2800` ve `#D05800`.

## Çizim

Logo iki parçadır: üstte F, altta V. İkisi birlikte aşağı bakan bir üçgen verir. Köşeler keskindir, kenar çizgisi yoktur.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="8 16 73.5 74" fill="#FE6B00">
  <path d="M8 16 L78.9 16 L53.41 28 L28 28 L33.39 37.43 L22.4 42.6 Z"/>
  <path d="M81.5 28 L48 90 L28.1 53.2 L39.36 47.88 L48 63 L63.02 36.72 Z"/>
</svg>
```

Yerleşimler altın orana (φ = 1,618) göredir:

| Resim | Oran |
|---|---|
| `kilit` | Logolar ekranın altın noktası çevresine altın açıyla (137,5°) dizilir ve dışa doğru büyür. |
| `ucgen` | Üçgenler yukarı ve aşağı bakarak iç içe geçer. Logo, satır yüksekliğinin 1 / √φ katıdır. |
| `ufak-doseme` | Hücre 60 px, logo 60 / φ = 37 px. Her satır 37 px kayar. |
| `altin-dikdortgen` | Altın dikdörtgen karelere bölünür. Her kare bir öncekinin 1 / φ katıdır. |
| `buyuk-logo` | Büyük logonun yüksekliği 1080 / φ = 667 px. 24 px'lik hücrelerdeki küçük logolardan oluşur. |
| `buyuklu-kucuklu` | Logoların %61,8'i büyük, %38,2'si küçüktür. |
| `profil` | Logonun yüksekliği 1080 / φ = 667 px. Daire kırpmaya göre yerleştirilmiştir. |
