### Wyjaśnienie wybranych kwestii projektu:
- **Skalowanie wartości:**<br/>
Odbywa się w prosty sposób: wartość która normalnie mieści się w przedziale 0-255, czyli na 8 bitach jest proporcjonalnie zmniejszana ze wzoru:<br/> `fiveBitValue = eightBitValue*31/255`<br/> na wartość mieszczącą się w przedziale 0-31, czyli na 5 bitach. <br/>
Trzeba pamiętać, że oba kodowania korzystają z serii wartości już przeskalowanych, chociaż w przypadku Byteruna jest to jedynie uproszczenie, bo zapisywane są one nadal na 8 bitach.

- **Header:**
  + Rozmiar: 40 bitów
  + 16-bitów na szerokość obrazka
  + 16-bitów na wysokość obrazka
  + Skala szarości (1 bit: 0 zachowanie kolorów, 1 przejście na odcienie szarości) na MSB bajtu (5), numer metody na pozostałych jego bitach (0 kodowanie arytmetyczne, 1 Byterun, 2 skalowanie na wartości 5-bitowe)

  Przy odczytywaniu ilość bloków może zostać obliczona, więc jej nie będziemy zapisywać.
  Header wygląda więc dla **little endian** przykładowo tak: (numery w nawiasach to kolejność bajtów, adresy rosną w prawo, kolejność (2), (1), (4), (3), (5) wynika z tego, że zapisujemy header do pliku po 2 bajty na raz, najpierw (1) i (2), potem (3) i (4), na końcu (5))
  ```
     (2)        (1)        (4)        (3)        (5)
 1100 0010  0000 0010  0001 1101  0000 0000  1000 0001
 [szer(2)]  [szer(1)]  [wys (2)]  [wys (1)]  [ Metoda]

 Czyli mamy w tym przykładzie:
 - Obrazek 706px (szer.) x 29px (wys.)
 - Kodowanie Byterun
 - Przejście na odcienie szarości                                              
  ```
- **Docelowy wygląd pliku binarnego:**
  + **Dla kodowania arytmetycznego:**<br/>
  To kodowanie działa na zasadzie przedziałów prawdopodobieństwa, tak więc wymaga mnożenia przez siebie małych liczb zmiennoprzecinkowych. Przyjmujemy równe prawdopodobieństwa dla wszystkich wartości (0-31) równe 1/32 (0.03125), stąd musimy ustalić ile razy możemy przemnożyć przez siebie tą wartość, zanim przekroczymy granicę dokładności typu float. Wynik [tego programu](https://gist.github.com/Dayve/85a770f07bcfbd9541f8) i zapoznanie się z [artykułem o binary32](https://en.wikipedia.org/wiki/Single-precision_floating-point_format) ułatwia zauważenie limitu, wynoszącego 24 mnożenia. <br/>
  Okazuje się jednak, że takie wnioskowanie ma sens tylko dla serii wartości 0. W innym wypadku (czyli też w praktyce) limit będzie wynosił 3 mnożenia, czyli 4 liczby na jedną zmiennoprzecinkową. Wartość tą ustaliłem na podstawie testów, analityczne jej uzasadnienie pozostaje do zrobienia. Plik wynikowy będzie wyglądał w następujący sposób:<br/>
  _Header, 32 bity, a po nim seria liczb zmiennoprzecinkowych (po 32 bity)._

  + **Dla kodowania Byterun:**<br/>
  Byterun działa na zasadzie zliczania wystąpień (n) powtarzających się wartości (B), bądź serii różnych wartości (B1,...,Bn+1). Plik wynikowy będzie zatem wyglądał w następujący sposób:<br/>
  _Header, 32 bity, a po nim seria powtarzających się:<br/> n (ilość, 1 bajt) i B (1 bajt) lub B1,...,Bn+1 (n+1 bajtów),_<br/>gdzie B jest/są przeskalowane na mieszczące się na 5 bitach, ale zapisane nadal na ośmiu.