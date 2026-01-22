## Examples
Catch all movement requests and block them
```
on move ? ? {
  cancel;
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