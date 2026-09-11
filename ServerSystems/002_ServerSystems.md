# x86 & x64 Bit Kavramları ve Çok İşlemcili Sunucular

## 1. x86 (32-bit) mimarisi

### 1.1
- Veriler **0 ve 1**'lerden oluşan **binary (ikili) dizi** ile ifade edilir.
- RAM'de her adres = **1 byte**'tır.
- 32 Bit'lik bir sayı sisteminde toplam kombinasyon: **2^32 = 4.294.965.296** 
- 32 bit bellek adresleyebilen bir işlemci -> **4.294.965.296 Byte = 4 GB** bellek alanı işleyebilir.

### 1.2 Sonuçları
- 32 bitlik işletim sistemleri en fazla 4 GB RAM Destekler. Fİziksel olarak daha fazla ram takılsa bile bu durum değişmez.
- İşlemci, veriyi en fazla 32'şer bitik parçalar halinde işleyebildiği için 64 bit'e göre **daha yavaştır.**
- **PAE (Physcial Addressing Extensions)** teknolojisi ile Windows'ta görünen ~ 3 GB Ram kullanımı **4 GB'a çıkarılabilir.**

### "x86" İsminin Kökeni
- Intel ilk başarılı işlemci mimarisi (x32 değil x86 denir.)
- Intel'in 1980-1990'lar arası çıkan i286, i386, i486 gibi işlemcilerin model numaraları **hep 86** ile bittiyordu.
- Bu işlemcilerin hepsi 32 bit mimarideydi.
- Bu yüzden 32 bit mimarinin adı, eski işlemcilere atıfta "x86" olarak terminolojiye geçti.
- **x86 terimiin isim babası Intel'idir.**

## 2. x64 (64-bit) Mimarisi

### 2.1 Temel Mantık
- 64 bit için teorik kombinasyon sayısı **2^64'tür** (yaklaşık 16EB - günümüz için aşırı büyük.)
- Bu yüzden günümüzde pratikte **2^48** ile sınırlandırılmıştır.
- **2^48** bitlik bir işlemci -> 256 TB Veri adresleyebilir.
- PAE ile teorik olarak adres alanı **2^64**'e çıkarılabilir (ama teoriden ibarettir.)

### 2.2 Özellikler
- İşlemci veriyi **64'er bitlik parçalar** halinde işleyebildiği için 32 bit'e göre daha hızlıdır.
- 64 vbit verinin işlenebilemesi için işletim sistemi ve uygulamaların desteklemesi gerekir.
- x64 işlemciler ve işletim sistemleri x86 ile uyumludur.

## 3. Çok İşlemcili Sunucular (Multirocessor Servers)
- İçinde 1'den fazla CPU olabilen sunuculardır.
- Model numarasında/özelliklerinde genelde **"P"** harfiyle temisil edilirler
- İş Yükü paylaşımında **2 Yöntem** vardır.

### 3.1 Asymmetric Multiprocessing (AMP)
- Her görev/uygulamanın **kendine özel, ayrılmış bir CPU'su** vardır.
- **Her durumda verimli olmayabilir**, CPU çoklamak fayda etmeyebilir (bir CPU boşta kalırken diğeri yoğun olabilir.)

### 3.2 Symmetric Multiprocessing (SMP)
- Her görev/uyuglama, **boşta olan herhangi bir CPU'da** işlenebilir.
- **Yük dengelemesi (load balancing)** sağlanabilir -> CPU çoklamak **fayda eder**.

## 4. SMP'de Bellek Kullanım Yöntemleri
Smp Sistemlerinde işler birden fazla CPU'da işlendiği için RAM kullanımının 2 metodu vardır.

| Yöntem | Açıklama | Avantaj/Dezavantaj |
| --- | --- | --- |
| **Tightly Coupled (Sıkı Bağımlı)** | Tüm CPU'lar ortak bellek kullanır. | Bellekte oluşan tüm CPU'ları etkiler. |
| **Loosely Coupled (Gevşek Bağımlı)** | Bellekler bölüştürülmüştür, **her CPU kendi ayrı bellek grubu** vardır, birbirleriyle paylaşmazlar (ama aralarında ortaklaşa çalışabilirler). | Her CPU'ya ayrı ram eklemek gerekir -> maliyetlidir. |

## Question Notes
#### Loosely Coupled
1. Eklenen her CPU'ya ayrı RAM'de eklemek gerekir.
2. Bellekler bölüştürülmüştür, her CPU'nun ayrı bellek grubu vardır.
3. Kendi belleklerini CPU'lar ile paylaşmazlar fakat onun yerine bir işi yüklenebilirler.