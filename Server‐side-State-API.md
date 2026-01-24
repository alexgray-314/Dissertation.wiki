The following can be parsed to the state to request and update to the system:
### Movement Requests
```javascript
{

  request: "MOVE",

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

  request: "ACTION",
  
  id: "snap",
  
  player: 0

}
```