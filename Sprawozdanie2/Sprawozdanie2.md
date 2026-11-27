# Sprawozdanie 2 - GeoPandas i Rastrio

## Autor - Karol Bogucki

## Prliminaria teoretyczne

### NDVI - Normalized Difference Vegetation Index

NDVI czyli znormalizowany różnicowy wskaźnik wegetacji służy do określania miejsc występowania kondycji i gęstości roślinności. Jego wartość znajduje się w zakresie od -1 do 1 gdzie wartości poniżej zera to woda czy chmury, wartości do 0,2 to budynki czy gleba zaś wyższe to już roślinność od szczątkowej do bujnej. Wskaźnik ten można wyliczyć ze wzoru:
NVDI = (NIR - RED) / (NIR + RED)

## Przebieg ekperymentu

### GeoPandas

Aby pobierane dane poprawnie wyświetlały się na tworzonych dalej przez nas mapach, muszą wcześniej zostać przekonwertowane z domyślnego CRS 4326 na CRS 2180.

#### Czujniki jakości powietrza

Dane dotyczące czujników jakości powietrza pobieramy z pliku csv do tablicy pandas. Po wstępnej analizie danych zauważamy że występują wśród nich błędne oraz puste wartości które uniemożliwiają nam analizę i wymagają naprawy.

##### Czyszczenie danych

W niektórych wierszach długość i szerokość geograficzna jest zamieniona miejscami powodując pojawienie się punktów nie na terenie Opola zaś na terenie Jemenu.

Niektóre wiersze zostały zduplikowane, nie mają wypisanych długości lub szerokości geograficznych albo mają wartość pomiaru -999. Takie wiersze usuwamy gdyż nie przydadzą się nam w dalszej analizie.

##### Mapowanie czujników

Wyczyszczone dane przenosimy na mapę za pomocą geoPandas, dodając formatowanie aby na pierwszy rzut oka móc określić pomiar danego czujnika.
![Położenie czujników na mapie Opola](image.png)

#### Dzielnice Opola

Pobieramy z pliku geojson dane o położeniu i kształcie granic dzielnic w Opolu. Za pomocą geopandasa może sprawdzić które czujniki znajdują się na terenie której dzielnicy. Obliczając średnią wartość pomiarów ze wszystkich czujników w danej dzielnicy możemy wyświetlić na mapie informacje o jakości powietrza w każdej dzielnicy.
![Podział Opola na dzielnice](image-1.png)

#### Bufory w okół szkół

Z pliku geojson pobieramy dane dotyczące lokalizacji szkół podstawowych. Tworzymy bufory w okół każdej z nich co pozwala nam określić czy znajdują się w ich pobliżu czujniki, a jeśli tak to które. Poprzez zebranie danych z czujników możemy określić jaka jest średnia jakość powietrza w pobliżu szkół przy założeniu że promień wynosi 500m.

Możemy wyświetlić mapę na której prezentujemy te dane zachowując lokalizacje czujników oraz granice dzielnic Opola. Teraz widzimy że nie każda szkoła ma w wyznaczonych przez nas granicach czujnik.
![Mapa czujników i okolic szkół z podziałem na dzielnice](image-2.png)

#### Zapis wyników

Za pomocą geopandasa możemy zapisać dane o czujnikach i dzielnicach w jednym pliku który potem będziemy mogli otworzyć w dedykowanej aplikacji na przykład QGIS.
![Zapisany plik w QGIS](image-3.png)

### Rastrio

#### Wstęp

Pobieramy dane rastrowe z dwóch plików, jeden z bandem czerwonym i drugi z bandem bliskiej podczerwieni. W przeciwieństwie do danych wektorowych tutaj mamy obraz w którym każdy piksel ma współrzędne lokalne, a nie stopnie oznaczające położenie na mapie świata. To sprawia że w pierwszym kroku musimy przekonwertować dane na stopnie w odpowiednim CRS, zatem 2180, przy zachowaniu odległości, jeden piksel na zdjęciach z Sentinela to 10m $^{2}$.

#### Obliczenie NDVI

Na podstawie danych z obu obrazów możemy obliczyć NDVI ze wzoru podanego w preliminariach teoretycznych. Następnie na ich podstawie tworzymy nowy obraz dodając do niego styl który pozwoli na wizualną reprezentację wyników. Analizując rozkład wartości na wykresie słupkowym możemy zdecydować o przedziale wartości dla kolorów żeby były wyraźne. Ja przyjąłem zakres od -0.2 do 0.9 gdyż wyższe i niższe wartości raczej nie występowały.

![Rozkład wartości pikseli](image-5.png)

![Mapa NDVI](image-4.png)

Powyższy obraz możemy przedstawić również tworząc dokładne przedziały wartości między którymi znajduje się gleba lub budynek, woda, bujna roślinność albo rzadko rosnąca roślinność.

![Mapa NDVI z przedziałami](image-6.png)

#### Zapis danych

Wyliczone NDVI zapisujemy do pliku tiff który możemy wyświetlić w dedykowanym do przetwarzania danych przestrzennych programie jak na przykład QGIS. Do zaimportowanego pliku dodajemy formatowanie stylu tak jak w ćwiczeniu pierwszym.

![Mapa w programie QGIS](image-7.png)

#### Średnie dzielnic

Podobnie jak w części z GeoPandas, tutaj możemy złączyć dane z dwóch źródeł, w tym przypadku dodając informacje o granicach dzielnic Opola. Możemy obliczyć średnią wartość NDVI dla każdej z dzielnic poprzez uśrednienie wartości każdego piksela zawierającego się w jej granicach. Niestety zdjęcie nie obejmuje całego Opola zatem nie będziemy brać pod uwagę dzielnic które nie zawierają się w jego obrębie.

Kilka dzielnic jest uwzględniona częściowo na zdjęciu jednak są to ich małe fragmenty. Nie chcemy liczyć średniej dla dzielnic jeżeli nie mamy danych o NDVI co najmniej dla połowy ich powierzchni. Posiadając dane przekształcone do postaci współrzędnych globalnych możemy obliczyć jaka część powierzchni każdej dzielnicy znajduje się na zdjęciu i wyeliminować te które są zbyt małe.

![Średnie NDVI dla dzielnic](image-8.png)