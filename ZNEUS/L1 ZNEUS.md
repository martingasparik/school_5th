**Day**: 23-09-2025

**SUBJECT**: #ZNEUS 

**Tags**: #funkcia #limita #derivacia
## References
[[seminar-week_1.pdf]]
[[01 prednaska ZNEUS.pdf]]
___
## L1 ZNEUS
### Funkcia viacerých premenných
opak.: y = f(x)
Jedna premenná
x - nezávisle premenná
y - závisle premenná

z = f(x,y); z - závisle premenná; x,y - nezávisle premenná
- priradím ku z-ku dvojicu x,y

y = f(x1,x2,x3...xn); existuje *jediné* y, ktoré priraďujem

z = y^2 - xy - sin(x) ← funkcia

(x^2)/4 + (y^2)/4 + (z^2)/4 = 1 ← NIE je to funkcia (GUĽA)

Opak. z MA:
1. Definičný obor
2. Spojitosť, 
	- (limita - aproximácia funkcie v bode)
	- problém s viac-rozmerom (v 3D sa ku bodu môžem blížiť z nekonečne veľa smerov :D )
#### Derivácia
derivácia je smernica dotyčnica - **SMER** (opačný smer je -derivácia)
pre viac-rozmer neexistuje derivácia ->
- parciálna derivácia 
- derivácia v smere
	- vyberieme rovinu a *rozrežeme ju v smere*
#### Gradient (grad)
je zovšeobecnenie sklonu (strmosti) funkcie pre viacero premenných
vektor derivácie
#### Hľadanie Extrémov
1. minimum
2. maximum
- hľadanie extrémov pomocou 1. a 2. derivácie
- inflexný bod

**2D**
všetky parcie porovnám s nulou → kandidáti na extrém
- 4 kombinácie 2. derivácií
- poskladáme z toho maticu 2. derivácií a vypočítame determinant (Jacobiho matica - matica druhých derivácií)