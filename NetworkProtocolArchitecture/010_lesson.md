# 1. Sayı Sistemleri

## 1.1 Binary (İkilik):
- 0 ve 1 olmak üzere **2** rakamdan oluşur.
- Örn; 110000001010100000000100001010
- Kayhan isminden ikilik (binary) düzende anlaığı şudur. <br/> 01001011 01100001 01111001 01101000 0110001 01101110

## 1.2 Decimal (Ondalık)
- 0,1,2,4,5,6,7,8 ve 9 olmak üzere **10** rakamdan oluşur.
- Örn; 192.168.1.10
- Kayhan isminden ondalık (decimal) düzende anladığı şudur. <br/> 075 097 121 104 097 110

## 1.3 Hexadecimal (Onaltılık)
- 0,1,2,4,5,6,7,8,9, A,B,C,D,E,F olmak üzere **16** karakterden oluşur.
- Örn; 86:7F:74:12:34:56
- Kayhan isminden onaltılık (hexadecimal) düzende anladığı şudur. <br/> 4B 61 79 68 61 6E

# 2. IP (Internet Protocol) Adresi
- Ip Adresleri, cihazların network'teki yerlerini belirtir. Hangi ağda olduğunu ve ağdaki kimliğini (ID'sini) belirtir.
- Ip adresleri 32 bit'lik, binary düzende olan mantıksal bir sayıdır.
- Örn: 110000001010100000000100001010 <br/><br/> Böyle bir sayıyı hatırlamk ve yazmak zor olduğu için önce 4 parçaya bölünür.<br/>11000000.10101000.00000100.000010100 <br/> her bir parçaya **'oktet'** adı verilir. Her IP'de4 octet vardır.<br/><br/> Her octet de decimal'e (ondalık'a) çevrilir.<br/> IP artık bizler için 192.168.1.10 şeklindedir.<br/>Bilgisayar için hala en başındaki gibi binary'dir (ikilik'tir.)
- Kolaylık sağladığımız bu işleme **'Dotted Decimal'** adı verilir.
- Her octet minimum 0;maksimum 255 değerini alabilir.

## 2.1 Network ID
Network'ün kendine ait ID'sidir. Bu ID, cihazların hangi ağda olduğunu belirtir. Aynı ağda olan cihazların Network ID'leri aynı olmak zorundadır. (Binary İkilik'de 1'lik bitlerin art arda diziliminden oluşur.Araya 0 giremez)

## 2.2 Host ID
Cihazın, ağda kendisini tanımlayan ID'dir. Aynı ağda olan cihazlaırn HOST ID'leri farklı olmak zorundadır. Host ID'leri minimum 0;maksimum 254 olabilir. (C class'ta mimimum 1'dir, 0 olamaz. )

# ÖZET (ÇOK ÖNEMLİ UNUTMA)
- Bir Networkteki IP'lerin Network ID'si aynı, Host ID'leri farklı olmak zorundadır.
- Bir IP Adresinde (Network ve HOST ID dahil) 255'ten büyük rakam olamaz.
- Her IP'nin, subnet'i de olmak zorundadır. (Network ve Host ID'lerini belirlemek adınadır.)
- 127.0.0.1 IP'sini kullanamazsınız! Bu IP, bilgisayarın kendinse tahsistir. Network'teki yerinden bağımsız olarak her bilgisayarın kendisini temsil eder. (Loopback IP denir.)
- 223'ten büyük rakalı IP'leride kullanamzsınız! <br/> 224 ile 255 arasındaki bu aralık, networksel işlemler ve ototatik iletşimler içindir. (Örneğin broadcast yapmak gibi.)

