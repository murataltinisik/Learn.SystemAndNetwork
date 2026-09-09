# Sunucu Belleklerinde Koruma ve Hata Toleransı

## 1. Genel Bakış
Sunucu belleklerinde **2 tip** hata meydana gelir.

| Hata Tipi | Sebep | Özellik |
| --- | --- | --- |
| **Soft Error** | Bellek hücresinin elektirk sinyalinden etkilenemesi ile oluşur. | Geçicidir: **3 Yöntemle** tespit/onarım yapılır. |
| **Hard Error** | Fiziksel bir hatadan kaynaklanır. | Giderilene kadar devam eder, **3 yöntemle** önlenir. |

```Bu teknolojilerden yararlanmak için: (1) RAM'ler üreticinin belirttiği şekilde sırlanmalı, (2) üreticinin yazılımıyla teknolojiler aktif edilmelidir.```

## 2. Soft Error Çözümler
### 2.1 Parity Control 
- Belleğe yazılan **her 1 byte'a 1 bit** parity bilgisi eklenir.
- Byte içindeki **1'leri sayısı sayılır**:
    - Toplam **çift** ise parity biti -> 0
    - Toplam **tek** ise parity biti -> 1
- Okuma sırasında sistem, byte içindeki bitlerle parity bilgisini karşılaştırır.
- **Sınırlama:** Uyuşmazlık tespit edilir ama **hangi bit'te hata olduğunu bilienemediği için düzeltilemez** - sadece tekrar yazma talep edlir.

### 2.2 ECC (Error Checking and Correcting Memory)
- Belleğe yazılan **her 64 bit'e, 8 bit** parity bilgisi eklenir.
- Parity Control'e göre daha **gelişmiş matematiksel hesaplarla** çalışır.
- **4 bit'e kadar hata algılayabilir**, ancak **sadece 1 bit'lik hatayı düzeltebilir.**
- Memory Controller, okuma sırasında **tekrar sağlama (recheck)** yapıp veriyi öyle gönderir.

### 2.3 AECC (Advanced ECC)
- Memory Controller'da **4 Adet** hata algılama/düzeltme devresi blulunur -> bu devrelere **EDC (Error Detection and Corretion)** denir.
- **256 bit'lik veri**, 4 EDC devresine **4'e bölünerek** (256/4=64 bit) gönderir.
- Her EDC, kendisine gelen **64 bit'lik veriye 8 bit'lik ECC** ekler -> 64+8 = 72 bit.
- Bu 72 bit'lik veri, RAM üzerindeki **tüm bellek çiplerine 1'er bit halinde** dağıtılarak gönderilir -> Hata toleransı arttırır.
- **4 RAM kullanımı zorunludur.**

```
📌 Bir RAM'de 9'ar bit'lik iki yüzeyde toplam 18 bellek çipi bulunur → 18 çip × 4 RAM = 72 çip, her çipe 1'er bit veri gönderilir.
```
### 2.4 Soft Error Yöntemlerinin Karşılaştırılması
| Yöntem | Ek Bilgi | Algılama | Düzeltme | RAM Sayısı |
| --- | --- | --- | --- | --- |
| **Parity Control** | 1 bit / 8 bit | Var (hangi bit belli değil) | Yapamaz | 1 |
| **ECC** | 8 bit / 64 bit | 4 bit'e kadar | Sadece 1 bit | 1 |
| **AECC** | 4 x (8bit/64bit) | Gelişmiş | Daha güçlü | 4 (**zorunlu**) |

## 3. Hard Error Çözümleri

### 3.1 Online Spare Memory
- Aktif RAM setlerinin (banklarının) yanında **1 adet yedek RAM seti** bulunur.
- Bir RAM'deki hata sayısı **eşiğe ulaştığında,** içeriği **yedek tarafa taşınır.**
- Taşıma sırasında hatalı bellekten **sadece okuma** yapılır.
- Taşıma tamamlandıktan sonra **okuma/yazma yedek taraftan** devam eder.
- **RAM değiştirmek için sunucuyu kapatmaya gerek kalmaz**
- Sürekli hata üretn bir CPU/işletim sisteminin RAM performansını düşürmesi engellenir.

### 3.2 Mirrored Memory
- Aktif RAM setlerinin yanında yine **1 Adet yedek RAM seti bulunur.**
- Ancak burada **veri aynı anda her iki banka da (Primary + Mİrror)** yazılır.
- Okuma işlemi sadece bir bank'tan (genelde primary) gerçekleşir.
- Bank'lar **Primary** ve **Mirror** olarak görevlendirilir; **24 saatte bir görev değiştirebilirler.**
- İki bank birbirini yedekler.

```
📌 Online Spare vs Mirrored fark: Spare'de yedek bank sadece hata anında devreye girer (pasif yedek); Mirrored'da veri her zaman her iki banka da yazılır (aktif yedek).
```

### 3.3 RAID Memory
- Gelen veri, Memory Controller içindeki **RAID çipleriyle XOR işlemine alınır.**
- XOR sonucunda verinin **parity bilgisi** çıkarılır ve ayrıca tutulur.
- Veri **4 parçaya bölünerek** RAM'lere gönderilir.
- RAM'lerden birinde veri **bozulur/kaybolursa, parity bilgisiyle veri yeniden oluşturulur** ve CPU'ya öyle gönderilir.
- Arızalanan bir RAM modülünün yol açacağı **veri kaybı tolerae edilir.**

## XOR İşleminin Mantığı
| X | Y | SONUC |
| --- | --- | --- |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 | 

### 3.4. Hard Error Yöntemleri Karşılaştırması
 
| Yöntem | Yedek Kullanımı | Veri Yazma | Devreye Girme |
|---|---|---|---|
| **Online Spare Memory** | 1 yedek bank | Sadece aktif banka | Hata eşiğine ulaşınca |
| **Mirrored Memory** | 1 yedek bank | Her iki banka aynı anda | Sürekli aktif (yedekli) |
| **RAID Memory** | Parity + 4 parçalı veri | XOR ile parity hesaplanır | RAM arızasında veri yeniden üretilir |
 
## Question Notes
AMD
- Her İşlemci, DIMM'lere direkt olarak bağlı Memory Bus'a sahiptir.
- Memory Controller, İşlemcinin kendi üzerindedir.
- Bellek yoğun uygulamalr için ön plana çıkar.
- CPU'lar birbirine ve I/O alt sistemine Hyper Transport linkleri ile bağlıdır.
INTEL
- FSB darboğazını aşmak için 4 CPU'lu bazı sunucularda 2 adet FSB bulunur.
- Memory Controller, Kuzey köprüsü üzerindedir.
- Klavye, Seri Port, PCI'lar Güney Köprüsü üzerinden Kuzey Köprüsüne bağlanırlar.