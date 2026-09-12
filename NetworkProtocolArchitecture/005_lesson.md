# Ağ Mimarisi (Network Architecture)
- Bir ağın mimarisini belirleyen iki temel özellik vardır.
    1. **Ağ Toplojisi:** Cihazların kablo ve bağlantı yerlerşim haritasi gibi düşünülebilir.
        - **Bus Topoloji:** Bütün cihazları birbirine bağlamak için hepsine uğrayan **doğrusal bir kablo** ile sağlanır.
        - **Star Topoloji:** Bilgisayarların switch, router gibi **cihazlar ile** birbirine bağlandıkları yapıdır.
        - **Ring Topoloji:** Fiziksel olarak Star'a benzer ama mantıksal olarak Ring'tir. Veriler ağ üzerinde **halka şeklinde bir döngüye** sahiptir.
    
    2. **Ağın Büyüklüğü:** Ağlar, büyüklüklere göre 2'ye ayrılırlar;
        - **LAN (Local Area Network):** LAN'lar yüksek hızlı, güvenilir ve küçük bir alana yayılmış olan local ağlardır. Örn; bir şirketin içindeki ağdır.
        - **WAN (Wide Area Network):** Coğrafi olarak birbirinde uzak LAN'ların birleştirilmesiyle oluşan ağdır. Örn; İnternet Ağı

# WAN Terminoloji
1. **Toll Network:** Servis sağlayıcına ait ağ bulutudur.
2. **POP (Point Of Presence):** Servis Sağlayıcısının cihazlarının bulunduğu noktadır.
3. **CPE (Costumer Premises Equipment):** Servis sağlayıcısının, kullanıcıların binalarında bulundurduğu cihazdır.
4. **Local Loop:** POP'tan servis sağlayacının merkezine yapılan kablolamadır.
5. **CO Switch:** Kullanıcıya hizmet sağlayan en yakın switch'lerdir.
6. **Demarcation:** CPE'nin bittiği ve Local Loop'un başladığı noktadır.
7. **ISP (Internet Service Provider):** Internet servis hizmeti sağlayıcısıdır.

# Ağ Protokolü (Network Protocol)
- Ağda çalışan cihazların iletişim kurabilmeleri için gerekli kurallar bütünüdür.
- Ağ protokollerini dillere benzetebiliriz. İnsanların anlaşabilmesi gibi bilgsayarların da aynı protokolleri kullanıp anlaşabilmeleri gereki.r
- Günümüzde en yaygın kullanılan protokol **TCP/IP** (Transmission Control Protocol/Internet Protocol)'dir.
- Kullanılmak istenen protokolü, işletim sistemleri sağlar.
- Bu kurallar IETF (Internet Engineering Task Force) tarafından, RFC (Requset for Comments) bildirileriyle bilernir ve standartlaştırılır.