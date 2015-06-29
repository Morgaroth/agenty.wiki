# Budowanie projektu
## Wstęp
Projekt jest zarządzany przez sbt (narzędzie zbliżone konceptem do maven'a) [link tutaj](http://www.scala-sbt.org/).

Projekt/aplikacja może być uruchamiana na dwa sposoby:
* serwer http
* program w wierszu poleceń

Obie z tych możliwości mogą być uruchomione za pomocą samego *sbt* w tzw trybie developerskim:

```
# w katalogu projektu uruchamiamy konsolę sbt
mateusz@mateusz ~/D/S/s/A/projekt> sbt #
[info] Loading project definition from /home/mateusz/Dropbox/Studia/semVIII/Agenty/projekt/project
[info] Set current project to agenty projekt (in build file:/home/mateusz/Dropbox/Studia/semVIII/Agenty/projekt/)

# komenda kompiluje i wyszukuje obiekty z main'em:
> reStart
[warn] Multiple main classes detected.  Run 'show discoveredMainClasses' to see the list

Multiple main classes detected, select one to run:

 [1] io.github.morgaroth.agenty.api.FetchDataApp
 [2] io.github.morgaroth.agenty.api.Server

Enter number: 2
```

Po podaniu numeru klasy, jest ona uruchamiana.

Możliwe jest zbudowanie projektu do archiwum JAR wraz ze wszystkimi zależnościami wymagającego potem tylko javy do uruchomienia:

## Serwera http

Serwer HTTP ma być docelowo główną aplikacją umożliwiającą podgląd oraz sterowanie systemem agentów oraz symulacji.

Aby zbudować serwer http, należy wykonać kilka poleceń w konsoli sbt:
```scala
set mainClass in assembly := Some("io.github.morgaroth.agenty.api.Server")
set assemblyJarName in assembly := "http-serwer.jar"
assembly
```

## Budowanie programu do wiersza poleceń
Program do wiersza poleceń służy do wykonania zadania pobierania dużych ilości redditów do bazy danych.
Aby zbudować ten program jako samouruchamiane archiwum JAR, należy wykonać kilka poleceń w konsoli sbt:
```scala
set mainClass in assembly := Some("io.github.morgaroth.agenty.api.FetchDataApp")
set assemblyJarName in assembly := "download.jar"
assembly
```
