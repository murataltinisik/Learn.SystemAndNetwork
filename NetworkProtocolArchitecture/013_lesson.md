# Subnet'leme ve VLSM (Variable Length Subnetmask)

## 1. Klasik IP Sınıfları (Classful Addressing)

| Sınıf | 1. Octet Decimal Aralık | 1. Octet İlk Bitler | Network ID / Host ID | Subnet Mask | Network Sayısı | Host Sayısı |
|---|---|---|---|---|---|---|
| **A** | 1 – 126 | 0 | N.H.H.H | 255.0.0.0 | 126 | 16.777.214 |
| **B** | 128 – 191 | 10 | N.N.H.H | 255.255.0.0 | 16.382 | 65.534 |
| **C** | 192 – 223 | 110 | N.N.N.H | 255.255.255.0 | 2.097.150 | 254 |
| **D** | 224 – 239 | 1110 | *Multicast için ayrılmıştır* | — | — | — |
| **E** | 240 – 254 | 11110 | *Deneme ve test amaçlı kullanılır* | — | — | — |

**Örnek:** `192.168.1.10` → Binary: `11000000.10101000.00000001.00001010`
- İlk octet **192**, C sınıfı aralığında (192–223) → bu bir **C Class IP**'dir.

---

## 2. C Class'ın Sınırlaması (Problemin Ortaya Çıkışı)

- C Class'ın subnet mask'ı **255.255.255.0** (yani `/24`) → Network ID: `255.255.255.0`, Host ID: `0`.
- Bu network'e **255 IP sığar**, ama **255. IP kullanılamaz** (broadcast adresi için ayrılmıştır) → geriye **254 kullanılabilir host** kalır.
- **400 host'luk** bir network kurmak istersen:
  - C Class **yetmez** (254 < 400).
  - B Class'a geçilebilir ama **65.534 hostluk** yer açar → aşırı israf.
  - Çözüm: **CIDR** öğrenip ihtiyaca göre **özel boyutlu** bir subnet oluşturmak.

---

## 3. CIDR (Classless Inter-Domain Routing)

- CIDR'da **`/` (slash)** kullanımı vardır; bir subnet'in binary gösteriminde **kaç bit'in 1** olacağını belirtir.
- `/n` notasyonu, subnet mask'ın "sözleşmeli" (kısa) yazım şeklidir.

| CIDR | Binary Gösterim |
|---|---|
| `/24` | `11111111.11111111.11111111.00000000` |
| `/16` | `11111111.11111111.00000000.00000000` |
| `/8`  | `11111111.00000000.00000000.00000000` |
| `/32` | Tüm bitler 1 (bir IP adresinde toplam 32 bit vardır) |

> 💡 **Mask'taki 1'ler → Network kısmını**, **0'lar → Host kısmını** temsil eder.

### CIDR'da Sınır: Neden `/32` Değil, En Fazla `/30`?

- Host ID kuralı: bir network'teki host değerleri **1 – 254** aralığında olmalıdır (0 ve 255 kullanılamaz: 0 = Network ID, 255 = Broadcast).
- Bu yüzden her network'te **en az 1 host** ve **en az 1 broadcast IP**'si sığabilmesi gerekir → **en az 2 hostluk** yer açılmalıdır.
- Sonuç: bir subnet **en fazla `/30`** olabilir.
- `/30` binary: `11111111.11111111.11111111.11111100`

---

## 4. `/30`'u Decimal'e Çevirme (Örnek)

```
11111111 . 11111111 . 11111111 . 11111100
   255        255         255        ?
```

Son octet: `11111100`
```
128 + 64 + 32 + 16 + 8 + 4 = 252
```

**Sonuç:** `/30` = **255.255.255.252**

---

## 5. VLSM (Variable Length Subnetmask): Bit Ödünç Alma Mantığı

### ⚠️ Tek Kural (En Kritik Nokta!)

> **Subnet'lemede "octet" kavramını unut!**
> Her octet'te 2⁰'dan yeniden başlamazsın. 2⁷'den sonra bir sonraki octet'te **2⁰ değil, 2⁸ olarak devam edersin.**

```
11111111111111111111111 0 . 00000000
                        ↑2⁰ (YANLIŞ)

11111111111111111111111 0 . 00000000
                              ↑2⁸ (DOĞRU)
```

Çünkü 32 bitlik mask, aslında **kesintisiz tek bir bit dizisidir**; 4 ayrı 8'lik grup gibi düşünmek hataya yol açar.

### Örnek: 400 Host'luk Network İhtiyacı

C Class'ın subnet'i `255.255.255.0` (yani `/24`) idi ve 254 host sığdırıyordu.

400 host'a yer açmak için **1'leri sola doğru bir basamak azaltırız** (host tarafına 1 bit devrederiz):

```
/24:  11111111.11111111.11111111.00000000   → 254 host
/23:  11111111.11111111.11111110.00000000   → ?
```

**Hesaplama:**
- 3. octet'teki son bit artık 0 olduğu için, o bit **2⁸ = 256** değerinde host katkısı sağlar.
- Toplam host kapasitesi: `256 (2⁸) + 255 (son octet'in tamamı) = 511 host`
- **Broadcast için 1 adet çıkarılır** → **510 kullanılabilir IP**

**Sonuç:** `/23` seçilirse 400 host rahatça sığar (510 ≥ 400). ✅ `/24` yetersizdi. ❌

---

## 6. İkinin Kuvvetleri (Ezberlenmesi Gereken Tablo)

| Kuvvet | Değer | Kuvvet | Değer |
|---|---|---|---|
| 2⁰ | 1 | 2⁸ | 256 |
| 2¹ | 2 | 2⁹ | 512 |
| 2² | 4 | 2¹⁰ | 1.024 |
| 2³ | 8 | 2¹¹ | 2.048 |
| 2⁴ | 16 | 2¹² | 4.096 |
| 2⁵ | 32 | 2¹³ | 8.192 |
| 2⁶ | 64 | 2¹⁴ | 16.384 |
| 2⁷ | 128 | | |

---

## 7. Tam CIDR / Subnet Mask / Host Tablosu

| CIDR | Subnet Mask | Toplam IP | Kullanılabilir IP |
|---|---|---|---|
| /32 | 255.255.255.255 | 1 | 1 |
| /31 | 255.255.255.254 | 2 | 0 |
| /30 | 255.255.255.252 | 4 | 2 |
| /29 | 255.255.255.248 | 8 | 6 |
| /28 | 255.255.255.240 | 16 | 14 |
| /27 | 255.255.255.224 | 32 | 30 |
| /26 | 255.255.255.192 | 64 | 62 |
| /25 | 255.255.255.128 | 128 | 126 |
| /24 | 255.255.255.0 | 256 | 254 |
| /23 | 255.255.254.0 | 512 | 510 |
| /22 | 255.255.252.0 | 1.024 | 1.022 |
| /21 | 255.255.248.0 | 2.048 | 2.046 |
| /20 | 255.255.240.0 | 4.096 | 4.094 |
| /19 | 255.255.224.0 | 8.192 | 8.190 |
| /18 | 255.255.192.0 | 16.384 | 16.382 |
| /17 | 255.255.128.0 | 32.768 | 32.766 |
| /16 | 255.255.0.0 | 65.536 | 65.534 |
| /8  | 255.0.0.0 | 16.777.216 | 16.777.214 |

> 💡 **Genel formüller:**
> - Toplam IP = 2⁽³²⁻ᶜᵢᵈʳ⁾
> - Kullanılabilir IP = Toplam IP − 2 (Network ID ve Broadcast için)

---

## 8. Özet: Aklında Kalması Gereken 3 Kural

1. **Mask'taki 1 = Network, 0 = Host.** `/n`, kaç bit'in 1 olduğunu ifade eder.
2. **Bit ödünç aldıkça** (1'ler sağa doğru artırıldıkça) → network sayısı **2 katına çıkar**, host sayısı **yarıya iner**. Aksi yönde (1'ler sola azaltıldıkça) tam tersi olur.
3. Her subnette **Network ID ve Broadcast IP'si** her zaman rezervedir → bu yüzden en dar kullanılabilir subnet **`/30`**'dur (2 kullanılabilir host).