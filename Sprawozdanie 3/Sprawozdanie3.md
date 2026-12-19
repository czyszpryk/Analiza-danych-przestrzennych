# Sprawozdanie 3 - wykrywanie obiektów na zdjęciach lotniczych

Na początku budujemy podstawową architekturę aplikacji Streamlit, dodając tytuł, krótki opis i pole wczytywania obrazów które przyda nam się w docelowej funkcjonalności. Wczytany obraz od razu wyświetlamy w polu poniżej.

![Wczytywanie zdjęcia w aplikacji](zdj1.PNG)

Obrazy png czy jpg nie zawierają jednak potrzebnych nam metadanych geograficznych takich jak współrzędne zdjęcia na mapie świata, crs wskazujący jak powinniśmy odczytywać te dane oraz jak duży jest rozmiar każdego piksela w rzeczywistości. Zmieniamy funkcję tak aby wczytywała pliki GeoTiff które zwierają potrzebne nam informacje, a następnie przedstawiła metadane w panelu bocznym.

![Wczytywanie pliku GeoTiff do aplikacji](zdj2.PNG)

Poza układem współrzędnych crs i rozmiarem pikseli znajdujemy współrzędne. Są one wyświetlane w formacie crs 2180 zatem przedstawiają metry.

Dodajmy funkcję która przekształca dane na całkowite, nieujemne, 8-bitowe, gdyż wiele satelitarnych zdjęć może mieć większe wartości lub wartości zmiennoprzecinkowe. Dzięki temu upewniamy się że znajdą się w przedziale 0 - 255 czyli standardowej gamie kolorystycznej.

Modyfikujemy podgląd zdjęcia tak aby można było go przybliżać i oddalać oraz żeby niezależnie od rozmiarów mieścił się na stronie w wyznaczonych ramach.

![Metadane pliku GeoTiff w aplikacji](zdj3.PNG)

Pobieramy model YOLO11n-obb do wykrywania obiektów na zdjęciach satelitarnych i lotniczych. Po analizie modelu wyświetlamy jego wyniki na zdjęciu wraz z podpisem i pewnością. Od razu zauważamy jak mierne są jego wyniki. Model skaluje obraz do rozmiaru swojego wejścia przez co zmniejsza nasze 8000x8000 pikseli co wpływa bardzo negatywnie na jego jakość.

![Wyniki modelu YOLO w aplikacji](zdj4.PNG)

Aby temu zapobiec dzielimy większe obrazy na mniejsze kafelki tak by miały wymiary równe wymiarom wejściowym modelu. To jednak sprawia że niektóre samochody które chcemy wykryć zostaną podzielone między dwa albo i więcej kafelków jeżeli znajdują się na granicy. Żeby zlikwidować ten problem układamy kafelki w taki sposób aby częściowo zachodziły na siebie. Jeżeli jakiś element przez to zostanie wykryty wielokrotnie system porównuje współrzędne dwóch tych samych wykryć i wybiera tylko jeden z największą pewnością.

![Wyniki poprawionego YOLO w aplikacji](zdj5.PNG)

Dodajmy suwak który pozwala nam ustawić próg minimalnej pewności po której oceniamy poprawne wykrycie obiektu. Dodajemy zmienne streamlit które pozwalają nam zapisać ustawienia programu. Dzięki temu po każdej zmianie strona nie będzie realizować wykrywania od nowa tylko wykorzysta dane zapisane w pamięci. Poniżej wypisujemy wykryte obiekty w tabelce razem z klasą, pewnością i współrzędnymi.

![Tabela wykrytych obiektów](zdj6.PNG)

Dodajemy opcję wyszukiwania samochodów po kolorze, pole do wybierania koloru oraz suwak którym możemy określić pewność co do koloru. Kolor samochodów uzyskujemy poprzez uśrednienie koloru wykrytego pola. Nie jest to jednak idealne rozwiązanie gdyż samochodu stojące w cieniu, z szyberdachami czy bagażnikami dachowymi będą miały przekłamane wartości. Możemy to w niewielkim stopniu zniwelować poprzez zmianę średniej na medianę koloru jednak jest to i tak nieidealne rozwiązanie choć jedyne jakie jesteśmy w prosty sposób zapewnić.

![Tabela wykrytych obiektów z danymi kolorystycznymi](zdj7.PNG)

Dodajemy opcję pobierania wyszukanych danych w formacie xml oraz geojson. Dzięki temu możemy je zaimportować w formie warstwy do specjalnych narzędzi takich jak QGIS.

![Wyniki aplikacji QGIS](zdj8.PNG)

Do panela bocznego dodajemy informacje o statystykach takich jak liczba wyszukanych dużych i małych pojazdów, histogram pewności wykrycia, powierzchnia zdjęcia w hektarach oraz gęstość parkowania pojazdów.

![Statystyki panelu bocznego 1](zdj9.PNG)
![Statystyki panelu bocznego 2](zdj10.PNG)
