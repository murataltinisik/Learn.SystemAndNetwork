## 1. Bilgisayarın Tarihçesi

### 1.1 ENIAC (Electronic NUmerical Integrator and Computer)

```
ENIAC; mekanik, elektriksel ve elektronik bileşenlerin bir araya gelmesiyle oluşan, genel amaçlı ilk elektronik bilgisayar olarak kabul edilir.
```

### 1.2 ENIAC'dan Önceki Önemli Gelişmeler
| Sistem | Açıklama |
|---|---|
| **ABC** (Atanasoff–Berry Computer) | John Vincent Atanasoff ve öğrencisi Clifford Berry tarafından 1937–1942 yılları arasında Iowa State College'da geliştirilmiştir. İkili (binary) aritmetik kullanan, elektronik anahtarlama yapan ilk dijital hesaplama cihazıdır. Genel amaçlı değildir; yalnızca doğrusal denklem sistemlerini çözmek için tasarlanmıştır ve programlanabilir değildir. ENIAC'a doğrudan ilham kaynağı olmuştur. |
| **IBM'in İlk Bilgisayar'ı** | 1940'lardan itibaren delikli kart (punch card) tabanlı hesaplama makineleri ve ardından elektronik bilgisayarlar (örn. IBM 701) üretmeye başlamıştır. Ticari pazaraının öncülerindendir. |
| **DOS (Disk Operating System)** | Kişisel bilgisayarlarda disk üzerinden çalışan, komut satırı tabanlı erken dönem işletim sistemlerine verilen genel isimdir. En bilginen örneği MS-DOS'tur. (Microsoft, 1981) |

## Veri Temsili: Bit & Byte

### 2.1 İkili Sistem (Binary Sistem)
*Bilgisayarlar veriyi elktirik sinyali üzerinden ikili (binary) sistemle ifade ederler.*

| Değer | Açıklaması |
|:---:|---|
| **0** | Veri Yok ya da Elektrik Yok anlamına gelir |
| **1** | Veri var ya da Elektirk var anlamına gelir. |

### 2.2 Bit ve Byte Kavramları
- **Bit (b)**: *En küçük veri birimidir; yalnızca `0` veya `1` değerini alabilir.*
- **Byte (B)**: *8 bit'ten oluşan veri birimidir.*

```
byte "B" (Büyük harf ile)
bit "b" (küçük harf ile gösterilir.)
```

### 2.3 Bit-Byte Dönüşümü
`1` byte `8` bit'tir. Dönüştürme işlemi yaparken `byte * 8` şeklinde bir formül kullanabiliriz örn: 2 byte = 2 * 8 = 16 bit'tir.

### ÖZET
- İlk (Genel amaçlı), Elektiriksel, Elektronik ve Mekanik bilgisayar `ENIAC`'dır.
- Öncül (Referans olan) sistemler; ABC, DOS, IBM erken modelleridir.
- `0`: Elektirik Yok/Veri Yok, `1`: Elektirik var/Veri var anlamına gelir.
- 1 Byte (B) = 8 bit'tir (b)
- 1 Karakter = 1 Byte