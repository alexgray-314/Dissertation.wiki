# Cards
- `#4S` The 4 of Spades
- `#KD` The King of Diamonds
- `#Joker` A Joker

# Players
- `<0>` Player 0
- `<1>` Player 1
- `<.>` Player whose [turn](https://github.com/alexgray-314/Dissertation/wiki#current-turn) it is
- `<@>` Player who has most recently performed an action ([movement](https://github.com/alexgray-314/Dissertation/wiki/Adding-Rules#moving-cards), [interaction](https://github.com/alexgray-314/Dissertation/wiki/Adding-Rules#interacting-with-cards-double-clicking-on-them), [pressing a button](https://github.com/alexgray-314/Dissertation/wiki/Adding-Rules#defining-your-own-action))

# Layout
| Terminology| |
| - | - |
| Area | An array of stacks |
| Stack | An array of cards |

You can create a new area like so: `define area _id;`

Individual cards are referenced by their *area id*, *stack index* and *position index*, with 0 being the top position on a stack. For example:
| Area | Stack | Card Position | Code |
| - | - | - | - |
| x | 2 | top card (0) | `x[2,0]`

Every player has a pre-defined area that refers to the cards in front of them. Stack `0` in these __"player area"__ is reserved for their hand. I.e. `<5>[0,0]` is the top card in player 5's hand

### Visual Representation
<img width="805" height="447" alt="image" src="https://github.com/user-attachments/assets/488f9555-d67a-4231-96fb-f89271ebc06a" />

- `x[0,0]` == `#4S`
- `x[1,0]` == `#8C`
- `x[1,1]` == The card sitting below the 8♣ on the stack
- `<0>[0,0]` == `#3C`
- `<0>[0,1]` == `#3H`

# Doing stuff (basic commands)
|command|description|example|
| -- | -- | -- |
| `move _source _dest` | move a card from source to dest | `move #KH x[0,0]`, `move x[0,0] x[1,0]` |
| `log _arg _arg _arg ...` | display some text in the output console | `log "player" <@> "needs to pick up a card"` |
| `show _card _player`| privately display a card to a single player | `show #KD <@>`, `show x[1,0] <0>`

# Functions
``` javascript
define function f(card activeCard) {
  move activeCard x[0,0];
};
...
f(#KH);
```

# Sets
A set is a collection of different positions.
Use a colon to refer to the range of positions you would like to include.
You must provide a range for both the stack index and the position index.

`x[0:0, 0:2]` == `x[0, 0]`, `x[0, 1]`, `x[0, 2]`

> [!note]
> All indices are inclusive

# Properties and methods
| Type | Property | Description |
| - | - | - |
| Card | rank | e.g. 2-10, jack-ace |
|  | suit | e.g. hearts, clubs, etc |
|  | up() | Put the card face-up |
|  | down() | Put the card face-down |
| Stack | length | The number of non-empty cards currently within a stack |

# Evaluation and Types
There are only 3 primitive types in Deal:
- String
- Int
- Card

At evaluation, all terms will collapse to one of these 3
- e.g. `centre[0,0]` -> Card

# Variables
``` javascript
define card winningCard;
winningCard = #KH;
```

## Current Turn
The current players turn (`<.>`) is also stored as a "special variable" that can be updated like any other variable:
- `<.>++` Turn goes to the next player in a circle
- `<.> = 0` Set the turn to a specific player id

# If statements
``` javascript
if winningCard.rank == king {
  ...
}
```

### Logical Operators
- `==`
- `!=`
- `<`
- `>`
- `<=`
- `>=`
- `=?` contained within *set*
- `!?` not contained within *set*

### Examples
- `#4D.rank == #4H.rank` Values are equal
- `#AS =? centre[0:0, 0:3]` #AS is contained within the stack from indices 0-3 inclusive
- `#QH.rank << #KS.rank` Less than
- `#QH.rank >> #KS.rank` Greater than

# For loops
You can loop through an integer set or card set.
``` javascript
// Int set
for i in 0:5 {
  log "index" i;
}

// Card set
for c in x[0:1,0:] {
  if c.rank >> 10 {
    log "Picture card!!"
  }
}
```
Note: A loop on a card set will terminate, after the loop reaches an empty card.