### Overview of pieces and how they differ form traditional chess pieces
Each piece has the ability to move according to the rules of traditional chess, either by jumping to squares or sliding across them. Pieces may also be captured similarly to traditional chess by having the capturing piece move to the same square as the piece to be captured, with the exception of `gun` pieces, which capture from afar, and `bomb` pieces which also capture adjacent squares.

The following pieces are provided with [movement notation](https://github.com/Mattykins/chess/wiki/Notation), point value, and abilities.

## Piece Cards
---
| Piece | Movement | Type | Value | Misc |
|-------|----------|------|-------|------|
| <ul><li>[x] Bloodlust </li></ul> | `1(1/1), 1(1/0)` | | 3 | [`a`](https://github.com/Mattykins/chess/wiki/Notation#movement) movement increments with each capture. Can capture friendly pieces. |
| <ul><li>[ ] Accountant </li></ul> | `o1(1/0)` | | 3 | When taxing: +1 gold. |
| <ul><li>[ ] Absorber </li></ul> | `n(1/1)` | | 5 | Absorbs the movement of whatever piece it captures. |
| <ul><li>[ ] Timekeeper </li></ul> | `1(1/1)` | | | Rolls back clock after ply. |
| <ul><li>[ ] Giant </li></ul> | `1(1/0)` | | | Occupies four squares. |
| <ul><li>[x] Bomber </li></ul> | `2(1/0)o, 2(1/1)o` | | 5 | Detonates a one square radius when captured, remove all pieces in the radius, *friendly or otherwise.* |
| <ul><li>[ ] Magnet </li></ul> | `1(1/1)` | | | When a piece is moved to a specific square, their closest neighbours at the same rank and column (not diagonal) are repelled if they have the same charge (hence the same colour), and attracted if they have an opposite charge (hence have different colours). A king isn't repelled or attracted, doesn't repel or attract and has a blocking effect on the magnetic field lines |
| <ul><li>[x] Cannon </li></ul> | `1(1/0)o, 5(1/0)cf` | `ranged` | 12 | |
| <ul><li>[x] Ranger </li></ul> | `3(1/1)o, 4(1/1)c` | `ranged` | 6 | |
| <ul><li>[ ] Archer </li></ul> | `2(1/1)o, 2(1/0)o 2(1/0)c` | `ranged` | | |
| <ul><li>[x] Wall </li></ul> | `0(0/0)` | `invincible` | 5 | Cannot be captured. |
| <ul><li>[x] Teleporter </li></ul> | `1(1/0), 1(1/1)` | | | May move to any open square, or swap places with any friendly piece, or enemy adjacent piece. |
| <ul><li>[ ] Spider </li></ul> | `n(1/1)` | | | Any pieces within a one square radius of the spider are immobilized and cannot move or otherwise commit any action. |
| <ul><li>[ ] Bouncer </li></ul> | `n(1/1)` | | | May bounce off the edges at 90 degree angles. |
| <ul><li>[ ] Killer </li></ul> | `n(1/1)c, n(1/0)c` | | 3 | |
| <ul><li>[ ] Zebra </li></ul> | `1(2/3)` | | | |
| <ul><li>[x] Nightrider </li></ul> | `n(1/2)` | | 9 | Leaps like a knight any number of times in the same direction. |
| <ul><li>[x] Warlord </li></ul> | `2(1/1), 2(1/0)` | `royal` | 8 | |
| <ul><li>[ ] Princess </li></ul> | `2(1/1), 2(1/0)` | | | |
| <ul><li>[x] Archbishop </li></ul> | `1(1/2), 1(1/1)` | | | |
| <ul><li>[x] Empress </li></ul> | `1(1/2), n(1/0)` | | | |
| <ul><li>[x] Berolina </li></ul> | `o>1(1/1), oi>2(1/1), c>1(1/0)` | | | Inverse pawn. |
| <ul><li>[ ] Yawn </li></ul> | `>1(1/1), <(1/0)` | | 1 | Moves forward diagonally one square, moves backwards one square. |
| <ul><li>[ ] Sergeant </li></ul> | `oi>2(1/0), >1(1/0), >1(1/1)` | | 1.5 | Combines a Pawn an Berolina. |
| <ul><li>[x] Wazir </li></ul> | `1(1/0)` | | | A minister. |
| <ul><li>[x] Dabbaba </li></ul> | `1(2/0)` | | | A medieval siege engine. |
| <ul><li>[x] Ferz </li></ul> | `1(1/1)` | | 1.5 | A counsellor / Advisor. |
| <ul><li>[ ] Camel </li></ul> | `1(1/3)` | | | |
| <ul><li>[x] Alfil </li></ul> | `1(2/2)` | | | An Elephant knight. |
| <ul><li>[ ] Amazon </li></ul> | `n(1/1), n(1/0), 1(1/2)` | | 12 | Moves like a Queen and Knight. |
| <ul><li>[ ] Tripper </li></ul> | `1(3/3)` | | | |
| <ul><li>[ ] Paladin </li></ul> | `2(1/2)` | | | |
| <ul><li>[ ] Zombie </li></ul> | `o>1(1/0), oi>2(1/0), c>1(1/1)` | `ranged` | 2 | Turns enemy pieces it captures into friendly Zombie pieces. |
| <ul><li>[x] Shapeshifter </li></ul> | `1(1/0)>, 1(1/1)>` | | | Transforms into whatever piece it captures |
| <ul><li>[ ] Squire </li></ul> | `1(1/0)` | | | May move to squares already occupied by friendly piece. |
| <ul><li>[ ] Royal Knight </li></ul> | `1(1/2), 1(1/1), 1(1/0)` | | | |
| <ul><li>[ ] Enlightened Bishop</li></ul> | `n(1/1)` | | | Can move across the edges of the board like in asteroids. |
| <ul><li>[ ] Fortified Knight </li></ul> | `1(1/2)` | | | May "defend" for one ply, preventing its capture. |
| <ul><li>[ ] Shadow Mage </li></ul> | ??? | `hidden` | | Creates a "fog of war" effect that hides surrounding pieces. |
| <ul><li>[ ] Shadow Knight </li></ul> | 1(1/2) | `hidden` | 8 | Is invisible to the opposing player unless one or more of their pieces can legally capture it. |
| <ul><li>[ ] Mine </li></ul> | `0(0/0)` | | | Is invisible to opponent, when captured, detonates and destroys the capturing piece. |
| <ul><li>[ ] Decoy King </li></ul> | `1(1/1), 1(1/0)` | | | Player wins when their Decoy King is captured. |
| <ul><li>[ ] Decoy King </li></ul> | `0(0/0)` | | | Generates 0.1 per turn that can be used to add new pieces. |
| <ul><li>[ ] Archer Pawn </li></ul> | | `ranged` || |
| <ul><li>[ ] Merchant Pawn </li></ul> | | `ranged` || Battlecry: Draw a card. |
| <ul><li>[x] Thief </li></ul> | `2(1/0), 1(1/1)` | | | When capturing, the player gains gold equal to the point value of the captured piece minus 1. |
| <ul><li>[ ] Caravan </li></ul> | `` | | | Pieces can be drafted adjacent to the caravan. |
|<ul><li>[ ] Mercenary </li></ul> | `n(1/1), n(1/0)` | | 4 | Pay one gold whenever this piece moves. If you have no gold, you cannot move this piece. |
|<ul><li>[ ] Troll Princess </li></ul> | `n(1/1), n(1/0)` | | 2 | When drafted, turn any adjacent piece into a frog. |
|<ul><li>[ ] Martyr </li></ul> | `io2(1/0), o1(1/0) c1(1/1)` | | 2 | Gain 2 gold when this piece is captured. |
|<ul><li>[ ] Scout </li></ul> | `io2(1/0), o2(1/0) 02(1/1)` | | 1 | Draw one card at the start of your turn if this piece is being attacked. |
| <ul><li>[ ] Temple </li></ul> | `0(0/0)` | | 3 | Gain one action at the start of your turn. If captured, the captor draws 2 cards and gains 3 gold. |

## Action Card
---
| Card  | Type | Value | Misc |
|-------|------|-------|------|
| <ul><li>[x] Demotion </li></ul> | | 5 | Turns any piece into a pawn. |
| <ul><li>[ ] Foreign Aid </li></ul> | | 0 | Gain 3 gold. |
| <ul><li>[ ] Investment </li></ul> | | 4 | Gain 9 gold. |
| <ul><li>[ ] March </li></ul> | | | Move all pawns forward one square unless they are being blocked. |
| <ul><li>[ ] Mount </li></ul> | | 3 | Choose a piece on the board to add `1(1/2)` movement to. |
| <ul><li>[ ] Annoint </li></ul> | | 2 | Transform any friendly piece into a king. |
| <ul><li>[ ] Spacetime rift </li></ul> | | 2 | Swap a friendly piece with any non-royal enemy piece. |
| <ul><li>[ ] Refund </li></ul> | | 3 | Trash a card from your hand and gain 3 gold. |
| <ul><li>[x] Steal </li></ul> | | 0 | Steal one gold, plus one gold per Thief you have in play. |
| <ul><li>[ ] Deflation </li></ul> | | 5 | Reduce all the points in your hand by one. |
| <ul><li>[ ] Stallion </li></ul> | | 3 | All friendly knights gain +1 step. |
| <ul><li>[x] Perception </li></ul> | | 0 | Draw 3 cards. |
| <ul><li>[ ] Aristocrat </li></ul> | | 1 | Gain Gold equal to the amount of cards in hand (excluding this one). |
| <ul><li>[ ] Comeback </li></ul> | | 1 | Gain gold and draw cards equal to the amount of pieces your opponent has *more* than you. |
| <ul><li>[ ] Religious Tax </li></ul> | | 0 | Gain one gold for every *Pious* piece on the board. |
| <ul><li>[x] Coffer Upgrade </li></ul> | | 3 | Raise the max gold by 5. |
| <ul><li>[x] Curch and State </li></ul> | | 5 | Add `1(1/0)` to all friendly *Pious* units on the board. |
| <ul><li>[x] Fortify </li></ul> | `upgrade` | 2 | Make a piece `invincible` for one ply. |
| <ul><li>[x] Mind Control </li></ul> | | 12 | Take control of an enemy piece. |
| <ul><li>[x] Influence </li></ul> | | 1 | Gain an additional action on your next turn. |
| <ul><li>[ ] Poison </li></ul> | | 1 | Choose a piece to poison. They will die in ten rounds. |
| <ul><li>[ ] Antidote </li></ul> | | 1 | Remove *Poison* from a piece. |
| <ul><li>[x] Pin </li></ul> | | 1 | Pin an opponent's piece. If it moves, draw three cards, gain 2 gold. |
| <ul><li>[ ] Martyr </li></ul> | | 1 | Place a pawn on any square, it dies on your opponent's next turn. |
| <ul><li>[x] Labor </li></ul> | | 4 | +2 actions. |
| <ul><li>[ ] Armory </li></ul> | | 3 | Units can now be placed on the first 3 rows. |
| <ul><li>[x] Demolition </li></ul> | | 1 | Destroy a building, gain 3 gold. |
| <ul><li>[ ] Gold mine </li></ul> | | 0 | Costs 2 actions, gain 7 gold. |


### Spartan Chess

| Piece | Movement | Type | Value | Misc |
|---|---|---|---|---|
| Lieutenant | `1(1/1), 1(2/2)` | | 3.5 | |
| Captain | `1(1/0), 1(2/0)` | | 3 | |
| Warlord | `1(1/2), 1(1/1)` | | 8 | Similar to an Archbishop. |
| General | `n(1/0), 1(1/1)` | | 7 | Moves like a bishop / king compound. |
| Hoplite | `o>1(1/1), oi>1(2/2), c>1(1/0)` | | 1 | Similar to Sergeant. |