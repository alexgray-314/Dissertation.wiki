# Cards
- `#4S` The 4 of Spades
- `#KD` The King of Diamonds
- `#Joker` A Joker

# Players
- `<0>` Player 0
- `<1>` Player 1
- `<.>` Player whose turn it is
- `<@>` Player who has most recently performed an action (movement, interaction, pressing a button)

# Areas
- Area: An array of stacks
- Stack: An array of cards

There are 2 types of area:
- User-defined areas (e.g. `define area x;`)
- Player-specific areas (i.e. their hand and any cards on the table in front of them)

### Indexes
`x[<stack index>, <card index>]`

**Card Index**
- `0`  top card
- `1`  card beneath top card
- `-1`  bottom card

### Example
```
define area x;
move #4S x[0, 0];
```

# Sets
A set is a collection of different positions.

`x[0:0, 0:2]` == `x[0, 0]`, `x[0, 1]`, `x[0, 2]`

> [!note]
> All indices are inclusive

# Positions

- `/` The position a player is trying to move the card to
- `\` The position a player is trying to move the card from

# Properties and methods
| Type | Property | Description |
| - | - | - |
| Card | rank | e.g. 2-10, jack-ace |
|  | suit | e.g. hearts, clubs, etc |
|  | up() | Put the card face-up |
|  | down() | Put the card face-down |
|  | flip() | Change the orientation of the card |
| Stack | length | The number of non-empty cards currently within a stack |

# Logical Operators
- `==`
- `!=`
- `<<`
- `>>`
- `<=`
- `>=`
- `=?`
- `!?`

### Examples
- `#4D.rank == #4H.rank` Values are equal
- `#AS =? centre[0:0, 0:3]` #AS is contained within the stack from indices 0-3 inclusive
- `#QH.rank << #KS.rank` Less than
- `#QH.rank >> #KS.rank` Greater than


# Evaluation and Types
There are only 3 primitive types in Deal:
- String
- Int
- Card

At evaluation, all terms will collapse to one of these 3
- e.g. Position -> Card