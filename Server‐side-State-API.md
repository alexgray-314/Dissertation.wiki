The following can be parsed to the state to request and update to the system:
### Movement Requests
```javascript
{

  type: "MOVE",

  player: 1

  source: {
    area: "centre",
    index: {
      deck: 0,
      position: 0
    }
  },

  destination: {
    area: "centre",
    index: {
      deck: 1,
      position: 0
    }
  },

}
```
### Action
```javascript
{

  type: "ACTION",
  
  id: "snap",
  
  player: 0

}
```