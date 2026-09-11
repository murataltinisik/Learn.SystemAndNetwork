# Final Introduction Computer

## Depolama Üniteleri (Storage) ve Güç Üniteleri (PSU)

### 1. Depoloma Üniteleri
Depolama üniteleri; stabil erişim, kalıcı bilgi ve veri depolama amacıyla kullanılmaktadır.

### 2. Sabit Disk Sürücüler (HDD)

#### 2.1 Fiziksel Yapı
- Veriler **manyetik ortamda** saklanır.
- Toz geçirmez kutu içinde; **plakalar, okuma-yazma kafaları** ve bunları kontrol eden **elektronik kart** bulunur.
- Boyutları: 3.5", 2.5", 1.8" 

#### 2.2 RPM (Devir Hızı)
- Plakaların dakikadaki dönüş hızına **RPM (Revolutions per minute)** denir.
- Yayın Değerler: 5400, 7200, 10000, 15000
- **RPM yüksek olan disk** veriye daha hızlı bir erişim sağlar.

#### 2.3 Okuma-Yazma İşlemi
- Okuma yazma kafaları plakalara **temas etmez**.
- Kafalara güç verilince uçları **mıknatıslanır** ve demir oksitleri yönlendirir.
- Veri **sırayla değil, boş alanlara rastgele** yazılır.
- Yazılı veriye ulaşmak için **Disk Yerleşim Tablosu**'ndan konum bilgisi alınır.

#### 2.4 Adresleme Terimleri
| Terim | Açıklama | Yön |
| --- | --- | --- |
| **İz (Track)** | Plaka yüzeyindeki çemberler arasında ki alan. | YATAY |
| **Sektör (Sector)** | Plakanın merkezindeki dışa doğru oluşan iz parçaları. | DİKEY |
| **Küme (Cluster)** | Sektörler üzerinde formatlama/dosya sistemine göre oluşturulan bölümler. | --- |

#### 2.5 Performansı Etkileyen Faktörler
| Faktör | Açıklama |
| --- | --- |
| **İlk Erişim Hızı** | Veriyi aramaya başlarken geçen süre - düşük olmalı. |
| **Okuma-Yazma Hızı** | Veri dağınıklığıyla doğru orantılı; **Disk Birleştirme (Defragmentation)** ile iyileştirilir. |
| **Dönüş Hızı (RPM)** | Yüksek RPM -> Daha hızlı erişim. |

#### 2.6 Arayüzler (Interface)
| Arayüz | Detay |
| --- | --- |
| **EIDE (Enhanced IDE)** | 1984, IBM, ATA Tekonolojisi. 16 bit ISA veri yolu. Versiyonlar: ATA-2/3/4, Ultra ATA, Ultra-Ata/166 vb. Maks 166 MB/s. her port için master/slave önceliklendirilmesi. Portuna 2 HDD/CD-ROM bağlanabilir. | 
| **SATA (Serial ATA)** | PATA sonrası, günümüz standardı. 7 pinli kablo. |

### 3. Katı Hal Sürücüler (SSD)
- Mekanik değil, elektronik/dijital çalışır -> ısı, ses, mekanik aşınma yoktur.
- **RAM'lerle aynı prensipte** çalışır: bellek yongaları + dahili devrelerden oluşur.
- Veri yolları her mikroçipe paralel bağlıdır -> eş zamanlı erişim
- **HIZ:** HDD ~ 150 MB/s iken SSD ~ 550 MB/s'e ulaşabilir.
- Disk Parçalanması (Fragmentation) yoktur/tolere edilir.
- **Sınırlı yazma döngüsü** vardır -> hücreler silinip yazıldıkça izolatörler yıpranır -> HDD'ye göre daha kısa ömürlü

### 4. Optik Sürücüler (CD/DVD)
- Veriler **manyetik değil, optik** ortamda depolanır -> manyetik alandan etkilenmez.
- Veri lazer ışını ile okunur/yazılır; yüzeye merkezden dışa doğru **girinti-çıkıntı** şeklinde yazılır.
- Lazer, girinti-çıkıntılardan farklı açıyla yansır -> foto diyot bu yansımayı elektirk akımına çeviri.
- Depolam birimleri: **CD-ROM, DVD-ROM**.

### 5. Flash Bellek

#### 5.1 Flash Bellek (Genel)
- 1988, Toshiba Mühendisi Dr. Fujio Masuoka tarafından geliştirilmiştir.
- Bir EEPROM çeşididir; EEPROM'dan çok daha hızlıdır.
- EEPROM -> 1 byte'lık veri siler; **Flash Bellek -> bloklar halinde** veri siler.

### 5.2 Compact Flash
- Bir flash bellek türüdür.
- **FAT32** dosya sistemini kullanır.
- **160 MB/s** okuma-yazma hızı.
- Daha hızlı olmasına rağmen yerini **SD CARD'a** bırakmıştır.

### 5.3 Secure Digital (SD Card)
- Bir flash bellek türüdür, compact flash'a göre **daha yavaş** ve **düşük kapasitelidir.**
- Küçük/mobil cihazlar için tasarlanmıştır.
- Boyut çeşitleri: **Mini SD, Micro SD**

## 6. Disket Sürücüler (Floppy Drive)
- 1971, IBM tarafından geliştirilmiştir.
- 1.44 MB veri depolama kapasitesi vardır.
- Veriler plastik tabaka üzerine demir oksit yönlendirilerek yazılır, silinip tekrar yazılabilir.
- **Manyetik alandan etkilen veri kaybedebilir.**