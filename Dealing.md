# Pre-defined dealing patterns
Use built-in function `deal(...);` to deal cards to players hands (i.e. <0>[0], <1>[0], etc).

<table>
  <tr>
    <th>Parameter</th>
    <th>Description</th>
    <th>Argument</th>
    <th>Behaviour</th>
  </tr>
  <tr>
    <td rowspan="2">distribute</td>
    <td rowspan="2">how should cards be split up in cases where the number of cards doesn't evenly line up with the number of players</td>
    <td>"all" (default)</td>
    <td>deal out all the cards until there are none left</td>
  </tr>
  <tr>
    <td>"even"</td>
    <td>deal out as many cards as possible, leaving each player with the same number of cards</td>
  </tr>
  <tr>
    <td>hand_max</td>
    <td>maximum number of cards to include in each player's hand</td>
    <td>integer</td>
    <td>By default, this value is unbounded</td>
  </tr>
</table>

### Examples
``` javascript
deal(); // use all default parameters
deal("even"); // use default for hand_max
deal("all", 7);
```

# Your own custom dealing pattern
At the start of a program, the stack deck[0] (this area is hidden and never shown to the player, but behaves like any normal area) contains all 52 cards sorted in order of rank and suit. These can be moved to players hands with a normal `move _ _` command.

By default, the deck is not shuffled. The built-in function `shuffle();` will shuffle the deck.

### Example
``` javascript
// deck[] is not shuffled by default, you must add this
shuffle();

// Custom Dealing
for p in <*> { // loop through all players
    for i in 1:4 { // give each player 4 cards
        move deck[0,0] <p>[i,0];
    };
};
```

## Jokers
If you want to add jokers to the deck before dealing, you can do so like this at the start of your program:
``` javascript
for i in 1:3 {
  // Add 4 jokers to the deck
  move #joker deck[0,0];
}
shuffle();
deal(); // will deal from the deck that now contains 4 jokers
```
