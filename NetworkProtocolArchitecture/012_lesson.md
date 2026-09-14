# Decimal'den Binary'ye Çevirme

## 1. Temel Mantık

Bir IP adresi **4 octet**'ten (8'er bitlik 4 bölümden) oluşur. Örnek:

```
10 . 5 . 37 . 156
```

Her octet, 8 bitlik bir ikili sayıya karşılık gelir:

```
10.5.37.156  →  00001010 . 00000101 . 00100101 . 10011100
```

Her bir bit basamağı, 2'nin kuvvetlerini temsil eder (soldan sağa 2⁷'den 2⁰'a):

| 2⁷ | 2⁶ | 2⁵ | 2⁴ | 2³ | 2² | 2¹ | 2⁰ |
|---|---|---|---|---|---|---|---|
| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

> 💡 Bu 8 sayıyı (**128 64 32 16 8 4 2 1**) ezbere bilmek, çevrim işleminin temelini oluşturur.

---

## 2. Çevrim Yöntemi (Adım Adım)

**Kural:** Her octet'teki decimal sayının altına `128 64 32 16 8 4 2 1` dizisini yaz ve soldan sağa doğru şu soruyu sor:

> *"Elimdeki sayının içinde bu değer var mı (bu değerden büyük/eşit mi)?"*
> - **Var/Eşit veya büyükse:** bit'e **1** yaz, o değeri sayıdan **çıkar**, kalanla devam et.
> - **Yoksa:** bit'e **0** yaz, aynı sayı ile bir sonraki (daha küçük) değere geç.

---

## 3. Örnek: 192 → Binary

```
       128  64  32  16  8  4  2  1
192 →    1   1   0   0  0  0  0  0
```

**Adım adım:**
1. 192'nin içinde **128** var mı? → Var! **1** koy → 192 − 128 = **64** kaldı.
2. 64'ün içinde **64** var mı? → Var! **1** koy → 64 − 64 = **0** kaldı.
3. 0'ın içinde **32** var mı? → Yok! **0** koy.
4. Kalan tüm basamaklar için de 0'ın içinde o değer olmadığından hepsine **0** yazılır.

**Sonuç:** `192 = 11000000`

---

## 4. Örnek: 168 → Binary

```
       128  64  32  16  8  4  2  1
168 →    1   0   1   0  1  0  0  0
```

**Adım adım:**
1. 168'in içinde **128** var mı? → Var! **1** koy → 168 − 128 = **40** kaldı.
2. 40'ın içinde **64** var mı? → Yok! **0** koy.
3. 40'ın içinde **32** var mı? → Var! **1** koy → 40 − 32 = **8** kaldı.
4. 8'in içinde **16** var mı? → Yok! **0** koy.
5. 8'in içinde **8** var mı? → Var! **1** koy → 8 − 8 = **0** kaldı.
6. Kalan basamaklar (4, 2, 1) için 0'ın içinde o değerler olmadığından hepsine **0** yazılır.

**Sonuç:** `168 = 10101000`

---

## 5. Tam Örnek: 192.168.5.10 → Binary

| Octet | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 | Binary |
|---|---|---|---|---|---|---|---|---|---|
| **192** | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | `11000000` |
| **168** | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | `10101000` |
| **5**   | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | `00000101` |
| **10**  | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | `00001010` |

**Sonuç:**
```
192.168.5.10  →  11000000.10101000.00000101.00001010
```

---

## 6. Pratik İpucu

- Her zaman **128**'den başlanır, en büyükten en küçüğe doğru gidilir.
- Bir basamakta "var" denilirse o değer sayıdan çıkarılır ve kalan değerle devam edilir.
- 8 basamağın toplamı her zaman **255**'tir (128+64+32+16+8+4+2+1=255) → bu yüzden bir octet'in maksimum decimal değeri **255**'tir.
- Sonuç her zaman 8 haneli (8 bit) olmalıdır; eksik haneler baştan **0** ile tamamlanır (örn: 5 → `00000101`).