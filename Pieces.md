### Overview of pieces and how they differ form traditional chess pieces
Each piece has the ability to move according to the rules of traditional chess, either by jumping to squares or sliding across them. Pieces may also be captured similarly to traditional chess by having the capturing piece move to the same square as the piece to be captured, with the exception of `gun` pieces, which capture from afar, and `bomb` pieces which also capture adjacent squares.

The following pieces are provided with [movement notation](https://github.com/Mattykins/chess/wiki/Notation), point value, and abilities.

| Piece | Movement | Type | Misc |
|-------|----------|------|------|
| Bloodlust | `1(1/1), 1(1/0)` | `default` | [`a`](https://github.com/Mattykins/chess/wiki/Notation#movement) movement increments with each capture. |
| Timekeeper | `1(1/1)` | `default` | Rolls back clock after ply. |
| Giant | `1(1/0)` | `default` | Occupies four squares. |
| Bomber | `2(1/0)o, 2(1/1)o` | `default` | Captures pieces by detonating 1 square radius. |
| Magnet | `1(1/1)` | `default` | No enemy piece can move within 1 square radius. |
| Cannon | `1(1/0)o, n(1/0)c` | `gun` | |
| Wall | `0(0/0)` | `default` | Cannot be captured. |
| Teleporter | `1(1/0), 1(1/1)` | `default` | May swap places with any friendly piece, or enemy adjacent piece. |
| Bouncer | `n(1/1)` | `default` | May bounce off the edges at 90 degree angles. |
| Killer | `n(1/1)c, n(1/0)c` | `default` | |
| Zebra | `1(2/3)` | `default` | |
| Warlord | `2(1/1), 2(1/0)` | `default` `royal` | |
| Princess | `2(1/1), 2(1/0)` | `default` | |
| Archbishop | `1(1/2), 1(1/1)` | `default` | |
| Empress | `1(1/2), n(1/0)` | `default` | |
| Sergeant | `o>1(1/1), oi>2(1/1), c>1(1/0)` | `default` | Inverse pawn. |
| Wazir | `1(1/0)` | `default` | |
| Dabbaba | `1(2/0)` | `default` | |
| Ferz | `1(1/1)` | `default` | |
| Camel | `1(1/3)` | `default` | |
| Alfil | `1(2/2)` | `default` | |
| Tripper | `1(3/3)` | `default` | |
| Paladin | `2(1/2)` | `default` | |
| Zombie | `o>1(1/0), oi>2(1/0), c>1(1/1)` | `default` | Turns enemy pieces it captures into friendly Zombie pieces. |
| Shapeshifter | `1(1/0)>, 1(1/1)>` | `default` | Transforms into whatever piece it captures |
| Squire | `1(1/0)` | `default` | May move to squares already occupied by friendly piece. |
| Royal Knight | `1(1/2), 1(1/1), 1(1/0)` | `default` | |
| Enlightened | `n(1/1)` | `default` | Can move across the edges of the board like in asteroids. |
| Fortified Knight | `1(1/2)` | `default` | May "defend" for one ply, preventing its capture. |
| Shadow Mage | ??? | `default` | Creates a "fog of war" effect that hides surrounding pieces. |
| Mine | 0(0/0) | | Is invisible to opponent, when captured, detonates and destroys the capturing piece. |