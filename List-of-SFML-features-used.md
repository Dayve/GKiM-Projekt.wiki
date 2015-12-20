1) Obiekt klasy sf::Image <br/>
http://www.sfml-dev.org/documentation/2.3.2/classsf_1_1Image.php <br/>
zadeklarowany tu: <br/>
https://github.com/Dayve/GKiM-Projekt/blob/master/BMP%20to%20File/src/ImageWrapper/ImageWrapper.hpp#L13 <br/>
i tutaj: <br/>
https://github.com/Dayve/GKiM-Projekt/blob/master/File%20to%20BMP/src/FileWrapper/FileWrapper.hpp#L12 <br/>
<br/>
2) Wykorzystana jego funkcja loadFromFile: <br/>
http://www.sfml-dev.org/documentation/2.3.2/classsf_1_1Image.php#a9e4f2aa8e36d0cabde5ed5a4ef80290b <br/>
tutaj: <br/>
https://github.com/Dayve/GKiM-Projekt/blob/master/BMP%20to%20File/src/ImageWrapper/ImageWrapper.cpp#L15 <br/>
<br/>
3) Miejscami wykorzystany typ "sf::Uin8", czyli unsigned int 8-bitowy, to samo co "uint8_t" <br/>
<br/>
4) Wykorzystana funkcja (z sf::Image) getPixel: <br/>
http://www.sfml-dev.org/documentation/2.3.2/classsf_1_1Image.php#a8c8460e311dcb00557cb00a81c29163d <br/>
zwracająca sf::Color: <br/>
http://www.sfml-dev.org/documentation/2.0/classsf_1_1Color.php <br/>
tutaj: <br/>
https://github.com/Dayve/GKiM-Projekt/blob/master/SharedCode/BinaryFile/BinaryFile.cpp#L11 <br/>
 <br/>
5) Wykorzystana funkcja (z sf::Image) create: <br/>
http://www.sfml-dev.org/documentation/2.3.2/classsf_1_1Image.php#a1c2b960ea12bdbb29e80934ce5268ebf <br/>
tutaj: <br/>
https://github.com/Dayve/GKiM-Projekt/blob/master/File%20to%20BMP/src/FileWrapper/FileWrapper.cpp#L21 <br/>
 <br/>
6) Wykorzystana funkcja (z sf::Image) saveToFile: <br/>
http://www.sfml-dev.org/documentation/2.3.2/classsf_1_1Image.php#aec0ed16b67df7b512aaa5c53388ba14e <br/>
tutaj: <br/>
https://github.com/Dayve/GKiM-Projekt/blob/master/File%20to%20BMP/src/FileWrapper/FileWrapper.cpp#L22 <br/>