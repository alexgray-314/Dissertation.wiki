# Pre-defined dealing patterns
`deal(jokers:"false", distribute:"all", hand_max:52);`

### Arguments
jokers
- "true"
- "false"

distribute
- "all" _Distribute cards evenly, stopping when there are none left._
- "even" _Distribute cards, so that all players end up with the same number. Discard any spares._

hand_max
- 0-52 _The max number of cards in the deck that can be dealt to each player._

### Example
Give each player 5 cards and put the rest in the centre.
```
define area centre();
deal(hand_max:5);
move deck[0, -] centre[0, 0];
```
The remainaing cards in the deck can be referenced like any other [stack](url)

# Your own custom dealing pattern
Please note, the deck will not be shuffled by default. You must run `deck..shuffle();`

deal() {
... TODO
}