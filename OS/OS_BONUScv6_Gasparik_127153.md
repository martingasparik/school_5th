**Day**: 03-11-2025

**SUBJECT**: #OS 

**Tags**:
## References
[[C6 OS]]
___
### Prerequisites
Tieto príkazy treba spúšťať v adresári, kde je umiestnený `access.log`
Treba spustiť:
```bash
sudo apt install dnsutils
```
### 1. Výpis adries (at the end of the day redundant)
```bash
cat access.log | awk '{print $1}' | sort | uniq -c | sort -nr | head -10 | awk '{print $2}'
```

### 2.  Uloženie adries do premennej
```bash
IP_LIST=$(cat access.log | awk '{print $1}' | sort | uniq -c | sort -nr | head -10 | awk '{print $2
}')
```

### 3. Finálny výpis
```bash
for ip in $IP_LIST; do
    echo "IP: $ip"
    nslookup "$ip" | awk '/name = / {print $4}'
    echo "---"
done
```

