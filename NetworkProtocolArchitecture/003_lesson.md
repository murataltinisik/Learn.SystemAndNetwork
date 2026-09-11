# Güvenlik Duvarı (Firewall)
- Yazılımsal ve donanımsal olarak 2 tiptir.
- Yazılımsal firewall'lar işletim sistemleri üzerine uygulama olarak kurulabilriler.
- İç ve dış ağ arasaında gelen-giden verilerin (paketleirn) **konrolünü yapar.** Zararlı verileri ve siber tehditleri bloklar.
- Sistem yönetici tarafından yapılandırılması gerekir. Tak-Çalıştır olarak gelmez.
- Zaafiyet göstermemesi için doğru yaılandırılması önemlidir.
- **Web Arayüzü** veya **komut arayüzü** (CLI) ile yapılandırılabilir.
- Birden çok güvenlik önlemi özellikli firewall'lar, **UTM (Unified Threat Management)** firewall'dur.
- **Router gibi de davrana bilir; verilerin (paketlerin) yönlendirilesini sağlayaiblir.**

# Ağ Kabloları (Network Cables)
- Birbilerine ikili (pair) olarak sarılmış kablolardan oluşurlar.
- Bir yerel ağda, bilgisayarlar ile switch arasında ve telefon bağlantılarında kullanılabilirler.
- 100 metre mesafeye kadar sinyal taşıyabilriler
- RJ45 Jack Kullanırlar, ve tip olarak ikiye ayrılırlar.
    1. **Unshielded Twisted Pair (UTP):**
    Pair'lerin etrafında **koruyucu yoktur.** Elektromanyetik alandan etkilenirler.
    2. **Shielded Twisted Pair (STP):**
    Hem Pai'lerin hemde kablonun etrafı **metal bir koruyucu ile sarılır**. Elektromanyetik alandan etkilenmezler.

    # Twisted Pair Kablolar
    Bağlantı tipi olarak 2'ye ayrılırlar
    1. **Düz (Straight) Kablo:**
        - Kablonun her iki ucu **aynı renk** sırasına göre bağlanırlar.
        - Bilgisayar-switch, switch-router gibi farklı kategori cihazlar içindir.
        - İki farklı renk sırasına göre sıralanabilir.
        ```
            568B:  1-TB   2-T   3-YB   4-M   5-MB   6-Y   7-KB   8-K          
        ```
    2. **Çapraz (Crossover) Kablo:**
        - Kablonun her iki ucu **farklı renk** sırasına göre bağlanır.
        - Bilgisayar-Bilgisayar, switch-switch gibi **aynı kategori cihazlar içindir.**
        - RJ45'teki 8 pinden sadece 1,2,3 ve 6. pin kullanılır.
        - 1 ve 2.pin veri gödnermek, 3 ve 6.pin veri almak içindir.
        - **Bir ucu 568A, diğer ucu 568B** olarak bağlanmalıdır.
        - **100 Mbps hız alınır.**
        - Artık cihaz NIC'leri düz-çapraz ayrımını kendi içlerinde yapabildikleri için gerek kalmamıştır.
        