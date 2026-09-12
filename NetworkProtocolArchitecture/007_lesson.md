# OSI KATMANLARI

## 7 - Application Layer (Uygulama Katmanı)
- E-posta, dosya transfer, web erişimi gibi ağ hizmetlerini sağlayan servisleri destekler.
- Kullanıcının Google.com'u çağırdığını Presentation Katmanına bildirir.
- Presentation katmanından gelen paketi de uygualmada açık kullanıcıya görüntüler

## 6 - Presentation Layer (Sunum Katmanı)
- Application katmanından gelen kullanıcın isteklerini yorumlayup, alt katmanlara hazılanması için işe koyulur.
- Dönüştürme işlemi yaparlar.
- Şifreleme, çözme; sıkıştırma, karakteri sei değişşimi, grafik komutlarının yorumlanması gibi işler burada yapılır.
- Gelen patkelerin kullanıcıya sunumu için de, burada hazırlık yapılır.

## 5 - Session Layer (Oturum Katmanı)
- Diğer bilgisayarlar ile iletişim sağlandığında uygulamalar arasında oturum burada açılır.
- Karşılıklı iki uygulamanın birbirini bulduğu katmandır.
- BU oturumun kopmaması, stabil olması, oturumda veri seknonziasyonu gibi görevleri vardır. Çakışmaları önler.
- İletişimde problem olması halinde gönderilen verinni baştan komple gönderilememesi için veriye checkpoin'ler koyar. Aksaklık halinde ne kadar gönderilmediği tespit edilerek sadece o kısım göndeirlr.

## 4 - Transport Layer (Ulaşım Katmanı)
- Birincil görevi, paketin alıcıya ulaştığında emin olmaktır.
- Session katmanından gelen verileri, network katmanının daha iyi anlayabileceği şekilde küçük parçalara böler.
- Bu parçalara segment adı verilir. Segment'leme görevi burasıdır.
- Alt ve üst katmanlaırn eş zamanlı çalışabilemsini de sağlar, bu işleme multiplexing adı verilir.
- Web'de gezerken aynı anda download yapılabilesinde bu katman sorumludur.
- TCP (Transmission Control Protocol) ve UDP (User Datagram Protocol) bu katmanda işlenir.

## 3 - Network Layer (Ağ Katmanı)
- En Önenmli katmandır.
- Paketlerin hangi route (rota) üzerinden gideceğini belirler.
- Paketin hedefe ulaşımında birden fazla rota varsa doğrusuna kara vermekle sorumludur.
- Bu yüzden IP adresi burada girilir.
- Verinin kalite (QoS - Quality of Service) de burada belirlenir.
- Segment boyutlarını, Data-Link katmanının daha iyi anlayabileceği daha küçük segmentlere böler.

## 2 - Data Link Layer (Veri Bağlantı Katmanı)
- Gönderilen verilerin elektirk sinyallerine dönüştürülüp kabloya iletilmesi ve tersi yönderki işlemi gerçekeştiren katmandır.
- MAC bilgisi burada girilir.
- Network Katmanından gelen segment'leri, Physcial katmanda yola çıkabilecek şekilde framel'lere göler.
- Frame tipi gibi bilgiler burada eklenir.
- Yolda bozulabilecek frame'leri tespit etmek için frame'lere CRC (Cyclic Redundancy Check) bilgilerini ekler.
- Karşı bilgisayarlada CRC bilgisi doğru okunuyorsa frame bozulmamıştır.

## 1 - Physical Layer (Fiziksel Katman)
- Elektiriksel, optik veya kablosuz sinyalleri A noktasından B noktasına iletmekle sorumludur.
- Sadece bit'lerin bir bilgisayardan diğerine ulaşmasıyla ilgilenir.
- Paketi teslim etmekle sorumludur, içierğiyle ilgilenmez.
- Bu katmanda pakete, paketin hangi sinyalle taşınacağı, bitlerin ne şekilde dizileceği, konnektörlerdeki kaç pin ile çalışılacağı, adaptörün ne zmana veri gönderip alacağı, teslimatın başarı durumu gibi detaylar tanımlarnır, pakete yazılır.