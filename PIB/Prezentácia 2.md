### **(Slide 2: Cieľ a ciele projektu)**  
Cieľom môjho projektu je analyzovať, ako môže caching pomôcť zmierniť dopad DDoS útokov, ktoré majú za cieľ preťažiť infraštruktúru a spôsobiť výpadok služby. Kľúčovými krokmi je analýza, simulácia útoku bez cache, nasadenie cache a následné porovnanie výsledkov.

### **(Slide 3: Architektúra experimentu)**  
Pre experimenty som vytvoril virtualizované prostredie pomocou VirtualBoxu s OS Ubuntu. V ňom beží webový server Apache s databázou MySQL a CMS WordPress, ktoré budem testovať. Na simuláciu DDoS útoku používam nástroj ApacheBench. Do budúcnosti plánujem nasadiť cache server Varnish a monitorovací nástroj Nagios.

### **(Slide 4: Metodológia - Základná línia)**  
V tejto fáze som sa zameral na vytvorenie takzvanej "základnej línie" – teda na otestovanie výkonu systému **bez prítomnosti cache**. Naštartoval som čistú inštaláciu WordPressu a pomocou ApacheBench som simuloval DDoS útok s rôznymi úrovňami súbežných užívateľov. Sledoval som kľúčové metríky ako počet požiadavok za sekundu alebo čas odozvy.

### **(Slide 5: Predbežné výsledky - Statický vs. dynamický obsah)**  
Pozrime sa teraz na prvé výsledky. Tu som porovnával výkon pri načítaní statického CSS súboru a dynamickej WordPress stránky pri rovnakej záťaži. Ako vidíte, statický obsah bol servírovaný rýchlejšie a s vyššou priepustnosťou. Toto je presne tá oblasť, kde môže caching výrazne pomôcť – znížiť záťáž spôsobenú dynamickým obsahom.

### **(Slide 6: Predbežné výsledky - Škálovanie užívateľov)**  
Ďalej som testoval, ako si systém poradí so vzrastajúcim počtom súbežných užívateľov. Zaujímavé je, že celkový počet obslúžených požiadavok za sekundu ostal pomerne vysoký. Avšak, dôležitejšia metrika, **čas odozvy pre jednu požiadavku, výrazne stúpla** – z 0,93 milisekundy pri 10 užívateľoch na takmer 8,4 milisekundy pri 100 užívateľoch. To jasne ukazuje, že so zvyšujúcou sa záťažou server pomalieje.

### **(Slide 7: Vyhodnotenie základnej línie)**  
Aké sú teda hlavné závery z tohto baseline testovania?

1. Server je pri tejto záťaži stabilný, žiadne požiadavky nezlomili.
    
2. Avšak, latencia rastie lineárne so záťažou. To je presne slabé miesto, ktoré DDoS útok využíva – pri masívnejšom útoku by sa tento čas ešte výrazne predĺžil, až by viesol k výpadku.
    
3. Najdôležitejšie: bez cache každá jediná požiadavka, aj na rovnakú stránku, musí prejsť celým backendom – Apache, PHP a MySQL. To je veľmi neefektívne a náročné. Táto základná línia nám teda jednoznačne dokazuje **potrebu a priestor pre zlepšenie** pomocou caching vrstvy.
    

### **(Slide 8: Plán dokončenia projektu)**  
Čo bude nasledovať ďalej? V nasledujúcich týždňoch:

1. Nasadím a nakonfigurujem cache server Varnish.
    
2. **Zopakujem presne tie isté testy**, ale už s aktivovanou cache, aby výsledky boli priamo porovnateľné.
    
3. Aktivujem monitorovací nástroj Nagios, aby som mohol ukázať, ako cache odľahčuje backend.
    
4. Všetky zistenia vyhodnotím a zapíšem do záverečnej správy.
    

### **(Slide 9: Očakávané výsledky s cache)**  
S čím konkrétne očakávam zlepšenie?

- **Radovo vyšší počet požiadavok za sekundu**, keďže cache bude odpovedať priamo.
    
- **Drastické zníženie času odozvy**.
    
- A hlavne – **výrazne odľahčený backend**. Apache a databáza budú spracovávať len minimum požiadavok, čo priamo zvýši odolnosť systému proti DDoS útoku.
    

### Slide 11
- **Performance is good under baseline load:** The server handles ~10-11k RPS for simple pages without failing.
    
- **Latency increases with concurrency:** The time a user waits for a response grows linearly with the number of concurrent users. This is the vulnerability DDoS attacks exploit.
    
- **No failures recorded:** Under this simulated load, the server remained stable but slower.
    
- **Conclusion:** Without caching, **every request hits the backend** (Apache, PHP, MySQL). A real DDoS would exhaust these resources, leading to timeouts and crashes. This baseline proves the need for a caching layer to absorb traffic.