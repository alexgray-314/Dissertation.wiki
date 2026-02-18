## Syntax
- `/` The destination of the moving card
- `\` The source of the moving card
- `?` Wildcard - catch for any movement on this term
- `cancel;` Prevent the card from being moved

## Order Matters!!
Case 1:
- The movement will be allowed
- x = 0 at the end of a move requests

``` javascript
define int x;
x = 0;

on move ? ? {
  // Movement has been allowed and will go through. No more code will be run
};

on move ? ? {
  x = 1;
  cancel;
};
```

Case 2:
- Movement will be allowed
- x = 1 at the end of move requests

``` javascript
define int x;
x = 0;

on move ? ? {
  cancel;
};

on move ? ? {
  // This code is still run
  x = 1;
  // Movement has been allowed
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
  if \ == <.>[0, 0] {

  } else {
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