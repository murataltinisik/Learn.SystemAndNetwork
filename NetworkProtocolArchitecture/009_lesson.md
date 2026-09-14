# TCP (Transmission Control Protocol)
- Bağlantı temelli, güvenilir bir iletim protokolüdür.
- Veri iletimine başlamdan önce gönderici ve alıcı arasında anlaşma sağlar.
- Alıcıya ulamayan veriyi tekrar yollar.

# UDP (User Datagram Protocol)
- Bğalantı temelli değilir ve kontrol mekanizmaları içermez.
- Kontroller yapmadığı içn TCP'den hızlıdır.
- Hızın, güvenirlilikten önemli olduğu bağlantılarda kullanılır.

# PORT
- Portlar, Bilgisarların giriş kapılarıdır.
- TCP ve UDP bağlantılar, veriyi üst katmanlara taşımak veya uygulamaya iletmek için port numaralrı kullanırlar.
- Port numaraları, aynı anda yapılan farklı iletişimleri ayrıtetmek için kullanılır.
- Her application katmanı servisi, belrili bir port'tan sunulur.
- Bir bilgisayarda 65536 adet port vardır, 1024 tanesi iyi bilenendir.

# TCP Bağlantı Başarım Araçları
- **ARP (Address Resolution Protocol)** 
    - **MAC:** <br/>Fiziksel Adrestir. <br/>Ağ kartlarına üretici tarafından ROM belleğine yazılır. <br/> 48 Bitlik hexadecimal (on altılık) bir sayıdır. <br/> ORN; 4F-00-1C-25-1B-4B
    - **IP:** <br/> Mantıksal Adresdir. <br/> 32 bit'lik binary (ikili) bir sayıdır.<br/> ORN: 11000000.1010100.00000001.00001010 <br/> böyle bir sayıyı hatırlamk ve yazmak zor olduğu için hre 8'li grup decimal'e (ondalığa) çevrilmiştir. <br/> Sayı artık 192.168.1.10'dur.

```Verinin gönderilebilmesi için her iki adresinde bilinmesi gerekir. Bilinmiyorsa ARP Request mesajı yayınlayıp öğrenebilir. "IP adresi 172.16.1.15 olan bilgisayarın MAC'i kaçtur?" şeklinde.```

# ICMP (Internet Control Message Protocol)
- **PING:** Kaynaktan hedefin IP'sine gönderilen 32'bitlik küçük bir mesajdır (ECHO REQUEST)<br/>Mesajı alan biglisayar cevap verir (ECHO REPLY) <br/> Mesajın hedefe ulaşması zamanlarını daha gösteri (Roun Trip Time/RTT).
- **Tracert:** Kaynaktan hedef IP'ye giderken geçilen IP'leri ve cevap verme sürelrini gösterir. Yol (Rota-Route) üzerindeki her bir IP'ye hop adı verilir.
