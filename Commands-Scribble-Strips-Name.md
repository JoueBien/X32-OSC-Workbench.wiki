## Get Scribble Name
We can get the channel name value with
```
/<type>/<id>/config/name
```
This will respond with
```
[
  {
    "type":"s",
    "value":"Kick drum 01"
  }
]
```

## Set Scribble Name
```
/<type>/<id>/config/name
[
  {
    "type":"s",
    "value":"Kick drum 01"
  }
]
```
Channel names must be 12 characters or shorter.

## Params
- `<type>` The location of the scribble strip 
```
/ch/<id>/config/name
/auxin/<id>/config/name
/fxrtn/<id>/config/name 
/bus/<id>/config/name 
/mtx/<id>/config/name 
/main/st/config/name 
/main/m/config/name
```
- `<id>` the index of the channel/bus/fx/aux/stereo/mono
```
01-32: /ch/<id>/config/name
01-08: /auxin/<id>/config/name
01-08: /fxrtn/<id>/config/name 
01-16: /bus/<id>/config/name 
01-06: /mtx/<id>/config/name 
st: /main/st/config/name 
m: /main/m/config/name
```



