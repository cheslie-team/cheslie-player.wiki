Hvem er vi og agenda
--------------------
### Hvem er Teodor og Simen?
* Teodor
* Simen

### Agenda
* Kort presentasjon: Introduksjon til kunstig intelligens og sjakkprogrammering
* Ca. 1.5 timer med programmering og spørsmål
* Uformell turnering og kåring av vinner

En sjakkcomputers anatomi
-------------------------
### Hvilke deler finner man i en typisk sjakkcomputer?
* Noe som holder på brettet, noe som beregner et flytt
* Vi konsentrer oss om det som gjør flytt

![sjakk-og-verden](https://raw.githubusercontent.com/wiki/cheslie-team/cheslie-player/img/sjakk-og-verden.png)

```javascript
ai.move = function (board) {
  var chess = new Chess(board),
      moves = chess.moves(),
      move = moves[Math.floor(Math.random() * moves.length)];

  return move;
};
```
[Gjør et trekk](https://jsfiddle.net/s4df5bpy/1/)

### Hvordan gjøre et godt trekk
  * Hvordan representere et sjakkspill som et beslutningstre
  * Vi regner ut på forhånd! Skalerer ikke, men funker som sluttspilldatabase
  * Man kan ikke se på hele treet på en gang

![beslutningstre-endgame](https://raw.githubusercontent.com/wiki/cheslie-team/cheslie-player/img/beslutningstre-endgame.png)

```javascript
ai.move = function (board) {
    var chess = new Chess(board);

    if(chess.numberOfPieces() <= 5) {
        return Modules.endgame(board);
    } else {
        return SamplePlayers.RndJesus.move(board);
    }
};
```
[Bruk endgame](https://jsfiddle.net/h39eg7wx/5/)

Heuristikk hele veien hjem
--------------------------
### MinMax
* Gå gjennom hvordan MinMax fungerer for et eksempel hvor man kan se på alle muligheter.
* Nevn at det finnes en smart optimalisering som heter Alfa-Beta pruning.
* Hva gjør vi hvis man ikke kan finne alle løsninger? Bruk Heuristikk!

![beslutningstre-minmax](https://raw.githubusercontent.com/wiki/cheslie-team/cheslie-player/img/beslutningstre-minmax.png)

```javascript
ai.move = function (board) {
    var depth = 2,
        score = function (chess) { // chess is a chess.js instance
            var playingAsColor = chess.turn(); // Is your player playing as white or black?
            return chess.numberOfPieces(playingAsColor); // Return a number between Number.NEGATIVE_INFINITY and Number.POSITIVE_INFINITY
        };

    return Modules.minmax(board, depth, score);
};
```
[Minmax eksempel](https://jsfiddle.net/mw7b2c4z/1/)

### Iterative deepening
* Hva om det er for dyrt å kjøre MinMax på alle "barn"?
* Evaluere og velge ut noen barn som man regner videre på.

![beslutningstre-iterative-deepening](https://raw.githubusercontent.com/wiki/cheslie-team/cheslie-player/img/beslutningstre-iterative-deepening.png)

```javascript
ai.move = function (board) {
    var depth = 3,
      score = function (chess) {
          var playingAsColor = chess.turn();
          return chess.numberOfPieces(playingAsColor);
      },
      span = 3; // How many promising moves will we examine?

      return Modules.deepening(board, depth, score, span);
};
```
[Iterative deepening eksempel](https://jsfiddle.net/vo5sc0r6/5/)

Kort om Konkurransen
--------------------
* Uformell turnering om heder og ære.
* Deadline er ca. 15-20 min før workshopen slutter (12:55-13:00)
* Her er [reglene](https://github.com/cheslie-team/cheslie-player/wiki/Informal-tournament)

