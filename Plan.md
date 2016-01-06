### Planowane dwa programy:
* **Kodowanie do naszego formatu. Trzy argumenty na wejściu:**
  - nazwa pliku
  - 0-1 dla rodzaju kodowania
    + 0 kodowanie arytmetyczne na 5 bitach
    + 1 kodowanie Byterun
  - 0-1 dla opcji skala szarości
    + 0 z zachowaniem kolorów
    + 1 przejście na odcienie szarości
* **Dekodowanie do .bmp**

**Przydział pracy:**
  - Kodowanie arytmetyczne: kodowanie: [Dawid](https://github.com/Dayve), dekodowanie: [Bartek](https://github.com/mistraali)
  - Kodowanie Byterun: kodowanie: [Paweł](https://github.com/pawelp022), dekodowanie: [Tomek](https://github.com/BladeRunn3r)

**Jak?/Kto?/Co? - Jeśli przydziały nie są wystarczająco jasne:**
- [x] **ExportFromImg(...)**:<br/>
BMP ==[skalowanie wartości z proporcji]==> 5-bitowe wartości w pliku binarnym
- [x] **ImportFromFile(...)**:<br/>
5bitowe wartości w binarnym ==[skalowanie wartości z proporcji]==> BMP

- [ ] **ExportFromImg_coding(...)**:  (Byterun: [Paweł](https://github.com/pawelp022), Kodowanie Arytmetyczne: [Dawid](https://github.com/Dayve))<br/>
BMP ==[algorytm: Byterun (kodowanie) lub Kodowanie Arytmetyczne]==> Sekwencja generowana przez Byterun lub Kodowanie Arytmetyczne w pliku binarnym
- [ ] **ImportFromFile_coding(...)**:  (Byterun: [Tomek](https://github.com/BladeRunn3r), De-kodowanie Arytmetyczne: [Bartek](https://github.com/mistraali))<br/>
Sekwencja generowana przez Byterun lub Kodowanie Arytmetyczne w pliku binarnym ==[algorytm: Byterun (dekodowanie) lub De-kodowanie Arytmetyczne]==> BMP