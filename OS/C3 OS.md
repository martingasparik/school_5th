**Day**: 08-10-2025

**SUBJECT**: #OS

**Tags**:
## References
[Regex](https://regex101.com)
___
## C3 OS
```
find -type f -name "*2025*.history" -mtime -7
```
\- nájde súbory, ktoré boli za posledných 7 dni updated
- head
- tail
- sort
- exec - aký prikaz ma executnut nad operaciu
```
-exec tail -n 1 {} \;
```

- subshell - $
- grep !!!
	- zaciatok riadku strieška
- alias - farebné
- > - presmerovanie (prepíše)
- ≫ - append
- < - tail 2 < /root/vystup
- ≪ tail ≪ hlavicka - piseme dokument (ukoncujeme nazvom doc)
- <<< - string 
- 0 - stdin
- 1 -stdout
- 2 - stderr