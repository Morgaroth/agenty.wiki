# Użycie

Dwa podstawowe użycia programu to :
* pobranie danych do bazy danych
* symulacja z użyciem danych z bazy danych

## Pobieranie danych
aby pobrać dane należy uruchomić program z dwoma argumentami, poleceniem *fetch* oraz ilością redditów do pobrania wstecz od aktualnej chwili, rzeczywista ilość pobranych redditów jest zmienna i zależna od serwisu reddit.com
```scala 
// w konsoli sbt:
> reStart fetch 4000
```
```bash
# w wierszu polecen:
$ java -jar command.jar fetch 4000
```
wykonanie komendy kończy się informacją o ilości pobranych redditów, po czym program sie kończy

## Symulacja
aby przeprowadzić symulację nalezy uruchomić program z jednym argumentem: poleceniem *simulate*
```scala 
// w konsoli sbt:
> reStart simulate
```
```bash
# w wierszu polecen ze zbudowanym archiwum JAR:
$ java -jar command.jar simulate
```

wykonanie zakończy się wypisaniem zebranych statystyk w konsoli.

group statistics statistics:

| reddits time live | count of occur |
| ----------------- | -------------- |
| 1 | 374 |

reddit group statistics statistics:

| groups from reddit | count of occur |
| ----------------- | -------------- |
| 16 | 1 |
| 12 | 1 |
| 11 | 1 |
| 8 |  2 |
| 7 | 4 |
| 6 | 1 |
| 5 | 7 |
| 4 |  10 |
| 3  | 13
| 2 |  40 |
| 1 | 91 |
| 0 | 933 |