# Bellek (RAM & ROM), BIOS/CMOS/POST ve USB

## 1. Bellek (Memory)
Bellekler; **Hızlı erişim**, **sabit bilgi** ve **açılış süreçleri** için kullanılır. İki ana türü vardır:
`RAM` ve `ROM`.

### 1.1 RAM (Random Access Memory)
- İşlemcinin hesapları için kullandığı **hızlı fakat geçici** veri deposudur.
- Veriyi **elektiriksel ortamda geçici** olarak saklar -> **güç kesilince veriler silinir.**

### 1.1.1 Çalışma Prensibine Göre (2 Tür)
| TÜR | ÖZELLİK |
| --- | --- |
| **Statik Ram** | Güç tazelemeye gerek duymaz. Pahalıdır. İşlemci içi L1/L2 Cache statik RAM'dir. |
| **Dinamik Ram** | Veri **kapasitörlere** saklanır -> **sürekli tazelenmesi gerekir.** Sistemin ana **belleğidir. ECC** (Error Correcting Code) ile hata denetmi yapılabilir. |

### 1.1.2 Yapısına Göre (3 Tür)
| TÜR | PİN | BANK GENİŞLİĞİ | AÇIKLAMA |
| --- | --- | --- | --- |
| **SIMM** | 30/72 | 16/32 | Tek taraflı veri yolu, **çift olarak kullanılmak zorundadır**, günümüzde kullanılmaz. |
| **DIMM** | 184 | 64 | Çift taraflı veri yolu, **tek başına kullanılabilir**, en yaygın. |
| **RIMM** | 184 | 16 bit, 800 Mhz | Hızlı ama **pahlıdır**, yaygınlaşamamıştır. |

### 1.1.3 Çeşitlerine Göre (7 Tür)
| Çeşit | Slot | Bant | Hız | Notlar |
|---|---|---|---|---|
| **EDO** | SIMM | — | 50–70 ns | Pentium II'ye kadar kullanıldı. |
| **SDRAM** | DIMM | 64 bit | 66/100/133 MHz | Sistem veri yolu hızında çalışır. |
| **DDR-SDRAM** | DIMM | 64 bit | 400 MHz, 1.6 GB/s | SDRAM'in **2 katı** hızlı; **Double Pumping** (hem yükselen hem alçalan darbe). |
| **RDRAM** | RIMM | 16 bit | 800 MHz | Double Pumping var; pahalı. |
| **DDR2-SDRAM** | DIMM | 64 bit | 800 MHz, 6.4 GB/s | DDR'ye göre **2 kat hızlı**, daha az güç (1.8V). |
| **DDR3-SDRAM** | DIMM | 64 bit | 1600 MHz, 12.8 GB/s | DDR2'ye göre **2 kat hızlı**, 1.5V, mobil cihaza uygun. |
| **DDR4-SDRAM** | — | — | 3200 MHz | 2011 Samsung; **%40 performans↑, %50 güç↓**; 1.2V; **geriye dönük uyumlu değil.** |

### 1.1.4 Ekran Kartlarında Kullanılan RAM'ler
| Tür | Özellik |
| --- | --- |
| **VRAM** | Dual Port (aynı anda okuma/yazma). |
| **WRAM** | VRAM gibi Dual Port, VRAM'den %25 daha hızlı |
| **SGRAM** | Okuma/Yazma Performansına özel geliştirilmiştir. |

## 1.2 ROM (Read Only Memory)
- Veri **yazılımsal ve kalıcı** olarak saklar -> **güç kesilse de veri silinmez.**
- Her bilgisayar kartı üzerinde üreticinin yazılımını içeren bir ROM bulunur.
| Tür | Yazma | Silme |
| --- | --- | --- |
| **ROM** | Sadece üretimde 1 kez yazılır. | Değiştirilemez. |
| **PROM** | Kullanıcı tarafından 1 kez yazılabilir | Değiştirilemez. |
| **EPROM** | Kullanıcı tarafından **birden fazla** yazılabilir. | **Ultraviyole ışın** ile silinir. |
| **EEPROM** | Birden fazla yazılabilir | **Elektirk** silinir. |
| **FLASH ROM** | EEPROM türev, **daha hızlı** | Elektirik ile silinir, **Flash Disk** olarak yaygın. |

## 2. BIOS / CMOS / POST / Shadowing
- BIOS (Basic Input Output System): içinde yazılım olan bir **ROM** türüdür.
    - Anakart üzerindeki kaynakları yönetir.
    - **Donanım ile işletim sistemi arasında ki köprüdür.**
    - Bilgiler **CMOS**'ta tutar; bilgisayar kapalıyken bu bilgii BIOS Pili ile saklar.
    - Anakart marka/modeline göre açılışta genelde **DEL** veya **F2** tuşuyla girilir.

### 2.1 BIOS'un 3 Temel Görevi
| Görev | Açıklama |
| --- | --- |
| **CMOS** | Açılışın hangi sürücüden yapılacağı bilgisini tutar. |
| **POST (Power on selft test)** | İşlemci, bellek ve ekran kartının çalışırlık tetsini yapar. |
| **Shadowing** | İşlemcinin ilk çalışması için gereken biglileri diskten alıp belleğe koyar. |

### 2.2. BIOS Ses (Bip) Hata Kodları
 
| Ses | Anlamı |
|---|---|
| Sürekli ses | Güç kaynağı arızası |
| Birçok kısa bip | Anakart arızası |
| 1 uzun ses | Bellek tazelenmesinde hata |
| 1 uzun + 1 kısa | Anakart veya BIOS çipi arızası |
| 1 uzun + 2 kısa | Ekran kartı arızası |
| 2 uzun + 1 kısa | RAMDAC arızası |
| 2 kısa | Bellek parity hatası |
| 3 kısa | Belleğin ilk 64 KB'lık bölümünde hata |
| 4 kısa | Timer hatası |
| 5 kısa | İşlemci hatası |
| 6 kısa | Klavye işlemcisi hatası |
| 8 kısa | Ekran kartı belleğinde okuma/yazma hatası |
| 9 kısa | BIOS RAM hatası |
| 10 kısa | CMOS okuma-yazma hatası |
| 11 kısa | Tampon bellek hatası |
 
## 3. USB (Universal Serial Bus)
- Tüm bağlantı tipleri için **en uyumlu** bağlantı noktasıdır.
- **Tak-Çalıştır (Plug in Play)** uyumludur.

## 3.1 USB Versiyonları ve Hızları
| Versiyon | Yıl | Hız |
| --- | --- | --- |
| **1.0** | 1996 | 1.5 MB/s |
| **2.0** | 2001 | 60 MB/s |
| **3.0 (Mavi Renk)** | 2011 | 625 MB/s |
| **3.1** | 2014 | 1.22 GB/s |
| **3.2** | 2017 | 2.60 GB/s |

## 3.2 Diğer Tenkik Detaylar
- USB 3.0 rengi: **mavi**
- Çıkış Gerilimi: 5 VOLT
- Ideal Kablo uznlugu: 5 metee

## ÖZET
- **RAM:** geçici, hızlı; yapı (SIMM,DIMM,RIMM), çeşit (EDO-DDR4).
- **ROM:** Kalıcı; ROM, PROM, EPROM, EEPROM, Flash ROM dur.