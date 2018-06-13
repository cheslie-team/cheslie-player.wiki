![Sample People](https://images-na.ssl-images-amazon.com/images/I/51SRB0B2KYL._SY300_.jpg)

Using the RndJesus sample player
--------------------------------
Lets use RndJesus to make random moves. Starting where we left off in the [getting started tutoral](https://github.com/cheslie-team/cheslie-player/wiki/Getting-started), empty out the `move` function.

```javascript
var Chess = require('./modules/chess-extended.js').Chess;

exports.name = 'rnd-jesus';

exports.move = function (board) {
    // RndJesus stuff goes here
};
```

### Where is RndJesus?
If you're using the JSFiddle, RndJesus is already available from `SamplePlayers.RndJesus`. If you're using node you have to require `sample-players/rnd-jesus.js` at the top of the file.

```javascript
// JSFiddle
SamplePlayers.RndJesus.move(...);

// node
var RndJesus = require('./sample-players/rnd-jesus.js');
...
    RndJesus.move(...);
```

### How to use .move()
RndJesus have a `.move()` function that works the same way as the `.move()` function in your ai, so it can siply be used by passing the board argument, and returning the result.

```javascript
var Chess = require('./modules/chess-extended.js').Chess,
    RndJesus = require('./sample-players/rnd-jesus.js');

exports.name = 'rnd-jesus';

exports.move = function (board) {
    return RndJesus.move(board);
    // SamplePlayers.RndJesus.move(board);
};
```

All sample players
------------------
The sample players are available in the `/sample-players` folder. All support the `.move(board)` construct, so you can use them directly in your own ai.js code. They also demonstrate how to use the minmax, iterative deepening and endgame functions. There are four sample players available in the cheslie-player repo.

### RndJesus
RndJesus is capable of making random moves. That's it. You can load it using the code below.

```javascript
// JSFiddle
SamplePlayers.RndJesus

// node
var RndJesus = require('./sample-players/rnd-jesus.js');
```

### Minmaxer
Minmaxer makes moves by using the [minmax algorithm](https://en.wikipedia.org/wiki/Minimax).

```javascript
// JSFiddle
SamplePlayers.Minmaxer

// node
var Minmaxer = require('./sample-players/minmaxer.js');
```

### Decender
Decender uses an iterative deepening variant of minmax algorithm.

```javascript
// JSFiddle
SamplePlayers.Decender

// node
var Decender = require('./sample-players/deepening.js');
```

### Endgamer
Endgamer will preform a lookup in an [endgame tablebase](https://chessprogramming.wikispaces.com/Endgame+Tablebases) containing all positions for games with five or fewer pieces left. If the board has more than five pieces left, a random move will be returned.

```javascript
// JSFiddle
SamplePlayers.Endgamer

// node
var Endgamer = require('./sample-players/endgamer.js');
```

Where to go from here
---------------------
Try to use rnd-jesus at the start of the game, when there are many pieces and possible moves. Then use the decender and minmaxer when there are fewer pieces left. Finally use endgamer for the last few moves.

You can also try to improve the scoring function used in minmaxer and decender. All pieces might not be equal in value.