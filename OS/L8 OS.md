**Day**: 12-11-2025

**SUBJECT**: #OS

**Tags**: #stránkovanie
## References
[[08_mem.pdf]]
___
## Návrh Stránkovania
**Demand Paging**- technika kedy sa stránka procesu načíta do hlavnej pamäte, keď ich treba
**Pre-paging**- načítajú sa do pamäte ešte predtým ako sa začnú používať
**Working Set**- množina najpoužívanejších stránok
### Veľkosť stránky
- interná fragmentácia
- množstvo neaktívnej pamäte v hlavnej
- počet záznamov
- rýchlosť vyhľadávania a čítania
- efektivita využitia TLB
### Alokačná politika
**Lokálna** - každý proces má svoj vyhradený priestor pre stránky
**Globálna** - OS udržiava informácie o rámcoch bez rozlišovania jednotlivých procesov. V prípade Page Fault sa vyberá obeť, ktorá je všeobecne najmenej používaná
**Process Thrashing** - je výrazné spomalenie vykonávania procesu z dôvodu častého výpadku stránok.
### Čistenie Pamäte
- Page Fault - začne sa hľadať voľný stránkový rám
- ak nie je voľný rám → obeť
- ak je modifikovaná (obeť) → zapíšeme ju do pamäte
**Paging Daemon** - Ak je pamäte málo, proces vyberá stránky, ktoré sú odstránené. A ak je stránka modifikovaná proces zabezpečí uloženie na disk
### Zdieľanie Stránok
- konštantné dáta sú zapísane na stránkach, ktoré sa nedajú prepisovať
#### Zdieľanie knižníc
- redukujú duplicitu kódu
- Knižnice môžeme linkovať dynamicky, kedy do programu odkladáme referencie jednotlivých funkcií z knižníc. - súbory na toto (.dll, .so)
## Implementácia Stránkovania
OS a stránkovanie ak:
- proces vzniká, vykonáva sa alebo zaniká
- prebieha Page Fault
- prebieha čistenie pamäte
pri vzniku procesu OS
- zistí veľkosť a vytvorí Page Table
- vytvorí priestor v swap pamäti
- uloží poiters  na Page Table a Swap
Po skončení procesu sa musí všetko vyčistiť
### Page Fault
#### 1. Spracovanie
HW odloží PC do stacku
HW odloží stav do vykonania inštrukcie
HW vyvolá TRAP = prerušenie
stustí sa podprogram OS spracujúci prerušenie
#### 2. Spracovanie
cool ass obrázky, ktorým nerozumiem :3  
[[08_mem.pdf#page=19|08_mem, page 19]] & [[08_mem.pdf#page=20|08_mem, page 20]]
#### 3. Ukončenie prerušenia
- podprogram načíta pôvodný proces
- prečíta sa PC
### Záloha inštrukcie
- Page Fault môže vzniknúť 
	- pri čítaní inštrukcie z pamäte
	- pri čítaní operandov
## Algoritmy výmeny stránok
### Optimálny algoritmus
- na predvídaní budúcnosti
- o stránke info kedy bude potrebná
- pri Page Fault obeď vybraná čo bude potrebná najneskôr
### Not Recently Used (NRU)
> použijeme na projekte
- M-bit a R-bit pri výbere obete
- Triedy:
	1. Trieda 0: M=0; R=0
	2. Trieda 1: M=1; R=0
	3. Trieda 2: M=0; R=1
	4. Trieda 3: M=1; R=1
### FIFO
- poradie v akom stránky boli načítané do pamäte
- obeť je najstaršia stránka
- najstaršia ≠ nepoužívaná
### Second Chance
- upravený FIFO
- algoritmus pokračuje 2 najstaršou...
### Clock
- cyklický zoznam
- najstaršia v zozname
- Kontrola R-bitu
- R=0 - obeť; R=1 - stránka sa používa
### Least Recently Used (LRU)
- optimálny alg.
- často použ. budú použ. aj naďalej
- Najmenej používané sú obete
- zoznam sa aktualizuje
- usporadúvanie je neefektívne
### Not Frequently Used (NRU)
- NFU je aproximácia LRU bez usporiadania zoznamu stránok