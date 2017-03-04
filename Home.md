Małe wiki, czyli istotne elementy dla tego projektu.

**Gałąź develop**
Główna gałąź to master, ale na niej są umieszczane pliki, które nie mają konfliktów.
Prace, które mogą mieć jakieś błędy znajdują się w developie.

Aby wejść w developa po sklonowaniu użyj następującego ciągu komend:
```
git branch -a
git branch remotes/origin/develop
```
**Aktualizacja wszystkich gałęzi**

Na wszelki wypadek. Aktualizacja wszystkich branchy to git fetch --all

**instalacja**

Po ściągnięciu projektu w konsoli odpal komendę `npm install` To skonfiguruje Tobie środowisko do pracy.

**Automatyzacja zadań**
Aktualnie są dodane funkcje, które tworzą katalog public, którego zawartość potem możesz użyć w sieci.

Lista funkcji:
```
grunt clean -czyszczenie katalogu public
grunt css -uruchamia konwersję scss do css
grunt copyfiles -kopiuje pliki ze źródeł do katalogu public
grunt images -minimalizuje wielkości plików graficznych w publicu
grunt templates -pobiera pliki szablonu i łączy je z JSONem otrzymanym z serwera lub jak tutaj dostarczonym w osobnym pliku
grunt build -wszystkie operacje po wyżej w jednym ciągu
grunt htmlminify - minimalizuje wielkość plików HTML w katalogu public
grunt cssminify - minimalizuje wielkość plików CSS w katalogu public
```

c.d.n.