# Análisis de procesos y consumo de CPU en Linux

> Guía de ingeniería, de los fundamentos del scheduler hasta el troubleshooting en producción, con `uptime`, `top`, `ps`, `mpstat`, `pidstat` y herramientas avanzadas. Cubre **RHEL y derivados** (Rocky, AlmaLinux, CentOS Stream, Oracle Linux, Fedora) y **Debian y derivados** (Ubuntu, Mint, Kali).

Parte de **linux-engineering-notes**, por Gerardo Arévalo Carranza.

---

## Índice

- [1. Cómo usar este documento](#1-cómo-usar-este-documento)
- [2. Teoría](#2-teoría)
- [3. Metodología de troubleshooting](#3-metodología-de-troubleshooting)
- [4. Preparación del entorno por distribución](#4-preparación-del-entorno-por-distribución)
- [5. Reconocimiento del hardware](#5-reconocimiento-del-hardware)
- [6. uptime y load average](#6-uptime-y-load-average)
- [7. top](#7-top)
- [8. ps](#8-ps)
- [9. mpstat](#9-mpstat)
- [10. pidstat](#10-pidstat)
- [11. Herramientas complementarias](#11-herramientas-complementarias)
- [12. /proc y /sys: la fuente de los datos](#12-proc-y-sys-la-fuente-de-los-datos)
- [13. PSI: Pressure Stall Information](#13-psi-pressure-stall-information)
- [14. cgroups, systemd y contenedores](#14-cgroups-systemd-y-contenedores)
- [15. Interrupciones y softirqs](#15-interrupciones-y-softirqs)
- [16. Frecuencia y thermal throttling](#16-frecuencia-y-thermal-throttling)
- [17. Profiling y tracing](#17-profiling-y-tracing)
- [18. Análisis histórico con sar](#18-análisis-histórico-con-sar)
- [19. Árbol de decisión](#19-árbol-de-decisión)
- [20. Playbooks por escenario](#20-playbooks-por-escenario)
- [21. Análisis desde la óptica de seguridad](#21-análisis-desde-la-óptica-de-seguridad)
- [22. Mitigación y remediación](#22-mitigación-y-remediación)
- [23. Script de triage](#23-script-de-triage)
- [24. Laboratorios](#24-laboratorios)
- [25. Plantilla de RCA](#25-plantilla-de-rca)
- [26. Errores comunes](#26-errores-comunes)
- [27. Diferencias RHEL vs Debian](#27-diferencias-rhel-vs-debian)
- [28. Cheatsheet](#28-cheatsheet)
- [29. Preguntas de entrevista](#29-preguntas-de-entrevista)
- [30. Glosario](#30-glosario)
- [31. Referencias](#31-referencias)

---

## 1. Cómo usar este documento

| Si necesitas... | Ve a |
|---|---|
| Resolver un incidente **ahora** | [Árbol de decisión](#19-árbol-de-decisión) y [Script de triage](#23-script-de-triage) |
| Recordar un comando | [Cheatsheet](#28-cheatsheet) |
| Entender por qué pasa algo | [Teoría](#2-teoría) |
| Practicar | [Laboratorios](#24-laboratorios) |
| Investigar algo que pasó anoche | [Análisis histórico con sar](#18-análisis-histórico-con-sar) |
| Preparar una entrevista | [Preguntas de entrevista](#29-preguntas-de-entrevista) |

---

## 2. Teoría

### 2.1 Programa, proceso y thread

- **Programa:** un ejecutable en disco. Es pasivo.
- **Proceso:** una instancia en ejecución, con su espacio de direcciones, file descriptors, credenciales y PID.
- **Thread:** una línea de ejecución dentro de un proceso. Comparte memoria con sus hermanos.
- **Task:** la unidad que ve el scheduler (`task_struct`). En Linux, cada thread es una task.

En userspace, el "PID" de un proceso es el **TGID** (Thread Group ID). Cada thread tiene además su propio **TID**.

### 2.2 Ciclo de vida

```mermaid
stateDiagram-v2
    [*] --> R: fork() / clone()
    R --> S: espera un evento
    S --> R: ocurre el evento o llega una señal
    R --> D: espera no interrumpible
    D --> R: termina la espera
    R --> T: SIGSTOP
    T --> R: SIGCONT
    R --> Z: exit()
    Z --> [*]: el padre ejecuta wait()
```

`fork()` crea el proceso, `execve()` reemplaza su imagen por otro programa, `exit()` lo termina y `wait()` permite al padre recoger el exit status.

### 2.3 Estados

| Estado | Nombre | Descripción | ¿Usa CPU? | ¿Suma al load? |
|---|---|---|---|---|
| `R` | Running / Runnable | Ejecutándose o en la run queue | Sí o lo quiere | Sí |
| `S` | Interruptible sleep | Espera un evento, atiende señales | No | No |
| `D` | Uninterruptible sleep | Espera sin atender señales normales, típicamente I/O | No | **Sí** |
| `I` | Idle | Kernel thread inactivo | No | No |
| `T` | Stopped | Detenido por job control o `SIGSTOP` | No | No |
| `t` | Tracing stop | Detenido por un debugger o tracer | No | No |
| `Z` | Zombie | Terminó, su padre no ha hecho `wait()` | No | No |
| `X` | Dead | Estado final, casi nunca visible | No | No |

Flags adicionales en la columna `STAT` de `ps`:

| Flag | Significado |
|---|---|
| `<` | Alta prioridad |
| `N` | Baja prioridad |
| `L` | Tiene páginas bloqueadas en memoria |
| `s` | Session leader |
| `l` | Multithreaded |
| `+` | Grupo de procesos en foreground |

### 2.4 El scheduler

El scheduler decide qué task corre, en qué CPU y por cuánto tiempo.

- Hasta el kernel 6.5, el scheduler para tareas normales fue **CFS** (Completely Fair Scheduler).
- Desde el kernel 6.6 se usa **EEVDF** (Earliest Eligible Virtual Deadline First).
- RHEL mantiene kernels con backports: valida el comportamiento contra la documentación de tu versión y no solo contra el número de kernel.

**Políticas de scheduling**

| Política | Uso | Prioridad |
|---|---|---|
| `SCHED_OTHER` | Default | nice de -20 a 19 |
| `SCHED_BATCH` | Cargas batch no interactivas | nice |
| `SCHED_IDLE` | Solo cuando sobra CPU | La más baja |
| `SCHED_FIFO` | Real time, sin time slice | 1 a 99 |
| `SCHED_RR` | Real time, round robin | 1 a 99 |
| `SCHED_DEADLINE` | Real time por deadline | runtime, deadline, period |

```bash
chrt -p <PID>     # política y prioridad de un proceso
chrt -m           # rangos soportados
```

### 2.5 Nice y prioridad

El valor **nice** va de `-20` (más peso) a `19` (menos peso). No es un límite de consumo: un proceso con nice 19 puede usar 100% de un CPU si nadie más lo quiere. Para poner un techo se usan cgroups.

### 2.6 Context switches

| Tipo | Causa | Si está alto, sospecha de |
|---|---|---|
| Voluntario | La task se bloquea por algo que no está disponible | I/O, locks, sleeps cortos |
| Involuntario | El scheduler la desaloja | Competencia por CPU |

### 2.7 Contabilidad del tiempo de CPU

| `top` | `mpstat` | Significado |
|---|---|---|
| `us` | `%usr` | Código de user space |
| `ni` | `%nice` | User space con nice positivo |
| `sy` | `%sys` | Código de kernel |
| `id` | `%idle` | CPU libre |
| `wa` | `%iowait` | CPU libre mientras había I/O de disco pendiente |
| `hi` | `%irq` | Hardware interrupts |
| `si` | `%soft` | Software interrupts |
| `st` | `%steal` | Tiempo que el hypervisor dio a otros |
| - | `%guest` | Tiempo ejecutando un CPU virtual |
| - | `%gnice` | Guest con nice |

> **Sobre `iowait`:** la documentación del kernel advierte que no es confiable. Puede disminuir en ciertas condiciones y, si otra task ocupa el CPU mientras hay I/O pendiente, la espera queda oculta. Un `wa` bajo **no descarta** un problema de I/O.

### 2.8 Utilización, saturación y errores

El método **USE** de Brendan Gregg aplicado a CPU:

| Dimensión | Pregunta | Dónde verla |
|---|---|---|
| **U**tilization | ¿Qué tan ocupado está? | `mpstat -P ALL`, `top` |
| **S**aturation | ¿Cuánto trabajo espera? | `vmstat` columna `r`, PSI, `pidstat` columna `%wait` |
| **E**rrors | ¿Hay fallas? | `dmesg`, `journalctl -k`, contadores térmicos, MCE |

Un CPU al 90% sin cola puede estar perfectamente sano. Un CPU al 90% con 40 tasks esperando es un incidente.

### 2.9 Cores, threads y porcentajes

- `nproc` devuelve los CPUs lógicos disponibles para el proceso actual.
- Con SMT / Hyper-Threading, dos CPUs lógicos comparten un core físico.
- En `top` y `pidstat`, por defecto **100% = un CPU lógico completo**. Un proceso multithread puede marcar 400%.
- En el header de `top` y en la fila `all` de `mpstat`, **100% = toda la capacidad**.

---

## 3. Metodología de troubleshooting

```mermaid
flowchart TD
    A[1. Definir el síntoma] --> B[2. Delimitar: cuándo, a quién, qué cambió]
    B --> C[3. Recolectar evidencia]
    C --> D[4. Formular hipótesis]
    D --> E[5. Probar la hipótesis]
    E -->|Descartada| D
    E -->|Confirmada| F[6. Mitigar]
    F --> G[7. Corregir la causa raíz]
    G --> H[8. Verificar contra baseline]
    H -->|Persiste| C
    H -->|Resuelto| I[9. Documentar y prevenir]
```

| Fase | Entregable | Ejemplo |
|---|---|---|
| Definir | Síntoma medible | p95 de la API pasó de 200 ms a 4 s |
| Delimitar | Ventana y alcance | Desde las 14:10, solo en 2 de 6 nodos |
| Recolectar | Evidencia con timestamp | Output del script de triage |
| Hipótesis | Explicación falsable | Un thread de Java en loop tras el deploy |
| Probar | Confirmación | `pidstat -t` + thread dump |
| Mitigar | Servicio restaurado | Rollback |
| Corregir | Fix permanente | Patch de la condición del loop |
| Verificar | Métricas comparadas | p95 de vuelta en 210 ms |
| Documentar | RCA y prevención | Alerta nueva y runbook |

### Principios

1. **Captura antes de reiniciar.** Un reboot destruye la evidencia.
2. **Cambia una variable a la vez.**
3. **Nunca diagnostiques con una sola muestra.**
4. **Compara contra un baseline.** "70% de CPU" no dice nada si ese servidor siempre está en 70%.
5. **Correlaciona con cambios.** Deploys, parches, cron, timers, tráfico.
6. **Separa mitigación de solución.** `renice` no es un RCA.

---

## 4. Preparación del entorno por distribución

### 4.1 Paquetes

| Herramienta | RHEL / Rocky / Alma / Fedora | Debian | Ubuntu |
|---|---|---|---|
| `ps`, `top`, `uptime`, `vmstat` | `procps-ng` | `procps` | `procps` |
| `mpstat`, `pidstat`, `sar`, `iostat` | `sysstat` | `sysstat` | `sysstat` |
| `perf` | `perf` | `linux-perf` | `linux-tools-$(uname -r)` |
| `strace` | `strace` | `strace` | `strace` |
| `execsnoop` y BCC | `bcc-tools` | `bpfcc-tools` | `bpfcc-tools` |
| `bpftrace` | `bpftrace` | `bpftrace` | `bpftrace` |
| `turbostat` | `kernel-tools` | `linux-cpupower` | `linux-tools-$(uname -r)` |
| `sensors` | `lm_sensors` | `lm-sensors` | `lm-sensors` |
| `stress-ng` | `stress-ng` | `stress-ng` | `stress-ng` |
| `htop` | `htop` (EPEL en varias versiones) | `htop` | `htop` |

### 4.2 Instalación en RHEL y derivados

```bash
sudo dnf install -y procps-ng sysstat perf strace bcc-tools bpftrace \
                    kernel-tools lm_sensors psmisc
sudo systemctl enable --now sysstat
```

`stress-ng` y `htop` pueden requerir repositorios adicionales (AppStream o EPEL, según versión).

### 4.3 Instalación en Debian

```bash
sudo apt update
sudo apt install -y procps sysstat linux-perf strace bpfcc-tools bpftrace \
                    linux-cpupower lm-sensors psmisc stress-ng htop
```

### 4.4 Instalación en Ubuntu

```bash
sudo apt update
sudo apt install -y procps sysstat "linux-tools-$(uname -r)" strace bpfcc-tools \
                    bpftrace lm-sensors psmisc stress-ng htop
```

### 4.5 Activar la recolección histórica

En Debian y Ubuntu, sysstat puede venir instalado pero **sin recolectar**:

```bash
sudo sed -i 's/^ENABLED=.*/ENABLED="true"/' /etc/default/sysstat
sudo systemctl enable --now sysstat
```

Verificación en cualquier familia:

```bash
systemctl status sysstat
systemctl list-timers | grep -i sysstat
sar -u
```

### 4.6 Activar PSI si no está disponible

Si `/proc/pressure/cpu` no existe o no se puede leer, el kernel puede tener PSI deshabilitado por default. Requiere reboot.

```bash
# RHEL y derivados
sudo grubby --update-kernel=ALL --args="psi=1"

# Debian / Ubuntu: agregar psi=1 a GRUB_CMDLINE_LINUX en /etc/default/grub
sudoedit /etc/default/grub
sudo update-grub
```

---

## 5. Reconocimiento del hardware

Antes de interpretar cualquier porcentaje, hay que saber sobre qué máquina se está parado.

```bash
nproc                          # CPUs lógicos disponibles
lscpu                          # modelo, sockets, cores, threads, caches, NUMA
lscpu -e                       # topología por CPU lógico
systemd-detect-virt            # none, kvm, vmware, microsoft, docker...
cat /etc/os-release            # distribución y versión
uname -r                       # kernel
stat -fc %T /sys/fs/cgroup     # cgroup2fs = v2, tmpfs = v1 o híbrido
```

| Pregunta | Por qué importa |
|---|---|
| ¿Cuántos CPUs lógicos? | Es el denominador del load average |
| ¿Es VM? | Habilita la hipótesis de `%steal` |
| ¿Es contenedor? | El load que ves puede ser el del host |
| ¿Hay NUMA? | El acceso a memoria remota afecta el rendimiento |
| ¿cgroup v1 o v2? | Cambian las rutas y archivos de throttling |

---

## 6. uptime y load average

### 6.1 Uso

```bash
uptime          # hora, uptime, usuarios, load
uptime -p       # uptime legible
uptime -s       # fecha y hora del último boot
cat /proc/loadavg
w               # load + quién está conectado y qué ejecuta
```

### 6.2 Anatomía

```text
18:14:02 up 42 days,  3:11,  2 users,  load average: 12.40, 8.15, 3.02
   │          │                 │                      │     │     │
   │          │                 │                      │     │     └─ 15 min
   │          │                 │                      │     └─────── 5 min
   │          │                 │                      └───────────── 1 min
   │          │                 └─ sesiones
   │          └─ tiempo encendido
   └─ hora actual
```

Y en `/proc/loadavg`:

```text
12.40 8.15 3.02 14/892 31337
  │    │    │   │   │    └─ último PID creado
  │    │    │   │   └────── tasks totales
  │    │    │   └────────── tasks runnable en este instante
  └────┴────┴────────────── load de 1, 5 y 15 min
```

### 6.3 Qué mide realmente

El load average es un promedio exponencialmente amortiguado del número de tasks en estado `R` **más** las tasks en estado `D`. En Linux no es una métrica pura de CPU: un NFS colgado puede producir load 40 con el CPU casi libre.

### 6.4 Interpretación

Normaliza siempre por CPUs lógicos:

```bash
awk -v n="$(nproc)" '{printf "load/CPU  1m=%.2f  5m=%.2f  15m=%.2f\n", $1/n, $2/n, $3/n}' /proc/loadavg
```

| Load / CPUs | Lectura orientativa |
|---|---|
| < 0.7 | Holgado |
| 0.7 a 1.0 | Vigilar |
| 1.0 a 2.0 | Probable encolamiento |
| > 2.0 | Saturación seria o muchas tasks en `D` |

| Patrón (1m, 5m, 15m) | Significado |
|---|---|
| `12, 8, 3` | Empeorando |
| `3, 8, 12` | Recuperándose, el pico ya pasó |
| `12, 12, 12` | Problema sostenido |
| `12, 2, 1` | Spike reciente |

### 6.5 Práctica

```bash
# Observar la evolución
watch -n 2 cat /proc/loadavg

# Contar quién compone el load en este momento, por estado
ps -eLo state= | awk '$1 ~ /^[RD]/ {c[substr($1,1,1)]++} END {for (s in c) print s, c[s]}'
```

---

## 7. top

### 7.1 Invocación

```bash
top                              # interactivo
top -o %CPU                      # ordenado por CPU
top -o %MEM                      # ordenado por memoria
top -d 1                         # refresco cada segundo
top -p 1234,5678                 # PIDs específicos
top -u nginx                     # por usuario
top -H -p 1234                   # threads de un proceso
top -c                           # command line completa
top -b -n 2 -d 2 -w 200          # batch, dos muestras
```

> En modo batch, la primera iteración puede no representar el consumo actual. Toma al menos dos muestras y **lee la segunda**.

### 7.2 Anatomía

```text
top - 18:14:02 up 42 days,  3:11,  2 users,  load average: 12.40, 8.15, 3.02
Tasks: 312 total,  14 running, 296 sleeping,   0 stopped,   2 zombie
%Cpu(s): 92.1 us,  5.3 sy,  0.0 ni,  1.8 id,  0.2 wa,  0.0 hi,  0.6 si,  0.0 st
MiB Mem :  32011.4 total,   2104.2 free,  21877.9 used,   8029.3 buff/cache
MiB Swap:   4096.0 total,   4090.0 free,      6.0 used.   9612.7 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
  28471 app       20   0   12.4g   4.1g  31204 R 398.7  13.1 812:44.19 java
```

| Columna | Significado |
|---|---|
| `PR` | Prioridad vista por el kernel. `rt` indica real time |
| `NI` | Valor nice |
| `VIRT` | Memoria virtual reservada |
| `RES` | Memoria física residente |
| `SHR` | Memoria potencialmente compartida |
| `S` | Estado |
| `%CPU` | CPU usado desde el refresco anterior |
| `TIME+` | CPU acumulado, con centésimas |

### 7.3 Teclas

| Tecla | Acción |
|---|---|
| `1` | Desglose por CPU |
| `P` | Ordenar por CPU |
| `M` | Ordenar por memoria |
| `T` | Ordenar por tiempo acumulado |
| `N` | Ordenar por PID |
| `H` | Mostrar threads |
| `c` | Command line completa |
| `V` | Vista de árbol |
| `i` | Ocultar tasks idle |
| `u` | Filtrar por usuario |
| `f` | Elegir columnas (agrega `P` para ver el último CPU usado) |
| `d` | Cambiar intervalo |
| `k` | Enviar una señal |
| `r` | Renice |
| `W` | Guardar configuración |
| `q` | Salir |

### 7.4 Patrones de lectura

| Patrón | Diagnóstico probable | Siguiente paso |
|---|---|---|
| `us` alto | Aplicación CPU-bound | `pidstat -u 1` |
| `sy` sobre 20-30% | Syscalls, forks, contención en kernel | `pidstat -w 1`, `perf top` |
| `wa` alto | Posible cuello de I/O | `iostat -xz 1`, `pidstat -d 1` |
| `si` alto | Red u otras softirqs | `mpstat -I SCPU -P ALL 1` |
| `hi` alto | Dispositivo o driver | `/proc/interrupts` |
| `st` sobre 5-10% | Contención en el hypervisor | Métricas de virtualización |
| `id` alto y app lenta | Un core saturado, throttling, locks, dependencia externa | `mpstat -P ALL 1`, PSI, `cpu.stat` |
| `zombie` creciendo | Padre que no hace `wait()` | `ps -eo pid,ppid,stat,cmd` |

### 7.5 Práctica

```bash
# Evidencia: solo la segunda muestra
top -b -d 2 -n 2 -w 200 | awk '/^top -/{n++} n==2' | head -35

# Los 10 threads más costosos de un proceso
top -b -H -d 2 -n 2 -p <PID> -w 200 | awk '/^top -/{n++} n==2' | head -17
```

---

## 8. ps

### 8.1 Sintaxis

`ps` acepta tres estilos: UNIX (con guion), BSD (sin guion) y GNU (doble guion).

```bash
ps -ef          # UNIX: todos, formato completo
ps aux          # BSD: todos, con %CPU y %MEM
ps -eLf         # incluye threads
ps -ef --forest # árbol
```

### 8.2 La trampa del %CPU

El `%CPU` de `ps` es **tiempo de CPU usado / tiempo de vida del proceso**. Es un promedio desde que nació:

- Un daemon con 30 días arriba que se clavó hace 5 minutos puede mostrar 0.5%.
- Un proceso nacido hace 2 segundos puede mostrar 100% y ser normal.

`ps` sirve para **identificar**. Para **medir ahora**, usa `top` o `pidstat`.

### 8.3 Columnas útiles con -o

| Keyword | Contenido |
|---|---|
| `pid`, `ppid`, `tid` | Process, parent y thread ID |
| `user`, `group` | Propietario |
| `stat`, `state` | Estado |
| `ni`, `pri`, `cls`, `rtprio` | Nice, prioridad, clase y prioridad RT |
| `psr` | CPU donde corre o corrió por última vez |
| `nlwp` | Número de threads |
| `%cpu`, `%mem` | Porcentajes |
| `rss`, `vsz` | Memoria residente y virtual, en KiB |
| `time`, `etime`, `etimes` | CPU acumulado, tiempo de vida, tiempo de vida en segundos |
| `lstart` | Fecha y hora de arranque |
| `wchan` | Función de kernel donde está esperando |
| `cgroup`, `unit` | cgroup y unidad de systemd |
| `comm`, `args` | Nombre corto y command line completa |

### 8.4 Recetario

```bash
# Top 15 por CPU
ps -eo pid,ppid,user,stat,ni,psr,%cpu,%mem,etime,time,args --sort=-%cpu | head -16

# Top 15 por CPU acumulado
ps -eo pid,user,time,etime,args --sort=-time | head -16

# Threads de un proceso
ps -L -p <PID> -o pid,tid,psr,stat,%cpu,time,comm --sort=-%cpu

# Procesos con más threads
ps -eo pid,user,nlwp,comm --sort=-nlwp | head

# Procesos en estado D y dónde esperan
ps -eo state,pid,user,wchan:32,args | awk '$1 ~ /^D/'

# Zombies y su padre
ps -eo pid,ppid,stat,user,args | awk '$3 ~ /^Z/'

# Cuándo arrancó un proceso
ps -p <PID> -o pid,lstart,etime,args

# A qué unidad de systemd pertenece
ps -p <PID> -o pid,unit,cgroup

# %CPU agregado por usuario (promedios de vida)
ps -eo user:20,%cpu --no-headers \
  | awk '{c[$1]+=$2} END {for (u in c) printf "%-20s %7.1f%%\n", u, c[u]}' \
  | sort -k2 -nr

# Procesos con política real time
ps -eo pid,cls,rtprio,user,comm | awk '$2=="FF" || $2=="RR"'
```

### 8.5 Herramientas hermanas

```bash
pgrep -a nginx        # PID y command line por nombre
pstree -aps <PID>     # ancestros y argumentos
pwdx <PID>            # directorio de trabajo
```

---

## 9. mpstat

### 9.1 Uso

```bash
mpstat                       # promedio desde el boot
mpstat 1 5                   # global, 5 muestras de 1 s
mpstat -P ALL 1 5            # por CPU lógico
mpstat -P 0,3 1              # CPUs específicos
mpstat -I SUM -P ALL 1       # interrupciones totales
mpstat -I SCPU -P ALL 1      # softirqs por tipo y CPU
mpstat -N ALL 1              # por nodo NUMA
mpstat -o JSON 1 3           # salida JSON
```

### 9.2 Por qué el promedio miente

```text
CPU    %usr   %sys  %iowait  %soft  %steal  %idle
all   25.10   1.20     0.00   0.30    0.00  73.40   <- "todo bien"
  0   99.00   1.00     0.00   0.00    0.00   0.00   <- aquí está el incidente
  1    0.50   1.30     0.00   0.40    0.00  97.80
  2    0.40   1.20     0.00   0.40    0.00  98.00
  3    0.50   1.30     0.00   0.40    0.00  97.80
```

### 9.3 Patrones

| Patrón | Interpretación | Acción |
|---|---|---|
| Un CPU al 100% en `%usr` | App single-threaded o thread en loop | `pidstat -t`. Agregar cores no lo resuelve |
| Un CPU al 100% en `%soft` | Softirqs concentradas | Revisar colas de la NIC, RSS/RPS, `irqbalance` |
| Todos altos en `%usr` | Saturación real | Optimizar o escalar |
| Todos altos en `%sys` | Contención en kernel, fork storm, memory reclaim | `perf top`, forks/s |
| `%steal` en todos | Problema fuera de la VM | Hypervisor o proveedor |
| Carga que salta entre CPUs | Un thread migrando | `pidstat -t`, evaluar affinity |

### 9.4 Práctica

```bash
# CPUs con menos de 10% idle en el promedio de 5 s
LC_ALL=C mpstat -P ALL 1 5 \
  | awk '/^Average/ && $2 ~ /^[0-9]+$/ && $NF < 10 {print "CPU " $2 " idle=" $NF "%"}'
```

---

## 10. pidstat

### 10.1 Modos

| Flag | Reporta |
|---|---|
| `-u` | CPU (default) |
| `-t` | Desglose por thread |
| `-w` | Context switches |
| `-d` | I/O de disco |
| `-r` | Page faults y memoria |
| `-s` | Stack |
| `-R` | Política y prioridad real time |
| `-l` | Command line con argumentos |
| `-I` | Divide el %CPU entre el número de procesadores |
| `-p` | PID específico |
| `-C` | Filtro por nombre |
| `-T ALL` | Incluye estadísticas de hijos |

### 10.2 Recetario

```bash
pidstat 1                           # procesos activos
pidstat -u -p <PID> 1               # CPU de un PID
pidstat -t -p <PID> 1               # por thread
pidstat -w -p <PID> 1               # context switches
pidstat -wt -p <PID> 1              # context switches por thread
pidstat -d 1                        # I/O por proceso
pidstat -r -p <PID> 1               # page faults
pidstat -u -l -C "java|nginx" 1     # por nombre
pidstat -urd -h -p <PID> 1          # CPU + memoria + I/O en una línea
```

### 10.3 Lectura

```text
18:20:21      UID       PID    %usr %system  %guest   %wait    %CPU   CPU  Command
18:20:22     1001     28471   91.00    6.00    0.00   38.00   97.00     3  java
```

| Métrica | Qué indica |
|---|---|
| `%usr` alto | Está calculando en user space |
| `%system` alto | Está pidiendo mucho trabajo al kernel |
| `%wait` alto | **Quiere correr y no le dan CPU** |
| `CPU` cambia seguido | Migraciones entre CPUs |
| `cswch/s` alto | Se bloquea seguido: I/O o locks |
| `nvcswch/s` alto | La desalojan seguido: competencia por CPU |
| `majflt/s` alto | Lee páginas de disco: sospecha de memoria |
| `iodelay` alto | Pasa tiempo esperando block I/O o swap-in |

### 10.4 Práctica: capturar un proceso durante 5 minutos

```bash
S_TIME_FORMAT=ISO pidstat -u -t -p <PID> 5 60 | tee "pidstat_<PID>_$(date +%F_%H%M).log"
```

---

## 11. Herramientas complementarias

### 11.1 vmstat

```bash
vmstat 1            # la primera línea es el promedio desde el boot
vmstat -y 1 5       # versiones recientes de procps-ng: omite esa línea
```

| Columna | Significado |
|---|---|
| `r` | Tasks runnable. Sostenido por encima de `nproc` = saturación |
| `b` | Tasks bloqueadas en espera no interrumpible |
| `si`, `so` | Swap in y swap out |
| `in` | Interrupciones por segundo |
| `cs` | Context switches por segundo |

### 11.2 iostat

Para confirmar o descartar que el problema es de disco:

```bash
iostat -xz 1 5      # latencias (r_await, w_await), cola (aqu-sz), %util
```

### 11.3 free

Memory pressure se disfraza de problema de CPU (reclaim, `kswapd`, swapping):

```bash
free -h
cat /proc/pressure/memory
```

### 11.4 dmesg y journalctl

```bash
sudo dmesg -T | tail -50
sudo journalctl -k -p warning --since "1 hour ago"
sudo journalctl -k | grep -Ei 'soft lockup|hard lockup|rcu.*stall|blocked for more than|mce|thermal'
```

| Mensaje | Significado |
|---|---|
| `soft lockup` | Un CPU estuvo demasiado tiempo en kernel sin ceder |
| `rcu ... stall` | Un CPU o task no avanzó en RCU dentro del plazo |
| `blocked for more than N seconds` | Task colgada en `D` |
| `mce` | Posible error de hardware |

### 11.5 taskset, chrt, lsof

```bash
taskset -cp <PID>       # CPUs permitidos
chrt -p <PID>           # política de scheduling
sudo lsof -p <PID>      # archivos y sockets abiertos
```

---

## 12. /proc y /sys: la fuente de los datos

Casi todas las herramientas anteriores son una vista formateada de estos archivos.

| Ruta | Contenido | Lo usa |
|---|---|---|
| `/proc/loadavg` | Load average | `uptime`, `top` |
| `/proc/stat` | Contadores de CPU desde el boot, forks | `top`, `mpstat`, `vmstat` |
| `/proc/<PID>/stat` | Estado y tiempos del proceso | `ps`, `top`, `pidstat` |
| `/proc/<PID>/status` | Estado legible, context switches, affinity | `ps` |
| `/proc/<PID>/task/` | Un directorio por thread | `top -H`, `ps -L` |
| `/proc/<PID>/sched` | Estadísticas del scheduler | Lectura directa |
| `/proc/<PID>/schedstat` | Tiempo en CPU y tiempo esperando CPU | `pidstat` |
| `/proc/<PID>/cgroup` | Pertenencia a cgroups | Lectura directa |
| `/proc/interrupts` | Interrupciones por CPU | `mpstat -I` |
| `/proc/softirqs` | Softirqs por CPU | `mpstat -I SCPU` |
| `/proc/pressure/` | PSI de cpu, memory e io | Lectura directa |
| `/sys/fs/cgroup/` | Límites y estadísticas de cgroups | `systemd-cgtop` |
| `/sys/devices/system/cpu/` | Topología, frecuencia, contadores térmicos | `lscpu` |

### Calcular el uso de CPU a mano

Un buen ejercicio para entender qué hace `top` por debajo:

```bash
read -r _ u1 n1 s1 i1 w1 q1 sq1 st1 _ < /proc/stat
sleep 2
read -r _ u2 n2 s2 i2 w2 q2 sq2 st2 _ < /proc/stat

idle=$(( (i2 + w2) - (i1 + w1) ))
total=$(( (u2+n2+s2+i2+w2+q2+sq2+st2) - (u1+n1+s1+i1+w1+q1+sq1+st1) ))
echo "CPU usado: $(( 100 * (total - idle) / total ))%"
```

> La propia documentación del kernel advierte que la contabilidad de `/proc/stat` puede ser engañosa en ciertos casos, por ejemplo con cargas que corren en ráfagas entre timer ticks. Si los números no cuadran con el síntoma, valida con `perf` y PSI.

---

## 13. PSI: Pressure Stall Information

Disponible desde el kernel 4.20. Mide **cuánto tiempo se perdió esperando un recurso**, que es una señal de saturación mucho más directa que el load average.

```bash
cat /proc/pressure/cpu
cat /proc/pressure/memory
cat /proc/pressure/io
```

```text
some avg10=43.21 avg60=38.10 avg300=12.55 total=98234123
full avg10=0.00 avg60=0.00 avg300=0.00 total=0
```

| Campo | Significado |
|---|---|
| `some` | % del tiempo en que al menos algunas tasks estuvieron detenidas por el recurso |
| `full` | % del tiempo en que todas las tasks no idle estuvieron detenidas a la vez. Para CPU a nivel sistema no está definido |
| `avg10`, `avg60`, `avg300` | Promedios sobre 10, 60 y 300 segundos |
| `total` | Tiempo acumulado en microsegundos |

```bash
# Comparar los tres recursos de un vistazo
for r in cpu memory io; do printf '%-7s ' "$r"; head -1 "/proc/pressure/$r"; done
```

---

## 14. cgroups, systemd y contenedores

Un host puede estar al 30% de CPU mientras un servicio está ahogado por su propio límite.

### 14.1 Cómo funciona

El grupo recibe una **quota** de tiempo por cada **period**. Si la agota, sus threads quedan frenados hasta el siguiente periodo. Ejemplo: 20 ms por cada 100 ms equivale a 20% de un CPU.

### 14.2 Archivos por versión

| Dato | cgroup v2 | cgroup v1 |
|---|---|---|
| Límite | `cpu.max` | `cpu.cfs_quota_us`, `cpu.cfs_period_us` |
| Periodos transcurridos | `nr_periods` en `cpu.stat` | `nr_periods` en `cpu.stat` |
| Periodos frenados | `nr_throttled` en `cpu.stat` | `nr_throttled` en `cpu.stat` |
| Tiempo frenado | `throttled_usec` (µs) | `throttled_time` (ns) |
| Presión del grupo | `cpu.pressure` | No disponible de la misma forma |

RHEL 8 usa v1 por default. RHEL 9 y 10, Debian 11+ y Ubuntu 22.04+ usan v2 por default. Verifica siempre con `stat -fc %T /sys/fs/cgroup`.

### 14.3 Medir el throttling

Los contadores son acumulados, así que lo útil es el delta:

```text
% frenado = Δnr_throttled / Δnr_periods × 100
```

```bash
f=/sys/fs/cgroup/system.slice/<servicio>.service/cpu.stat
read -r p1 t1 < <(awk '$1=="nr_periods"{p=$2} $1=="nr_throttled"{t=$2} END{print p+0, t+0}' "$f")
sleep 10
read -r p2 t2 < <(awk '$1=="nr_periods"{p=$2} $1=="nr_throttled"{t=$2} END{print p+0, t+0}' "$f")
awk -v p=$((p2-p1)) -v t=$((t2-t1)) \
  'BEGIN {if (p>0) printf "%.1f%% de periodos frenados\n", 100*t/p; else print "sin periodos en la muestra"}'
```

| % de periodos frenados | Lectura orientativa |
|---|---|
| < 1% | Normal |
| 1 a 5% | Vigilar latencia p99 |
| 5 a 25% | Límite probablemente corto |
| > 25% | Muy probable causa del incidente |

### 14.4 systemd

```bash
systemd-cgtop                                   # top por unidad
systemctl status <servicio>
systemctl show <servicio> -p CPUQuotaPerSecUSec -p CPUWeight -p CPUUsageNSec
sudo systemctl set-property --runtime <servicio> CPUQuota=150%
```

### 14.5 Contenedores

```bash
podman stats --no-stream
podman top <contenedor>
docker stats --no-stream
docker top <contenedor>
kubectl top pods -A --sort-by=cpu        # requiere metrics-server
```

---

## 15. Interrupciones y softirqs

Cuando hay demasiadas softirqs, el kernel delega parte del trabajo a los threads `ksoftirqd/N`, uno por CPU. Verlos arriba en `top` es la pista.

```bash
mpstat -I SCPU -P ALL 1
watch -d -n 1 cat /proc/softirqs
watch -d -n 1 cat /proc/interrupts
systemctl status irqbalance
```

| Softirq dominante | Sospecha |
|---|---|
| `NET_RX` | Alto volumen de paquetes entrantes |
| `NET_TX` | Alto volumen de paquetes salientes |
| `BLOCK` | Mucha actividad de block devices |
| `TIMER`, `HRTIMER` | Exceso de timers |
| `SCHED` | Mucho rebalanceo del scheduler |
| `RCU` | Alta actividad de RCU |

---

## 16. Frecuencia y thermal throttling

En bare metal, "100% de CPU" no garantiza "100% del rendimiento". Si el procesador baja su frecuencia por temperatura o por política de energía, hace menos trabajo en el mismo tiempo.

```bash
# Contadores térmicos (Intel, desde el boot)
grep . /sys/devices/system/cpu/cpu*/thermal_throttle/*_throttle_count

# Frecuencia real, C-states y temperatura
sudo turbostat --interval 5

# Sensores
sensors

# Governor actual
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor | sort | uniq -c
```

En una VM estos datos normalmente no están expuestos.

---

## 17. Profiling y tracing

Cuando ya sabes **quién** consume, toca averiguar **por qué**.

### 17.1 perf

```bash
sudo perf stat -a -- sleep 10                         # resumen del sistema
sudo perf stat -p <PID> -- sleep 10                   # resumen de un proceso
sudo perf top -p <PID>                                # funciones en vivo
sudo perf record -F 99 -g -p <PID> -- sleep 30        # muestreo con stacks
sudo perf report
```

### 17.2 Flame graphs

```bash
git clone https://github.com/brendangregg/FlameGraph
sudo perf record -F 99 -a -g -- sleep 30
sudo perf script | ./FlameGraph/stackcollapse-perf.pl | ./FlameGraph/flamegraph.pl > cpu.svg
```

Cómo leerlos: el **ancho** de cada caja es la proporción de muestras, el eje vertical es la profundidad del stack y el eje horizontal **no** es tiempo.

### 17.3 strace

```bash
sudo timeout -s INT 15 strace -c -f -p <PID>   # resumen de syscalls por 15 s
```

> `strace` puede degradar fuertemente al proceso observado. En producción, úsalo con ventana corta y autorización.

### 17.4 eBPF

```bash
# Procesos de vida corta
sudo execsnoop-bpfcc                         # Debian / Ubuntu
sudo /usr/share/bcc/tools/execsnoop          # RHEL y derivados

# Latencia en la run queue
sudo runqlat-bpfcc 10 1                      # Debian / Ubuntu
sudo /usr/share/bcc/tools/runqlat 10 1       # RHEL y derivados

# Context switches por proceso
sudo bpftrace -e 'tracepoint:sched:sched_switch { @[comm] = count(); }'
```

### 17.5 Stacks por lenguaje

```bash
# Java: del thread caliente al stack trace
top -H -p <PID>                               # obtener el TID, ej. 28473
printf '0x%x\n' 28473                         # 0x6f39
jstack <PID> | grep -A 30 'nid=0x6f39'        # en JDK recientes el nid puede salir en decimal

# Python (requiere py-spy)
sudo py-spy top --pid <PID>
sudo py-spy dump --pid <PID>
```

---

## 18. Análisis histórico con sar

### 18.1 Ubicación de los datos

| Familia | Ruta |
|---|---|
| RHEL y derivados | `/var/log/sa/saDD` |
| Debian / Ubuntu | `/var/log/sysstat/saDD` |

`DD` es el día del mes. La retención depende de `HISTORY` en la configuración de sysstat.

### 18.2 Recetario

```bash
sar -u                                        # CPU de hoy
sar -P ALL                                    # por CPU
sar -q                                        # load y run queue
sar -w                                        # creación de tasks y context switches
sar -u -f /var/log/sa/sa15                    # día 15, RHEL
sar -u -f /var/log/sysstat/sa15               # día 15, Debian
sar -P ALL -s 02:30:00 -e 03:30:00 -f /var/log/sa/sa15   # ventana específica
```

### 18.3 Resolución

El intervalo de recolección suele ser de 10 minutos, así que un spike de 90 segundos se diluye en el promedio. Para un incidente recurrente, captura con mayor resolución:

```bash
# 5 segundos por 1 hora
nohup sar -o "$HOME/incidente_$(date +%F_%H%M).sar" 5 720 >/dev/null 2>&1 &
```

---

## 19. Árbol de decisión

```mermaid
flowchart TD
    A[El servidor o la app están lentos] --> B{¿Load mayor que nproc?}

    B -->|Sí| C{¿Idle bajo en top?}
    B -->|No| D{¿Algún CPU al 100% en mpstat -P ALL?}

    C -->|Sí| E{¿Qué domina en mpstat?}
    C -->|No| F{¿Hay tasks en estado D?}

    E -->|usr| E1[pidstat -u, pidstat -t, perf]
    E -->|sys| E2[pidstat -w, forks por segundo, perf top]
    E -->|soft| E3[mpstat -I SCPU, red, irqbalance]
    E -->|steal| E4[Hypervisor o proveedor cloud]

    F -->|Sí| F1[No es CPU: iostat, PSI io, NFS, SAN, dmesg]
    F -->|No| F2[Ráfagas o pico pasado: sar, execsnoop, perf]

    D -->|Sí| D1[Single thread: pidstat -t y profiling]
    D -->|No| G{¿Sube nr_throttled?}

    G -->|Sí| G1[Límite de cgroup]
    G -->|No| G2[Probablemente no es CPU: memoria, red, DB, DNS, locks]
```

---

## 20. Playbooks por escenario

### 20.1 Un proceso consume todo el CPU

```bash
pidstat -u -l 1 5
ps -p <PID> -o pid,ppid,user,lstart,etime,unit,args
pidstat -t -p <PID> 1 5
sudo perf top -p <PID>
```

Preguntas: ¿es esperado?, ¿desde cuándo?, ¿coincide con un deploy, cron o timer?

### 20.2 Load alto con CPU libre

```bash
ps -eo state,pid,user,wchan:32,args | awk '$1 ~ /^D/'
cat /proc/pressure/io
vmstat 1 5
iostat -xz 1 5
findmnt -t nfs,nfs4
sudo dmesg -T | grep -i 'blocked for more than'
```

Causas típicas: NFS colgado, disco degradado, path de SAN caído. Matar el proceso en `D` no resuelve nada: hay que arreglar el I/O.

### 20.3 `sy` alto y ningún PID culpable

```bash
a=$(awk '$1=="processes"{print $2}' /proc/stat); sleep 5
b=$(awk '$1=="processes"{print $2}' /proc/stat); echo "$(((b-a)/5)) forks/s"
sudo execsnoop-bpfcc            # o la ruta de bcc-tools en RHEL
```

Causas típicas: script en loop, healthcheck agresivo, servicio en crash loop.

```bash
systemctl --failed
sudo journalctl --since "15 min ago" | grep -i 'scheduled restart job'
```

### 20.4 Un solo core saturado

```bash
mpstat -P ALL 1 5
ps -eLo pid,tid,psr,%cpu,comm --sort=-%cpu | head
taskset -cp <PID>
```

Causas típicas: aplicación single-threaded, lock global, affinity mal configurada.

### 20.5 `ksoftirqd` alto

```bash
mpstat -I SCPU -P ALL 1 5
watch -d -n 1 cat /proc/softirqs
sar -n DEV 1 5
systemctl status irqbalance
```

Causas típicas: tormenta de paquetes, DDoS, IRQs de la NIC fijadas a un solo CPU.

### 20.6 `%steal` alto

```bash
systemd-detect-virt
mpstat -P ALL 1 10
sar -u
```

Causas típicas: overcommit en el hypervisor, noisy neighbor, créditos de CPU agotados en instancias burstable. La solución está fuera del guest: migrar, redimensionar o escalar el caso.

### 20.7 App lenta con el host libre

```bash
cat /proc/<PID>/cgroup
systemctl show <servicio> -p CPUQuotaPerSecUSec
# medir Δnr_throttled / Δnr_periods: ver sección 14.3
```

Causas típicas: `CPUQuota` o `limits.cpu` demasiado bajos.

### 20.8 Zombies acumulándose

```bash
ps -eo pid,ppid,stat,user,args | awk '$3 ~ /^Z/'
ps -p <PPID> -o pid,user,lstart,args
pstree -aps <PPID>
```

Un zombie ya está muerto, no se puede matar. Se corrige o reinicia al **padre**.

### 20.9 Picos a la misma hora

```bash
systemctl list-timers --all
for u in $(cut -d: -f1 /etc/passwd); do sudo crontab -l -u "$u" 2>/dev/null | sed "s/^/$u: /"; done
ls -la /etc/cron.* /etc/crontab
sar -u -s 02:30:00 -e 03:30:00
```

Sospechosos habituales: backups, `logrotate`, escaneos de antivirus, `updatedb`, jobs de reporting.

---

## 21. Análisis desde la óptica de seguridad

Un consumo de CPU inexplicable también puede ser un incidente de seguridad, por ejemplo cryptomining.

### 21.1 Indicadores

- Procesos con nombre aleatorio o que imitan kernel threads (`[kworker/...]` corriendo desde un path de userspace)
- Ejecutables en `/tmp`, `/var/tmp` o `/dev/shm`
- Binario borrado del disco con el proceso aún vivo
- Conexiones salientes hacia destinos desconocidos
- Cron jobs o units de systemd que nadie reconoce

### 21.2 Comandos de revisión

```bash
PID=<PID>
sudo readlink -f "/proc/$PID/exe"
sudo ls -la "/proc/$PID/exe" "/proc/$PID/cwd"
sudo tr '\0' ' ' < "/proc/$PID/cmdline"; echo
sudo ss -tunap | grep "pid=$PID,"
pstree -aps "$PID"

# Procesos cuyo ejecutable fue borrado
sudo ls -l /proc/[0-9]*/exe 2>/dev/null | grep '(deleted)'
```

Verificación de integridad del binario contra el package manager:

```bash
# RHEL y derivados
rpm -qf <ruta>
rpm -V <paquete>

# Debian y derivados
dpkg -S <ruta>
sudo apt install debsums && sudo debsums -s <paquete>
```

> Un `(deleted)` por sí solo no implica compromiso: es normal después de actualizar un paquete sin reiniciar el servicio.

### 21.3 Si sospechas compromiso

1. **No mates el proceso ni reinicies.** Pierdes evidencia volátil.
2. Sigue el plan de respuesta a incidentes y escala al SOC.
3. Preserva evidencia: procesos, conexiones, memoria y logs, con timestamps y hashes.
4. La contención (aislar la red, por ejemplo) se decide con el equipo de IR.
5. Trata el host como no confiable: un rootkit puede alterar la salida de `ps` y `top`.

---

## 22. Mitigación y remediación

### 22.1 De menos a más agresivo

| Nivel | Acción | Comando | Riesgo |
|---|---|---|---|
| 1 | Bajar prioridad | `sudo renice +10 -p <PID>` | Bajo |
| 2 | Confinar a ciertos CPUs | `sudo taskset -acp 2,3 <PID>` | Bajo a medio |
| 3 | Limitar el servicio | `sudo systemctl set-property --runtime <svc> CPUQuota=150%` | Medio |
| 4 | Pausar | `kill -STOP <PID>` y luego `kill -CONT <PID>` | Medio a alto, timeouts |
| 5 | Detener limpio | `sudo systemctl stop <svc>` o `kill -TERM <PID>` | Alto |
| 6 | Matar | `kill -KILL <PID>` | Muy alto, posible pérdida o corrupción de datos |

### 22.2 Remediación permanente

**systemd, en cualquier familia:**

```bash
sudo systemctl edit <servicio>
```

```ini
[Service]
CPUQuota=200%
CPUWeight=80
Nice=5
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart <servicio>
```

**TuneD y tuna, documentados por Red Hat:**

```bash
tuned-adm active
tuned-adm recommend
tuned-adm list
sudo tuned-adm profile throughput-performance
```

TuneD administra perfiles persistentes. `tuna` permite ajustar prioridad de threads, affinity de IRQs y aislamiento de cores. Ambos deben pasar por change management en producción.

---

## 23. Script de triage

Captura de evidencia de solo lectura, tarda alrededor de 40 segundos. Guardar como `cpu-triage.sh` y ejecutar con `sudo bash cpu-triage.sh`.

```bash
#!/usr/bin/env bash
# cpu-triage.sh v2 - captura de evidencia de CPU (solo lectura, ~40 s)
# Uso: sudo bash cpu-triage.sh
export LC_ALL=C
umask 077
OUT="$(mktemp "/tmp/cpu-triage_$(date +%F_%H%M%S).XXXXXX")" || exit 1

section() { printf '\n===== %s =====\n' "$1"; }
run() { section "$1"; bash -o pipefail -c "$1" 2>&1 || echo "[sin datos o comando no disponible]"; }

throttle_snapshot() {
  find /sys/fs/cgroup -name cpu.stat -type f 2>/dev/null | while read -r f; do
    awk -v f="$f" '$1=="nr_periods"{p=$2} $1=="nr_throttled"{t=$2}
                   END{if (p!="") print f, p, t+0}' "$f" 2>/dev/null
  done
}

throttle_delta() {
  section 'cgroups con throttling en los ultimos 10 s'
  local before after
  before="$(throttle_snapshot)"
  sleep 10
  after="$(throttle_snapshot)"
  awk 'NF!=3 {next}
       NR==FNR {p[$1]=$2; t[$1]=$3; next}
       ($1 in p) && $3>t[$1] && $2>p[$1] {
         printf "%6.1f%% de periodos frenados  %s\n", 100*($3-t[$1])/($2-p[$1]), $1; n++
       }
       END {if (!n) print "ninguno detectado"}' \
      <(printf '%s\n' "$before") <(printf '%s\n' "$after")
}

forks_rate() {
  section 'procesos/threads creados por segundo'
  local a b
  a=$(awk '$1=="processes"{print $2}' /proc/stat)
  sleep 5
  b=$(awk '$1=="processes"{print $2}' /proc/stat)
  echo "$(( (b - a) / 5 )) forks/s"
}

thermal() {
  section 'thermal throttling (Intel, contadores desde el boot)'
  local f found=0
  for f in /sys/devices/system/cpu/cpu[0-9]*/thermal_throttle/*_throttle_count; do
    [[ -r $f ]] || continue
    found=1
    printf '%s = %s\n' "$f" "$(<"$f")"
  done
  (( found )) || echo 'no expuesto (VM, AMD/ARM o sin soporte)'
}

{
  run 'date; hostname; uname -r; nproc'
  run 'uptime; cat /proc/loadavg'
  run 'cat /proc/pressure/cpu'
  run 'dmesg -T | tail -30'
  run "vmstat 1 6 | awk 'NR!=3'"
  run "top -b -d 2 -n 2 -w 200 | awk '/^top -/{n++} n==2' | head -35"
  run 'mpstat -P ALL 1 5'
  run 'mpstat -I SCPU -P ALL 1 2'
  run 'pidstat -u 1 5'
  run 'pidstat -w 1 3'
  run 'ps -eo pid,ppid,user,stat,ni,psr,%cpu,%mem,etime,time,args --sort=-%cpu | head -20'
  run "ps -eo state,pid,user,wchan:32,args | awk '\$1 ~ /^D/'"
  forks_rate
  throttle_delta
  thermal
} | tee "$OUT"

printf '\nEvidencia: %s\n' "$OUT"
```

> El output incluye command lines, que pueden contener passwords o tokens. Sanitízalo antes de adjuntarlo a un ticket, en especial en entornos bajo PCI DSS.

---

## 24. Laboratorios

> Solo en una VM de pruebas. Provoca la falla en una terminal, diagnostica en otra y abre la solución hasta tener tu respuesta.

### Lab 1: un core saturado

```bash
stress-ng --cpu 1 --taskset 0 -t 120s
```

<details>
<summary>Solución</summary>

- `mpstat -P ALL 1` muestra CPU 0 cerca de 100% en `%usr` y el resto libre.
- El `%idle` global puede verse alto.
- `pidstat -u 1` identifica a `stress-ng`.
- **Lección:** el promedio global oculta la saturación de un core.

</details>

### Lab 2: saturación total

```bash
stress-ng --cpu $(( $(nproc) * 3 )) -t 120s
```

<details>
<summary>Solución</summary>

- El load tiende a 3 por CPU.
- `vmstat 1` muestra `r` por encima de `nproc`.
- `pidstat -u 1` muestra `%wait` alto y PSI de CPU sube.
- **Lección:** utilización y saturación son métricas distintas.

</details>

### Lab 3: context switches

```bash
stress-ng --switch 4 -t 120s
```

<details>
<summary>Solución</summary>

- `vmstat 1` muestra la columna `cs` disparada.
- `pidstat -wt 1` identifica a los responsables.
- **Lección:** se puede quemar CPU cambiando de tarea, sin hacer trabajo útil.

</details>

### Lab 4: fork storm

```bash
stress-ng --fork 4 -t 120s
```

<details>
<summary>Solución</summary>

- `%sys` alto y forks/s elevados.
- `execsnoop` sirve para programas que hacen `exec`. Forks sin `exec` se ven mejor con el contador `processes` de `/proc/stat` o con `sar -w`.
- **Lección:** los procesos efímeros pueden escapar de `top`.

</details>

### Lab 5: presión de I/O

```bash
stress-ng --hdd 4 -t 120s
```

<details>
<summary>Solución</summary>

- Tasks en `D`, columna `b` de `vmstat` y PSI de io al alza. El resultado depende del disco.
- `wa` puede subir o no.
- **Lección:** load alto no es sinónimo de CPU, y `wa` no es un detector confiable.
- Ejecuta el lab en un directorio con espacio libre suficiente.

</details>

### Lab 6: throttling por cgroup

```bash
sudo systemd-run --unit=lab-throttle -p CPUQuota=20% stress-ng --cpu 1 -t 120s
```

En otra terminal (cgroup v2):

```bash
watch -n 1 cat /sys/fs/cgroup/system.slice/lab-throttle.service/cpu.stat
```

<details>
<summary>Solución</summary>

- `nr_throttled` crece junto con `nr_periods`, mientras el host tiene CPU libre.
- `top` muestra el proceso alrededor de 20%.
- **Lección:** la app puede estar ahogada aunque el servidor esté sano.

</details>

### Lab 7: zombie controlado

```bash
python3 -c '
import os, time
if os.fork() == 0:
    os._exit(0)
time.sleep(60)
'
```

<details>
<summary>Solución</summary>

- `ps -eo pid,ppid,stat,args | awk '$3 ~ /^Z/'` muestra al zombie y su PPID.
- `kill -9` sobre el zombie no hace nada.
- Cuando el padre termina a los 60 s, el zombie es adoptado y recogido.
- **Lección:** el problema siempre es el padre.

</details>

---

## 25. Plantilla de RCA

```markdown
# RCA: <título del incidente>

## Resumen
- Fecha y hora (con timezone):
- Duración:
- Severidad:
- Servicios afectados:
- Ticket:

## Síntoma
<Qué se observó, con métricas>

## Línea de tiempo
| Hora | Evento |
|---|---|
|  | Detección |
|  | Inicio de investigación |
|  | Mitigación |
|  | Resolución |

## Evidencia
- uptime / load:
- mpstat -P ALL:
- pidstat:
- PSI:
- Logs relevantes:

## Hipótesis evaluadas
| Hipótesis | Prueba | Resultado |
|---|---|---|

## Causa raíz

## Mitigación aplicada

## Solución permanente

## Verificación
| Métrica | Baseline | Incidente | Después del fix |
|---|---|---|---|

## Acciones preventivas
| Acción | Responsable | Fecha | Estado |
|---|---|---|---|
```

---

## 26. Errores comunes

| # | Error | Qué hacer |
|---|---|---|
| 1 | Reiniciar antes de investigar | Correr primero el script de triage |
| 2 | Asumir que load alto = CPU alto | Revisar tasks en `D` |
| 3 | Mirar solo el promedio global | `mpstat -P ALL 1` |
| 4 | Usar el `%CPU` de `ps` como consumo actual | `top` o `pidstat` |
| 5 | Diagnosticar con una muestra | Muestrear en el tiempo |
| 6 | Descartar I/O porque `wa` está bajo | PSI io, `iostat`, tasks en `D` |
| 7 | Ignorar `%steal` en VMs | Revisarlo siempre que haya virtualización |
| 8 | Ignorar límites de cgroup | Medir `nr_throttled` |
| 9 | Intentar matar un proceso en `D` | Arreglar el I/O |
| 10 | Intentar matar un zombie | Corregir al padre |
| 11 | Usar `kill -9` como primer recurso | Escalar de `TERM` a `KILL` |
| 12 | Correr `strace` largo en producción | Ventana corta, o `perf` / eBPF |
| 13 | No tener baseline | Activar `sysstat` desde el día uno |
| 14 | Confundir nice con un límite | Usar `CPUQuota` para poner techo |

---

## 27. Diferencias RHEL vs Debian

| Tema | RHEL y derivados | Debian y derivados |
|---|---|---|
| Gestor de paquetes | `dnf` | `apt` |
| Paquete de `ps` / `top` | `procps-ng` | `procps` |
| sysstat tras instalar | Habilitar el servicio | Habilitar el servicio y revisar `ENABLED` en `/etc/default/sysstat` |
| Config de sysstat | `/etc/sysconfig/sysstat` | `/etc/sysstat/sysstat` |
| Datos de `sar` | `/var/log/sa/` | `/var/log/sysstat/` |
| `perf` | Paquete `perf` | `linux-perf` en Debian, `linux-tools-*` en Ubuntu |
| Herramientas BCC | `/usr/share/bcc/tools/<tool>` | `<tool>-bpfcc` |
| Parámetros de kernel | `grubby` | `/etc/default/grub` + `update-grub` |
| Tuning por perfiles | TuneD, integrado y documentado por Red Hat | TuneD disponible como paquete, menos habitual |
| Log general | `/var/log/messages` o journal | `/var/log/syslog` o journal |
| Verificación de paquetes | `rpm -V` | `debsums` o `dpkg -V` |
| MAC por default | SELinux | AppArmor en Debian y Ubuntu |

Los comandos de análisis (`uptime`, `top`, `ps`, `mpstat`, `pidstat`) son prácticamente idénticos en ambas familias. Lo que cambia es la instalación, las rutas y la versión de cada herramienta.

---

## 28. Cheatsheet

```bash
# --- ¿Hay problema? ---
uptime
nproc
cat /proc/pressure/cpu

# --- ¿Es CPU? ¿De qué tipo? ---
top
vmstat 1 5

# --- ¿Qué core? ---
mpstat -P ALL 1 5

# --- ¿Qué proceso? ---
pidstat -u -l 1 5
ps -eo pid,user,stat,%cpu,time,args --sort=-%cpu | head

# --- ¿Qué thread? ---
top -H -p <PID>
pidstat -t -p <PID> 1 5

# --- ¿Está esperando CPU? ---
pidstat -u -p <PID> 1                 # columna %wait
pidstat -w -p <PID> 1                 # nvcswch/s

# --- ¿Es I/O disfrazado? ---
ps -eo state,pid,wchan:32,args | awk '$1 ~ /^D/'
cat /proc/pressure/io
iostat -xz 1 5

# --- ¿Es throttling? ---
cat /proc/<PID>/cgroup
grep -E 'nr_periods|nr_throttled' /sys/fs/cgroup/<ruta>/cpu.stat

# --- ¿Son interrupciones? ---
mpstat -I SCPU -P ALL 1 5

# --- ¿Qué función? ---
sudo perf top -p <PID>

# --- ¿Qué pasó antes? ---
sar -u
sar -q
```

---

## 29. Preguntas de entrevista

<details>
<summary>El load average es 30 y el CPU está 95% idle. ¿Qué está pasando?</summary>

Lo más probable es que haya muchas tasks en estado `D`, que suman al load sin consumir CPU. Confirmaría con `ps` filtrando por estado, revisaría `wchan`, PSI de io, `iostat` y `dmesg`. Sospechosos: NFS, disco o SAN.

</details>

<details>
<summary>¿Por qué ps dice que un proceso usa 2% y top dice que usa 100%?</summary>

`ps` reporta el promedio de CPU sobre toda la vida del proceso. `top` reporta el consumo desde el último refresco.

</details>

<details>
<summary>¿Qué diferencia hay entre utilización y saturación?</summary>

Utilización es el porcentaje de tiempo que el CPU estuvo ocupado. Saturación es el trabajo que quiso correr y tuvo que esperar. Se ve en la run queue, PSI y `%wait`.

</details>

<details>
<summary>¿Cómo matas un proceso zombie?</summary>

No se mata, ya terminó. Hay que lograr que su padre haga `wait()`, o terminar al padre para que el zombie sea adoptado y recogido.

</details>

<details>
<summary>Una app en Kubernetes tiene latencia alta y el nodo está al 30% de CPU. ¿Qué revisas?</summary>

CPU throttling por `limits.cpu`. Mediría el delta de `nr_throttled` contra `nr_periods` en el cgroup del contenedor y lo correlacionaría con la latencia.

</details>

<details>
<summary>¿Qué es %steal?</summary>

Tiempo en el que el CPU virtual quería correr y el hypervisor estaba atendiendo otra cosa. Sostenido y alto apunta a overcommit, noisy neighbors o créditos agotados.

</details>

<details>
<summary>¿Diferencia entre context switch voluntario e involuntario?</summary>

El voluntario ocurre cuando la task se bloquea por un recurso no disponible. El involuntario, cuando el scheduler la desaloja. Muchos involuntarios sugieren competencia por CPU.

</details>

<details>
<summary>¿nice 19 limita un proceso a poco CPU?</summary>

No. Solo reduce su peso cuando hay competencia. Con el sistema libre puede usar 100% de un CPU. Para poner un techo se usa la quota de cgroups, por ejemplo `CPUQuota=` en systemd.

</details>

---

## 30. Glosario

| Término | Definición |
|---|---|
| **Affinity** | Conjunto de CPUs en los que una task puede correr |
| **Baseline** | Comportamiento normal medido, contra el que se compara |
| **cgroup** | Mecanismo del kernel para agrupar procesos y controlar sus recursos |
| **Context switch** | Cambio de la task que ocupa un CPU |
| **EEVDF** | Earliest Eligible Virtual Deadline First, scheduler desde Linux 6.6 |
| **CFS** | Completely Fair Scheduler, su antecesor |
| **IRQ** | Interrupt request de hardware |
| **Load average** | Promedio amortiguado de tasks en `R` y `D` |
| **NUMA** | Arquitectura con acceso no uniforme a memoria |
| **PSI** | Pressure Stall Information |
| **Run queue** | Cola de tasks listas para correr |
| **SMT** | Simultaneous Multithreading |
| **softirq** | Trabajo de interrupción diferido dentro del kernel |
| **Steal time** | Tiempo de CPU que el hypervisor no le dio a la VM |
| **Syscall** | Llamada de user space al kernel |
| **TGID / TID** | Thread Group ID / Thread ID |
| **Throttling** | Freno impuesto por quota o por temperatura |
| **Zombie** | Proceso terminado cuyo padre no ha recogido su exit status |

---

## 31. Referencias

### Documentación oficial

- [Red Hat: Monitoring and managing system status and performance (RHEL 9)](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html-single/monitoring_and_managing_system_status_and_performance/index)
- [Red Hat: Monitoring and managing system status and performance (RHEL 10)](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/monitoring_and_managing_system_status_and_performance/index)
- [Kernel Docs: The /proc Filesystem](https://docs.kernel.org/filesystems/proc.html)
- [Kernel Docs: CPU load](https://docs.kernel.org/admin-guide/cpu-load.html)
- [Kernel Docs: PSI, Pressure Stall Information](https://docs.kernel.org/accounting/psi.html)
- [Kernel Docs: Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Kernel Docs: CFS Bandwidth Control](https://docs.kernel.org/scheduler/sched-bwc.html)
- [Kernel Docs: Intel thermal throttle events](https://docs.kernel.org/admin-guide/thermal/intel_thermal_throttle.html)

### Man pages

- [pidstat(1)](https://man7.org/linux/man-pages/man1/pidstat.1.html)
- [mpstat(1)](https://man7.org/linux/man-pages/man1/mpstat.1.html)

### Artículos y tutoriales

- [Brendan Gregg: Linux Load Averages, Solving the Mystery](https://www.brendangregg.com/blog/2017-08-08/linux-load-averages.html)
- [Brendan Gregg: Performance Checklists for SREs](https://www.brendangregg.com/blog/2016-05-04/srecon2016-perf-checklists-for-sres.html)
- [Baeldung: How to Troubleshoot Invisible High Load Processes](https://www.baeldung.com/linux/invisible-process-high-load)
- [Baeldung: High CPU Usage of ksoftirqd Processes](https://www.baeldung.com/linux/ksoftirqd-processes-high-cpu)
- [Baeldung: Profiling Processes in Linux](https://www.baeldung.com/linux/profiling-processes)
- [Linuxize: How to Check CPU Usage in Linux](https://linuxize.com/post/how-to-check-cpu-usage-in-linux/)
- [Linuxize: vmstat Command in Linux](https://linuxize.com/post/vmstat-command-in-linux/)
- [Linux Handbook: View Linux System Resource Usage History](https://linuxhandbook.com/resource-usage-history/)
- [Linux Handbook: Using sar Command](https://linuxhandbook.com/sar-command/)
- [nixCraft: Linux pidstat Command](https://www.cyberciti.biz/open-source/command-line-hacks/linux-monitor-process-using-pidstat/)
- [GeeksforGeeks: mpstat Command in Linux with Examples](https://www.geeksforgeeks.org/linux-unix/mpstat-command-in-linux-with-examples/)

---

> Los umbrales de este documento son heurísticas de campo. Calíbralos contra el baseline de cada sistema.
