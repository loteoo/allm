```
echo "give me just a JSON of an array of 10 spherical fruits objects with name, color, diameter and weight" | allm -l | sed '1d;$d' | jq
```

```
ln -s ~/dev/loteoo/allm/allm ~/bin/allm
```
