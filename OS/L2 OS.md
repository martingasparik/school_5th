**Day**: 01-10-2025

**SUBJECT**: #OS 

**Tags**:
## References
___
## Klasifikácia OS
- História predtým - kukni prezentáciu - [[02_kamene.pdf#page=3|02_kamene, page 3]]

- ### Podľa určenia:
	- Mainframe OS
		- Batch a transakčné spracovania (timesharing)
	- Server OS
		- zabezpečenie prístupu veľa používateľov
	- PC OS
		- určený pre jedného používateľa
	- Multiprocessor OS
	- Embedded OS (realtime)
		- riadenie výpočtových systémov, bez priameho zásahu používateľa
	- Real-time OS
		- rozdiel medzi Embedded a Real-time je doba odozvy - musí byť dodržaná
- ### Podľa štruktúry:
	- Monolitické
		- Jadro je jeden blok s privilegovaným režimom
		- Nízka latencia systému
	- Microkernel
		-  vyššia latencia
		- je stabilný, chyba jednej služby nezhodí celý OS
## Stručný opis HW
[[02_kamene.pdf#page=28|02_kamene, page 28]]
### CPU
- Mozog vyp. systému
- Rozhraním pre OS sú:
	- Množina inštrukcii
	- Registre 
	- Režimy CPU - kernel, user...
- Multithreading & Hyperthreading
### Pamäť
- Druhy Úložiska
	- Registre
	- Cache
	- Hlavná pamäť
	- Disk
- [[02_kamene.pdf#page=38|02_kamene, page 38]]
### I/O Zariadenia
[[02_kamene.pdf#page=45|02_kamene, page 45]]
- klávesnica, myš monitor...
- Device Controller obsahuje registre, ktoré slúžia  na jeho ovládanie
- Device Drivers možno implementovať:
- Pooling
- Interrupt
- DMA (Direct Memory Access)
### Stavebné Kamene OS
- Procesy a Vlákna
- Adresný priestor
- Systémové volania
- Súborové systémy
- Používateľské rozhrania
- Manažment I/O