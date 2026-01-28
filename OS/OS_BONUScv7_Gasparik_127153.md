**Day**: 11-11-2025

**SUBJECT**: #OS 

**Tags**:
## References
___
### Prerequisites
-
### 1. Transformácia, ktorá Anonymizuje na platné adresy
```bash
awk '{
    split($1, octets, ".")
    for (i=1; i<=4; i++) {
        octets[i] = (octets[i] * 17 + 23) % 256
    }
    $1 = octets[1] "." octets[2] "." octets[3] "." octets[4]
    print
}' access.log > anon.log
```

### Jednoduchý has
```
(oktet*17 + 23) % 256
```
(oktet * 17 + 23) % 256 - je jednoduchá hashovacia transformácia;
17 a 256 sú nesúditeľné zabraňuje sa tomu že adresa sa náhodou anonymizuje na rovnakú adresu; a 23 je offset aby sa zabránilo medzi vzťahom vstupu a výstupu napr. 0 → 0 
### Výsledok
```bash
awk '{print $1}' anon.log | sort | uniq -c | sort -nr | head
```

```
    482 121.160.240.14
    364 37.16.5.156
    357 185.212.145.205
    273 18.136.176.2
    113 105.39.90.244
    102 248.188.229.78
     99 155.11.247.8
     84 187.242.154.48
     83 231.186.118.223
     82 61.37.252.150
```