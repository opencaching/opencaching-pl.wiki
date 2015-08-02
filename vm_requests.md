**UWAGA:** Ten dokument został automatycznie przekonwertowany podczas migracji
*Google Code -> GitHub* i może zawierać błędne formatowanie.


# Lista rzeczy do dodania w następnej wersji VM

**Drobna uwaga :) Wypuszczenie nowej wersji maszyny wirtualnej to trochę pracy i generalnie nikomu się tego robić nie chce. Dlatego ta lista może tu leżeć naprawdę długo, aż do momentu kiedy NAPRAWDĘ trzeba to zrobić.**

----

Listę rzeczy dodanych w poprzednich wersjach znajdziesz w [tutaj](vm_making_of).

## Do zrobienia w wersji 6

  - Zrobić porządek z cronjobami. Sprawdzić, które powinny się wykonywać, a które nie. W poprzedniej wersji w crontabie jest 5 wpisów, a w cron-job-list jest sporo więcej.

  - Zainstalować aktualną wersję phpmyadmina - w tej chwili jest 3.3.10deb1 a dostępna jest 3.5.1 która ma parę bardzo przydatnych funkcji, np generowanie gotowych zapytań sql. (**UPDATE:** W wersji 5 podniosłem do 3.4.10.1deb1, bo taka była w dystrybucji Ubuntu 12.)

  - w VM'ce w pliku settings.inc.php nie ma linijki ustawiającej zmienną $GLOBALS['owncache_limit'], co też wywołuje notice, a także powoduje niemozność w VMce założenia owncache wogóle. (u siebie poprawiłem, ale chyba trzeba też w VM-ce dodać tę linijkę) (dla odmiany jest ona w settings-example.inc.php)

  - włączyć wyświetlanie błędów w php.ini

  - Baza MySQL: dodac pełne dane z tabelki nuts_layer

  - Być może warto odświeżyć ogólnie całą bazę, bo dane są dość stare. Tzn. zgrać ją na nowo i usunąć z niej wszelkie prywatne dane. Ponieważ znalezienie wszystkich prywatnych danych jest trudne, być może lepiej byłoby odświeżyć jedynie niektóre tabele.