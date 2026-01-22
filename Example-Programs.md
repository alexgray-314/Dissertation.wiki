## Snap
```
define action s(text:"SNAP!!");
define area a(min:1);
define action x(text:"Place Card");

on x {
  move </>[0] a[0];
};

on s {
  if a[0, 0].suit == a[0, 1].suit {
    if </> == <0> {
      move a[0]  <1>[0,0];
      move a[0]  <1>[0,0];
    } else {
      move a[0]  <0>[0,0];
      move a[0]  <0>[0,0];
    };
  } else {
    move  a[0]  </>[0];
    move a[0] </>[0];
  };
};

deal();
```