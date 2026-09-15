# 1 Ağ Servisleri
Ağ ortamında, kullanıcılara ve bilgisayarlara hizmet etmesi gerek temel servisler vardır.

| Servis | Görevi |
| --- | --- |
| **DHCP** | Talep eden bilgisayalara ağa katılmaları için IP dağıtır. |
| **DNS** | İsim <-> IP çözümlemelerine yardımcı olur |
| **NAT** | IP çevrimleri yaparak bilgisayaların dış dünyaya açılmasını veya network'ler arası yolculuğa çıkmasını sağlar. |

# 2. NAT (Network Address Translation)
## 2.1 Temel Kavram
Bir network içn geçerli **2 tür IP** vardır.

| IP Türü | Tanım |
| **Private IP** | Local network'te (LAN'da) kullanılan, local network'e ait **iç IP'lerdir** |
| **Public IP** | Dış network'te (WAN'da/internet'te) kullanılan **dış IP**'lerdir. |

- **NAT**, bu iki ağ arasıda **IP Çevirme** işini yapar.
- Public (WAN) ve Private (LAN) ağların **birbirleriyle haberleşebilemesini** sağlar.
- Bilgisayarının IP'si -> **Private IP**
- Evinin/Şirketinin (modem/router'ın dış bacağı) IP'si -> **Public IP**
- Modem, eve bakan bacağında **Private IP**, internete bakan bacağında ise **Public IP** taşır.

```
Örnek;
192.168.2.1     -> Private IP (LAN)
88.249.51.114   -> Public IP  (WAN)
```

## 2.2 NAT Neden Gereklidir?
- Bir client'in `192.168.2.10` (Private IP) adresi, 3000 portu ile bir server'ın `85.74.114.32` (Public IP) adresinin 80 portuyla **doğrudan haberleşemez**, çünkü farklı network'telerdir. Network ID'leri ve subnet'leri farklıdır.
- **NAT araya girerse** haberleşebilerler.
    - Modemde, internet hizmet sağlayıcı (ISP) tarafından atanmış bir **PUBLIC IP** vardır.
    - NAT, client'in **Private IP'sini, modemin Public IP'si ile değiştirerek** hedefe gönderir.
    - Bu çevrim işlemi **tersi yönde** de gerçekleşir (cevap gelirken Pubic IP tekrar Private IP'ye çevrilir.)

## 2.3 NAT Şeması
```
[PC 192.168.1.2] ─┐
[PC 192.168.1.3] ─┼─ SW1 ── R1 (NAT Device) ── Internet
[PC 192.168.1.2] ─┘   (Private IP: 192.168.1.1)   (Public IP: 202.45.1.1)
```

# 3. DHCP (Dynamic Host Configuration Protocol)
## 3.1 Genel Özellikler
- Ağdaki bilgisayalara şu bilgileri dağıtan servistir:
    - **IP Adresi**
    - **Alt Ağ Maskesi** (subnet mask)
    - **Varsayılan Ağ Geçidi** (Default Gateway)
    - **DNS Server**
- IP'lerin benzersi olması için **IP Çakışmalarını Önler**
- Verilern IP'ler ömür boyu değildir, geçici süreliğine **kiralanır.** Varsayılan kira süresi **8 gündür.**
- Kira süresi bitince IP dağıtır.
- **Exclusion Range:** Dağıtılan Ip aralığının içinden istenmeyen bir aralık dağıtımdan dışlanabilir.
- **Rezervasyon:** Farklı IP istenmeyen, sürekli aynı IP'yi kullanması gerekne client'lara **MAC adresiyle** rezaervasyon yapılabilr.
- DHCP kullanılmayan ağlarda IP Adresi ve diğer bilgiler her client'a **manuel** girilmek zorundaır.

## 3.2 DORA Süreci (Ip Alma Adımları)
Clien'lar IP adreslini otomaik almak için ortamdaki DHCP sunucusunu **broadcast yayını** yaparak öğrenirler. Süreç 4 adımdır (**D-O-R-A**)

| Adım | Mesaj | Açıklama |
| --- | --- | --- |
| **1. Discover** | `DHCPDISCOVER` | İlk kez IP alacak client, **broadcast** yayını yapar, Yayının içinde kendi **MAC adresini** ekler. |
| **2. Offer** | `DHCPOFFER` | DCHP sunucusu ağa braodcast mesaj yayınlar. Mesaj tüm client'lara gider ama içinde MAC bilgisi olduğu için **sadece ilgilisi** alır. |
| **3. Request** | `DHCPREQUEST` | Client, teklifi kabul ederse broadcast ile cevap verir. |
| **4. Acknowledgement** | `DHCPACK` | DHCP, isteği kabul ettiğini broadcast ile duyurur, client artık IP adresini almış olur. |

```
DHCP Client                              DHCP Server
    │──────── ① DHCPDiscover ──────────────▶│
    │◀─────── ② DHCPOffer ───────────────────│
    │──────── ③ DHCPRequest ────────────────▶│
    │◀─────── ④ DHCPAck ─────────────────────│
```

## 3.3 APIPA (Automatic Private IP Addressing)
- `DHCPDISCOVER` yayınına bir DHCP sunucusundan **cevap alamayan** client, ağ IP'si alamaz.
- Ancak client **kendine bir IP atar** -> buna **APIPA** denir.
- APIPA IP'si **169.254.x.x** şeklindedir, subnet mask'ı **255.255.0.0**'dır.
- APIPA IP'si almış diğer client'larla **görüşebilir** (ama DHCP/internet erişimi olan client'larla göremez - genelde DHCP sorununun belirtisidir.)

# 4. DNS (Domain Name System)
## 4.1 Neden DNS Gerekli?
- Bilgisayarlar birbirleriyle **sadece IP'lerle** haberleşir.
- `www.murataltinisik.com` veya `\\SERVER01` gibi adresler bilgisayarlar için bir anlam ifade etmez.
- Bu isimlerin **IP karşılıklarının** bulunması gerekir -> buna **isim çözümlemesi** denir.
- DNS sunucusuna *"www.murataltinisik.com" kimdir, IP'si nedir?* diye sorulur, oda cevap verir.

```
Client (Resolver) ──"www.google.com.tr kimdir?"──▶ DNS Sistemi
Client (Resolver) ◀──────── "66.249.93.147" ────────DNS Sistemi
Client ──────────────── Web sayfası isteği ────────▶ Web Server
```

## 4.2 DNS Hiyerarşisi
- İnternet'teki DNS'ler **hiyerarşik** bir isimlendirme metodu kullanır.
- Ağaç şeklinde **domain grupları** ve bu grupların **alt grupları** şeklindedir.
- bütün domain'ler **Root (kök)** adı verilen tek bir domain'de birleşir; tüm domain'ler root domain'in üyesidir.

```
                         ROOT
        ┌──────┬──────┬──────┬──────┬──────┐
      .com    .gov   .edu   .org   .biz     ← Top Level Domain (TLD)
     ┌──┴──┐                 │
  google microsoft        wikipedia         ← 2. Seviye Domain
     │       │                │
   mail   destek              tr            ← Alt Domain (Subdomain)
```

## 4.3 FQDN (Fully Qualified Domain Name)
- DNS ağacında bir bilgisayarım tam adresini belirten, tamamlanmış addır.
- Örnek: `mail.google.com` ve `destek.microsoft.com` birer **FQDN**'dir.

## 4.4 Zone (Bölge)
- **Zone** bir dns sunucunun yetkili olduğu bölgedir.
- Bir dns sunucusu birden fazla böldegen sorumlu olaiblir.

## 4.5 İsim Çözümleme Bileşenleri
Windows bilgisarlar isim çözümlerken, DNS'e gitmeden önce **kendi yöntemleriyle** dener, sıralam şu şekildedir.

| Bileşen | Açıklama |
| --- | --- |
| **Host Dosyası** | Host isimlerini çözmek içinddir, Diskte sabit bir dosyadır, `C:\WINDOWS\System32\Drivers\Etc`. Manuel doldurulur. |
| **Önbelle (Cache)** | Öğrenilen IP'lerin, tejrar istenmesi halinde geçici süreliğine tutulduğu bellektir, Bu süreyi **TTL (Time to Live)** belirler. |
| **DNS Sunucusu** | Veritabanında host-IP eşleşmelrini tutan sunucudur. Client'ların sorgu yapbilmesi için DNS sunucuyu tanıtması gerkir (örn: `192.168.2.1` modem veya `8.8.8.8` Google). |
| **Broadcast** | Bİlgisayların isimlerin çözmek için **tüm ağa çağrı** yapılmasıdır. |

### 4.6 DNS Resolver, Resource Records, Query
 
| Kavram | Açıklama |
|---|---|
| **DNS Resolver (DNS Çözücü)** | DNS sunucularına sorgu atan, client'larda çalışan servislerdir. İnternet tarayıcı (Chrome, Firefox) ve işletim sistemi de birer resolver'dır. |
| **Resource Records (Kaynak Kayıtları)** | Client'lardan gelen sorguları yanıtlamak için kullanılan, DNS veritabanındaki bilgilerdir. Her DNS sunucu resource records'a sahiptir. |
| **Query (Sorgu)** | Client'ların DNS sunucuya veya DNS sunucunun başka bir DNS sunucuya gönderdiği isim çözümleme isteğidir. |
 
**Query Tipleri:**
 
| Tip | Yön | Açıklama |
|---|---|---|
| **Recursive** | Client → Server | Client, DNS sunucudan **kesin bir cevap** ister; DNS sunucu bulana kadar araştırıp sonucu döner. |
| **Iterative** | Server → Server | Bir DNS sunucusunun, cevabı bilmediği durumda başka bir DNS sunucusuna yönlendirme/sorgu yapmasıdır. |
 
### 4.7 Faydalı Komutlar
 
| Komut | İşlev |
|---|---|
| `ipconfig /displaydns` | Resolver tarafından kaydedilmiş (önbellekteki) DNS sorgularını gösterir. |
| `ipconfig /flushdns` | Kaydedilmiş DNS sorgularını (önbelleği) temizler. |
 
---
 
## Özet Tablo
 
| Servis | Kısaltma | Görev | Anahtar Kavram |
|---|---|---|---|
| **NAT** | Network Address Translation | Private ↔ Public IP çevirimi | LAN'ın internete çıkmasını sağlar |
| **DHCP** | Dynamic Host Configuration Protocol | Otomatik IP dağıtımı | DORA süreci (Discover-Offer-Request-Ack) |
| **DNS** | Domain Name System | İsim ↔ IP çözümleme | Hiyerarşi, FQDN, Zone, Resolver |