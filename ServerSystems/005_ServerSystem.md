## Hot Spare 
- Arızalı diskin yerine geçmek için **PASIF** konumda bekleyen **yedek disktir.**
- **Boyut hesabına katılmazlar.**
- Arızalı disk değiştirildiğinde **eski konumuna** geri döner.
- Spare diskler, **RAID kurulumu sırasında veya sonrasında** belirtilirler.
- RAID'le ilgili bir teknoloji değildir.

## Stripe Size, Sector Kavramı
**Sector:** İşletim sisteminin (dosya sisteminin) bir veriyi **diske** kaçar boyutluk büyüklüklerde yazacağı anlamına gelir.
**Stripe Size:** Array Controller'ın verileri hangi boyutlara bölerek diske yazacağı anlamına gelir. BU boyutlara **stripe size** denir. Performans için sunucu rolüne bağlı olarak seçimi önemlidir.

## Array Accelerator ve BBWC (Battery Backed Write Cache) Kavramı
**Array Accelerator:** Array Controller'ın, okunacak verileri önceden tahmin edip önbelleğe alıp talebi beklemesidir. Diskler meşgulken de yazılacak verileri geçici süre öncebelleğinde bekletmesidir.
**BMWC:** Array Controller'ın elektririk kesintisi halinde, önbellekteki veileri kabetmememsi için bir pile bağlı olmasıdır. Pil sayesinde çipler 72 saat elektirikle beslenebilir ve veri korunur.