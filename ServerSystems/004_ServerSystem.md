# Sunucu Sistemleri: Depolama Teknolojileri (Storage Technologies)

## 1. Arayüzler (Interfaces)
### 1.1 SCSI (Small Computer System Interface)
Çevre birimi aygıtlar (disk, yazıcı, tarayıcı, yedekleme üniteleri) arasındaki iletişimi sağlamak için kullanılan **paralel** bir arayüzdür.
- 8 ila 16 adet aygıt bulunabilir.
- ATA/IDE disklerinden daha hızlıdır, **15K RPM**'e kadar çıkabilir
- **320 MB/s** bant genişliğine sabittir.
- Daha düşük arama süresi (seek time) ve daha hızlı aktarım süresine sahitir.
- Aynı anda birden fazla **transacition**'ı destekler.
- **HotPlug** desteği vardır.
- Yüksek sıcaklıkta (55 derecede) çalışabilir.

### 1.2 SAS (Serial Attached SCSI)
Paralel yapıtdaki SCSI'ye **seri arayüz** kazandıran teknolojidir.
- Her aygıtın ortal değil, **kendi portu** vardır -> kablolama sadeleşir, stabilite ve güvenilirlik artar.
- Paralel SCSI'de görülen **sinyal düşüşleri yaşanmaz**.
- **Expandar** kullanılarak 64 adete kadar aygıta genişleyebilir.
- SATA ile aynı elektriksel/fiziksel arayüzü kullanır -> **SATA ile birlikte çalışabiir**.
- 8 metreye kadar kablo kullanılabilir.

### 1.3 Fibre Channel (FC)
Bir aygıt değil, verinin **daha hızlı ve daha uzak mesafelere** taşınmasını sağlayan bir **iletim protokolüdür** (Fibre Channel Protocol - FCP)
- Genelde **depolama network'lerinde** (SAN) kullanılır.
- SCSI/SAS komutlarının Fibre Channel Networkleri için dönüşümü yapar.
- Genelde **FC HBA** (FC Host Bus Adapter) kartı ve ona takılı **SFP** ile kullanılır.
-SFP'ye takılan **fiber kablo** ile veri taşır.

### 1.4 iSCSI (Internet SCSI)
Bir aygıt değil, SCSI verilerinin **TCP/IP Network'ü** aracılığıla uzak sistemlere taşınmasını sağlayan bir **uzak iletim protokolüdür.**
- **Initiator** (başlatıcı) ve **Target** (hedef) isimli noktalar arasında oturum gerçekleşir.
- SCSI Komutları ve veriyi **iSCSI Protocol Data Unit** ile enkapsüle ederek güvenliği sağlar.
- **Uzaklık limiti yoktur.**
- Performans istenmediği sürece standart **Ethernet** ile kurulabilir.
- FC'ye göre **daha ucuz**, kurulumu **daha kolay** ve **daha erişebilir.**

## Arayüz Karşılaştırma Özeti
| Arayüz | Yapı | Bağlantı Türü | Mesafe | Maliyet |
| --- | --- | --- | --- | --- |
| **SCSI** | Paralel | Yerel | Kısa | Orta |
| **SAS** | Seri | Yerel | ~8m | Orta |
| **Fibre Channel** | Seri (Protokol) | SAN | Uzun | Yüksek |
| **iSCSI** | Seri (TCP/IP üzerinden) | LAN/WAN | Limitsiz | Düşük |

## 2. Array (Sıralama/Dizi) Teknolojileri
- **Array,** bir grup diskin tek **bir disk gibi** algılanmasını ve davranmasını sağlayan mantıksal bir yapıdır.
- Veriler, array içindeki tüm disklere ayrı ayrı dağıtılır. Bu işlemi **Array Contoroller** kartı yapar.
- Verilerin bölünerek sıralı bir biçimde tüm disklere dağıtılması işlemine **Data Striping** denir.
- Tüm disklere aynı anda erişildiği tek tek diske göre **Okuma-Yazma (I/O) daha hızlıdır.**
- Disk sayısı arttıkça veri transfer hızı **artar**.
- **Büyük kapasiteli az sayıda disk** yerine **küçük kapasiteli çok sayıda disk kullanmak performansı arttır.**
- Sistemde kullanılacak disk ve array tercihi, **Array Controller kartı tarafından desteklenmelidir.**

## 3. RAID (Redundant Array of Independent Disks)
RAID, iki veya daha fazla diskin özel bir yazılım veya donanım ile **tek bir mantıksal sürücüye** dönüştürülmesidr. **XOR** işlemi sonucu disklerin partity biglileri hespalanır gruptaki tüm disklere dağıtılır.
### Temel 3 Kavram
| Kavram | Açıklama |
| --- | --- |
| **Mirroring** | Bir verinin birden fazla diskte bulunması halidir. |
| **String** | Bir verinin birden fazla diske yazılması işlemidir. |
| **Error-Correction** | Arıza halinde, arızalı diskin verisinin diğer disklerden elde edilmesidir. |

### RAID Türleri
| Tür | Yapan | Parity İşlemi | Performans |
| --- | --- | --- | --- |
| **Yazılımsal RAID** | İşletim Sistemi | CPU tarafından | Düşük |
| **Donanımsal RAID** | Array Controller | Array Controller tarafından | Yüksek |

### 3.1 RAID 0
**Disk Striping** olarak da bilinir.
- Hata toleransı **sağlanmaz**. Bir disk arızası **tüm verirnin kaybına** yol açar.
- Performans ve kapasitenin, veri bütünlüğü **daha önemli** olduğu sistemlerde kullanılır.
- **En hızlı** RAID seviyesidir; seçilen strip size'a göre veriyi bölerek tüm disklere yazar.
- **Minimum 2 disk** gereklidir.

```
RAID 0
Disk 0: A1 A3 A5 A7
Disk 1: A2 A4 A6 A8
```

### 3.2 RAID 1
**Disk Mirroring** olarak da bilinir.
- Hata toleransı **sağlar.** Disk arızası diğer disklerle tolere edilir.
- Veri bütünlüğünün, performans ve kapsiteden **daha önemli** olduğu sistemlerde kullanılır.
- Her diskte **aynı veri** bulunur. (mirror)
- **Okuma** işleminde performans avantajı sağlar (veriye yakın kafa kullanılır).
- **Minimum 2 disk** kullanılır.

```
RAID 1
Disk 0: A1 A2 A3 A4
Disk 1: A1 A2 A3 A4
```

### 3.3 RAID 5
**Distributed Data Guarding (DDG)** olarak da bilinir. **En sık kullanılan** RAID türüdür.
- **1 diskte kadar** hata toleransı sağlar. **2 disk arızası tolere edilemez.**
- Veri bütünlüğü ve performans arasında **dengeli** bir yapı sunar.
- Parity bilgisi tüm disklere dağıtıldığı için **okuma yoğun** işlerde paralel çalışabilir.
- **Minimum 3 disk** gereklidir.
- Kullanılabilir alan = toplam disk boyutu - **1 disk kapasitesi**

```
RAID 5
Disk0: A1 B1 C1 Dp
Disk1: A2 B2 Cp D2
Disk2: A3 Bp C3 D3
Disk3: Ap B4 C4 D4
```

### 3.4 RAID 0,1 ve 5'in Varyasyonları
| RAID Türü | Yapı | Açıklama |
| --- | --- | --- |
| **RAID 1+0 (10)** | RAID 0 üzerine RAID 1 grupları | Önce mirror, sonra stripe; hem hız hem hata toleransıdır. |
| **RAID 2** | Bit seviyesinde striping + Hamming code | Nadiren kullanılır, ayrı parity diskleri. |
| **RAID 4** | Block seviyesinde striping + ayrık parity diski | Tüm parity tek diskte toplanır (darboğaz oluşabilir) |
| **RAID 6** | RAID 5 + çift parity (P & Q) | **2 disk arızasına** kadar toleransı sağlar. |

**RAID 10 (1+0) Örneği:**
```
          RAID 0
       /          \
   RAID 1        RAID 1
  /     \        /     \
Disk0  Disk1   Disk2  Disk3
 A1     A1      A2     A2
 A3     A3      A4     A4
 A5     A5      A6     A6
 A7     A7      A8     A8
```
İlk RAID 1 çiftleri veriyi mirror'lar, ardından RAID 0 bu çiftler arasında veriyi stripe eder. Böylece **hem performans hem de hata toleransı** bir arada sağlanır.

## Özet Karşılaştırma Tablosu
 
| RAID | Min. Disk | Hata Toleransı | Performans | Kullanılabilir Alan |
|---|---|---|---|---|
| RAID 0 | 2 | Yok | Çok Yüksek | %100 |
| RAID 1 | 2 | 1 disk | Okuma: Yüksek | %50 |
| RAID 5 | 3 | 1 disk | Dengeli | Toplam − 1 disk |
| RAID 6 | 4 | 2 disk | Orta | Toplam − 2 disk |
| RAID 10 | 4 | Her mirror grubunda 1 disk | Çok Yüksek | %50 |