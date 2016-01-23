### Wyjaśnienie wybranych kwestii projektu:
- **Skalowanie wartości:**<br/>
Odbywa się w prosty sposób: wartość która normalnie mieści się w przedziale 0-255, czyli na 8 bitach jest proporcjonalnie zmniejszana ze wzoru:<br/> `fiveBitValue = eightBitValue*31/255`<br/> na wartość mieszczącą się w przedziale 0-31, czyli na 5 bitach. <br/>
Trzeba pamiętać, że oba kodowania korzystają z serii wartości już przeskalowanych, chociaż w przypadku Byteruna jest to jedynie uproszczenie, bo zapisywane są one nadal na 8 bitach.

- **Header:**
  + Rozmiar: 72 bitów (9B)
  + 16 bitów na szerokość obrazka
  + 16 bitów na wysokość obrazka
  + 32 bity na ilość wartości w pliku (double-ów dla kodowanie arytmetycznego, char-ów dla Byteruna albo piątek bitów dla skalowania)
  + 1 bajt na: opcję skali szarości (1 bit: 0 zachowanie kolorów, 1 przejście na odcienie szarości) na MSB bajtu (5), numer metody na pozostałych jego bitach (0 kodowanie arytmetyczne, 1 Byterun, 2 skalowanie na wartości 5-bitowe)

  Przy odczytywaniu ilość bloków może zostać obliczona, więc jej nie będziemy zapisywać.
  Header wygląda więc dla **little endian** przykładowo tak: (numery w nawiasach to kolejność bajtów, adresy rosną w prawo, kolejność (2), (1), (4), (3), (5) wynika z tego, że zapisujemy header do pliku po 2 bajty na raz, najpierw (1) i (2), potem (3) i (4), na końcu (5))
  ```
     (2)        (1)        (4)        (3)        (8)        (7)        (6)        (5)        ( )
 0110 1000  0000 0001  0001 1101  0000 0000  1100 1010  0000 0001  0000 0000  0000 0000  1000 0001
 [szerokość obrazka ]  [ wysokość obrazka ]  [-------- ilość wartości w pliku --------]  [metoda ]

 Czyli mamy w tym przykładzie:
 - Obrazek 360px (szer.) x 29px (wys.)
 - 458 wartości w pliku (ilość jedynie przykładowa)
 - Kodowanie Byterun
 - Przejście na odcienie szarości                                              
  ```
- **Docelowy wygląd pliku binarnego:**
  + **Dla kodowania arytmetycznego:**<br/>
  To kodowanie działa na zasadzie przedziałów prawdopodobieństwa, tak więc wymaga mnożenia przez siebie małych liczb zmiennoprzecinkowych. Przyjmujemy równe prawdopodobieństwa dla wszystkich wartości (0-31) równe 1/32 (0.03125), stąd musimy ustalić ile razy możemy przemnożyć przez siebie tą wartość, zanim przekroczymy granicę dokładności typu float. Wynik [tego programu](https://gist.github.com/Dayve/85a770f07bcfbd9541f8) i zapoznanie się z [artykułem o binary32](https://en.wikipedia.org/wiki/Single-precision_floating-point_format) ułatwia zauważenie limitu, wynoszącego 24 mnożenia. <br/>
  Okazuje się jednak, że takie wnioskowanie ma sens tylko dla serii wartości 0. W innym wypadku (czyli też w praktyce) limit będzie wynosił 3 mnożenia, czyli 4 liczby na jedną zmiennoprzecinkową. <br/>
Jest to na tyle mało, że nie ma mowy o kompresji - wielkości plików wynikowych są wtedy praktycznie takie same jak wejściowych. Dlatego wybieramy typ ['double'](https://en.wikipedia.org/wiki/Double-precision_floating-point_format), który zapewni 10 liczb na jedną zmiennoprzecinkową. Wartość tą ustaliłem na podstawie testów, analityczne jej uzasadnienie pozostaje do zrobienia. Plik wynikowy będzie wyglądał w następujący sposób:<br/>
&nbsp; &nbsp; _Header, 72 bity, a po nim seria liczb zmiennoprzecinkowych (po 64 bity)._

  + **Dla kodowania Byterun:**<br/>
  Byterun działa na zasadzie zliczania wystąpień/długości sekwencji (n) powtarzających się wartości (B), bądź serii różnych wartości (B1,...,Bn+1). Uznałem, że może zostać ulepszony, ponieważ dotychczas kodował on powtarzające się wartości składowych kolorów, co skutkowało dobrą kompresją tylko dla odcieni szarości. Natomiast nawet dla obrazka, który był cały w jednym kolorze Byterun nie był w stanie zmniejszyć wielkości pliku wynikowego.<br/>
Dlaczego? Otóż taki obrazek (cały w jednym kolorze) wygląda np tak:<br/>
&nbsp; D7 21 F0 &nbsp; D7 21 F0 &nbsp; D7 21 F0 ...<br/>
Zadziałałby dobrze jeśli wartości miałyby postać np: (odcienie szarości)<br/>
&nbsp; 21 21 21 &nbsp; D7 D7 D7 &nbsp; F0 F0 F0 ...<br/>
Więc zmodyfikowałem Byterun, tak żeby traktował trójki wartości (kolory) tak jak wcześniej pojedyncze wartości (ten tryb też pozostawiłem, ponieważ sprawdza się dla ustawionej opcji skali szarości). W ten sposób, jeśli na obrazku znajdują się podobne kolory (niekoniecznie identyczne na oryginalnym, ponieważ przy skalowaniu podobne kolory otrzymają tą samą wartość, gdyż jest tylko 32 kolory wynikowe na kanał) to zostaną dobrze skompresowane.
Plik wynikowy będzie zatem wyglądał w następujący sposób:<br/>
&nbsp; &nbsp; _Header, 72 bity, a po nim seria powtarzających się:<br/> 
&nbsp; &nbsp; n (ilość, 1 bajt) i B (1 bajt) lub B1,...,Bn+1 (n+1 bajtów),_<br/>
&nbsp; &nbsp; gdzie B jest/są przeskalowane na mieszczące się na 5 bitach, ale zapisane nadal na ośmiu.<br/>
Lub:<br/>
&nbsp; &nbsp; _Header, 72 bity, a po nim seria powtarzających się:<br/>
&nbsp; &nbsp; n (ilość, 1 bajt) i R G B (po 1 bajcie) lub R1, G1, B1, ...,Rn+1, Gn+1, Bn+1 ((n+1)*3 bajtów),_<br/>
&nbsp; &nbsp; gdzie R G B są przeskalowane na mieszczące się na 5 bitach, ale zapisane nadal na ośmiu.

- **Statystyki - jak dobra jest kompresja:**<br/>
  Poniżej podaję rozdzielczości, rozmiary i procentowy stopień kompresji (im więcej tym lepiej).
  Obrazki do testowania (24-bit BMPs):
  + Losowe kolory pixeli, 256x256 px, 196.7 kB:
    + Kodowanie arytmetyczne: 157.3 kB (125%) ; 52.4kB (375%) (grayscale)
    + Byterun: 197.0 kB (99%) ; 68.4 kB (288%) (grayscale)
    + Skalowanie na 5 bitów: 122.9 kB (160%) ; 41.0 kB (480%) (grayscale)

  + Wszystkie kolory RGB na jednym obrazku, 2048x1024 px, 6.3 MB:
    + Kodowanie arytmetyczne: 5.0 MB (126%) ; 1.7 MB (371%) (grayscale)
    + Byterun: 6.2 MB (101%) ; 2.1 MB (300%) (grayscale)
    + Skalowanie na 5 bitów: 3.9 MB (162%) ; 1.3 MB (485%) (grayscale)

  + Kappa, 341x341 px, 349.3 kB:
    + Kodowanie arytmetyczne: 279.1 kB (125%) ; 93.0 kB (376%) (grayscale)
    + Byterun: 183.8 kB (190%) ; 53 kB (659%) (grayscale)
    + Skalowanie na 5 bitów: 218.0 kB (160%) ; 72.7 kB (480%) (grayscale)

  + Zdjęcie krajobrazu w dobrej jakości, 3872x2592 px, 30.1 MB:
    + Kodowanie arytmetyczne: 24.1 (124%) ; 8.0 MB (376%) (grayscale)
    + Byterun: 15.7 MB (192%) ; 4.8 MB (627%) (grayscale)
    + Skalowanie na 5 bitów: 18.8 MB (160%) ; 6.3 MB (478%) (grayscale)

  + Obrazek w jednym kolorze , 640x400 px, 768.1 kB:
    + Kodowanie arytmetyczne: 614.4 kB (125%) ; 204.8 kB (375%) (grayscale)
    + Byterun: 8.0 kB (9601%) ; 4.0 kB (19202%) (grayscale)
    + Skalowanie na 5 bitów: 480.0 kB (160%) ; 160 kB (480%) (grayscale)
