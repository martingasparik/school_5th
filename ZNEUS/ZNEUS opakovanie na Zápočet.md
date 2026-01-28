I. Základy umelej inteligencie (AI) a strojového učenia (ML)

• **Umelá inteligencia (AI)** je schopnosť stroja napodobniť inteligentné ľudské správanie. Definuje sa ako simulácia ľudskej inteligencie v strojoch, ktoré sú naprogramované tak, aby mysleli ako ľudia a napodobňovali ich činy.

• AI zahŕňa vývoj počítačových systémov schopných vykonávať úlohy, ktoré normálne vyžadujú ľudskú inteligenciu, ako je vizuálne vnímanie, rozpoznávanie reči, rozhodovanie a preklad medzi jazykmi.

• **Strojové učenie (ML)** je podoblasťou AI. Hlavným cieľom ML je učiť sa z dát a zovšeobecňovať (generalizovať) na neviditeľné dáta.

• Medzi techniky riešenia problémov v AI patria okrem iného vyhľadávanie, matematická optimalizácia a Umelé neurónové siete (ANN).

II. Paradigmy a základné úlohy ML

V ML existujú tri hlavné paradigmy:

1. **Učenie s učiteľom (Supervised Learning)**

2. **Učenie bez učiteľa (Unsupervised Learning)**

3. **Reinforcement Learning**

Základné úlohy ML sú:

|   |   |   |
|---|---|---|
|Úloha|Cieľ|Príklad|
|**Klasifikácia**|Predpovedá diskrétne štítky (napr. Pravda/Nepravda) a priraďuje vstupné dáta do 2 alebo viacerých tried.|Rozlíšenie **Spam / Nie spam**.|
|**Regresia**|Predpovedá spojitú numerickú hodnotu a odhaduje výstup na základe vstupných dát.|Predpovedanie spotreby paliva alebo účtu za elektrinu.|

Medzi algoritmy používané pre klasifikáciu a regresiu patria okrem iného Logistická regresia, Rozhodovacie stromy, Random Forest a Neurónové siete.

III. Hlboké učenie a reprezentácia dát

• **Reprezentačné učenie (Representation Learning)** je proces transformácie vstupných príznakov (input features) na reprezentáciu, ktorá je lepšie prispôsobená danej úlohe.

• **Feature Engineering** je manuálny proces vytvárania, transformovania alebo výberu príznakov zo surových dát, aby sa zlepšil výkon klasifikátora. Toto je často časovo najnáročnejšia časť.

• S Umelými neurónovými sieťami (ANN) sieť **sama nájde takéto reprezentácie**.

• **Hlboké učenie (Deep Learning)** využíva neurónové siete, kde každá vrstva vytvára iný typ reprezentácie, pričom hlbšie vrstvy extrahujú **abstraktnejšie príznaky** (features).

IV. Komponenty a tréning neurónových sietí

• **Umelý neurón** je inšpirovaný biologickým neurónom.

• **Perceptrón** je základná forma, pričom Kontinuálny perceptrón používa **Sigmoidnú aktivačnú funkciu**, ktorej výstup je interpretovaný ako pravdepodobnosť. Pôvodný diskrétny perceptrón bol obmedzený len na lineárne separovateľné problémy.

• **Viacvrstvový Perceptrón (MLP)** je sekvencia viacerých vrstiev – niekoľko skrytých vrstiev a finálna výstupná vrstva. Na učenie komplexných vzorov sú potrebné **nelineárne aktivačné funkcie** medzi po sebe idúcimi vrstvami.

• Príklady aktivačných funkcií sú **Sigmoid, TanH** (lepšia propagácia gradientu ako Sigmoid) a **ReLu/Leaky ReLu**.

• **Tréning MLP** prebieha pomocou **Spätnej propagácie chýb (Back-Propagation of Errors)**.

• **Gradient Descent** je metóda na nájdenie minima nákladovej funkcie. Gradient ukazuje smer najväčšej pozitívnej zmeny.

• **Learning Rate (**α**)** určuje veľkosť kroku (step size) pri klesaní gradientu.

• **Stratová funkcia (Loss Function)** kvantifikuje chybu pre akékoľvek vstupné dáta a meria, ako sa výstup siete líši od požadovaného výstupu.

  - Príklady strát: **L1 Loss** (Absolute Error, vhodná pre zašumené dáta) a **L2 Loss** (Square Error, zabezpečuje väčší gradient ďalej od minima). Pre binárnu klasifikáciu sa používa napr. **binárna cross-entropy loss**.

• **Stochastický gradient descent** sa používa pri veľkých súboroch dát, kde sa gradient odhaduje na malej náhodnej časti tréningového súboru (mini-batch).

V. Triedy architektúr neurónových sietí

Hlavné triedy architektúr sú:

1. **Feedforward Neural Networks (FNNs):** Najjednoduchší typ, kde dáta prúdia len jedným smerom (vstup -> výstup). Používajú sa na základnú klasifikáciu a regresiu (napr. MLP).

2. **Convolutional Neural Networks (CNNs):**

    ◦ Navrhnuté primárne pre spracovanie obrázkov.

    ◦ Používajú **konvolučné vrstvy** na extrakciu príznakov (farby, hrany, textúry).

    ◦ **Pooling vrstvy** (napr. MAX-pooling) redukujú priestorové dimenzie a podporujú translačnú invarianciu.

    ◦ Použitie: Klasifikácia obrázkov, detekcia objektov, rozpoznávanie tváre.

3. **Recurrent Neural Networks (RNNs):**

    ◦ Pracujú so **sekvenčnými dátami**.

    ◦ Udržiavajú "pamäť" predchádzajúcich vstupov prostredníctvom slučiek.

    ◦ Varianty ako **LSTM a GRU** riešia problémy miznúceho gradientu.

    ◦ Použitie: Predikcia časových radov, spracovanie prirodzeného jazyka (napr. generovanie textu).

4. **Transformer Architektúry:**

    ◦ Využívajú **mechanizmy pozornosti (attention)** na váženie dôležitosti rôznych častí vstupu.

    ◦ Vynikajú v paralelnom spracovaní sekvencií a zvládajú dlhodobé závislosti.

    ◦ Príklady: **BERT, GPT**.

    ◦ Použitie: NLP (strojový preklad) a Vision tasks (ViT).

5. **Generative Adversarial Networks (GANs):**

    ◦ Skladajú sa z dvoch sietí – **Generátora a Diskriminátora** – trénovaných kontradiktórne na generovanie realistických dát.

    ◦ Použitie: Generovanie obrázkov, augmentácia dát.

6. **Autoencoders:**

    ◦ Skladajú sa z **Encodera** (komprimuje vstup do latentnej reprezentácie) a **Decodera** (rekonštruuje vstup).

    ◦ Použitie: Redukcia dimenzionality, odšumenie, detekcia anomálií.

7. **Graph Neural Networks (GNNs):**

    ◦ Spracovávajú dáta štruktúrované ako **grafy** (vzťahy medzi uzlami a hranami).

    ◦ Použitie: Analýza sociálnych sietí, odporúčacie systémy.

--------------------------------------------------------------------------------

**Zhrnutie metaforou:** Ak je umelá inteligencia rozsiahly cieľový svet inteligentných strojov, potom je strojové učenie navigátor, ktorý sa učí pravidlá tohto sveta pomocou mapových dát. Neurónové siete sú zase stavebnými kameňmi tohto navigátora – namiesto pevnej cesty (programu) sú flexibilnou sieťou, ktorá sama tvaruje cestu (reprezentáciu), aby dosiahla cieľ (predikciu) čo najefektívnejšie.