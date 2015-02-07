# Lista komend

**Zdania złożone**

Można wydawać więcej niż jedną komendę służą do tago zdania złożone. Przykładowa formuła: _"komenda1 i komenda2"_.

**Komendy służące do przemieszczania:**
* **znajdź trase do [podaj współrzędne x, y]** - znajduje trase do podanych parametrów i się tam przemieszcza, jeśli parametry są poza obszarem ekploracji wypisuje "Podana pozycja jest poza obszarem ekploracji", jeśli znajduje się tam obiekt wypisze "Podana pozycja koliduje z obiektem: _nazwa obiektu_", rozkazy podobne: **_wyszukaj do, szukaj do, poszukaj do, automat do, auto do, automatycznie do, wyznacz do_**
* **idź do [podaj współrzędne x, y]** - przemieszcza sie do wskazanego kierunku, jeśli napotka przeszkodę wypisze "Nie można przejść gdyż napotkano obiekt: _nazwa obiektu_", jeśli łazik napotka koniec obszaru eksploracji do wypisze "Podana pozycja jest poza obszarem ekploracji"
* **idź po prostej do [podaj współrzędne x, y]** - przemieszcza sie do wskazanego kierunku, jeśli napotka przeszkodę wypisze "Nie można przejść gdyż napotkano obiekt: _nazwa obiektu_", jeśli łazik napotka koniec obszaru eksploracji do wypisze "Podana pozycja jest poza obszarem ekploracji"
* **przesuń się o [ile ma sie przesunąć] w [podaj kierunek]** - przemieszcza się we wskazany kierunek, jeśli napotka przeszkodę wypisze "Nie można przejść gdyż napotkano obiekt: _nazwa obiektu_", jeśli łazik napotka koniec obszaru eksploracji do wypisze "Podana pozycja jest poza obszarem ekploracji"
* **przesuń się o [ile ma sie przesunąć] [podaj kierunek]** - przemieszcza się we wskazany kierunek, jeśli napotka przeszkodę wypisze "Nie można przejść gdyż napotkano obiekt: _nazwa obiektu_", jeśli łazik napotka koniec obszaru eksploracji do wypisze "Podana pozycja jest poza obszarem ekploracji"
* **przesuń się w [podaj kierunek] o [ile ma sie przesunąć]** - przemieszcza się we wskazany kierunek, jeśli napotka przeszkodę wypisze "Nie można przejść gdyż napotkano obiekt: _nazwa obiektu_", jeśli łazik napotka koniec obszaru eksploracji do wypisze "Podana pozycja jest poza obszarem ekploracji"
* **przesuń się [ile ma sie przesunąć] [podaj kierunek] //parametry można dowolnie zamieniać** - przemieszcza się we wskazany kierunek, jeśli napotka przeszkodę wypisze "Nie można przejść gdyż napotkano obiekt: _nazwa obiektu_", jeśli łazik napotka koniec obszaru eksploracji do wypisze "Podana pozycja jest poza obszarem ekploracji"
* **cofać się [ile ma sie przesunąć] [podaj kierunek] //parametry można dowolnie zamieniać** - przemieszcza się we wskazany kierunek, jeśli napotka przeszkodę wypisze "Nie można przejść gdyż napotkano obiekt: _nazwa obiektu_", jeśli łazik napotka koniec obszaru eksploracji do wypisze "Podana pozycja jest poza obszarem ekploracji", inne rozkazy analogiczne do przesuń się
* **jechać [ile ma sie przesunąć] [podaj kierunek] //parametry można dowolnie zamieniać** - przemieszcza się we wskazany kierunek, jeśli napotka przeszkodę wypisze "Nie można przejść gdyż napotkano obiekt: _nazwa obiektu_", jeśli łazik napotka koniec obszaru eksploracji do wypisze "Podana pozycja jest poza obszarem ekploracji", inne rozkazy analogiczne do przesuń się
* **przesunąć się [ile ma sie przesunąć] [podaj kierunek] //parametry można dowolnie zamieniać** - przemieszcza się we wskazany kierunek, jeśli napotka przeszkodę wypisze "Nie można przejść gdyż napotkano obiekt: _nazwa obiektu_", jeśli łazik napotka koniec obszaru eksploracji do wypisze "Podana pozycja jest poza obszarem ekploracji", inne rozkazy analogiczne do przesuń się
* **obróć się w [podaj kierunek]** - obraca się we wskazany kierunek względem odniesienia pytającego
* **iść do [nazwa obiektu(parametr x, parametr y)]** - łazik idzie do podanego obiektu, chyba że napotka przeszkodę
* **jedź do [nazwa obiektu(parametr x, parametr y)]** - łazik idzie do podanego obiektu, chyba że napotka przeszkodę
* **przesuń do [nazwa obiektu(parametr x, parametr y)]** - łazik idzie do podanego obiektu, chyba że napotka przeszkodę
* **przesuń się do [nazwa obiektu(parametr x, parametr y)]** - łazik idzie do podanego obiektu, chyba że napotka przeszkodę

**Komendy komunikacyjne:**
* **opisz otoczenie** - wypisuje w info box'ie najbliższe obiekty
* **opisz najbliższe otoczenie** - wypisuje w info box'ie najbliższe obiekty
* **podaj swoje koordynaty** - podaje swoją pozycję

**Wyrazy służące do łączenia zdań:**
* i
* oraz
* potem
* następnie

**Kierunki:**
* lewy, zachód, zachodni
* góra, północ, północny
* prawy, wschód, wschodni
* dół, południe, południowy
* przed, przód
* tył, cofać