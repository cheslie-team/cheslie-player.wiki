_Introduction to Artificial Intelligence and Chess programming_

Who we are and agenda
---------------------
### Who are Teodor and Simen?
* Teodor
* Simen

### Agenda
* Short presentation: Introduction to artificial intelligence and chess programming
* About 1.5 hours of programming and questions
* Quick informal tournament

The anatomy of a chess engine
-----------------------------
### What parts does a typical chess engine consist of?
* Something keeping track of the board state and something that can make good chess moves.
* We're going to concentrate on the part that makes the moves

![Chess-and-world](https://raw.githubusercontent.com/wiki/cheslie-team/cheslie-player/img/sjakk-og-verden-eng.png)

```Javascript
// SamplePlayers.RndJesus
ai.move = function (board) {
  var chess = new chess(board)
      moves = chess.moves(),
      move = moves[math.floor (math.random() * moves.length)];

  return move;
};
```
[Make a move](https://jsfiddle.net/s4df5bpy/1/)

### How to make a good move
* Representing the chess game as a decision-tree
* We cannot calculate all moves in advance! It's just too many moves (but works for an endgame database)
* You cannot view the entire decision-tree at once.

![Decision tree-game end](https://raw.githubusercontent.com/wiki/cheslie-team/cheslie-player/img/beslutningstre-endgame-eng.png)

```Javascript
// SamplePlayers.Endgamer
ai.move = function (board) {
    var chess = new chess(board);

    if (chess.numberOfPieces() <= 5) {
        return Modules.endgame(board);
    } else {
        return SamplePlayers.RndJesus.move(board);
    }
};
```
[Use endgame](https://jsfiddle.net/h39eg7wx/5/)

Heuristics all the way down
---------------------------
### MinMax
* How does MinMax work?
* There is a smart optimization called Alfa-Beta pruning (won't go into the details).
* What do we do if you cannot find all solutions? Use Heuristics!

![Decision-tree minmax](https://raw.githubusercontent.com/wiki/cheslie-team/cheslie-player/img/beslutningstre-minmax-eng.png)

```Javascript
// SamplePlayers.Minmaxer
ai.move = function (board) {
    var depth = 2,
        score = function (chess) {
            was playingAsColor = chess.turn();
            return chess.numberOfPieces(playingAsColor);
        };

    return modules.minmax(board, depth, score);
};
```
[Minmax example](https://jsfiddle.net/mw7b2c4z/1/)

### Iterative deepening
* What if it's too expensive to run MinMax on all child nodes?
* Evaluate and traverse some sub-trees that looks promising.

![Decision tree-iterative-deepening](https://raw.githubusercontent.com/wiki/cheslie-team/cheslie-player/img/beslutningstre-iterative-deepening.png)

```Javascript
// SamplePlayers.Decender
ai.move = function (board) {
    var depth = 2,
      score = function (chess) {
          var playingAsColor = chess.turn();
          return chess.numberOfPieces(playingAsColor);
      },
      span = 1;

      return modules.deepening(board, depth, score, span);
};
```
[Iterative deepening example](https://jsfiddle.net/vo5sc0r6/6/)

A quick note about the competition
----------------------------------
* Informal tournament. Winner receives glory and honor.
* Deadline is approx. 15-20 min before the workshop ends.
* Here's [the rules](https://github.com/cheslie-team/cheslie-player/wiki/Informal-tournament)
