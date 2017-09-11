Hvem er vi og agenda
--------------------
### Hvem er Teodor og Simen?
* Teodor
* Simen

### Agenda
* Kort presentasjon: Introduksjon til kunstig intelligens og sjakkprogrammering
* Ca. 1.5 timer med programmering og spørsmål
* Uformell turnering og kåring av vinner.

En sjakkcomputers anatomi
-------------------------
### Hvilke deler finner man i en typisk sjakkcomputer?
Noe som holder på brettet, noe som beregner et flytt. Vi konsentrer oss om det som gjør flytt.

![sjakk-og-verden](https://raw.githubusercontent.com/wiki/cheslie-team/cheslie-player/img/sjakk-og-verden.png)

### Hvordan gjøre et godt trekk
  * Hvordan representere et sjakkspill som et beslutningstre.
  * Vi regner ut på forhånd! Skalerer ikke, men funker som sluttspilldatabase.
  * Tilsvarende finnes for åpningsdatabaser, men det er ikke med her.
  * Man får da et stort tre, hvor man ikke kan se på hele treet av gangen, men må generere opp nuen muligheter ut i fra der man er nå.

![beslutningstre-endgame](https://raw.githubusercontent.com/wiki/cheslie-team/cheslie-player/img/beslutningstre-endgame.png)

Heuristikk hele veien hjem (10 min)
-----------------------------------
### MinMax
* Gå gjennom hvordan MinMax fungerer for et eksempel hvor man kan se på alle muligheter.
* Nevn at det finnes en smart optimalisering som heter Alfa-Beta pruning.
* Hva gjør vi hvis man ikke kan finne alle løsninger? Bruk Heuristikk!

![beslutningstre-minmax](https://raw.githubusercontent.com/wiki/cheslie-team/cheslie-player/img/beslutningstre-minmax.png)

### Iterative deepening
* Hva om det er for dyrt å kjøre MinMax på alle "barn"?
* Evaluere og velge ut noen barn som man regner videre på.

![beslutningstre-iterative-deepening](https://raw.githubusercontent.com/wiki/cheslie-team/cheslie-player/img/beslutningstre-iterative-deepening.png)

Kort om Konkurransen
--------------------
* Uformell turnering om heder og ære.
* Deadline er ca. 15-20 min før workshopen slutter (12:55-13:00)
* Her er [reglene](https://github.com/cheslie-team/cheslie-player/wiki/Informal-tournament)

