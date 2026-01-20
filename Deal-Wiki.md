Syntax and semantics of the deal language

# Areas
Area: An array of decks
Deck: An array of cards

### Indexes
x[\<deck index\>, \<card index\>]

**Card Index**
- _0_  top card
- _1_  card beneath top card
- _\-0_  bottom card

### Example
```
define area x();
move #4S x[0, 0];
```

