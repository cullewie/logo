# cullewie logo

![cullewie logo](profil/profil-turuncu.png)

## Çizim

Logo iki parçadan oluşur: üstte F, altta V. İki parça birlikte aşağı bakan bir üçgen verir.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="8 16 73.5 74" fill="#FE6B00">
  <path d="M8 16 L78.9 16 L53.41 28 L28 28 L33.39 37.43 L22.4 42.6 Z"/>
  <path d="M81.5 28 L48 90 L28.1 53.2 L39.36 47.88 L48 63 L63.02 36.72 Z"/>
</svg>
```

- Ölçü: 73,5 × 74 birim (96 × 96 birimlik karoda)
- Köşeler keskin, kenar çizgisi yok
- Kaynak: [cullewie-s-progress](https://github.com/cullewie/cullewie-s-progress), `src/Scripts/App/web/index.html`, `FV`

## Renkler

Zemin siyah: `#000000`. Her renk koyudan açığa dört tonla geçer.

| Renk | Koyu | Orta koyu | Ana | Açık |
|---|---|---|---|---|
| Turuncu | `#1C0C00` | `#7A3300` | `#FE6B00` | `#FE6B00` |
| Turkuaz | `#02181B` | `#07525C` | `#12B5C4` | `#3FDDE4` |
| Su yeşili | `#0A1F1A` | `#2F6F5C` | `#6FCBAB` | `#9BE6CA` |
| Koyu yeşil | `#03120B` | `#08351F` | `#0F5C38` | `#1C7A4B` |

`masaustu/ucgen-turuncu.png` ara tonlarda daha koyudur: `#5E2800` ve `#D05800`. En açık tonu yine `#FE6B00`.

## Altın oran

φ = 1,618

| Dosya | Boyut | Oran |
|---|---|---|
| `kilit/kilit-*` | 1920 × 1080 | Büyük logonun yüksekliği 1080 / φ² = 412,5 px. Üstünde 412,5 px, altında 255 px boşluk var. |
| `masaustu/ufak-doseme-*` | 1920 × 1080 | Hücre 60 px, logo 60 / φ = 37 px. Her satır 37 px kayar. |
| `masaustu/altin-dikdortgen-*` | 1920 × 1080 | Altın dikdörtgen karelere bölünür. Her kare bir öncekinin 1 / φ katıdır. |
| `masaustu/ucgen-*` | 1920 × 1080 | Üçgenler yukarı ve aşağı bakarak iç içe geçer. Logo, satır yüksekliğinin 1 / √φ katıdır. |
| `masaustu/buyuk-logo-*` | 1920 × 1080 | Büyük logonun yüksekliği 1080 / φ = 667 px. 24 px'lik hücrelerdeki küçük logolardan oluşur. |
| `masaustu/buyuklu-kucuklu-*` | 1920 × 1080 | Logoların %61,8'i büyük, %38,2'si küçüktür. |
| `profil/profil-*` | 1080 × 1080 | Logonun yüksekliği 1080 / φ = 667 px. Daire kırpmaya göre yerleştirilmiştir. |
