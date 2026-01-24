## Syntax
- `/` The destination of the moving card
- `\` The source of the moving card
- `##` The moving card
- `cancel;` Prevent the card from being moved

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