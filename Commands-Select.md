## Get Select 
You can get the currently selected item with
```
/-stat/selidx
```
This will respond with
```
[
  {
    "type":"i",
    "value": 1
  }
]
```

## Set Select
You can set what is selected with

```
/-stat/selidx
[
  {
    "type":"i",
    "value": <select>
  }
]
```

## Params
- `<select>` a number that represents what is selected
```
0-31: Ch 1-32
32-39: Aux in 1-8
40-47: FxRtn 1-8
48-63: Bus master
64-69: Matrix 1-6
70: L/R
71: Mono/Center
```

