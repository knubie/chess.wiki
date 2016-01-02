### Overview of pieces and how they differ form traditional chess pieces
Each piece has the ability to move according to the rules of traditional chess, either by jumping to squares or sliding across them. Pieces may also be captured similarly to traditional chess by having the capturing piece move to the same square as the piece to be captured, with the exception of `gun` pieces, which capture from afar, and `bomb` pieces which also capture adjacent squares.

The following pieces are provided with [movement notation](https://github.com/Mattykins/chess/wiki/Notation), point value, and abilities.

| <ul><li>[x] foo</li></ul> | Piece | Movement | Type | Value | Misc |
|----|-------|----------|------|-------|------|
| <ul><li>[ ] foo</li></ul> | Bloodlust | `1(1/1), 1(1/0)` | | 5 | [`a`](https://github.com/Mattykins/chess/wiki/Notation#movement) movement increments with each capture. |
| Timekeeper | `1(1/1)` | | | Rolls back clock after ply. |
| Giant | `1(1/0)` | | | Occupies four squares. |
| Bomber | `2(1/0)o, 2(1/1)o` | | 5 | Captures pieces by detonating 1 square radius. |
| Magnet | `1(1/1)` | | | No enemy piece can move within 1 square radius. |
| Cannon | `1(1/0)o, 5(1/0)cf` | `ranged` | 12 | |
| Ranger | `3(1/1)o, 4(1/1)c` | `ranged` | 6 | |
| Archer | `2(1/1)o, 2(1/0)o 2(1/0)c` | `ranged` | | |
| Wall | `0(0/0)` | `invincible` | 5 | Cannot be captured. |
| Teleporter | `1(1/0), 1(1/1)` | | | May swap places with any friendly piece, or enemy adjacent piece. |
| Bouncer | `n(1/1)` | | | May bounce off the edges at 90 degree angles. |
| Killer | `n(1/1)c, n(1/0)c` | | 3 | |
| Zebra | `1(2/3)` | | | |
| Warlord | `2(1/1), 2(1/0)` | `royal` | 8 | |
| Princess | `2(1/1), 2(1/0)` | | | |
| Archbishop | `1(1/2), 1(1/1)` | | | |
| Empress | `1(1/2), n(1/0)` | | | |
| Berolina | `o>1(1/1), oi>2(1/1), c>1(1/0)` | | | Inverse pawn. |
| Sergeant | `oi>2(1/0), >1(1/0), >1(1/1)` | | 1.5 | Combines a Pawn an Berolina. |
| Wazir | `1(1/0)` | | | A minister. |
| Dabbaba | `1(2/0)` | | | A medieval siege engine. |
| Ferz | `1(1/1)` | | 1.5 | A counsellor / Advisor. |
| Camel | `1(1/3)` | | | |
| Alfil | `1(2/2)` | | | An Elephant knight. |
| Amazon | `n(1/1), n(1/0), 1(1/2)` | | 12 | Moves like a Queen and Knight. |
| Tripper | `1(3/3)` | | | |
| Paladin | `2(1/2)` | | | |
| Zombie | `o>1(1/0), oi>2(1/0), c>1(1/1)` | | | Turns enemy pieces it captures into friendly Zombie pieces. |
| Shapeshifter | `1(1/0)>, 1(1/1)>` | | | Transforms into whatever piece it captures |
| Squire | `1(1/0)` | | | May move to squares already occupied by friendly piece. |
| Royal Knight | `1(1/2), 1(1/1), 1(1/0)` | | | |
| Enlightened | `n(1/1)` | | | Can move across the edges of the board like in asteroids. |
| Fortified Knight | `1(1/2)` | | | May "defend" for one ply, preventing its capture. |
| Shadow Mage | ??? | `hidden` | | Creates a "fog of war" effect that hides surrounding pieces. |
| Shadow Knight | 1(1/2) | `hidden` | 8 | Is invisible to the opposing player unless one or more of their pieces can legally capture it. |
| Mine | `0(0/0)` | | | Is invisible to opponent, when captured, detonates and destroys the capturing piece. |
| Decoy King | `1(1/1), 1(1/0)` | | | Player wins when their Decoy King is captured. |

### Spartan Chess

| Piece | Movement | Type | Value | Misc |
|---|---|---|---|---|
| Lieutenant | `1(1/1), 1(2/2)` | | 3.5 | |
| Captain | `1(1/0), 1(2/0)` | | 3 | |
| Warlord | `1(1/2), 1(1/1)` | | 8 | Similar to an Archbishop. |
| General | `n(1/0), 1(1/1)` | | 7 | Moves like a bishop / king compound. |
| Hoplite | `o>1(1/1), oi>1(2/2), c>1(1/0)` | | 1 | Similar to Sergeant. |