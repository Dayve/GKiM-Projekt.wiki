### Kompresja w liczbach:

**Jak dobrą uzyskujemy kompresję?**<br/>
  Poniżej podaję rozdzielczości, rozmiary i procentowy stosunek rozmiarów wejściowy/wynikowy.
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
