# C++ İle Döngüler (for ve do-while)


# Nerede Karşılaştım?
Programlamaya giriş dersinde aynı işlemi birden çok kez yazdırmak gerektiğinde karşılaştım, her seferinde aynı satırı tekrar yazmak yerine döngü kullanıldığını öğrendim.


# Ne Öğrendim?
Döngülerin bir koşul sağlandığı sürece kodun tekrar çalışmasını sağladığını öğrendim. Ve iki döngü arasında şöyle bir fark var:

- **for döngüsü:** Kaç kere döneceği baştan belli ise kullanılıyor. Başlangıç, koşul ve artış aynı satırda yazılıyor.
- **do-while döngüsü:** Koşul en sonda kontrol edildiği için koşul yanlış olsa bile içindeki kod en az bir kere çalışıyor.

# Örnek
Aşağıdaki örnekte **for** döngüsü ile 1'den 10'a kadar olan sayıların toplamı yapılıyor,
```cpp
 #include <iostream> 
 using namespace std;

int main() {
  int toplam = 0;
  for (int i = 1; i <= 10; i++) {
    toplam = toplam + i;
 }

 cout << "Toplam: " << toplam;
 return 0;
 } 
```

Bu örnekte de **do-while** döngüsü ile kullanıcı 0 girene kadar sayı isteniyor,
```cpp
#include <iostream>
using namespace std;

int main() {
  int sayi;

  do {
      cout << "Bir sayi girin (cikmak icin 0): ";
      cin >> sayi;
  } while (sayi != 0);

  cout << "Program bitti.";
  return 0;
  }
```
  # Kaynak
- [Programlamaya Giriş - for Döngüsü (GitHub)](https://github.com/sinanilyas/cpp/tree/master/Windows/14%20for%20dongusu)
- [Programlamaya Giriş - do-while Döngüsü (GitHub)](https://github.com/sinanilyas/cpp/tree/master/Windows/17%20do-while%20dongusu)




 
