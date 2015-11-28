###Wiki do projektu
***
**Narzędzia:**
+ [SFML](http://www.sfml-dev.org/index.php) (jedyne niezbędne z tej listy) - biblioteka graficzna pod C++
+ [Git](https://git-scm.com/) - system kontroli wersji, dobrze mieć aplikację konsolową, żeby nie musieć zmieniać plików przez serwis Github
+ [GNU Make](https://www.gnu.org/software/make/) - narzędzie wspomagające kompilację, tutaj jedynie pośrednie
+ [CMake](https://cmake.org/) - narzędzie do tworzenia plików makefile (na których działa GNU Make) automatycznie generuje zależności

**Układ plików i folderów na dysku:**
```
GKiM-Projekt
├── cmake_modules
│   └── FindSFML.cmake
├── BMP to File
│   ├── bin
│   ├── data
│   │   └── testfile.bmp
│   └── src
│       ├── Class1
│       │   ├── class1.cpp
│       │   └── class1.hpp
│       ├── CMakeLists.txt
│       └── Main
│           └── main.cpp
└── File to BMP
    ├── bin
    ├── data
    │   └── input.file
    └── src
        ├── Class2
        │   ├── class2.cpp
        │   └── class2.hpp
        ├── CMakeLists.txt
        └── Main
            └── main.cpp
(output: tree)
```
- **bin** _(nie uwzględniony w repo, dopisany w .gitignore)_  - Będzie zawierał pliki wygenerowane przez cmake i make (m.in. plik wykonywalny).
- **data** _(nie uwzględniony w repo, dopisany w .gitignore)_ - Będzie zawierał pliki do przerobienia/wynikowe.
- **src** - On i jego podfoldery będą zawierać kod (czy będzie potrzebny/sensowny układ "folder na klasę" nie jestem pewien, możliwe, że nie, ale nagłówkowych i źródłowych raczej nie ma sensu rozdzielać)

**Jak skompilować projekt i dokładać swój kod?**

1. Instalujemy sobie narzędzia: 
  * Linux (bazowany na Debianie, na innych istnieją odpowiedniki APT):
    - SFML: `sudo apt-get install libsfml-dev`
    - Git: `sudo apt-get install git`
    - GNU Make: `sudo apt-get install make`
    - CMake: `sudo apt-get install cmake` opcjonalnie `cmake-gui`
  * Windows:
    - [SFML](http://www.sfml-dev.org/download/sfml/2.3.2/)
    - [Git](https://git-for-windows.github.io/)
    - [GNU Make](http://gnuwin32.sourceforge.net/packages/make.htm)
    - [CMake](https://cmake.org/download/)
    - Dodatkowo:
      + Jeśli ktoś chce mieć więcej Linuxowych narzędzi to może pobrać [Cygwin](https://cygwin.com/).
      + Istnieje też [apka z GUI dla Windowsa](https://desktop.github.com/)

  Konfiguracja SFMLa z niektórymi IDE i nie tylko: 
    + [Tutorial na SFML-Dev](http://www.sfml-dev.org/tutorials/2.3/)
    + [Tutorial na CPP0x do Code::Blocks](http://cpp0x.pl/kursy/Kurs-SFML-2-x-C++/Instalacja-i-konfiguracja/Konfiguracja-SFML-2-0-Code-Blocks/464)

2. Teraz mamy narzędzia i możemy zająć się pobraniem repo, skompilowaniem projektu i dokładaniem swojego kodu:<br/>
[Poradnik "krok po kroku" o dokładaniu do repo](http://kbroman.org/github_tutorial/pages/fork.html)<br/>
Żeby skompilować kod, przechodzimy do katalogu `bin` w którymś z dwóch podkatalogów i uruchamiamy CMake, żeby wygenerować makefile: `cmake ../src`. Następnie kompilujemy kod: `make` i możemy już uruchomić apkę: `./App`.<br/>
Gdy podamy jej jakiś mały plik, powiedzmy 4x4 px to wygenerowany plik (binarny) można obejrzeć używając np:
  - Hexdumpa: `hexdump output.file -v -e '"[" 3/1 "%2X ""]\n"'` <br/>
(co daje wartości bajtów w formacie szesnastkowym postaci [r g b])
  - xxd: `xxd -b output.file` (co wypisuje binarnie pojedyncze bajty)
  - Programu, którego kod wrzuciłem [tutaj](https://gist.github.com/Dayve/a78aa55caea950eafb69) (ewentualnie zmieniając ścieżkę do pliku binarnego)

**Ważniejsze linki:**
- [Wyjaśnienie konfiguracji SFMLa i CMake](https://github.com/SFML/SFML/wiki/Tutorial%3A-Build-your-SFML-project-with-CMake) (zrobiona, działa, ale prawdopodobnie można ulepszyć, żeby nie używać FindSFML.cmake w obu projektach osobno)
- [Przewodniki](https://guides.github.com/) oraz [podstawowe komendy](http://rogerdudler.github.io/git-guide/) do Git'a
- [Colab na Githubie](http://code.tutsplus.com/articles/team-collaboration-with-github--net-29876)

**Wyjaśnienie wybranych kwestii projektu:**
- Skalowanie wartości odbywa się w prosty sposób: wartość która normalnie mieści się w przedziale 0-255, czyli na 8 bitach jest proporcjonalnie zmniejszana ze wzoru <br/> `fiveBit = eightBit*31/255` na wartość mieszczącą się w przedziale 0-31, czyli na 5 bitach.
- W headerze zapisujemy ilość bloków (struktura block, 5 bajtów) w pliku. Jako headera używamy zmiennej 32-bitowej, gdyż nie ma czegoś takiego jak uint24_t (_"There is no standard 24-bit or 48-bit integer types provided by GCC or MinGW in a platform independent way"_), a 16 bitów nie wystarczy do zapisania ilości bloków dla więcej niż 43 688 px (209 x 209 px), gdyż 2 bity musimy użyć na zapisanie opcji (1)skali szarości i (2)rodzaju kodowania. Stąd mamy maksymalne ilości bloków dla: <br/> 
  + Headera 16-bitowego: `(2^14 - 1) = 16 383 blocks = 131 064 fives = 43 688 px (209 x 209 px)`
  + Headera 32-bitowego: `(2^30 - 1) = 1 073 741 823 blocks = 8 589 934 584 fives = 2 863 311 528 px (53509 x 53509 px)`

  Kolejność dwóch bitów na początku headera, oznaczających rodzaj kodowania i przechodzenie na skalę szarości jest taka sama jak podawana w argumentach przy uruchamianiu programu. Header wygląda więc dla little endian tak: (numery w nawiasach to kolejność bajtów/bitów, adresy rosną w prawo)
  ```
      (4)        (3)        (2)         (1)
   0001 1101  0000 0000  0000 0000  11 00 0000
           ilość bloków(2)           ▲▲ ilość bloków(1)
                                     | \
Czyli w tym przykładzie:         |  grayscale (2^30)
- przechodzimy na skalę szarości |
- używamy kodowania Byterun      |
- ilość bloków to 29           codingType (2^31)
```

Jeśli ktoś czegoś nie wie to wpisuje po angielsku w Google/na StackOverflow. Komentarze w kodzie i nazwy zmiennych starałbym się pisać również po angielsku. Może się to wydawać niewygodne, ale zwiększa swobodę posługiwania się językiem i czasem wpadają nowe słówka. Nie zmuszam, ale polecam.

Welcome aboard<br/>
Dayve