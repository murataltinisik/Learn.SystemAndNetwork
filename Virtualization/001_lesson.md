# 1. Sanallaştırma Kavramı
- Misafir (Guest) olarak adlnadırılan birden fazla işletim sisteminin, **aynı fiziksel makinedeki** donanım kaynaklarını (resources) paylaşarak çalışmasını ifade eder.
- Sanallaştırma sistemleri, kullanıcı ile donanım arasında **mantıksal** bir katman oluşturarak, kullanıcının **doğrudan** fiziksel sistem kaynaklarına erişmesini engeller.
- Bu katman, kullanıcı taleplerini alarak, uygun bir şekilde donanıma ileten, sanallaştırmanın çekirdeği rolündeki **Hypervisor** veya **VMM** (Virtual Machine Monitor) olarak adlandırılan mantıksal bir katmandır. Hypervisor'un bulunduğu katmana göre sanallaştırmanın tipleri vardır.
- Sanallaştırma sadece işletim sistemleri için değildir. Network ve Storage'lar da sanallaştırılabilir.

## 1.1 Avantajları
| Avantaj | Açıklama |
| --- | --- |
| **1. Kolay Yönetilebilirlik** | Sanallaştırma kullanarak, tek bir fizikel makine üzerindeki sunucu ve biglisaların kontrol eidlmesini ve yönetilmesini sağlar. |
| **2. Uyum Sorununun Ortadan Kaldırmak** | Geçmişte çalışmakta olan bilgisayarlarda farklı işletim sistemleri arasaında uyumluluk sorunu yaşanmaktaydı. GÜnümüzede, bir tek fizikel makine üzerine farklı işletim sistmeine sahip ve birbirini etkilemeden aynı anda çalışabilen sanal makinelar kurulabilir. |
| **3. Hata Tespiti ve İzolasyonu** | Sanal makinelerdeki hata sadece o sanal makineyi bağlar, diğerlerini etkilemez. |
| **4. Artırılmış Güvenlik** | Sistem yöneticileri veri ve uygulamları, fiziksel makine üzerindeki farklı sanal makinelere ayırabilirler. |
| **5. Kaynakların Etkin Kullanımı** | Fiziksel makinelerde ek bir uygulama veya servisin çalışmasından ziyade birçok sanal makinenin tek bir fiziksel makine üzerine kurulmasını ile kaynaklar daha etkin kullanılır.  |
| **6. Verilerin Taşınabilirliği** | Sanal Makineler, herhangi bir veri kaybı ve fonksiyonellik kaybetmeden, bir fiziksel makinede, diğerine taşınıp çalışıtırlabilmektedir. |
| **7. Prolemsiz Testler** | Bir veya daha fazla sanal makine, test makinesi olarak kurulabilir, bu şekilde uygulama ve güncelleme sorunları, günlük iş akısı etkilemeden test makinelerinde görülebilir. |
| **8. Hızlı Dağıtım** | Sanal makine sabit diskleri, kopyalanıp başka bir fiziksel makineye kolayca transfer edilebilir. |
| **9. Maliyetlerin Azaltılması** | Daha az fisiksel donanım, elektirik sarfiyatı, soğutmak ihtiyacı ve fiziksel alan kullanımı nedeniyle maliyetler azalmaktadır. |
| **10. Uygulamaları Ayırmak** | Servisler ve uygulamaar birbirleriyle çakışabilir. Sanal makinelerde bunlar farklı yerlere kurularak ayırılabilmektedir. |