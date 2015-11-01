###Wiki do projektu
***
**Narzędzia**:
+ [SFML](http://www.sfml-dev.org/index.php) (jedyne niezbędne z tej listy) - biblioteka graficzna pod C++
+ [Git](https://git-scm.com/) - system kontroli wersji, dobrze mieć aplikację konsolową, żeby nie musieć zmieniać plików przez serwis Github
+ [GNU Make](https://www.gnu.org/software/make/) - narzędzie wspomagające kompilację, tutaj jedynie pośrednie
+ [CMake](https://cmake.org/) - narzędzie do tworzenia plików makefile (na których działa GNU Make) automatycznie generuje zależności

**Jak skompilować projekt i dokładać swój kod?** _(SEKCJA DO DOKOŃCZENIA)_
* Linux (Debian based):
  1. Instalujemy sobie narzędzia: 
    - SFML: `sudo apt-get install libsfml-dev`
    - Git: `sudo apt-get install git`
    - GNU Make: `sudo apt-get install make`
    - CMake: `sudo apt-get install cmake` opcjonalnie `cmake-gui`

  2. Teraz mamy narzędzia i możemy zająć się pobraniem repo, żeby dokładać swój kod:<br/>
[Poradnik "krok po kroku"](http://kbroman.org/github_tutorial/pages/fork.html)
* Windows:
  1. 

**Ważniejsze linki:**
- [Wyjaśnienie konfiguracji SFMLa i CMake](https://github.com/SFML/SFML/wiki/Tutorial%3A-Build-your-SFML-project-with-CMake) (zrobiona, działa, ale prawdopodobnie można ulepszyć, żeby nie używać FindSFML.cmake w obu projektach osobno)
- [Przewodniki](https://guides.github.com/) oraz [podstawowe komendy](http://rogerdudler.github.io/git-guide/) do Git'a

Jeśli ktoś czegoś nie wie to wpisuje po angielsku w Google/na StackOverflow. Komentarze w kodzie i nazwy zmiennych starałbym się pisać również po angielsku. Może się to wydawać niewygodne, ale zwiększa swobodę posługiwania się językiem i czasem wpadają nowe słówka. Nie zmuszam, ale polecam.

Welcome aboard<br/>
Dayve