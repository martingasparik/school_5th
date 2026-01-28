**Day**: 06-01-2026

**SUBJECT**:

**Tags**:
## References
___
### 1. co je working set a ako funguje wsc?
**Working Set (WS)** = množina stránok, ktoré proces **nedávno a často používa**. Slúži na efektívnu správu pamäte a **prevenciu thrashingu**. Je **dynamický** a jeho veľkosť závisí od politiky OS, dostupnej pamäte a procesu.

**Working Set Clock (WSC)** = praktická a efektívna implementácia WS, ktorá kombinuje **Working Set + Clock algoritmus**.

**Princíp WSC (stručne):**
- Stránky sú v **cyklickom zozname**.
- Pri **page fault** sa kontroluje **R-bit**.
- **R = 1** → stránka bola použitá, aktualizuje sa čas použitia, R sa vynuluje.
- **R = 0** → vypočíta sa vek
    - **vek > τ** → stránka nie je vo WS, vyberie sa ako obeť.
    - **vek ≤ τ** → stránka ostáva, hľadá sa ďalej.
___

### 2. opiste princip strankovania. pojmy stranky, strankovy ram, page table a virtualna a fyzicka adresa. ako vyuziva strankovanie koncept virtualizacie pamate. preco sa bloky pamate delia podla na velkosti mocnin 2

**Stránkovanie (paging)** = spôsob správy pamäte, ktorý delí **virtuálny adresný priestor procesu** aj **fyzickú pamäť** na **rovnako veľké bloky**. Proces môže byť v RAM uložený **nesúvisle**, čím sa lepšie využíva pamäť.
**Základné pojmy (stručne):**

- **Stránka** – logický blok pamäte procesu.
- **Stránkový rám** – fyzický blok v RAM rovnakej veľkosti ako stránka.
- **Tabuľka stránok** – mapuje virtuálne stránky procesu na fyzické rámce.
- **Virtuálna adresa** – číslo stránky + offset.
- **Fyzická adresa** – číslo rámca + offset (vypočíta MMU).
    

**Virtualizácia pamäte – výhody:**
- **Demand Paging** – v RAM sú len potrebné stránky → programy môžu byť väčšie než RAM.
- **Izolácia a bezpečnosť** – každý proces má vlastnú tabuľku stránok.
- **Riadenie prístupu** – práva r/w/x uložené v tabuľke stránok.

**Prečo veľkosti ako mocniny 2:**
- Jednoduchý preklad adries (rozdelenie bitov na stránku a offset).
- Rýchlejší hardvér (bitové operácie namiesto delenia).
- Pamäťové čipy sú takto konštruované.
___
### 3.  co je fragmentacia a kedy vznika. ci je externe fragmentovanie alebo aj interne fragmentovanie pri strankovani a aj pri segmente a preco.
**Fragmentácia** = problém **nevyužitej pamäte** vznikajúci pri prideľovaní a uvoľňovaní pamäte.

**Typy fragmentácie:**
- **Interná** – nevyužitá pamäť **vo vnútri prideleného bloku** (fixná veľkosť, napr. stránky)
- **Externá** – voľná pamäť je **roztrúsená do nesúvislých blokov**, hoci jej je dosť.
**Fragmentácia vs. mechanizmus:**
- **Stránkovanie** → **interná ÁNO**, **externá NIE**  
    (fixné stránky, posledná býva nevyužitá; stránky môžu byť uložené nesúvisle)
- **Segmentovanie** → **interná NIE**, **externá ÁNO**  
    (segmenty majú presnú veľkosť, ale musia byť súvislé → vznikajú diery)
    
**Riešenia:**
- **Kompakcia** – presúvanie segmentov, výkonnostne náročné.
- **Stránkované segmenty** – kombinácia segmentovania a stránkovania (bežné v praxi).
___

### 5. co je relokacia. princip statickej a princip dynamickej vysvetlit. ktora cast vypoctoveho systemu robi staticku a ktora dynamicku. je rozdiel pri relokacii bloku pevnej velkosti vs flexibilnej velkosti a preco.
**Relokácia** = úprava pamäťových adries programu, aby mohol bežať **z ľubovoľného miesta v RAM**, nie od adresy 0.

**Statická relokácia:**
- Adresy sa upravia **pri načítaní programu** do pamäte.
- Vykonáva ju **OS (loader)**.
- Pomalšie načítanie, **program sa nedá presúvať** bez opätovnej relokácie.
    
**Dynamická relokácia:**
- Adresy sa prekladajú **za behu** pomocou **MMU a bázového registra**.
- Veľmi rýchla, **umožňuje presúvať proces počas behu**.

**Bloky pamäte:**
- **Pevná veľkosť** → jednoduché, ale **interná fragmentácia** a obmedzenie veľkosti programu.
- **Flexibilná veľkosť** → nutná **dynamická relokácia**, umožňuje rast procesu, ale vzniká **externá fragmentácia**.
___
### 6. co je proces. co je scheduler. co je preemptivne a nepreemptivne planovanie.
**Proces** = vykonávaný program s pridelenými prostriedkami. Je **dynamický** a má:

- vlastný **adresný priestor**,
- **stav** (registre, PC, zásobník),
- pridelené **prostriedky** (súbory, I/O),
- **izoláciu** zabezpečenú OS.
    
**Scheduler (plánovač)** = časť OS, ktorá **vyberá proces z Ready stavu**, ktorý bude bežať na CPU, s cieľom férovosti, priepustnosti a rýchlej odozvy.

**Typy plánovania:**
- **Preemptívne** – OS môže **kedykoľvek prerušiť proces** (napr. **Round-robin**); vhodné pre interaktívne systémy.
- **Nepreemptívne** – proces beží, kým **neskončí alebo sa nezablokuje** (napr. **FCFS**); typické pre dávkové systémy.

### 7. Opíšte fungovanie stránkovania a segmentovania. Akým spôsobom tieto techniky využívajú koncept virtuálneho adresného priestoru? Porovnajte stránkovanie a segmentovanie.
**Stránkovanie a segmentovanie** sú techniky správy pamäte využívajúce **virtualizáciu** na efektívne využitie RAM a zvýšenie bezpečnosti.

**Segmentovanie:**
- Pamäť sa delí na **logické segmenty** (kód, dáta, zásobník).
- Každý segment má **bázu a limit** + vlastné **prístupové práva**.
- Fyzická adresa = báza + offset.
- Výhoda: logická štruktúra a ochrana.
- Nevýhoda: **externá fragmentácia**.
    

**Stránkovanie:**
- Pamäť sa delí na **fixné stránky** a rámce.
- Preklad adries robí **MMU pomocou tabuľky stránok**.
- Stránky nemusia byť súvislé, používa sa **demand paging**.
- Stavové bity (P, R, M) pomáhajú OS pri výmene stránok.
- Nevýhoda: **interná fragmentácia**.
    

**Virtuálny adresný priestor:**
- Proces vidí pamäť ako **súvislú od adresy 0**.
- Program môže byť **väčší než RAM** (swap, page fault).
- **Izolácia procesov** zvyšuje stabilitu systému.
    
**Porovnanie (stručne):**
- **Stránkovanie** – fixné bloky, interná fragmentácia, transparentné.
- **Segmentovanie** – variabilné bloky, externá fragmentácia, logické delenie.
___
