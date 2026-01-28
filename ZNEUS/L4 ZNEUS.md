**Day**: 14-10-2025

**SUBJECT**: #ZNEUS 

**Tags**:
## References
[[04 prednaska ZNEUs - na zaciatku bolo svetlo.pdf]]
___
## L4 ZNEUS
Kde NN začali
- 1943
- McCulloch - Pitts neurón
	- Pravdepodobne najstarší umelý neurón
- Architektúra
	- Y dostáva signály zo vstupu
1. neuróny sú zapojené pomocou smerových váhových funkcií
2. cesta excitovaná → ale váha je kladná 
- cesta je inhibovaná → ale váha je záporná
PR: 2x1 + x2 - \x3 = yin toto doputuje do 4

3. Aktivačná funkcia (rozhodnutie neuróny y)
binárna zapnutý 1; vypnutý 2

4. Daný bol pevný threshold - hranica
- kde y rozhodlo
- θ = 0.5 … f(y_m) ≥ θ  zapol; < θ vypnutý

VŠEOBECNÁ ARCHITEKTÚRA
Aktivačná funkcia
f(yin) ≥ θ zapol; inak vypol

AND
θ = 2... a nastavíme váhy na 1
OR
váhy budú 2
___
1962
**Perceptron** 
1962 Rosenblatt
1960 & 1988 - Minsky & Papert - či množina je konvexná alebo nie (spojím 2 body a všetky body na úsečke patria do tejto množiny)
1963 - Specht - NN na detekciu anomálií srdca
- jednovrstvové siete
	- bias (váha)
	- tým, že sme zaviedli bias do siete, aktivačná funkcia sa mohla zjednodušiť...
- lineárna separácia
***Binárna Aktivačná Funkcia***
f(yin) 0/1
***bipolárna aktivačná funkcia***
f(yin) -1/1
Single layer
- vie riešiť len lineárne separačné úlohy

HEBB NET
si - trénovací vstupný vektor
t - trénovacia výstupná hodnota
x - normálny vstup
y - normálny výstup

hebb pri binárnom nastavení aktivačnej funkcie nedokáže rozhodnúť

***Perceptrón***
1962 - Rosenblatt; Minsky & Pappert (1968/69)
vylepsili Hebb

Domáca - Trénovacia množina, ktorá bude obsahovať modré a červené body, aby boli rozdeliteľné a podľa algoritmu ich separuj