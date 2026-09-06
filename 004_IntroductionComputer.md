# Anakart (Mainboard) ve Form Faktörleri

## 1. Anakart Nedir?
**Anakart**, tüm donanımların:
- birbirleriyle **haberleşmesini**
- **kullanıcıya ulaşmasını** ve
- **dış dünyaya açılmasını**

Sağlayan taban donanımdır. Yani bir nevi **anakart sinir sistemidir.**

```
NOT: Bir bilgisayarın sahip olabileceği özellikleri anakart belirler.
```

## 2. Anakart Türleri (Form Factor)
| Form Factor | Dönem | Özellikler |
| --- | --- | --- |
| **AT Form-Factor** | 1982-1990'lar | • Küçük olduğu için montajı zordur.<br>• Paralel ve seri bağlantılar ayrı kablolandırılır.<br>• Soğutma sistemi gelişmiş değildir.<br>• Elektriği otomatik olarak kesmez. |
| **ATX Form-Factor** | AT Sonrası | • Soğutma amacıyla AT standardı üzerine geliştirilmiştir.<br>• Büyük ve montajı kolaydır. <br>• Paralel ve seri bağlantıları tümleşiktir. <br>• Soğutma sistemi geliştmiştir. <br>• Elektiriği otomatik olarak **kesebilir.**|

### 2.1 ATX'inn Alt Türleri (Boyuta Göre)
Günümüzde ATX standartının kendi içinde farklı boyut varyasyonları varıdr. (büyükten > küçüpe)
```
EATX -> ATX -> Micro-ATX -> Mini-ITX
```

## 3. Anakart Üzerindeki Temel Bileşenler
| Bileşen | Açıklama |
| --- | --- |
| **İşlemci Soketi** | CPU'nun takıldığı yuvadır. |
| **RAM SLOTLARI** | Bellek Modüllerinin takıldığı yuvalardır. |
| **PCI/PCI-E Slotları** | Ekran kartı ve diğer genişleme kartlarının takıldığı yuvarlardır. |
| **Kuzey Köprüsü (Notrh Bridge)** | Aşağıda Anlatıldı |
| **Güney Köprüsü (South Bridge)** | Aşağıda Anlatıldı |
| **BIOS Pili** | BIOS ayarlarının korunmasını sağlayan pildir. |
| **SATA/IDE Girişleri** | Depolaa birimlerinin (disk, sürücü) bağlandığı portlar. |
| **ATX Güç Bağlantısı** | Güç kaynağından anakarta enerji sağlayan konnektör. |
| **Giriş/Çıkış Portları** | USB, ses, video vb. dış dünyaya açılan portlar. |
| **Kasa Ön Panel Bağlantıları** | Güç Düğmesi, Ledler vb. kasa bağlantıları |

## 4. Yonga Seti (Chipset)
Anakart üzerindeki veri trafiğini yöneten iki ana köprüden oluşur.

### 4.1 Kuzey Köprüsü (North Bridge)
- İşlemci, Bellek, AGP slotu ve Güney Köprüsü arasındaki iletişimi sağlar.
- Bu birimlerden gelen verileri **hızlandırarak işlemci'ye** gönderir.
- İşlemciden gelen verileri de **yavaşlatarak** bu birimlere gönderir.

### 4.2 Güney Köprüsü (South Bridge)
- ISA, PCI Portu, Paralel Port, Seri Port ve depolama birimleri arasındaki iletşimi sağlar.
- Bu birimlere gelen verileri kuzey köprüsüne iletir.
- Kuzey Köprüsü'nden gelen verileri de bu birimlere aktarır.

```
NOT: Anakart Hızı, Kuzey köprüsü ve Güney köprüsü arasındaki hızdır ve bilgisayarın genel hızına doğrudan etki eder.
```


## ÖZET
- Anakart donanımlara arındaki iletişim sağlayan taban bileşendir.
- Form-Factor'ler AT ve ATX olmak üzere iki çeşittir ve ATX kendi içerisinde 4 alt türü vardır.
- Yonga Seti iki köprüden oluşur:
    - North Bridge: CPU <-> Bellek/AGP/South Bridge
    - South Bridge: ISA/PCI/Depolama <-> North Bridge
- Anakart Hızı = North Bridge - South Bridge arasındaki hızdır, sistem performansına direkt etki eder. 