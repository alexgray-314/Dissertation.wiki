# Moving Cards
By default, a user can move a card from anywhere to anywhere. Programs restrict this by adding "movement catches" to specify which movements are allowed and which should be "cancelled".

## Pattern Matching
When a user tries to move a card, the game will enter the first movement block it finds that matches the attempted movement of a card from some source to destination: `on move [source] [dest]` where [source]/[dest] is a _Position_ or a *Position Set*
### Examples:
```
on move ? ? {
  // Any movement. Will always "catch" the movement request
}
```
```
on move ? x[0,0] {
  // Movement from anywhere to area x, stack 0, top card
}
```
```
on move <.>[0:0,0:] ? {
  // Movement from any card in the turn player's hand (player area, stack 0, all cards) to anywhere
}
```
```
on move x[0:0,0:] x[1:1,0:] {
  // Movement from stack 0 to stack 1 in area x
}
```

## Syntax
- `dest` The destination of the moving card
- `source` The source of the moving card
- `<@>` The player who is trying to move a card
- `cancel;` Prevent the card from being moved and stop all future move catch code from being ran. If a cancel statement is never reached, movement is allowed by default.

### Example
``` javascript
on move ? ? {
  if source.rank == ace {
    // Cancel movement if the user tries to move a card with rank ace
    cancel;
  };
};
```

## Order Matters!!
Case 1:
- The movement will be cancelled
- x = 1 at the end of a move requests

``` javascript
define int x;
x = 0;

on move ? ? {
  x = 1;
};

on move ? ? {
  // This code is still run
  cancel;
  // This code is never reached
  x = 3;
};
```

Case 2:
- Movement will be cancelled
- x = 0 at the end of move requests

``` javascript
define int x;
x = 0;

on move ? ? {
  cancel;
};

on move ? ? {
  // This code is never reached
  x = 1;
};
```

## Examples
Catch all movement requests and block them
```
on move ? ? {
  cancel;
};
```

Only allow movements from the top card of the player whose turn it is
```
on move {
  if \ != <.>[0, 0] {
    cancel;
  };
};
```

Catch movement requests to the area x and block them
```
on move ? x {
  cancel;
};
```

Players can only move a card out of their hand when it's their turn. 
When they do so, turn passes to the next player;
```
on move <#>[0] ? {
  if <#> == <.> {
    <.>++;
  } else {
    cancel;
  };
};
```

# Interacting with cards (double-clicking on them)
You can add a listener to trigger whenever a user interacts with a specific kind of card
``` javascript
on interact ? {
  // triggered by any interaction
};

on interact x[0,0] {
  // triggered by clicking the top card in stack 0 of area x
};

on interact <@>[0:0, 0:] {
  // Triggered by clicking any of the cards in that players hand
}/
```

# Defining your own action
You can add a clickable button to the UI with `define action id;`
Where id is can be any id.

Adding a listener:
``` javascript
on id {
  // This code will run whenever that action is triggered
  log <@> "pressed a button";
}
```