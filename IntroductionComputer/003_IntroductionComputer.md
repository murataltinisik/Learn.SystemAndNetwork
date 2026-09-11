# Merkezi İşlem Birimi (CPU - Central Processing Unit)

## 1. İşlemcinin Çalışma Mantığı
- İşleci, işlemleri parçalara bölerek işler. Bu parçalara **döngü (clock cycle)** denir.
- İşlemcinin bir saniyede işleyebildiği döngü sayısı, **işlemcinin hızını (Ghz)** belirler.
- Örnek: 3Ghz hızındaki bir işlemci saniyede 3 Milyar döngü işleyebilir.
    - Bir toplama işlemi 10 döngü gerektiryorsa -> bu işlemci saniyede 300 milyon toplama işlemi yapabilir.

## 2. İşlemcideki 7 Temel Birim
| # | Birim | Görev |
| :---: | --- | --- |
| 1 | **Control Unit (CU)** | İşlemciye gelen ve işlemcide çıkan işlemlerin organizasyonunu sağlar. | 
| 2 | **Prefecth Unit** | İşlemciye komut (instruction) gönderir, iş verir; işleri L1 Cache'e bırakır. | 
| 3 | **Decode Unit** | Bir komutu Execution Unit'e göndermeden önce alt parçalara (thread'lere) böler. |
| 4 | **Execution Unit** | `ALU` + `FPU`'dan oluşur. |
| 5 | **Register** | Control Unit ve Execution Unit için geçici bellek yani bir nevi karalama defteridir. |
| 6 | **Cache (L1/L2/L3)** | İşlemcinin `not defteri ve görev listesi`'dir. |
| 7 | **Bus Interface Unit** | Address ve Data Bus'lara erişim sağlar; işlemcinin giriş-çıkış kapısıdır. |

### 2.1 Execution Unit Alt Birimleri
- **ALU (Aritmetic Logic Unit):** İşlemcideki matematiksel ve mantıksal işlemleri yapar. Bir işlemcide birden fazla ALU bulunabilir.
- **FPU (Floating Point Unit):** İleri düzey matematiksel işlemleri yapar.

### 2.2 Cache Katmanları
- **L1:** İşlemci hızında çalışan önbellek; en sık kullanılan bilgiler burada tutulur.
- **L2:** L1 gibi kullanılır; L1'de yer kalmayınca devreye girer. L1 kadar hızlı olmasada daha kapasiteli.
- **L3:** En Kapasitel fakat en yavaş bellek katmanıdır.

> 🔺 **Bellek Hiyerarşisi (hızdan kapasiteye doğru):**
> `Register → L1 → L2 → L3 → RAM → Swap`
> Yukarı çıktıkça **hız artar**, aşağı indikçe **kapasite artar**.

## 3. Mikroişlemci Teknolojileri

### 3.1 Pipelining
- İşlemci, bir instruction'ı işlemeye başlamadan önce **süren instruction'ın bitmesini** *beklemez*.
- Prefetech Unit, Decode Unit'e iş gönderirken meşguliyet durumunu gözetmez; L1 Cache'de boş alan buldukç iş gönderir.
- İlk defa Intel i486 işlemcide kullanılmıştır.
- Daha gazla adım eklenerek **Hyper-Pipelined** teknolojisi geliştirilmiştir.

### 3.2 SuperScalar
- İşlemcide **birden fazla execution unit** bulmasını sağlayan teknolojidir.
- FPU tektir ve ortak kullanılır, fakat **ALU sayısı arttırılmıştır.**
- Execution Unit işleri **sıradan değil, karışık alabilir.**

### 3.3 Out-of-Order Execution
- A işleminin tamamlanması B işlenin sonucu bağlıysa kullanılır.
- A İşlemi, B İşlemini beklerken **pipeline'da değil, buffer'da (reservation/instuction buffer)** bekletilir - yani sırada değil, **kenarda bekletilir.**

### 3.4 Branch Prediction
- Prefect Unit, İşlemlerin başarı durumuna göre sıradaki işleri dallandırarak **branching** pipeline'a gönderir.
- Bir işlemin sonucu beklenenden farklı/hatalı çıkarsa, arkasındaki işler durdurulur ve pipeline'dan çıkarılır.
- Bu kaybı azaltmak için **tahmin belleği** kullanılır -> bu belleğe **Branch Target Buffer (BTB)** denir.

### 3.5 Speculative Execuion
- Matemetiksel işlemlerin yanı sıra **mantıksal işlemleri'de** Out-of-Order Execution'a dahil eder.
- Koşul içermeyen mantıksal işlemleri tahmin yoluyla yapar.
- Kesinleşmiş tahminleri **geçiçi register'dan alıp kalıcı regitser'a gönderir.**

### 3.6 EPIC (Explicitly Parallel Instruction Computing)
- Paralel işlem yapabilmeyi hızlandırmak amacıyla geliştirilmiştir.
- Prefecth Unit, Execution Unit'e hangi işlemlerini paralel işlenebileceğini bildirir.
- Tahminlerin başarısı için ileri matemetiksel formüller içerir.

### 3.7 Hyper Threading
- Tek bir çekirdek içinde 2 set register'a sahip olmak teknolojisidir.
- Bu sayede her işlemci mantıksal olarak 2 adet gibi çalışır.
- 2 Çekirdekli Hyper-Threading bir CPU, 4 Thread'i eş zamanlı işleyebilir.
- İşletim sistemi Threadleri tanır ve farklı mantıksal/fiziksel işlemcilere dağıtır.
- Sonuç olarak: %30'a varak performans artışı sağlanır.

## 4. CPU'larda Veri Yolları (BUS)
### 4.1 Adres Yolu (Address Bus)
- Veriler bellekte 8 bitlik bloklar halinde saklanır ve her bloğun bir adresi vardır.
- İşlemci, bellekteki verilere ulaşırken bu adresleri adres yolu üzerinden kullanılır.

### 4.2 Veri Yolu (Data Bus)
- Bellekte adreslenmiş bloklardaki veriler, veri yolu aracaılığıyla taşınır.

### 4.3 Front Side Bus (FSB) ve Back Side Bus (BSB)
| YOL | KONUM | TANIM |
| --- | --- | --- |
| **FRONT SIDE BUS (FSX)** | Anakart Üzerinde | **İşlemci ile bellek arasındaki** veri yoludur |
| **BACK SIDE BUS (BSB)**| İşlemcinin içinde | **İşlemci ile L2 CACHE arasındaki** veri yoludur.|  