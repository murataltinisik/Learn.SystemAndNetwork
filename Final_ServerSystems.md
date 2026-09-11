# 1. iSCSI Nedir?
- Aygıt değil; bir uzak iletim protokolüdür.
- Uzaklık Limiti Yoktur.
- Initiator (Başlatıcı) ve Target (Hedef) isimli noktalar arasında oturum gerçekleşir.
- SCSI komutlarını ve veriyi iSCSI Protocol Data Unit ile enkapsüle eder, güvenliği sağlar.

# 2. SAS Nedir?
- Her aygıtın ortak değil, kendi portu vardır.
- Expander ile 64 adet aygıta kadar genişleyebilir.
- SATA ile aynı elektiriksel ve fiziksel arayüzü kullanır, Birlikte çalışabilirler.

# 3. Array Teknolojileri Nedir?
- Büyük kapasiteli az sayıda disk yerine, küçük kapasiteli çok sayıda disk kullanılması performansı arttır.
- Veriler, Array içindeki tüm disklere ayrı ayrı dağılırlar, bunu Array Controller yapar.
- Verilerin bölünerek sıralı halde tüm disklere dağıtılması işlemine **Data Striping** denir.

# 4. HotSpare (Spare Disk) Nedir?
- Arızalı diskin yerine geçebilen yedek disktikr.
- Arızalı disk değiştirildiğinde, Hot Spare disk, eski rolüne geri döner.
- Spare diskler, RAID kurulumu sırasında belirtilier.

# 5. Stripe Size Nedir?
Array Controller'ın verileri hangi boyutlara bölerek diske yazacağı anlamına gelir.

# 6. Array Accelerator Nedir?
