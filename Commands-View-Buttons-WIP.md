
```
/-stat/screen/CHAN/page
```
```
[
{
"type" : "s",
"value": <page>
}
]

[
{
"type" : "i",
"value": <page>
}
]
```

Note if you choose a screen and change it in x-edit and then call the same screen it will not change the view in x-edit 

## Params
- `<page>` can be a string or number. When a get command is sent it will return as a number
```
`0` or `HOME`: Home Screen
`1` or `CONFIG`: Config Screen
`2` or `GATE`: Gate Screen
`3` or `DYN`:  Dynamics Screen
`4` or `EQ`: EQ Page
`5` or `MIX`: Sends Screen
`6` or `MAIN`: Main Screen
```
