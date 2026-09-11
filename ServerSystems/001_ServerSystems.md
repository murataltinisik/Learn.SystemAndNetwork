# Sunucu Sistemler (Server Systems)

## 1. Sunucular (Servers) - Genel Tanım
- Sunucular donanımsal ve yazılımsal olarak anılırlar.
- Birden fazla işi **en az sürede** yapabilmek için tasarlanmış **performans odaklı** donanım ve işletim sistemleridir.
- Mimarileri; İşlemler sırasındaki darboğazı **(bottleneck)** en az indirmek ve **yüksek erişebilirlik (high availability)** sağlamak amaçlıdır.
- **Isı, sıvı ve nem** değerleri kontrollü ortamlarda, **kabinetler** içerisinde tutulurlar.

## 1.1 Yükseklik Birim: U (Unit)
- Sunucu yükseklikleri **U (Unit)** ile ifade edilir -> 1U, 2U, 3U, 12U vb.
- **1U = 4.4 cm**

## 2. Sunucu Boyut Türleri
| Tip | Yön | Özellikler |
| --- | --- | --- |
| **Rack-Mount** | Yatay | Kabinetlerin içine yatay konurlur. **Genelde 2U;** 1U ve 4U olanlarıda vardır. |
| **Tower** | Dikey | Kabinetlere **uygun değildir.** Rack Tipi sunucular kadar **verimli ve güvenli değildir. (Sistem açığı olarak değil, performans ve depolama amacıyla)**. |
| **Blade** | Dikey | Birden fazla sunucunun **bir şasde** görev yaptığı sunucu türüdür. **Performans ve depolama odaklı** kullanılır. Genelde **10U yani 44 cm'dir.** |

## 3. Sunucu Parçaları
| # | Parça | # | Parça |
| --- | --- | --- | --- |
| **1** | HDD/SSD'ler | **11** | Üst Kapak |
| **2** | Ön Led'ler | **12** | Dahili M2 SSD sürücü |
| **3** | Disk Slotları | **13** | PCI-E Kart |
| **4** | Kapasitör | **14** | RAID Kontrolcüsü |
| **5** | Fanlar | **15** | PCI-E Kart |
| **6** | Anakart | **16** | PCI-E Kart |
| **7** | İşlemci ve Soğutucusu | **17** | PCI-E Basamakları |
| **8** | Batarya/Pil | **18** | RAM'ler |
| **9** | Dahili USB Sürücüsü | **19** | PSU'lar |
| **10** | Hava Bölmesi | **** |  |

## 3.1 Tower Server'a Özgü Parçalar
- **Ön Panel Kontrolleri:** Power butonu/Led, Driver Activity/Led, Network Activity LED, ID Butonu/LED, System Error Led.
- **Sürücü Yuvaları (Driver Bay) Seçenekleri:** 4x3.5" SS/HS Sürücü veya 8x2.5" HS sürücü
- **Diğer:** Ambient Thermal Sensor, USB 3.1/USB 2.0 Portları, 5.25" medya yuvaları (optik/tape sürücü), kilitli ön kapak.
- **Anakart Tarafı:** Çift CPU + 12'şer DIMM slotu, PCIe SLotları (CPU başıan gruplu) hot-swap Fanlar, HDD sürücü yuvaları.

## 3.2 Blade Server'a özgü parçalar
- Hot-Swap sürücü yuvaları, POWER & KVM Kontrolleri/Led'leri.
- Her modüle: **Processor 1/2, bellek (memory), CIOv connector, CFFh connector, USB connector, 10Gb interposer.**

## Question Notes
1. HotSwap, HotPlug parçalar kırmızı, mavi gibi renkler ile belirtilir.
2. Diskler; HotPlug, HotSwap özellikle olabilirler.
3. HotPlug, HotSwap donanımların değiştirilmesi veya takılması için sunucunun durdurulması gerekmez.
4. PDU, kabinet içerisinde bulunan güç dağıtım ünitesidir. Priz Şeklindedir.