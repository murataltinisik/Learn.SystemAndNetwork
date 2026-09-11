# 2. Veri Yolu (Data Bus) ve Giriş / İşlem / Çıkış Modeli

## 1. Veri Yolu (Data Bus)
```
Veri Yolu (Data Bus); Bilgisayar içindeki bileşenlerin (işlemci, ram, disk, vb.) arasında veri ve sinyal taşımak için kullanılan iletşim hattıdır. Bileşenler birbirleriyle bu hatlar üzerinde konuş ve bağlanırlar.
```

### 1.1 Veri Yolu Türleri
| Yol Türü | Açıklama |
| :---: | --- |
| **Veri Yolu (Data Bus)** | İşlemci ile bellek/giriş-çıkış birimmleri arasında asıl verinin taşınmasını sağlar. Çift Yönlüdür (hem gönderir hem alır) |
| **Adres Yolu (Address Bus)** | Verinin nereye yazılacağını veya nereden okunacağını belirten bellek adresini taşır. Tek Yönlüdür (İşlemciden Belleğe) |
| ***Kontrol Yolu (Control Bus)* | İşlemin okuma mı yazma mı olduğunu, zamanlamayı ve komutları belirten kontrol sinyallerini taşır. |

```
NOT: Adres yolu "nereye", veri yolu "ne", kontrol yolu "nasıl" sorusuna cevap verir. 
```

### 1.2 Veri Yolu Genişliği
- Veri yolunun bit genişliği (örn: 32 bit, 64-bit), aynı anda kaç bit veri taşıyabileceğini belirler.
- Daha geniş veri yolu: aynı anda daha fazla veri taşınır -> daha yüksek performans anlamına gelir.

## 2. Bilgisayarların Temel İşlem Modeli: Input - Process - Output
```
Her bilgisayar sistemi, temelde şu üç aşamalı döngüyle çalışır.
```

### 2.1 INPUT (Giriş)
- Kullanıcıdan veya dış ortamdan bilgisayara `veri girişini` ifade eder.
- Örnekler: Klavye, fare, tarayıcı, mikrofon, sensörler vs.

### 2.2 PROCESS (İşlem)
- Girilen verinin `İşlemci (CPU)` tarafından işlenmesi, hesaplanması veya yorumlanması aşamasıdır.
- Veri Yolu (data bus), bu aşamada işlemci ile bellek arasındaki veri akışını sağlayan alt yapıdır.

### 2.3 OUTPUT (Çıkış)
- İşlenen verinin kullanıcıya veya başka bir sisteme `sonuç olarak sunulmsıdır.`
- Örnek: Ekran, Yazıcı, Hoparler

## ÖZET
- Veri Yolu (Data bus): Bileşenler arasında iletişim hattı -> Veri / Adres / Kontrol yolu olmak üzere 3 türü vardır.
- Input: Veri Girişi (Klavye, Fare, vb.)
- Process: Verinin CPU üzerinde işlenmesi ve diğer donanım aygıtları ile iletişimi sağlamak.
- Output: İşlenmiş verinin sunulması.