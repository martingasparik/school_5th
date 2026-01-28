**Day**: 16-11-2025

**SUBJECT**: #OS 

**Tags**:
## References
___
## Prerekvizity
```bash
chmod +x B8.sh
```

```bash
#!/bin/bash

if [ $# -lt 5 ]; then
    echo "Použitie: $0 sprava1 sprava2 sprava3 sprava4 sprava5 ..."
    exit 1
fi

signals=(USR1 USR2 HUP INT QUIT)

child() {
    echo "[Dieta] Spustené. PID = $$"
    for sig in "${signals[@]}"; do
        trap "echo '[Dieta] Prijatý signál $sig od rodiča.'; :" $sig
    done
    while true; do sleep 1; done
}

child &
CHILD_PID=$!
echo "[Rodic] Dieťa spustené s PID $CHILD_PID"

i=1
for sig in "${signals[@]}"; do
    echo "[Rodic] Posielam signál $sig dieťaťu."
    kill -$sig $CHILD_PID
    sleep 1
    echo "[Rodic] Správa od používateľa: ${!i}"
    i=$((i+1))
done

echo
echo "[Rodic] Ukončujem dieťa signálom QUIT."
kill -QUIT $CHILD_PID
wait $CHILD_PID 2>/dev/null
echo "[Rodic] Skript dokončený."
```
___
## **Použité signály**
Skript používa tieto signály:
### **1. USR1**
Používateľský signál určený na ľubovoľné spracovanie medzi procesmi.
### **2. USR2**
Druhý používateľský signál, vhodný na podobné účely ako USR1.
### **3. HUP**
Bežne používaný na reload konfigurácie alebo informáciu, že proces stratil terminál.
### **4. INT**
Signál prerušenia (ako keď používateľ stlačí `Ctrl+C`).
### **5. QUIT**
Signál na ukončenie procesu, podobný INT, ale typicky spôsobuje čistejšie ukončenie.
Tieto signály sú spracované pomocou `trap`, takže dieťa sa po prijatí signálu neukončí, ale iba vypíše správu.