## Variable Access

```
{{= it.stats.strength }}
```

## Loop

```
{{~ it.abilities : a }}
   I have ability {{= a.name}} that does {{= a.description}}.
{{~}}
```

## Condition

```
{{? it.is_evil }}
   Oh no... he is evil...
{{?? it.is_neutral}}
   Oh. He is neutral!
{{??}}
   He must be good...
{{?}}
```

## Function

#### Defining:
```
{{##def.fntest = function(a, b, c) {
   // This is Javascript now
   return a + " " + b + " " + c;
}
#}}
```

#### Using:
```
{{#def.fntest("hello", it.name, 42)}}
```
