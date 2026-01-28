**Day**: 11-10-2025

**SUBJECT**: #OS

**Tags**:
## References
___
## OS_BONUScv3_Gasparik_127153

**Zadanie**: ako z echo $PATH odstrániť to co je za bin

```bash
PATH="${PATH%%:/usr/bin:*}:/usr/bin"
```