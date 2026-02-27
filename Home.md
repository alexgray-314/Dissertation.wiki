# Layout
| Terminology| |
| - | - |
| Area | An array of stacks |
| Stack | An array of cards |

Individual cards are referenced by their *area id*, *stack index* and *position index*, with 0 being the top position on a stack. For example:
| Area | Stack | Card Position | Code |
| - | - | - | - |
| centre | 2 | top card (0) | `centre[2,0]`

Every player has a pre-defined area that refers to the cards in front of them. Stack `0` in these __"player area"__ is reserved for their hand. I.e. `<5>[0,0]` is the top card in player 5's hand

### Visual Representation
<img width="805" height="447" alt="image" src="https://github.com/user-attachments/assets/488f9555-d67a-4231-96fb-f89271ebc06a" />

- `x[0,0]` == `#4S`
- `x[1,0]` == `#8C`
- `x[1,1]` == The card sitting below the 8♣ on the stack
- `<0>[0,0]` == `#3C`
- `<0>[0,1]` == `#3H`
