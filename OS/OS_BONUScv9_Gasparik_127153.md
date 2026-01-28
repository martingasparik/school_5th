**Day**: 29-11-2025

**SUBJECT**: #OS 

**Tags**:
## References
___
## OS_BONUScv9_Gasparik_127153
```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <semaphore.h>
#include <sys/mman.h>
#include <sys/wait.h>
#include "os_base.h"

int main() {
    sem_t *p1_p2 = mmap(NULL, sizeof(sem_t), PROT_READ | PROT_WRITE, MAP_SHARED | MAP_ANONYMOUS, -1, 0);
    sem_t *p2_p3p5 = mmap(NULL, sizeof(sem_t), PROT_READ | PROT_WRITE, MAP_SHARED | MAP_ANONYMOUS, -1, 0);
    sem_t *p3_p4 = mmap(NULL, sizeof(sem_t), PROT_READ | PROT_WRITE, MAP_SHARED | MAP_ANONYMOUS, -1, 0);
    sem_t *p4p5_p6 = mmap(NULL, sizeof(sem_t), PROT_READ | PROT_WRITE, MAP_SHARED | MAP_ANONYMOUS, -1, 0);

    os_base_init(FALSE, FALSE);

    sem_init(p1_p2, 1, 0);
    sem_init(p2_p3p5, 1, 0);
    sem_init(p3_p4, 1, 0);
    sem_init(p4p5_p6, 1, 0);

    if (fork() == 0) { OS_WORK(); sem_post(p1_p2); exit(0); }
    if (fork() == 0) { sem_wait(p1_p2); OS_WORK(); sem_post(p2_p3p5); sem_post(p2_p3p5); exit(0); }
    if (fork() == 0) { sem_wait(p2_p3p5); OS_CS_WORK(); sem_post(p3_p4); exit(0); }
    if (fork() == 0) { sem_wait(p3_p4); OS_CS_WORK(); sem_post(p4p5_p6); exit(0); }
    if (fork() == 0) { sem_wait(p2_p3p5); OS_CS_WORK(); sem_post(p4p5_p6); exit(0); }
    if (fork() == 0) { sem_wait(p4p5_p6); sem_wait(p4p5_p6); OS_WORK(); exit(0); }

    for (int i = 0; i < 6; i++) wait(NULL);

    sem_destroy(p1_p2);
    sem_destroy(p2_p3p5);
    sem_destroy(p3_p4);
    sem_destroy(p4p5_p6);

    os_base_destroy();
    return 0;
}
```

### P1
P1 → P2
### P2
P2 čaká na P1
P2 zaktivuje P3 & P5
### P3
čaká ma P2
po kritickej oblasti zapne P4
### P4
čaká na P3
po kritickej oblasti → P6
### P5
čaká na P2
po kritickej oblasti → P6
### P6
čaká na P4 a P5 
končí