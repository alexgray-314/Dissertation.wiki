## Snap
``` javascript
define action snap(text:"SNAP!!");
define area a(min:1, text:"Discard Pile");

on move {
  // Can only move cards on your turn
  if <#> == <.> {
    // Can only take a card from your hand
    if \ == <.>[0,0] {
      // Can only put cards down in area a
      if / == a[0,0] {
        // next turn
        <.>++;
      } else {
        cancel;
      };
    } else {
      cancel;
    };
  } else {
    cancel;
  };
};

on snap {
  if a[0, 0].suit == a[0, 1].suit {
    // The cards matched
    if <@> == <0> {
      // Give the cards to the player who did not snap
      move a[0] <1>[0,0];
      move a[0] <1>[0,0];
    } else {
      move a[0] <0>[0,0];
      move a[0] <0>[0,0];
    };
  } else {
    // The cards did not match. Give them to the player who snapped
    move a[0] <@>[0];
    move a[0] <@>[0];
  };
};

deal();
```

## Black Maria
``` javascript
Black Maria

define area discard(min:1, max:1, facing:"down", take:"never", place:"never");
define area centre(min:1, max:1, facing:"up", take:"never", place:"turn"); // only take card on players turn

define card trick;
define int activePlayer;
define int winningPlayer;
define card topCard;

define Function countScores() {
	define int score;
	score = 0;

	if centre[0,0] == #QS {
		score = score + 13;
	};
	if centre[0,0] == #AH {
		score = score + 5;
	};
	if centre[0,0] == #KH {
		score = score + 4;
	};
	if centre[0,0] == #QH {
		score = score + 3;
	};
	if centre[0,0] == #JH {
		score = score + 2;
	};
	if centre[0,0] == #10H {
		score = score + 1;
	};
	if centre[0,0] == #9H {
		score = score + 13;
	};
	if centre[0,0] == #8H {
		score = score + 13;
	};
	if centre[0,0] == #7H {
		score = score + 13;
	};
	if centre[0,0] == #6H {
		score = score + 13;
	};
	if centre[0,0] == #5H {
		score = score + 13;
	};
	
	move centre[0,0] discard[0,0];
};

// whenever a card is moved anywhere else
on move <.> discard[0] {

	// block movement if it's not the players turn;
	if <#> == <.> {} else {cancel;};

	if <#> == <activePlayer> {
		trick = ##.suit;
		topCard = ##;
		winningPlayer = activePlayer;
	} else {

		// Check that the player does not have a card in the trick suit
		if <#>[0,0:-0].suit =? trick.suit {
			cancel;
		} else {
			if ##.rank >> topCard.rank && ##.suit == trick.suit {
				topCard = ##;
				winningPlayer = <#>.id;
			} else {};		
		};

	};

	move; // execute the movement command

	// this is the last card to be played
	if discard[0].size >> 3 {
		activePlayer = winningPlayer;
		<.> = <activePlayer>;
		countScores();
		countScores();
		countScores();
		countScores();
	} else {
		// It's the next players turn
		<.>++;
	};

};

// block all other card movements
on move ? ? {
	cancel;
};

deal(distribute:"even");
activePlayer = 0;
```