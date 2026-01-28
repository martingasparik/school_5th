**Day**: 05-11-2025

**SUBJECT**: #OS 

**Tags**:
## References
___
## KW7 OS
- **Semafor** – synchronizačný mechanizmus používaný na riadenie prístupu k zdieľaným prostriedkom v systéme viac procesov alebo vlákien.
- **Operácie nad semaforom** – základné operácie sú `wait` (P) a `signal` (V), ktoré znižujú alebo zvyšujú hodnotu semaforu a môžu blokovať alebo odblokovať procesy.
- **Semantika operácií nad semaforom** – definuje, ako presne sa správa `wait` a `signal`, napr. kedy sa proces zablokuje alebo prebudí, a aké sú ich účinky na čítanie a zmenu hodnoty semaforu.
- **Invariant semaforu** – logická podmienka, ktorá musí byť vždy pravdivá pre správne fungovanie semaforu (napr. hodnota semaforu ≥ 0).
- **Všeobecný semafor (counting semaphore)** – semafor, ktorého hodnota môže byť väčšia ako 1 a umožňuje obmedzený počet súbežných prístupov k zdroju.
- **Binárny semafor** – semafor s hodnotami iba 0 alebo 1, často používaný ako zámok (mutex) na zabezpečenie vzájomného vylúčenia.
- **Inicialná hodnota semaforu** – počiatočný počet povolení prístupu k zdroju, určuje, koľko procesov môže vstúpiť do kritickej sekcie bez čakania.
- **Monitor** – vysokoúrovňový synchronizačný prostriedok, ktorý spája dáta a operácie nad nimi a automaticky zabezpečuje vzájomné vylúčenie pri volaní metód.
