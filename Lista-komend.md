# Lista komend

**Zdania złożone**

Można wydawać więcej niż jedną komendę służą do tago zdania złożone. Przykładowa formuła: _"komenda1 i komenda2"_.

**Komendy służące do przemieszczania:**
* **znajdź trase do [podaj współrzędne x, y]** - znajduje trase do podanych parametrów i się tam przemieszcza, jeśli parametry są poza obszarem ekploracji wypisuje "Podana pozycja jest poza obszarem ekploracji", jeśli znajduje się tam obiekt wypisze "Podana pozycja koliduje z obiektem: _nazwa obiektu_", rozkazy podobne: **_wyszukaj do, szukaj do, poszukaj do, automat do, auto do, automatycznie do, wyznacz do_**
* **idź do [podaj współrzędne x, y]** - przemieszcza sie do wskazanego kierunku, jeśli napotka przeszkodę wypisze "Nie można przejść gdyż napotkano obiekt: _nazwa obiektu_", jeśli łazik napotka koniec obszaru eksploracji do wypisze "Podana pozycja jest poza obszarem ekploracji"
* **idź po prostej do [podaj współrzędne x, y]** - przemieszcza sie do wskazanego kierunku, jeśli napotka przeszkodę wypisze "Nie można przejść gdyż napotkano obiekt: _nazwa obiektu_", jeśli łazik napotka koniec obszaru eksploracji do wypisze "Podana pozycja jest poza obszarem ekploracji"
* **przesuń się o [ile ma sie przesunąć] w [podaj kierunek]** - przemieszcza się we wskazany kierunek, jeśli napotka przeszkodę wypisze "Nie można przejść gdyż napotkano obiekt: _nazwa obiektu_", jeśli łazik napotka koniec obszaru eksploracji do wypisze "Podana pozycja jest poza obszarem ekploracji", rozkazy podobne: _**cofać się, jechać, przesunąć się**_
* **przesuń się o [ile ma sie przesunąć] [podaj kierunek]** - przemieszcza się we wskazany kierunek, jeśli napotka przeszkodę wypisze "Nie można przejść gdyż napotkano obiekt: _nazwa obiektu_", jeśli łazik napotka koniec obszaru eksploracji do wypisze "Podana pozycja jest poza obszarem ekploracji", rozkazy podobne: _**cofać się, jechać, przesunąć się**_
* **przesuń się w [podaj kierunek] o [ile ma sie przesunąć]** - przemieszcza się we wskazany kierunek, jeśli napotka przeszkodę wypisze "Nie można przejść gdyż napotkano obiekt: _nazwa obiektu_", jeśli łazik napotka koniec obszaru eksploracji do wypisze "Podana pozycja jest poza obszarem ekploracji", rozkazy podobne: _**cofać się, jechać, przesunąć się**_
* **przesuń się [ile ma sie przesunąć] [podaj kierunek] //parametry można dowolnie zamieniać** - przemieszcza się we wskazany kierunek, jeśli napotka przeszkodę wypisze "Nie można przejść gdyż napotkano obiekt: _nazwa obiektu_", jeśli łazik napotka koniec obszaru eksploracji do wypisze "Podana pozycja jest poza obszarem ekploracji", rozkazy podobne: _**cofać się, jechać, przesunąć się**_
* **obróć się w [podaj kierunek]** - obraca się we wskazany kierunek względem odniesienia pytającego, rozkazy podobne: _**odwróć się, zwróć się, skręć**_
* **idź do [nazwa obiektu(parametr x, parametr y)]** - łazik idzie do podanego obiektu, chyba że napotka przeszkodę, rozkazy podobne: _**jedź do, przesuń do, przesuń się do**_
* **idź do [najbliższego, sąsiad, sąsiedni, sąsiadujący, sąsiedztwo, sąsiadować, obok, bliski, okolica] [nazwa obiektu lub obiekt/miejsce/rzecz]** - łazik idzie do najbliższego wskazanego obiektu, jeśli napotka przeszkodę przerwie przejazd, rozkazy analogiczne: jedź, wyszukaj, **_szukaj, znajdź, przesuń_**

**Komendy komunikacyjne:**
* **opisz [otoczenie, środowisko, okolice, pobliże]** - wypisuje w info box'ie najbliższe obiekty, rozkazy podobne: **_wymień, wskaż_**
* **opisz najbliższe otoczenie** - wypisuje w info box'ie najbliższe obiekty
* **opisz [sąsiad, sąsiedni, sąsiadujący, sąsiedztwo, sąsiadować, obok, blisko]** - opisuje przyległe obiekty do łazika, rozkazy podobne: **_wymień_**
* **"podaj" [swoje, łazika, aktualny, własny] [koordynaty, pozycję, współrzędne]** - podaje swoją pozycję
* **gdzie jesteś?** - podaje swoją pozycję, inne rozkazy **_stoisz_**

**Komendy operacyjne:**
* **rozłącz** - wychodzi z programu, analogiczne rozkazy: **_wyjdź, wyłącz, opuść_**
* **kopać [kierunek + za, naprzeciw, - cofać]** - kopie dziure w podanym kierunku

**Wyrazy służące do łączenia zdań:**
* i
* oraz
* potem
* następnie

**Kierunki:**
* lewy, zachód, zachodni
* góra, północ, północny
* prawy, wschód, wschodni
* dół, dołu, południe, południowy
* przed, przód
* tył, cofać