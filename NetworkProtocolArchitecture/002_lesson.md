# Ağ Arayüz Kartı (Network Interface Card)
- Ağa bağlanmak isteyen her cihaz ve bilgisayarda olması zorunlu bir donanımdır.
- Ağa gönderilecek olan veriyi elektirik sinyallerine dönüştürür ve kabloya/antene iletilir.
- **Sayısal-mantıksal çevrimler, başarım kontrolü, performans yönetimi** gibi özellikere sahiptir.
- ISA ve PCI slotlarına takılabillrler.
- Günümüzde anakarata tümleşik (on-board) de üretilirler.
- Hızları; **teknolojileri ve kablo tipine** bağlıdır.
- Kullanılan kablo cinsleri için farklı konnektör tilerine sahiptir.
- Ethernet NIC'ler hızlara göre 10, 100 Mbps veya 1, 10 Gbps olarak 4 seviyeye ayrılırlar.

# Repeater (Tekrarlayıcı) ve Hub (Merkez)
- Ağda kullanılan kabloların maksimum erişim mesafeileri vardır.
```
Örneğin UTP kablo, sinyali max 100 metre mesafeye taşıbilir. Daha uzak mesafeye taşınabilmesi için araya repeater veya hub konulması gerekir.
```
- Repeater veya Hub, azaln sinyal gücünü yükselterek daha uzak mesefaeye veri iletimini sağlar.
    - Repeater, **tek portlu**
    - Hub, **çok portludur**
- Bu, kablosuz yayınlar için de geçerlidir.

# Ağ Anahtarı (Network Switch)
- Bilgisayar ve diğer ağ donanımlarının birbirlerine bağlanmasını sağlar.
- Hub ve Repeater'lardan farklı olarak, kendisine bağlı olan cihazların MAC adreslerini bilmesi ve iletşiim bu MAC adresleirne göre adreslemei/anahtarlamasıdır.
- Gelen verileri hedefe, tablosuna (MAC, ARP Table) bakarak gönderir. Tablosunda yoksa herkese gönderir (Broadcast).
- OSI ve TCP/IP katmanlarının (Layers) 2 veya 3.'sünde çalışır.
- L3 switchlerede IP Routing, Port Mirroring, VLAN, Port-MAC Matching gibi teknolojiler bulunmaktardır.
- Switchler komut arayüzü (CLI) veya web arayüzğ (HTTP) üzerinden konfigüre edilebilir.
- Birbirlerine de bağlanabilirler. birbirlerine bağlı olukları porta **Uplink Port** adı verilir.

# Yönlendirici (Router)
- **Geniş ağlarda** ve internette kullanılırlar.
- Yapısı birbirinden farklı networkleri haberleştirirler.
- Verileri bir ağdan diğerine yönlendirirler.
- Sadece mac adreslerine göre değil, Ip adreslerine göre de yönlendirme yaparlar.
- Kendisine gelen veriyi, hedefe en kıa yoldan erişitirme heaplarlamaları yapalrlar.
- Yazılımsal olarak da bu rolü temel düzeyde üstelmiş farklı cihazlar vardır.

# Modem (Modem)
- **Mo**dulator-**dem**odulator kelimelerinin ilk kısımlarından türetilen bir terimdir.
- **Analog-Dijital** ve **Dijital-Dijital** dönüşüm yapan 2 tiptedir.
- Ethernet kartından gönderilen veriyi, internet sağlayıcıdan (ISP'den) kiralanan hattın türen göre **dönüşüm yapar.**
- Ethernet sinyalerini xDSL, PSTN, ISDN, Fiber veya Kablo hatta üzerinde hareket edecek yapıya dönüştürür.
- Eğer hat dijital ise Dijital-Dijital; analog ise Dijtal-Analog dönüşümü yapar.
