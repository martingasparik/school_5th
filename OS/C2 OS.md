**Day**: 01-10-2025

**SUBJECT**: #OS 

**Tags**:
## References
___
## C2 OS
chmod - práca s právami
- rwx - read/write/execute
- \+/-  - pridávanie/odoberanie
- u - user; g -group; o -others
- bitovo - 777 - vsetko; 001 - iba execute; 002 - iba write; 004 - iba read
chown <meno súboru> - change owner
whoami - aký užívateľ som
who - zvyšní užívatelia, ktorí sú prihlásení
groups - v akých skupinách som
last - kedy naposledny som bol prihlásený
history - posledné použité príkazy
su - switch user
ps (aux)/top - vypíš procesy
jobs 
- CTRL+C - ukončí
- CTRL+Z - zastaví
fg - foreground - dá nam vybraný job do popredia
bg - background - … to iste len naopak
kill -9 - it kills the job/process
### vim
i -insert
q - quit
wq - save and quit
[Vim Cheat Sheet](https://vim.rtorr.com)
apt install …
| (pipe) - skombinovanie 2 skriptov 
!<číslo> - pustí sa príkaz z daným číslo
find - hľadanie súbory v dir
```
find ../../public -type f -and -name 'kw*'
find ../../public -type f -and -name 'kw'
find ../../public/ -type f -name 'kw*' -size +70c
find ../../public/ -type f -name 'kw*' -or -name '\*.c'
find ../../public/ -type f \(  -name '*.txt' -or -name '*.c' \) -size -20c
```