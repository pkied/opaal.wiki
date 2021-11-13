# Informacje ogólne
Lampa służy do oświetlania roślinnego akwarium słodkowodnego. Światło lampy jest odpowiednie dla uprawy roślin akwariowych oraz dobrze odwzorowuje kolory ryb. Lampa symuluje cykl oświetlenia słonecznego w ciągu doby: świt, dzień, zmierzch, księżyc i noc. Konfiguracja lampy odbywa się przy użyciu przycisków i ekranu oled, które zostały umieszczone na obudowie.

# Obudowa
Aluminiowa obudowa umożliwia odprowadzanie ciepła. Dodatkowe wentylatory chłodzą obudowę. Wentylatory włączają się automatycznie. Na obudowie umieszczony jest ekran OLED, który służy do wyświetlania bieżącego stanu lampy oraz jej konfiguracji.
![Lamp top](http://opaal.raon.pl/opaal_top.jpg)

Nóżki lampy umieszczone są z obu stron obudowy. Na jednej z nóżek znajdują się 2 gniazda oraz 2 przyciski sterujące.
![Lamp side](http://opaal.raon.pl/opaal_side.jpg)

Od lewej widoczne:
* gniazdo USB 2.0 połączone bezpośrednio z Arduino (umożliwia bezpośrednie programowanie lampy);
* przycisk wyboru trybu konfiguracji (_ang. mode_), dalej oznaczony jako **MODE**;
* przycisk wyboru wartości (_ang. select), dalej oznaczony jako **SELECT**;
* gniazdo DC 9V.

![Lamp ports and buttons](http://opaal.raon.pl/opaal_ports.jpg)

# Ekran
Ekran podzielony jest na 2 części: pasek stanu na górze, oraz obszar robocze poniżej. Zaraz po włączeniu zasilania widoczny jest zarówno pasek stanu jak i obszar roboczy, na którym wyświetlana jest bieżący czas (godzina i minuta).

![OLED clock](http://opaal.raon.pl/md01.jpg)

Na pasku stanu wyświetlane są bieżące informacje o stanie oświetlenia (od lewej):
* aktualna pora dnia (Sunrise, Day, Sunset, Moon, Night);
* globalna moc światła (0 - 100%);
* temperatura wewnątrz obudowy lampy w stopniach celsiusza;
* stan aktywnego chłodzenia (~ gdy włączone).

Ekran zostanie automatyczne wyłączony po upływie 1 minuty (tryb uśpienia). Aby włączyć ekran, wybierz **MODE**.

# Konfiguracja lampy
Konfiguracja odbywa się poprzez zmianę trybu konfiguracji przyciskiem **MODE** oraz wybór odpowiedniej wartości przyciskiem **SELECT**. Na ekranie będziesz widział właściwość, którą konfigurujesz oraz wybraną wartość. Za każdym razem, gdy wciśniesz **MODE**, na ekranie zostanie wyświetlona kolejna właściwość konfiguracji oraz jej aktualna wartość

## Bieżący czas (godzina)
W tym trybie ustawiasz aktualną godzinę.

![Time setting (hour)](http://opaal.raon.pl/md02a.jpg)

## Bieżący czas (minuta)
W tym trybie ustawiasz aktualną minutę.

![Time setting (minute)](http://opaal.raon.pl/md03a.jpg)

## Czas rozpoczęcia cyklu dziennego (godzina)
W tym trybie ustawisz godzinę, od której lampa symuluje początek dnia.

![Start time (hour)](http://opaal.raon.pl/md04.jpg)

## Czas rozpoczęcia cyklu dziennego (minuta)
W tym trybie ustawisz minutę, od której lampa symuluje początek dnia.

![Start time (minute)](http://opaal.raon.pl/md05.jpg)

## Czas trwania dnia
W tym trybie ustawisz liczbę godzin symulacji dnia.

![Day duration](http://opaal.raon.pl/md06.jpg)

## Czas trwania oświetlenia księżycowego
W tym trybie ustawisz liczbę godzin symulacji światła księżycowego.

![Moon duration](http://opaal.raon.pl/md07.jpg)

## Globalna moc oświetlenia
W tym trybie ustawisz % mocy z jaką będzie działać lampa. 100% to pełna moc.

![Global power](http://opaal.raon.pl/md08.jpg)

## Temperatura barwowa
W tym trybie ustawisz płynnie temperaturę barwową światła - od ciepłej (W, _ang. warm_), przez neutralną do zimnej (C, _ang. cold).

![Light temperature](http://opaal.raon.pl/md09.jpg)

## Czas trwania zmiany barwy
w tym trybie ustawisz czas trwania przejścia z jednej barwy światłą w kolejną, w trakcie symulacji pór dnia.

![Light color transition time](http://opaal.raon.pl/md10.jpg)

## Zapis ustawień
w tym trybie zapiszesz ustawienia, łącznie z bieżącym czasem. Jeśli tego nie zrobisz, po zaniku zasilania, Twoje ustawienia nie będą widoczne. Dzięki temu, możesz również eksperymentować z ustawieniami - jeśli nie będą Ci odpowiadać - wyłącz zasilanie i włącz ponownie. Lampa włączy sięz ostatnio zapisanymi ustawieniami konfiguracji. 

![Save settings](http://opaal.raon.pl/md11.jpg)

Aby wykonać zapis ustawień, wciśnij **SELECT**. Na ekranie roboczym zobaczysz zmianę NO na YES, po czym ekran zgaśnie przejdzie w tryb uśpienia.