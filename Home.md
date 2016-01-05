###Wiki do projektu
***
**Narzędzia:**
+ [SFML](http://www.sfml-dev.org/index.php) (jedyne niezbędne z tej listy) - biblioteka graficzna pod C++
+ [Git](https://git-scm.com/) - system kontroli wersji, dobrze mieć aplikację konsolową, żeby nie musieć zmieniać plików przez serwis Github
+ [GNU Make](https://www.gnu.org/software/make/) - narzędzie wspomagające kompilację, tutaj jedynie pośrednie
+ [CMake](https://cmake.org/) - narzędzie do tworzenia plików makefile (na których działa GNU Make) automatycznie generuje zależności

**Standardowy układ plików i folderów na dysku:**
```
GKiM-Projekt
.
├── BMP to File
│   ├── bin
│   ├── data
│   │   ├── kappa.bmp      (PLIK WEJŚCIOWY)
│   │   ├── output.file    (PLIK WYJŚCIOWY - skompresowana postać obrazka z BMP)
│   └── src
│       ├── CMakeLists.txt
│       ├── ImageWrapper
│       │   ├── ImageWrapper.cpp
│       │   └── ImageWrapper.hpp
│       └── Main
│           └── main.cpp
├── CMake_config
│   ├── ConfigSFML.cmake
│   └── FindSFML.cmake
├── File to BMP
│   ├── bin
│   ├── data
│   │   ├── output.file    (PLIK WEJŚCIOWY, skopiowany z "BMP to file/data")
│   │   └── result.bmp     (PLIK WYJŚCIOWY, BMP utworzony na podstawie danych z powyższego pliku binarnego)
│   └── src
│       ├── CMakeLists.txt
│       ├── FileWrapper
│       │   ├── FileWrapper.cpp
│       │   └── FileWrapper.hpp
│       └── Main
│           └── main.cpp
├── README.md
└── SharedCode
    ├── BinaryFile
    │   ├── BinaryFile.cpp
    │   └── BinaryFile.hpp
    ├── Block
    │   ├── Block.cpp
    │   └── Block.hpp
    └── ByteRun
        ├── ByteRun.cpp
        └── ByteRun.hpp

(output: tree)
```
- **bin** _(nie uwzględniony w repo, dopisany w .gitignore)_  - Będzie zawierał pliki wygenerowane przez cmake i make (m.in. plik wykonywalny).
- **data** _(uwzględniony tylko w "BMP to File", zawiera przykładowe BMPki, dopisany w .gitignore)_ - Będzie zawierał pliki do przerobienia/wynikowe.
- **src** - On i jego podfoldery będą zawierać kod (czy będzie potrzebny/sensowny układ "folder na klasę" nie jestem pewien, możliwe, że nie, ale nagłówkowych i źródłowych raczej nie ma sensu rozdzielać)

**Jak skompilować projekt i dokładać swój kod?**

1. Instalujemy sobie narzędzia: 
  * Linux (bazowany na Debianie, na innych istnieją odpowiedniki APT):
    - SFML: `sudo apt-get install libsfml-dev`
    - Git: `sudo apt-get install git`
    - GNU Make: `sudo apt-get install make`
    - CMake: `sudo apt-get install cmake` opcjonalnie `cmake-gui`<br/>
    W przypadku braku pakietu sudo można go doinstalować poprzez managera pakietów (wyszukać "sudo" i dodać 2 paczki, "sudo..." oraz "sudo-ldap...")
  * Windows:
    - [SFML](http://www.sfml-dev.org/download/sfml/2.3.2/)
    - [Git](https://git-for-windows.github.io/)
    - [GNU Make](http://gnuwin32.sourceforge.net/packages/make.htm)
    - [CMake](https://cmake.org/download/)
    - Dodatkowo:
      + Jeśli ktoś chce mieć więcej Linuxowych narzędzi to może pobrać [Cygwin](https://cygwin.com/).
      + Istnieje też [apka Githuba z GUI dla Windowsa](https://desktop.github.com/)

  Konfiguracja SFMLa z niektórymi IDE i nie tylko: 
    + [Tutorial na SFML-Dev](http://www.sfml-dev.org/tutorials/2.3/)
    + [Tutorial na CPP0x do Code::Blocks](http://cpp0x.pl/kursy/Kurs-SFML-2-x-C++/Instalacja-i-konfiguracja/Konfiguracja-SFML-2-0-Code-Blocks/464)

2. Teraz mamy narzędzia i możemy zająć się pobraniem repo, skompilowaniem projektu i dokładaniem swojego kodu:<br/>
  + [Updateowanie swojego forka repo](http://stackoverflow.com/a/19506355)
  + [Poradnik "krok po kroku" o dokładaniu do repo](http://kbroman.org/github_tutorial/pages/fork.html)

  Kompilacja: [Readme](https://github.com/Dayve/GKiM-Projekt/blob/master/README.md)

  Gdy podamy aplikacji zamieniającej BMP na plik binarny jakiś mały plik, powiedzmy 4x4 px to wygenerowany plik (binarny) można obejrzeć używając np:
  - xxd: `xxd -b ../data/output.file` (co wypisuje binarnie pojedyncze bajty)
  - Programu, którego kod wrzuciłem [tutaj](https://gist.github.com/Dayve/a78aa55caea950eafb69) (ewentualnie zmieniając ścieżkę do pliku binarnego)

**Ważniejsze linki:**
- [Wyjaśnienie konfiguracji SFMLa i CMake](https://github.com/SFML/SFML/wiki/Tutorial%3A-Build-your-SFML-project-with-CMake) (zrobiona, działa, ale prawdopodobnie można ulepszyć, żeby nie używać FindSFML.cmake w obu projektach osobno)
- [Przewodniki](https://guides.github.com/) oraz [podstawowe komendy](http://rogerdudler.github.io/git-guide/) do Git'a
- [Colab na Githubie](http://code.tutsplus.com/articles/team-collaboration-with-github--net-29876)

**Wyjaśnienie wybranych kwestii projektu:**
- Skalowanie wartości odbywa się w prosty sposób: wartość która normalnie mieści się w przedziale 0-255, czyli na 8 bitach jest proporcjonalnie zmniejszana ze wzoru <br/> `fiveBit = eightBit*31/255` na wartość mieszczącą się w przedziale 0-31, czyli na 5 bitach.
- W headerze (32 bity) zapisujemy opcje:
  + Rodzaj kodowania na MSB (najbardziej znaczącym bicie) pierwszej w pamięci 16-bitowej częsci headera, która zawiera na pozostałych bitach szerokość obrazka
  + Skala szarości na MSB drugiej w pamięci 16-bitowej częsci headera, która zawiera na pozostałych bitach wysokość obrazka

  Przy odczytywaniu ilość bloków może zostać obliczona, więc jej nie będziemy zapisywać.
  Header wygląda więc dla little endian przykładowo tak: (numery w nawiasach to kolejność bajtów, adresy rosną w prawo, kolejność (2), (1), (4), (3) wynika z tego, że zapisujemy header do pliku po 2 bajty na raz, najpierw (1) i (2), potem (3) i (4))
  ```
     (2)        (1)        (4)        (3)      Czyli mamy w tym przykładzie:
   1100 0010  1000 0010  0001 1101  0000 0000   - Obrazek 706px (szer.) x 29px (wys.)
   [szer(2)]  ▲[szer(1)] [wys (2)]  ▲[wys(1)]   - Kodowanie Byterun
               |                     |           - Zachowanie kolorów
           codingType            grayscale
  ```

Jeśli ktoś czegoś nie wie to wpisuje po angielsku w Google/na StackOverflow. Komentarze w kodzie i nazwy zmiennych starałbym się pisać również po angielsku. Może się to wydawać niewygodne, ale zwiększa swobodę posługiwania się językiem i czasem wpadają nowe słówka. Nie zmuszam, ale polecam.