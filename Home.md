###Pseudo-Wiki do projektu
***
Linki do tutoriali:
+ SFML:
  * [Main Page](http://www.sfml-dev.org/index.php)
  * [Dokumentacja](http://www.sfml-dev.org/documentation/2.3.2/)
  * Najważniejsza klasa: [Image Class](http://www.sfml-dev.org/documentation/2.0/classsf_1_1Image.php)
+ Make:
  * [GNU Make - Strona główna](http://www.gnu.org/software/make/)
  * [Manual](http://www.gnu.org/software/make/manual/html_node/index.html#toc-Overview-of-make)
+ Git:
  * [Simple Guide](http://rogerdudler.github.io/git-guide/)

Jeśli masz pobranego SFML'a i zainstalowanego g++ i GNU Make to możesz po pobraniu całego repo skompilować kod jednym poleceniem:
    `make`,
i uruchomić apkę:
    `make run`.
Nie trzeba usuwać binarki (poprzez `make clean`) przed wrzuceniem commita, bo dodałem ignorowanie katalogu bin/ (do którego wrzucana jest tworzona binarka - patrz makefile). Gdyby nie to, binarka bez rozszerzenia byłaby wyświetlana jako dodany plik przez `git status`.

Jeśli korzystasz z winshitu i np: Code::Blocks to w necie idzie znaleźć tutoriale jak to skonfigurować z SFML'em. Można korzystać z make też pod winshitem.

Oprócz tego, jeśli ktoś czegoś nie wie to wpisuje po angielsku w Google/na StackOverflow (jeszcze nie miałem problemu z kodem/konfiguracją, którego nie rozwiązałem w ten sposób). Komentarze w kodzie i nazwy zmiennych starałbym się pisać również po angielsku. Może się to wydawać niewygodne, ale zwiększa swobodę posługiwania się językiem i czasem wpadają nowe słówka, nie zmuszam, ale polecam.

Welcome aboard<br/>
Dayve