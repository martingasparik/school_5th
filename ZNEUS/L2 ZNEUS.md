**Day**: 30-09-2025

**SUBJECT**: #ZNEUS 

**Tags**: #iteracneMetody 
## References
[[02 prednaska - hladame minimum.pdf]]
___
## Hľadanie min/max iteračnými metódami
- Metódy:
	1. **Metódy typu 0** - nepotrebujú derivácie
		- relaxačné, komparatívne - *Golden Search, Fibonacci Search*
	2. **Metódy typu 1** - využívajú 1. deriváciu
		- gradientné metódy - *Deepest Descent Gradient, Downhill*
	3. **Metódy typu 2** - používajú 2. deriváciu alebo sú veľmi rýchle
		- *Newton, Nelder-Mead, Powel, Fletcher, Reeves*
> Scientific Computing - Subject

#### Newtonova metóda na hľadanie koreňa rovnice
x → koreň
štart. bod x0

Do \[xi+1=xi - (f(xi)/f'(xi))]
opakuj, dovtedy dokedy, ťa podmienka nezastaví |xi-1 - xi| < ε 

#### Gradientné metódy
hľadanie minima pozrie sa akým smerom je "hore" a akým je "dole" - pôjde dole a keď "prekročí" minimu tak zmenší krok o polovicu a zmení smer

1. Zvoľ štartovací bod
2. zisti smer, kedy je maximálny
3. urob krok
#### Nelder-Mead 
- princíp ako hľadať viacrozmer, bez toho aby sme potrebovali gradient
