#summary How to commit changes to our repository.

**Spis treści**

<wiki:toc max_depth="3" />

# Jak wprowadzać zmiany w OpenCaching.PL?

## Prolog ;) Czy znasz SVN/Git?

Nie musisz znać SVN, żeby pracować z OC, ale jeśli poznasz dobrze SVN, to praca będzie dla Ciebie dużo łatwiejsza. Jeśli dobrze znasz Git, to polecamy [git-svn](https://git.wiki.kernel.org/index.php/Git-svn) (dobre połączenie dwóch "światów").

Zacznij naukę od ściągnięcia [TortoiseSVN](http://tortoisesvn.tigris.org/) (ewentualnie TortoiseGit, jeśli dobrze znasz zarówno SVN jak i Git) i stworzenia własnego, testowego repozytorium. Potem wyciągnij dwie kopie robocze tego samego repozytorium. Zmieniaj je na zmianę, commit-uj, update-uj. Jak będziesz już potrafił: dodawać, usuwać pliki, przenosić katalogi, rozwiązywać konflikty i mergować branche - to możesz uznać, że już rozumiesz. ;)

*PS. Wielu osobom SVN wydaje się proste, "głupie" i mało przydatne, podczas gdy korzystają z niego w sposób bardzo odbiegający od poprawnego. W Internecie krąży mnóstwo tutoriali, które uczą podstaw SVN, lecz również robią to niekoniecznie poprawnie. Jeśli korzystasz z takich tutoriali (szczególnie w języku polskim), miej otwarty umysł. Najlepiej uczyć się przez samodzielne próby i błędy.*

## Jak wprowadzać zmiany w kodzie OC (nie dot. OKAPI)

Jeśli chcesz, żeby jakaś zmiana pojawiła się na serwerze produkcyjnym, to wystarczy ją commitować do wersji "trunk" (**nie dotyczy katalogu `okapi`**, patrz niżej). Google automatycznie powinien odpalić skrypt `post-commit.php` na serwerze produkcyjnym, który z kolei wykona "svn update".

### Wersja 1a: Poprawna, bez użycia SVN

  - Zainstaluj i uruchom naszą [wirtualną maszynę dla deweloperów](vm_installation_and_usage).
  - Zmieniaj pliki do woli, testuj dokładnie jak wpływa to na zachowanie serwera OC.
  - Prześlij nam (rt@opencaching.pl) gotową przetestowaną poprawkę w postaci plików, które zmieniłeś.
    - Jeśli założyliśmy Ci konto w naszym repozytorium, to przyjrzyj się też metodom niżej.

### Wersja 1b: Poprawna, z użyciem SVN

  - Zainstaluj i uruchom naszą [wirtualną maszynę dla deweloperów](vm_installation_and_usage).
  - Zmieniaj pliki do woli, testuj dokładnie jak wpływa to na zachowanie serwera OC.
  - Jeśli potrzebujesz, żebyśmy przejrzeli Twoje zmiany przed wyciągnięciem na produkcję, to stwórz własnego brancha z aktualnym kodem OC (`svn branch`...), następnie przełącz kopię roboczą na maszynie wirtualnej na swojego brancha (`svn switch`...). Jeśli czujesz się w miarę pewnie, to możesz pracować bezpośrednio na trunku.
    - Zanim stworzysz brancha i poprosisz kogoś z RT o opinię, upewnij się, czy ktoś będzie miał czas go przejrzeć.
  - Jeśli pracujesz bezpośrednio na trunku, to **commituj zmiany dopiero wtedy, gdy je dokładnie przetestujesz**. Staramy się unikać efektu "5 commitów pod rząd".

### Wersja 2: Średnio poprawna, przez Google Code

Jeśli dobrze przetestowałeś swoją zmianę i masz chwilowy problem z wrzuceniem plików na serwer, to od biedy nie trzeba nawet znać SVN, o ile masz konto w Google Code:

  - Na górze tej strony kliknij *Source*, dostaniesz się do przeglądarki kodu. Wejdź do katalogu "trunk", a następnie znajdź plik, który chcesz zmienić.
  - Kliknij plik, aby go wyświetlić. Na górze znajdziesz odnośnik "edit file".
  - Możesz edytować plik bezpośrednio na stronie. Czyli wkleić swoje poprawki i w ten sposób commitować. Te zmiany od razu pojawiają się na serwerze, więc powinieneś zmienione pliki edytować "szybko po sobie".

Przy wrzucaniu plików tą metodą pozbywasz się zabezpieczeń przed konfliktami. Tzn. musisz sam stwierdzić, czy przypadkiem ktoś inny tego pliku nie zmieniał, od czasu kiedy Ty pobrałeś swoją kopię i ją edytowałeś. Możesz to zrobić na dwa sposoby:

  - patrząc na ramkę "change log" po prawej,
  - klikając "preview diff" i przeglądając zmiany, zanim klikniesz "commit".

### Wersja 3: Niepoprawna, z dostępem do roota

Jeśli masz dostęp do naszego shella i do konta root, i **naprawdę** potrzebujesz coś debugować bezpośrednio na serwerze (bo np. postcommit hook przestał działać), to pamiętaj, żeby **od razu po zakończeniu pracy** commitować lub revertować swoje zmiany. Jeśli tego nie zrobisz, lub (co gorsza) zrobisz na innej kopii roboczej, to przy kolejnym odpaleniu "svn up" SVN może znaleźć konflikty, a kod może, z grubsza, rozsypać się (pamiętaj, że ktoś inny może commitować coś w trakcie gdy Ty tam pracujesz, wtedy "svn up" odpali się automatycznie).

## Jak wprowadzać zmiany w OKAPI?

OKAPI jest oddzielnym projektem (http://code.google.com/p/opencaching-api/) i ma **swoje własne repozytorium**. Katalog `okapi` w naszym repozytorium jest **jedynie kopią** oryginalnego projektu.

  - **Jeśli chcesz wprowadzić jakiekolwiek zmiany w OKAPI**, to należy wprowadzać je w oryginalnym repozytorium OKAPI, a nie w katalogu `okapi` w naszym repozytorium.
  - Wszelkie zmiany w repozytorium OKAPI są automatycznie zgrywane do naszego repozytorium oraz instalowane na serwerze. Około 30 sekund po commitowaniu zmiana powinna być już widoczna.
  - W przypadku nie przestrzegania powyższego (tzn. commitowania jakiś zmian do katalogu `okapi`), zmiany te zostaną wycofane przy najbliższej aktualizacji OKAPI. Aktualny skrypt aktualizujący nie wykrywa takich sytuacji, zatem nikt nie dostanie żadnego maila z ostrzeżeniem - zmiany po prostu zostaną zastąpione najnowszą paczką OKAPI.

Jednym z założeń projektu OKAPI jest to, że jego kod jest **dokładnie** taki sam na **wszystkich** serwerach OpenCaching. Dlatego przed commitowaniem poprawki należy upewnić się, że będzie ona działać na wszystkich instalacjach, pamiętając o tym, że każda instalacja jest inna (w szczególności te bazujące na branchu OpenCaching.DE). Podobnie jak w przypadku głównego repozytorium OCPL, pierwszą pracę nad OKAPI zalecamy wykonywać w branchu i dać potem do przejrzenia komuś z nas.