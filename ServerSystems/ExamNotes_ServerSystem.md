# 1. Soft Error Nedir? 
Bellek hücresinin elektirik sinyalinden geçici olarak etkilenmesidir.

# 2. Hard Error
Fiziksel bir hatadan kaynaklanır ve 3 yöntemle (Online Spare, Mirrored, RAID Memory) ile önlenid.r

# 3. Parity Control'de 
- Her 1 byte'a 1 bit parity bilgisi eklenir.
- Hatayı tespit eder ama hangi bitte olduğunu bilemediği için düzeltemez.

# 4. ECC (Error Checking and Correcting)'de
- Belleğe yazılan her 64 bit'e 8 bit parity bilgisi ekler.
- 4 bit'lik hatayı algılar ama sadece 1 tanesini düzeltebilir.

# 5. AECC (Advanced ECC) 
- Memory controller'da 4 adet EDC (Error Detection and Correction) devresi bulunur.
- 256 bit'lik veri bu 4 devreye 64'er bit halinde bölünerek gönderilir.
- 4 adet ram zorunlduur.

# 6. iSCSI'de Initiator ve Target arasında;
- oturum (session) işlemi gerçekleşir.

# 7. RAID 5
- En az 3 disk gereklidir.
- 1 diske kadar hata toleransı sağlar, **(kabul edilemez 2 disk arızası)**

# 8. RAID 10 (1+0)
RAID 10'da önce RAID 1 (mirror) grupları oluşturulur, ardından bu gruplar kendi arasında RAID 0 (stripe) uygulanır; böylece hem hız hem hata toleransı sağlanır.