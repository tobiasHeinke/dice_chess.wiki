
<!-- # Theory -->

Note the following document is about the games design and is not required for playing.


## Motivation

To prevent patterns like in chess, the setup is randomized and
exact planing in advance over multiple rounds is more difficult.
Anticipating the next board situation is difficult
because even on the same square dice can have different values when reached differently.
The small number of different pieces should ease the accessibility.
It's scalable starting from three dice (which is like Tic-tac-toe with luck).


## Pieces

### King

Same as in chess: covers its own near field, few number of moves, small advantage through diagonal moves.

### Dice

Even numbers move and capture on squares with the same color and odds on differently colored.
A color change starting with even requires two turns and this way allows the opponent to attack.
Cover is the same as in chess.
The value of individual dice are: the threat potential against the king,
the covered squares especially in the center and generally the dice value at the current freedom of movement.
Differentiating is more the parity (even or odd numbers) and less the reach,
because high numbers can also attack in the near field (if they are not blocked).
The amount of ways to reach a square is the possibility to get the wanted value.
The number of choices to change value is in average between two and three with a maximum of four,
depending on the start value and freedom of movement.
The count of odd values leads to disparity between the flanks.

### Queen

Requires tactical craftsmanship. Breaks the opponents defense,
and has an advantage in the own defense through greater freedom of movement.

### Rook

The free placement is only possible in theory, since the king can't rarely be moved without losing the initiative.
Diagonally placed rooks make an escape of the king possible.
Covering the kings is much more effective as covering the flanks.
Movement allows skewers; which has to be included into planning by the opponent.
Three rooks would split the board in half.


## Phases

### Opening

Mobilization of the smaller dice values define the opening.
Early domination of the center is match-winning and forces a move.
Disadvantages through a lower start mobility can be quickly mitigated in most cases or forces a defensive play style.
The potential movement of higher dice values are blocked at the start of the game through other pieces.
High dynamic through the change of dice values prevent or break up a stalemate after the opening.
(In chess: advance of the pawns and a gambit.) Additionally to the high reach and no cover by pawns.
Keeping or reaching the initiative is more important as in chess caused by the quickly changing board situations.

### Midgame

Being highly mobile in the midgame is decisive, squares with low values
are therefor such sub-optimal that they can be considered blocked.
Small optimizations at the end of the chain of cover prevent in most cases a dead lock, since ever dice counts.
A board sweep can occur through the utilization of a higher value of a single die
if the both square colors are badly covered.

### Endgame

At the end of the game and with decreasing dice count raise the freedom of movement and
with that also the chance to pin down the king.
Whereby the king profits less because of its low range.
An end with just one dice leads to a cat-and-mouse game
because the diagonal change of the king between even and odd reachable squares.


## Breaks

- Stalemate: Both player start with high start values and none wants to take the risk of attacking.
  Losing a dice has a high price.
  In chess the advance of pawns forces a confrontation and causes entanglement.
- Dragged end: An end game with two versus one dice
  while the attacker has a low mobility, is far away and thus can't immediately checkmate the king.
  The defense has still the chance to reach a draw.
- Kings dance: A long end game where the king switch repeatedly between even and odd.
- Board sweep: A sweep (every move is a capture) is caused by luck and not a severe mistake.
  Or after a stalemate leading to a luck based single battle.
- Predetermination: If a player has the feel of having no chance because of luck.
  Keeping the difference of the start sums below ten helps here. 
- Early loss: A single dice loss by a minor mistake or bad luck during the opening
  causes the feeling of unfair punishment and having already lost.
