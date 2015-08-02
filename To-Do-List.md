**UWAGA:** Ten dokument został automatycznie przekonwertowany podczas migracji
*Google Code -> GitHub* i może zawierać błędne formatowanie.


**Rzeczy (pomysly), problemy do zrobienia / rozwazenia  w OC PL**:



**Pomysly, usprawnienia .....**

** refaktoring printcache.php - przepisać od nowa:
- rodzielić kod od warstwy
- uprościć kod
- usunąć belkę akcji dla userów 'admin'

** quizy, taka funkcjonalność, która jest bardzo przydatna.
Przy multi, quizie itp można sobie 'poprawić' współrzędne i do GPXa ściągnąć nie te oryginalne, ale te obliczone. Jest szansa na implementację czegoś takiego?,  opcjonalnie integracja to z OpenSprawdzaczem?

- dla skrzynek mobilnych:
 - wprowadzic opcje w editlog.php możliwość edycji współrzędnych skrzynki.
 - rozważyć sumę km zapisywaną w tabelce caches lub oddzielnej tabelce dedykowanej, z kluczem zewnętrznym do tabelki caches (w tej chwili suma ta zlicza się przy generowaniu widoku skrzynki). tabelka może oszczędzić nieco zasobów serwera, zwłaszcza gdy nazbiera się już sporo logów "przeniesiona"
 - pokazanie na mapie drogi przebytej przez skrzynkę


- wgrywanie awatara uzytkownika w profilu,widoczny w viewprofile zamiast domyslnego jakim obecnie sa "stopy". max wymiar awatara 64x64. Moze import z Forum ?

- dolozenie skrzynki typu CITO z wlasna nazwa np "Czysto Wokol Skrzynki"  moze atrybut dla skrzynki EVENT ? CWS itp oraz opracowanie loga i materialow na wiki, patrz watek: http://forum.opencaching.pl/viewtopic.php?t=4950 zaczatek opracowania na wiki http://wiki.opencaching.pl/index.php/Czysto_Wok%C3%B3%C5%82_Skrzynki_%28CWS%29_czyli_CITO

- stronicowanie jest potrzebne do wykazu wszystkich logow np http://www.opencaching.pl/viewlogs.php?cacheid=3199&showlogsall=y bo co jak bedzie 1000 logow i wiecej ?

- stronicowanie do wykazu wszystkich swoich logów. userom z kilkoma tysiącami logów muli+

- dolozenie w newcache.php przy zakladaniu skrzynki (oraz w http://www.opencaching.pl/myprofile.php?action=change ) wyboru formatu wprowadzonych wspolrzednych:  DMS , DegDec, DMS ulatwi to ludziom zycie bo ciagle maja z tym problem

- superrekomendacja http://rushbase.net:5580/~rush/supercertificate64.png
przyznawanej raz na 100 znalezień. Skrzynki rekomendowane różnią się poziomem znacznie. Wyróżnienie skrzynek wyjątkowo udanych. Wskazanie obowiązkowych miejsc do odwiedzenia w mieście, które zamierzamy odwiedzić. Promowanie najciekawszych pomysłów.

- searchuser.php mozliwosc szukania uzytkownika podajac tylko czesc nazwy np: ra% da wykaz wszystkich users ktorzy maja nazwe zaczynajaca sie na "ra" jesli wynik szukanie = 1 to zamiast listy z linkami do viewprofile odrazu przechodzi do viewprofile tego zmalezionego usera.

- Z praktyki COG-owicza  pomysły:


   - możliwość pokazania przewodnikowi opisu weryfikowanego kesza - np. za pomocą podesłania mu jakiegoś spreparowanego linka żeby ułatwić możliwość weryfikacji w terenie jak COG ma daleko...


** Panel zarzdzanie OC PL **

  - dolozenie daty akceptacji skrzynki w bazie sql
  - dolozenie systemu notatek tak jak na "zglaszane problemy"

- admin-users.php - moze dodanie mozliwosci super_admin edycji emial,username, zmiane hasla uzytkownika, ulatwi to praca zamiast uzywac phpMyadmin



**Bledy, problemy  ....**