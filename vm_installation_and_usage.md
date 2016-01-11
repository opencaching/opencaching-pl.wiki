**UWAGA:** Ten dokument został automatycznie przekonwertowany podczas migracji
*Google Code -> GitHub* i może zawierać błędne formatowanie.


# Jak uruchomić serwer OC na własnym komputerze

## Brief instructions in English (po polsku jest niżej)

If you're reading this in English then we assume you know what to do (we will be brief). All you need is:

  - Our VM: See the link below (in "Krok 1" chapter).
  - Username: `user`, Password: `ubuntu`. Use `sudo` to execute commands as `root`.
  - MySQL password for user `user` is `ubuntu`.
  - MySQL password for user `root` is `toor`.
  - Samba user `user`, password `ubuntu`.
  - Update the [hosts file](http://en.wikipedia.org/wiki/Hosts_(file)#Location_in_the_file_system) on your **host** (!) machine - bind your guest's IP address (the one from `ifconfig`) to `local.opencaching.pl` and `local.m.opencaching.pl` domains.
  - Once you have the web running, you can login as any user by using password `haslo`.
  - Update the code to the latest version using:
    -  Install git `sudo apt-get install git`
    -  Run one time `git clone https://github.com/opencaching/opencaching-pl.git` (in `/srv/ocpl` directory)
    -  For periodically updates run `git pull` also in `/srv/ocpl` directory 
    - `http://local.opencaching.pl/okapi/update` (just visit it in your host's browser)
    - `http://local.opencaching.pl/okapi/devel/dbstruct?compare_to=http://opencaching.pl/okapi/devel/dbstruct` (apply this diff to your VM's MySQL database).
    - You **may** be required to do some additional steps from time to time (e.g. install a missing dependency). Some of these dependencies might be present on our "VM TODO" list [here](vm_requests) (in Polish).
  - If you intend to `svn commit`:
    - Remember to update the code periodically (see above).
    - Be aware that all the stuff you commit to **trunk** goes online on our production servers immediately!
    - You need write access to our repo in order to commit (contact us).

Also note, that some of our developers (esp. those who don't "like" Linux) choose to NOT use VM and they set up their environments themselves.

## Instalacja

**Ten dokument jest przeznaczony dla programistów.** Zakładamy, że znasz podstawy Linuksa, Apache i PHP.

### Krok 1.

Przygotuj wymagane rzeczy:

  - Ściągnij i zainstaluj [VMware Player](http://www.vmware.com/products/player/) (lub inny podobny program, np. [VirtualBox](https://www.virtualbox.org/)),
  - Pobierz najnowszą wersję przygotowanego przez nas obrazu serwera:
    - [OCPL-DEVEL Virtual Machine, version 5](http://goo.gl/Vjbjg) (VMware, compressed with 7z, 795MB),
  - Jeśli nie chcesz naszej wirtualnej maszyny i wolisz postawić serwer OC na własnej maszynie, to [ten dokument](vm_making_of) może być przydatny.
  - Jeśli masz problem z rozpakowaniem formatu 7z, pobierz program [7-Zip](http://www.7-zip.org/).
  - Jeśli korzystasz z VirtualBoxa (zamiast VMware), przed uruchmieniem ustaw w System/Processor "Enable PAE/NX", jeśli masz problem z siecią, to możesz też spróbować w Network zmienić tryb NAT na Bridged.

### Krok 2.

Otwórz pobraną maszynę w VMware Playerze. Zaloguj się jako `user`, hasło `ubuntu`.
Odpal komendę `ifconfig` i zwróć uwagę na adres przy `inet addr`. U każdego pojawia się
inny adres (najczęściej ma formę 192.168.x.x). Musisz ten adres dodać do
[pliku `hosts`](http://pl.wikipedia.org/wiki/Hosts#Po.C5.82o.C5.BCenie_w_r.C3.B3.C5.BCnych_systemach_operacyjnych)
na Twoim komputerze **hoście** następująco:

```
192.168.x.x local.opencaching.pl
192.168.x.x local.m.opencaching.pl
```

### Krok 3.

Otwórz w swojej przeglądarce (na komputerze hoście) stronę `http://local.opencaching.pl/`.
Powinieneś zobaczyć jako tako działający serwer OC. Ale jeśli zamierzasz coś w nim zmieniać, to powinieneś wykonać jeszcze Krok 4.

### Krok 4.

Wersja OC, którą widzisz, może być stara - mniej więcej tak stara jak wirtualna maszyna, którą
pobrałeś. Żeby ją zaktualizować do najnowszej wersji:

  - Wejdź z konsoli do katalogu `/srv/ocpl`.
  - Uruchom komendę `svn up`. (Po wykonaniu tej komendy konieczne jest wykonanie kolejnych. Jeśli tego nie zrobisz, kod nie będzie zgodny z bazą danych.)
  - Wejdź w przeglądarce na stronę `http://local.opencaching.pl/okapi/update`.
  - Przejrzyj stronę `http://local.opencaching.pl/okapi/devel/dbstruct?compare_to=http://opencaching.pl/okapi/devel/dbstruct` i zaaplikuj odpowiednie ALTERy na swojej bazie. Zwróć uwagę, że ten skrypt jest generowany automatycznie, może być nie do końca poprawny i być może należy go poprawić. W razie wątpliwości, napisz do nas.
  - Jeśli chcesz mieć zawsze aktualną wersję, to powinieneś co jakiś czas tę operację powtarzać. Pamiętaj jednak, że krok `svn up` może być dla Ciebie trudny, jeśli nie znasz dobrze SVN, a wprowadziłeś już jakieś lokalne zmiany. (W skrócie: chodzi o to, że ktoś inny mógł wprowadzić inne zmiany w tych samych plikach, które ty zmieniłeś i SVN może zgłosić "konflikty".)

W razie problemów, napisz do nas (rt@opencaching.pl).

## Nazwy i hasła

  - Twój login: `user`, hasło: `ubuntu`. Użyj `sudo` jeśli potrzebujesz wykonać komendę jako `root`.
  - Hasło użytkownika `root` na MySQL to `toor` (do użycia np. w phpmyadmin).
  - Hasło użytkownika `user` na MySQL to `ubuntu` (do użycia np. w phpmyadmin).
  - Aby zalogować się na stronie jako dowolny użytkownik (np. jako Ty), wpisz jego login i hasło `haslo` (bez Ł). Listę użytkowników możesz przeglądać w tabeli `user` przez phpmyadmin.

## Praca z konsolą

  - W wielu przypadkach praca z konsolą nie jest potrzebna. Jeśli nie przepadasz za Linuksem, to praktycznie każdą czynność możesz wykonać [zdalnie z Windowsa](vm_windows), a ten dział możesz pominąć.
  - Jeśli łączysz się z Windowsa, użyj [PuTTy](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html). W polu "Host Name" wpisz adres IP maszyny. Skocz do zakładki "Translation", w polu "Remote character set" wybierz "UTF-8". Wróć do zakładki "Session", w polu pod "Saved Sessions" wpisz "ocpl-devel" i kliknij "Save". Potem możesz już szybko łączyć się klikając dwukrotnie "ocpl-devel".
  - W PuTTy użyj środkowego klawisza myszy do kopiowania zaznaczonego tekstu, prawego do wklejania.
  - Bardzo przydatna jest komenda `screen` ([więcej informacji](http://www.rackaid.com/resources/linux-screen-tutorial-and-how-to/)). Zamiast musieć otwierać 10 okienek przy każdym wzowieniu maszyny, otwierasz tylko jedno i masz w nim od razu wszystkie.

## Praca z bazą danych

  - Z bazy zostały usunięte wszystkie prywatne dane użytkowników. Możesz się zalogować jako dowolny użytkownik, ale masz dostęp tylko do jego publicznych danych.
  - Baza była (celowo - żeby nie było złych przyzwyczajeń) wzorowana na dumpie z przed roku, więc nazwy użytkowników (oraz wszelkie inne pozostałe dane) nie będą aktualne. Nie dziw się więc, że w bazie nie ma któregoś Twojego kesza itp. To są dane tylko i wyłącznie testowe.
  - Z bazy zostało usuniętych wiele danych, m.in. w celu ograniczenia jej wielkości. Pierwszą rzeczą, którą zauważysz to braki w znalezionych skrzynkach (lub, inaczej mówiąc, wpisach do logów). Jedynie co trzydziesty wpis do logu znajduje się w bazie. Jeśli do rozwinięcia swojej funkcjonalności **potrzebujesz dodatkowych danych**, skontaktuj się z nami, damy Ci odpowiedniego dumpa.
  - Maszyna posiada zainstalowane **phpmyadmin** (`http://local.opencaching.pl/phpmyadmin/`). Logowanie jak wyżej (`user`/`ubuntu`).

## Praca z kodem PHP

  - Kod OC leży w `/srv/ocpl`.
  - Możesz go edytować przez konsolę lub zdalnie, z poziomu hosta). Zobacz też [Sposoby edycji zdalnej z Windowsa](vm_windows).
  - Sprawdzaj co jakiś czas maile wysyłane do użytkownika `user`. Pojawiają się w nich komunikaty i informacje o błędach. Wpisz `alpine` aby uruchomić klienta poczty.
  - Jeśli dostajesz "Error 500", to zajrzyj do logów Apache (np. komendą `tail /var/log/apache2/error.log`). Ostatnia linia w tym logu powie Ci co źle robisz.
  - **Prawdopodobnie wiele funkcjonalności nie działa.** Wynika to z tego, że to jedna z pierwszych wersji maszyny. Tzn. dopiero gdy ktoś zechce zmienić funkcjonalność X, okaże się, że funkcjonalność X na maszynie deweloperskiej nie do końca działa. To normalne - nie mamy przecież w tym przypadku tysiąca testerów, którzy znalezienie błędu zgłaszają nam na maila. ;) Jeśli potrzebujesz, żeby coś co NIE działa - działało, skontaktuj się z nami - postaramy się pomóc. Prawdopodobnie trzeba doinstalować dodatkowe biblioteki lub dodać parę rzeczy do crontaba. Jeśli wiesz co trzeba doinstalować, to też nam o tym napisz (zobacz [tutaj](vm_requests)).

## Czegoś brakuje?

Jeśli czegoś Ci brakuje na naszej wirtualnej maszynie, napisz nam o tym. Być może w następnej wersji dodamy.
[Aktualna lista rzeczy do dodania](vm_requests).