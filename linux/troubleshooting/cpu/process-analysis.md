# Análisis de procesos y consumo de CPU en Linux

> Guía de ingeniería, de los fundamentos del scheduler hasta el troubleshooting en producción, con `uptime`, `top`, `ps`, `mpstat`, `pidstat` y herramientas avanzadas. Cubre **RHEL y derivados** (Rocky, AlmaLinux, CentOS Stream, Oracle Linux, Fedora) y **Debian y derivados** (Ubuntu, Mint, Kali).

![Linux](https://img.shields.io/badge/Linux-Performance-FCC624?logo=linux&logoColor=black)
![RHEL](https://img.shields.io/badge/RHEL-8%20%7C%209%20%7C%2010-EE0000?logo=redhat&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-11%20%7C%2012%20%7C%2013-A81D33?logo=debian&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04%20%7C%2024.04-E95420?logo=ubuntu&logoColor=white)
![Nivel](https://img.shields.io/badge/Nivel-B%C3%A1sico%20a%20avanzado-blue)

Parte de **linux-engineering-notes**, por Gerardo Arévalo Carranza.

> **Versión con comandos comentados.** Mismo contenido que `process-analysis.md`. Cada caja de comandos lleva un título y un comentario con `#` que explica qué hace cada comando.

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
# === Título: Política de scheduling de un proceso ===

# Muestra la política (SCHED_OTHER, FIFO, RR...) y la prioridad de un PID
chrt -p <PID>
# Lista los rangos de prioridad que soporta cada política en este kernel
chrt -m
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

> **Sobre `%nice`:** solo incluye tiempo de user space de tasks con nice **positivo** (1 a 19). Una task con nice negativo se contabiliza en `us` / `%usr`. Se puede comprobar con un loop fijado a un CPU: con `nice -n 10` sube `%nice` y con `sudo nice -n -10` sube `%usr`.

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

> Los nombres y la disponibilidad de los paquetes cambian entre versiones y repositorios. Verifica en tu release con `dnf info <paquete>` o `apt-cache policy <paquete>` antes de meterlos en automatización.

### 4.2 Instalación en RHEL y derivados

```bash
# === Título: Instalar herramientas de análisis en RHEL y derivados ===

# Instala procps-ng (ps, top), sysstat (mpstat, pidstat, sar), perf, strace,
# herramientas eBPF (bcc-tools, bpftrace), kernel-tools (turbostat), sensores y psmisc
sudo dnf install -y procps-ng sysstat perf strace bcc-tools bpftrace \
                    kernel-tools lm_sensors psmisc
# Habilita y arranca ahora la recolección histórica de sysstat (la que lee sar)
sudo systemctl enable --now sysstat
```

`stress-ng` y `htop` pueden requerir repositorios adicionales (AppStream o EPEL, según versión).

### 4.3 Instalación en Debian

```bash
# === Título: Instalar herramientas de análisis en Debian ===

# Actualiza el índice de paquetes disponibles
sudo apt update
# Instala procps, sysstat, perf (linux-perf), strace, eBPF (bpfcc-tools, bpftrace),
# herramientas de frecuencia (linux-cpupower), sensores, psmisc, stress-ng (labs) y htop
sudo apt install -y procps sysstat linux-perf strace bpfcc-tools bpftrace \
                    linux-cpupower lm-sensors psmisc stress-ng htop
```

### 4.4 Instalación en Ubuntu

```bash
# === Título: Instalar herramientas de análisis en Ubuntu ===

# Actualiza el índice de paquetes disponibles
sudo apt update
# Instala las mismas herramientas; perf y turbostat vienen en linux-tools del kernel en uso
sudo apt install -y procps sysstat "linux-tools-$(uname -r)" strace bpfcc-tools \
                    bpftrace lm-sensors psmisc stress-ng htop
```

### 4.5 Activar la recolección histórica

En Debian y Ubuntu, sysstat puede venir instalado pero **sin recolectar**:

```bash
# === Título: Activar la recolección de sysstat en Debian y Ubuntu ===

# Cambia ENABLED=... por ENABLED="true" para que el paquete recolecte datos
sudo sed -i 's/^ENABLED=.*/ENABLED="true"/' /etc/default/sysstat
# Habilita el servicio al arranque y lo inicia ahora
sudo systemctl enable --now sysstat
```

Verificación en cualquier familia:

```bash
# === Título: Verificar que sysstat está recolectando datos ===

# Estado del servicio de sysstat
systemctl status sysstat
# Confirma que existe el timer que dispara la recolección periódica
systemctl list-timers | grep -i sysstat
# Muestra el uso de CPU del día; si hay filas con hora, ya hay datos
sar -u
```

### 4.6 Activar PSI si no está disponible

Si `/proc/pressure/cpu` no existe o no se puede leer, el kernel puede tener PSI deshabilitado por default. Requiere reboot.

```bash
# === Título: Activar PSI (Pressure Stall Information) en el kernel ===

# RHEL y derivados
# Agrega el parámetro psi=1 a todos los kernels instalados (requiere reboot)
sudo grubby --update-kernel=ALL --args="psi=1"

# Debian / Ubuntu: agregar psi=1 a GRUB_CMDLINE_LINUX en /etc/default/grub
# Abre el archivo de GRUB con el editor configurado
sudoedit /etc/default/grub
# Regenera la configuración de GRUB con el cambio (requiere reboot)
sudo update-grub
```

---

## 5. Reconocimiento del hardware

Antes de interpretar cualquier porcentaje, hay que saber sobre qué máquina se está parado.

```bash
# === Título: Reconocimiento del hardware y del entorno ===

# CPUs lógicos disponibles para el proceso actual (denominador del load average)
nproc
# Modelo, sockets, cores, threads, caches y NUMA
lscpu
# Topología por CPU lógico: a qué core, socket y nodo pertenece cada uno
lscpu -e
# Detecta si corre en una VM o contenedor (none, kvm, vmware, microsoft, docker...)
systemd-detect-virt
# Distribución y versión
cat /etc/os-release
# Versión del kernel
uname -r
# Tipo de cgroup: cgroup2fs = v2 unificado, tmpfs = v1 o híbrido
stat -fc %T /sys/fs/cgroup
# Qué hay montado realmente (stat no distingue v1 de híbrido)
findmnt -t cgroup,cgroup2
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
# === Título: uptime y load average ===

# Hora, tiempo encendido, usuarios y load average de 1, 5 y 15 min
uptime
# Tiempo encendido en formato legible
uptime -p
# Fecha y hora del último arranque
uptime -s
# Load average crudo, tasks runnable/totales y último PID creado
cat /proc/loadavg
# Load + quién está conectado y qué ejecuta
w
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

Normaliza por la **capacidad efectiva del ámbito que estás evaluando**. En un host o VM sin restricciones, esa capacidad suele coincidir con `nproc`, pero no siempre:

| Escenario | Qué pasa | Denominador o métrica adecuada |
|---|---|---|
| Host o VM sin restricciones | Load y `nproc` hablan del mismo conjunto de CPUs | `nproc` |
| Shell o proceso con CPU affinity | `nproc` baja, pero el load sigue siendo de todo el sistema | CPUs online del sistema: `getconf _NPROCESSORS_ONLN` |
| Contenedor con cpuset | `nproc` refleja el cpuset, `/proc/loadavg` normalmente muestra el load del host | No dividir uno entre otro. Usar `cpu.pressure` del cgroup |
| Contenedor con quota (`cpu.max`) | `nproc` puede mostrar muchos más CPUs de los que la quota permite usar | quota / period, más `nr_throttled` y `cpu.pressure` |

> Los umbrales de load/CPU de esta sección son **orientativos, no reglas universales**. Y aunque conozcas la quota de un contenedor, el load del host no se convierte en una métrica de saturación de ese contenedor: para eso está el PSI de su cgroup.

Para un host sin restricciones:

```bash
# === Título: Load average normalizado por CPU ===

# Divide los tres promedios entre nproc para obtener load por CPU lógico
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
# === Título: Observar y desglosar el load average ===

# Observar la evolución
# Repite cat /proc/loadavg cada 2 s para ver la tendencia
watch -n 2 cat /proc/loadavg

# Contar quién compone el load en este momento, por estado
# Cuenta threads en R (runnable) y D (espera no interrumpible), que son los que suman al load
ps -eLo state= | awk '$1 ~ /^[RD]/ {c[substr($1,1,1)]++} END {for (s in c) print s, c[s]}'
```

---

## 7. top

### 7.1 Invocación

```bash
# === Título: Invocaciones habituales de top ===

# Modo interactivo
top
# Ordenado por uso de CPU
top -o %CPU
# Ordenado por uso de memoria
top -o %MEM
# Refresco cada segundo
top -d 1
# Solo los PIDs indicados
top -p 1234,5678
# Solo los procesos de un usuario
top -u nginx
# Muestra los threads de un proceso
top -H -p 1234
# Muestra la command line completa
top -c
# Modo batch: 2 muestras con 2 s de intervalo, líneas de hasta 200 caracteres
top -b -n 2 -d 2 -w 200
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
| `st` sostenido y superior al baseline | Posible contención en el hypervisor o el proveedor cloud. No hay un valor mínimo "seguro": importa el impacto en la app | Métricas de virtualización, latencia de la app |
| `id` alto y app lenta | Un core saturado, throttling, locks, dependencia externa | `mpstat -P ALL 1`, PSI, `cpu.stat` |
| `zombie` creciendo | Padre que no hace `wait()` | `ps -eo pid,ppid,stat,cmd` |

### 7.5 Práctica

```bash
# === Título: Capturar evidencia con top en modo batch ===

# Evidencia: solo la segunda muestra
# Toma 2 muestras, descarta la primera (poco confiable) y muestra las 35 primeras líneas de la segunda
top -b -d 2 -n 2 -w 200 | awk '/^top -/{n++} n==2' | head -35

# Los 10 threads más costosos de un proceso
# Igual, pero por thread (-H) de un PID: cabecera + 10 threads
top -b -H -d 2 -n 2 -p <PID> -w 200 | awk '/^top -/{n++} n==2' | head -17
```

### 7.6 %CPU por proceso vs. %CPU global

Son porcentajes con denominadores distintos. En una máquina de 8 CPUs lógicos, con un proceso de 4 threads ocupados al máximo y nada más corriendo:

| Dónde lo lees | Valor | Denominador |
|---|---|---|
| Fila del proceso en `top` (Irix mode, default) | 400% | Un CPU lógico |
| Cada thread en `top -H` | ~100% | Un CPU lógico |
| Fila del proceso tras presionar `I` (Solaris mode) | 50% | Los 8 CPUs |
| Línea `%Cpu(s)` del header | ~50% ocupado | Los 8 CPUs |

Por lo tanto, `400%` no significa que el servidor esté saturado, y un header en `50%` no significa que la app tenga margen: si la app solo puede usar 4 threads, ya llegó a su techo.

---

## 8. ps

### 8.1 Sintaxis

`ps` acepta tres estilos: UNIX (con guion), BSD (sin guion) y GNU (doble guion).

```bash
# === Título: Los tres estilos de ps ===

# UNIX: todos los procesos, formato completo
ps -ef
# BSD: todos los procesos, con %CPU y %MEM
ps aux
# Incluye threads (LWP)
ps -eLf
# Árbol de procesos padre-hijo
ps -ef --forest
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
# === Título: Recetario de ps ===

# Top 15 por CPU
# Procesos ordenados por %CPU (promedio de vida) con columnas útiles; 16 líneas = cabecera + 15
ps -eo pid,ppid,user,stat,ni,psr,%cpu,%mem,etime,time,args --sort=-%cpu | head -16

# Top 15 por CPU acumulado
# Ordena por CPU total consumido desde que nació el proceso
ps -eo pid,user,time,etime,args --sort=-time | head -16

# Threads de un proceso
# Un renglón por thread de un PID, con el CPU donde corrió (psr)
ps -L -p <PID> -o pid,tid,psr,stat,%cpu,time,comm --sort=-%cpu

# Procesos con más threads
# Ordena por número de threads (nlwp)
ps -eo pid,user,nlwp,comm --sort=-nlwp | head

# Procesos en estado D y dónde esperan
# Filtra los que están en espera no interrumpible y muestra la función del kernel donde esperan (wchan)
ps -eo state,pid,user,wchan:32,args | awk '$1 ~ /^D/'

# Zombies y su padre
# Filtra los zombies (Z) e imprime su PPID, que es el proceso a corregir
ps -eo pid,ppid,stat,user,args | awk '$3 ~ /^Z/'

# Cuándo arrancó un proceso
# Fecha de arranque (lstart) y tiempo de vida (etime) de un PID
ps -p <PID> -o pid,lstart,etime,args

# A qué unidad de systemd pertenece
# Unidad de systemd y cgroup al que pertenece el PID
ps -p <PID> -o pid,unit,cgroup

# %CPU agregado por usuario (promedios de vida)
# Suma el %CPU de cada usuario y ordena de mayor a menor
ps -eo user:20,%cpu --no-headers \
  | awk '{c[$1]+=$2} END {for (u in c) printf "%-20s %7.1f%%\n", u, c[u]}' \
  | sort -k2 -nr

# Procesos con política real time
# Filtra los que usan SCHED_FIFO (FF) o SCHED_RR (RR)
ps -eo pid,cls,rtprio,user,comm | awk '$2=="FF" || $2=="RR"'
```

### 8.5 Herramientas hermanas

```bash
# === Título: Herramientas hermanas de ps ===

# PID y command line de los procesos cuyo nombre coincide
pgrep -a nginx
# Árbol de ancestros y descendientes de un PID, con argumentos
pstree -aps <PID>
# Directorio de trabajo actual del proceso
pwdx <PID>
```

---

## 9. mpstat

### 9.1 Uso

```bash
# === Título: Uso de mpstat ===

# Promedio de todos los CPUs desde el arranque
mpstat
# Global: 5 muestras de 1 s
mpstat 1 5
# Un renglón por CPU lógico, 5 muestras de 1 s
mpstat -P ALL 1 5
# Solo los CPUs 0 y 3, cada 1 s
mpstat -P 0,3 1
# Interrupciones totales por segundo, por CPU
mpstat -I SUM -P ALL 1
# Softirqs por tipo (NET_RX, TIMER, BLOCK...) y por CPU
mpstat -I SCPU -P ALL 1
# Estadísticas por nodo NUMA
mpstat -N ALL 1
# 3 muestras en formato JSON (para scripts o dashboards)
mpstat -o JSON 1 3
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
# === Título: Detectar CPUs casi saturados con mpstat ===

# CPUs con menos de 10% idle en el promedio de 5 s
# Promedia 5 s por CPU y lista los que tienen %idle menor a 10 (LC_ALL=C fija el formato de salida)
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
# === Título: Recetario de pidstat ===

# Procesos con actividad, cada 1 s
pidstat 1
# CPU de un PID
pidstat -u -p <PID> 1
# CPU desglosado por thread de un PID
pidstat -t -p <PID> 1
# Context switches voluntarios e involuntarios de un PID
pidstat -w -p <PID> 1
# Context switches por thread
pidstat -wt -p <PID> 1
# I/O de disco por proceso
pidstat -d 1
# Page faults y memoria de un PID
pidstat -r -p <PID> 1
# Procesos cuyo nombre coincide con java o nginx, con command line completa
pidstat -u -l -C "java|nginx" 1
# CPU + memoria + I/O de un PID en una sola línea por muestra (formato para parsear)
pidstat -urd -h -p <PID> 1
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
| `%wait` alto | **Tiempo esperando CPU** estando lista para correr. No es espera de I/O y no tiene relación con `%iowait` |
| `CPU` cambia seguido | Migraciones entre CPUs |
| `cswch/s` alto | Se bloquea seguido: I/O o locks |
| `nvcswch/s` alto | La desalojan seguido: competencia por CPU |
| `majflt/s` alto | Lee páginas de disco: sospecha de memoria |
| `iodelay` alto | Pasa tiempo esperando block I/O o swap-in |

### 10.4 Práctica: capturar un proceso durante 5 minutos

```bash
# === Título: Capturar un proceso durante 5 minutos ===

# 60 muestras de 5 s con hora ISO, por thread, mostradas en pantalla y guardadas en un log
S_TIME_FORMAT=ISO pidstat -u -t -p <PID> 5 60 | tee "pidstat_<PID>_$(date +%F_%H%M).log"
```

### 10.5 Ejemplo: relacionar %wait, threads y saturación

Escenario ilustrativo: VM de 2 CPUs y una app con 4 workers que quieren CPU todo el tiempo.

```bash
# === Título: Relacionar %wait, threads y saturación ===

# Una muestra de 5 s por thread: busca %wait alto en cada uno
pidstat -u -t -p <PID> 5 1
# Presión de CPU del sistema: ¿cuánto tiempo hubo tasks esperando?
cat /proc/pressure/cpu
# Confirma con la run queue (columna r) durante 5 s
vmstat 1 5
```

```text
     TGID       TID    %usr %system  %guest   %wait    %CPU   CPU  Command
    28471         -  196.00    3.00    0.00    ...    199.00     0  app
        -     28473   49.00    1.00    0.00   49.00   50.00     0  |__worker-1
        -     28474   49.00    1.00    0.00   50.00   50.00     1  |__worker-2
        -     28475   49.00    0.50    0.00   50.00   49.50     0  |__worker-3
        -     28476   49.00    0.50    0.00   49.00   49.50     1  |__worker-4
```

Cómo se lee:

1. **El proceso usa ~200%**, que es toda la capacidad de una máquina de 2 CPUs.
2. **Cada thread usa ~50%.** Visto de forma aislada parece poco.
3. **Cada thread pasa ~50% en `%wait`.** La otra mitad del tiempo estaba listo para correr y no tenía CPU.
4. **Confirmación:** `r` en `vmstat` se mantiene alrededor de 4 o más y PSI `some` de CPU está alto.

Conclusión: los threads no son "ligeros", están **compitiendo**. Subir el número de workers empeoraría la situación. Si esos mismos threads mostraran 50% de CPU con `%wait` cercano a 0, la hipótesis sería otra: I/O, locks o falta de trabajo.

---

## 11. Herramientas complementarias

### 11.1 vmstat

```bash
# === Título: vmstat ===

# La primera línea es el promedio desde el boot
vmstat 1
# Versiones recientes de procps-ng: -y omite esa primera línea
vmstat -y 1 5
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
# === Título: iostat para confirmar o descartar disco ===

# Estadísticas extendidas por dispositivo (-x), sin los que están inactivos (-z): latencias
# (r_await, w_await), cola (aqu-sz) y %util; 5 muestras de 1 s
iostat -xz 1 5
```

### 11.3 free

Memory pressure se disfraza de problema de CPU (reclaim, `kswapd`, swapping):

```bash
# === Título: Memoria y presión de memoria ===

# Memoria total, usada, libre y disponible en formato legible
free -h
# PSI de memoria: tiempo perdido esperando memoria
cat /proc/pressure/memory
```

### 11.4 dmesg y journalctl

```bash
# === Título: Mensajes del kernel (dmesg y journalctl) ===

# Últimos 50 mensajes del kernel con fecha legible
sudo dmesg -T | tail -50
# Mensajes del kernel de nivel warning o peor en la última hora
sudo journalctl -k -p warning --since "1 hour ago"
# Busca lockups, stalls de RCU, tasks colgadas, errores MCE y eventos térmicos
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
# === Título: taskset, chrt y lsof ===

# CPUs en los que el proceso tiene permitido correr (affinity)
taskset -cp <PID>
# Política y prioridad de scheduling
chrt -p <PID>
# Archivos y sockets abiertos por el proceso
sudo lsof -p <PID>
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
# === Título: Calcular el uso de CPU a mano desde /proc/stat ===

# Primera lectura de los contadores acumulados (user nice system idle iowait irq softirq steal)
read -r _ u1 n1 s1 i1 w1 q1 sq1 st1 _ < /proc/stat
# Espera 2 s para tener un intervalo de medición
sleep 2
# Segunda lectura de los mismos contadores
read -r _ u2 n2 s2 i2 w2 q2 sq2 st2 _ < /proc/stat

# Delta de tiempo ocioso (idle + iowait)
idle=$(( (i2 + w2) - (i1 + w1) ))
# Delta de tiempo total de todos los estados
total=$(( (u2+n2+s2+i2+w2+q2+sq2+st2) - (u1+n1+s1+i1+w1+q1+sq1+st1) ))
# Porcentaje usado = (total - idle) / total
echo "CPU usado: $(( 100 * (total - idle) / total ))%"
```

> La propia documentación del kernel advierte que la contabilidad de `/proc/stat` puede ser engañosa en ciertos casos, por ejemplo con cargas que corren en ráfagas entre timer ticks. Si los números no cuadran con el síntoma, valida con `perf` y PSI.

---

## 13. PSI: Pressure Stall Information

Disponible desde el kernel 4.20. Mide **cuánto tiempo se perdió esperando un recurso**, que es una señal de saturación mucho más directa que el load average.

```bash
# === Título: Leer PSI (Pressure Stall Information) ===

# Presión de CPU: líneas some y full con avg10, avg60, avg300 y total
cat /proc/pressure/cpu
# Presión de memoria
cat /proc/pressure/memory
# Presión de I/O
cat /proc/pressure/io
```

```text
some avg10=43.21 avg60=38.10 avg300=12.55 total=98234123
full avg10=0.00 avg60=0.00 avg300=0.00 total=0
```

| Campo | Significado |
|---|---|
| `some` | % del tiempo en que al menos algunas tasks estuvieron detenidas por el recurso |
| `full` | % del tiempo en que todas las tasks no idle del ámbito medido estuvieron detenidas a la vez. Su lectura depende del ámbito, ver abajo |
| `avg10`, `avg60`, `avg300` | Promedios sobre 10, 60 y 300 segundos |
| `total` | Tiempo acumulado en microsegundos |

### PSI global vs. PSI por cgroup

| | Global | Por cgroup (v2) |
|---|---|---|
| Ruta | `/proc/pressure/cpu` | `/sys/fs/cgroup/<ruta>/cpu.pressure` |
| Ámbito | Todo el sistema | Solo las tasks de ese cgroup y sus descendientes |
| `some` para CPU | Hubo tasks del sistema esperando CPU | Hubo tasks del grupo esperando CPU |
| `full` para CPU | **No está definido.** Desde Linux 5.13 se reporta en cero por compatibilidad: no lo interpretes | **Sí es significativo:** ninguna task no idle del grupo pudo avanzar, por ejemplo por competencia con otros grupos o por su quota |

Un PSI global bajo no descarta que un servicio específico esté bajo presión. Si investigas un servicio, lee el `cpu.pressure` de su cgroup.

```bash
# === Título: Comparar la presión de CPU, memoria e I/O ===

# Comparar los tres recursos de un vistazo
# Imprime solo la línea some de cada recurso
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

Como referencia general, RHEL 8 suele arrancar en v1, mientras que RHEL 9 y 10, Debian 11+ y Ubuntu 22.04+ suelen arrancar en v2. **No lo des por hecho:** depende de la distribución, la versión, la versión de systemd, los parámetros de arranque y, en cloud o Kubernetes, de la imagen. Verifica en el host que estás diagnosticando:

```bash
# === Título: Detectar la versión de cgroup en uso ===

# cgroup2fs = v2 unificado; tmpfs = v1 o híbrido
stat -fc %T /sys/fs/cgroup
# Lista lo que está montado realmente como cgroup v1 y/o v2
findmnt -t cgroup,cgroup2
```

### 14.3 Medir el throttling

Los contadores son acumulados, así que lo útil es el delta:

```text
% frenado = Δnr_throttled / Δnr_periods × 100
```

```bash
# === Título: Medir el throttling de un servicio (cgroup v2) ===

# Ruta del cpu.stat del servicio (reemplaza <servicio>)
f=/sys/fs/cgroup/system.slice/<servicio>.service/cpu.stat
# Primera foto: periodos transcurridos (p1) y periodos frenados (t1)
read -r p1 t1 < <(awk '$1=="nr_periods"{p=$2} $1=="nr_throttled"{t=$2} END{print p+0, t+0}' "$f")
# Ventana de medición de 10 s
sleep 10
# Segunda foto
read -r p2 t2 < <(awk '$1=="nr_periods"{p=$2} $1=="nr_throttled"{t=$2} END{print p+0, t+0}' "$f")
# Porcentaje de periodos frenados = delta throttled / delta periods x 100
awk -v p=$((p2-p1)) -v t=$((t2-t1)) \
  'BEGIN {if (p>0) printf "%.1f%% de periodos frenados\n", 100*t/p; else print "sin periodos en la muestra"}'
```

> **Qué mide y qué no:** este indicador es la proporción de periodos *afectados* por throttling. No es el porcentaje de tiempo frenado ni el CPU que se dejó de recibir, así que dos servicios con el mismo valor pueden tener impactos muy distintos. Para estudiar la duración del freno, mide también el delta de `throttled_usec` (v2, microsegundos) o `throttled_time` (v1, nanosegundos) y correlaciónalo con la latencia.

Rangos **heurísticos**, para priorizar la investigación. No son umbrales oficiales del kernel:

| % de periodos frenados | Lectura orientativa |
|---|---|
| < 1% | Normal |
| 1 a 5% | Vigilar latencia p99 |
| 5 a 25% | Límite probablemente corto |
| > 25% | Muy probable causa del incidente |

### 14.4 systemd

```bash
# === Título: systemd y recursos de CPU ===

# Top de cgroups/unidades por consumo
systemd-cgtop
# Estado de la unidad
systemctl status <servicio>
# Quota, peso y CPU acumulado (en ns) configurados para la unidad
systemctl show <servicio> -p CPUQuotaPerSecUSec -p CPUWeight -p CPUUsageNSec
# Cambia la quota a 150% solo hasta el próximo reinicio (--runtime)
sudo systemctl set-property --runtime <servicio> CPUQuota=150%
```

### 14.5 Contenedores

```bash
# === Título: CPU en contenedores ===

# Consumo de CPU y memoria por contenedor (podman), una sola lectura
podman stats --no-stream
# Procesos dentro de un contenedor (podman)
podman top <contenedor>
# Consumo por contenedor (docker), una sola lectura
docker stats --no-stream
# Procesos dentro de un contenedor (docker)
docker top <contenedor>
# Pods ordenados por CPU en todos los namespaces; requiere metrics-server
kubectl top pods -A --sort-by=cpu
```

### 14.6 Caso práctico: servicio Java con throttling

**Síntoma:** `payments.service` (nombre de ejemplo) tiene picos de latencia p99. El host está al 30% de CPU.

**1. Ubicar el cgroup del proceso (v2)**

```bash
# === Título: Caso Java, paso 1: ubicar el cgroup y su límite ===

# PID principal del servicio según systemd
PID=$(systemctl show payments.service -p MainPID --value)
# Ruta del cgroup v2 del proceso (campo 3 de la línea "0::")
CG=/sys/fs/cgroup$(awk -F: '$1=="0"{print $3}' "/proc/$PID/cgroup")
# Límite configurado: "quota period" en microsegundos
cat "$CG/cpu.max"
```

```text
200000 100000      # 200 ms de CPU por cada 100 ms: el equivalente a 2 CPUs
```

**2. Medir el freno durante 30 segundos**

```bash
# === Título: Caso Java, paso 2: medir el throttling durante 30 s ===

# Función que lee periodos transcurridos y periodos frenados del cpu.stat
snap() { awk '$1=="nr_periods"{p=$2} $1=="nr_throttled"{t=$2} END{print p+0, t+0}' "$CG/cpu.stat"; }
# Foto inicial, espera 30 s y foto final
read -r p1 t1 < <(snap); sleep 30; read -r p2 t2 < <(snap)
# Porcentaje de periodos frenados en la ventana
awk -v p=$((p2-p1)) -v t=$((t2-t1)) 'BEGIN{if (p>0) printf "%.1f%% de periodos frenados\n", 100*t/p; else print "sin periodos"}'
# Presión de CPU del cgroup (some y full)
cat "$CG/cpu.pressure"
```

```text
41.3% de periodos frenados
```

**3. Ver qué está gastando la quota**

```bash
# === Título: Caso Java, paso 3: ver qué threads gastan la quota ===

# CPU por thread del proceso, 10 muestras de 1 s
pidstat -t -p "$PID" 1 10
```

Con 16 threads activos a la vez, una quota de 200 ms se puede agotar en unos 12.5 ms de reloj. El servicio queda frenado el resto del periodo, unos 87 ms, aunque el promedio de CPU se vea moderado.

**4. Distinguir quién la consume**

- Threads de la aplicación: tráfico, un endpoint costoso o un loop. Sigue con [17.5](#175-stacks-por-lenguaje).
- Threads `GC Thread#N` o `G1 ...`: revisa GC logs, heap y número de GC threads.
- Threads `C1` / `C2 CompilerThread`: compilación JIT, típica después de un restart.
- Verifica cuántos CPUs cree tener la JVM: `jcmd <PID> VM.info`. Pools y GC se dimensionan con ese valor.

**5. Actuar y verificar**

Según la causa: corregir el código, ajustar pools o GC threads, evaluar `-XX:ActiveProcessorCount=<N>` o subir `CPUQuota`. Aplica un cambio a la vez y repite el paso 2. El éxito se demuestra con **menos periodos frenados y mejor p99**, no solo con uno de los dos.

---

## 15. Interrupciones y softirqs

Cuando hay demasiadas softirqs, el kernel delega parte del trabajo a los threads `ksoftirqd/N`, uno por CPU. Verlos arriba en `top` es la pista.

```bash
# === Título: Softirqs e interrupciones por CPU ===

# Softirqs por tipo (NET_RX, TIMER, BLOCK, RCU...) y por CPU, refresco cada 1 s
mpstat -I SCPU -P ALL 1
# Contadores de softirqs en vivo; -d resalta lo que cambia entre refrescos
watch -d -n 1 cat /proc/softirqs
# Contadores de interrupciones de hardware por CPU en vivo
watch -d -n 1 cat /proc/interrupts
# Estado del servicio que reparte las IRQs entre CPUs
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
# === Título: Frecuencia y thermal throttling del CPU ===

# Contadores térmicos (Intel, desde el boot)
# Muestra cuántas veces el CPU redujo su frecuencia por temperatura (archivo: valor)
grep . /sys/devices/system/cpu/cpu*/thermal_throttle/*_throttle_count

# Frecuencia real, C-states y temperatura
# Reporta frecuencia efectiva, estados de energía y temperatura cada 5 s
sudo turbostat --interval 5

# Sensores
# Temperaturas y ventiladores leídos por lm-sensors
sensors

# Governor actual
# Cuenta cuántos CPUs usan cada governor de frecuencia (performance, powersave...)
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor | sort | uniq -c
```

En una VM estos datos normalmente no están expuestos.

---

## 17. Profiling y tracing

Cuando ya sabes **quién** consume, toca averiguar **por qué**.

### 17.1 perf

```bash
# === Título: perf: del CPU al nivel de función ===

# Resumen de contadores de todo el sistema durante 10 s (context switches, migraciones, ciclos)
sudo perf stat -a -- sleep 10
# Lo mismo, solo para un proceso
sudo perf stat -p <PID> -- sleep 10
# Funciones que más CPU consumen, en vivo
sudo perf top -p <PID>
# Muestrea 30 s a 99 Hz guardando los call stacks (-g)
sudo perf record -F 99 -g -p <PID> -- sleep 30
# Abre el reporte interactivo del muestreo guardado (perf.data)
sudo perf report
```

### 17.2 Flame graphs

```bash
# === Título: Generar un flame graph ===

# Descarga las herramientas de Brendan Gregg
git clone https://github.com/brendangregg/FlameGraph
# Muestrea todo el sistema (-a) 30 s a 99 Hz con stacks
sudo perf record -F 99 -a -g -- sleep 30
# Convierte las muestras en un SVG interactivo (cpu.svg)
sudo perf script | ./FlameGraph/stackcollapse-perf.pl | ./FlameGraph/flamegraph.pl > cpu.svg
```

Cómo leerlos: el **ancho** de cada caja es la proporción de muestras, el eje vertical es la profundidad del stack y el eje horizontal **no** es tiempo.

### 17.3 strace

```bash
# === Título: strace: resumen de syscalls (alto impacto) ===

# Cuenta syscalls y tiempo por syscall del proceso y sus threads durante 15 s; frena la app
sudo timeout -s INT 15 strace -c -f -p <PID>
```

> `strace` puede degradar fuertemente al proceso observado. En producción, úsalo con ventana corta y autorización.

### 17.4 eBPF

> BCC y bpftrace requieren soporte en el kernel (eBPF y, según la herramienta, BTF o kernel headers), privilegios (root o capabilities como `CAP_BPF` y `CAP_PERFMON`) y versiones compatibles. Secure Boot con kernel lockdown o un contenedor sin privilegios pueden bloquearlos. Pruébalos antes de necesitarlos en un incidente.

```bash
# === Título: eBPF: procesos efímeros, run queue y context switches ===

# Procesos de vida corta
# Muestra cada proceso nuevo (exec) que se lanza, incluso los que duran milisegundos
sudo execsnoop-bpfcc                         # Debian / Ubuntu
sudo /usr/share/bcc/tools/execsnoop          # RHEL y derivados

# Latencia en la run queue
# Histograma de cuánto esperan las tasks para obtener CPU: 1 reporte de 10 s
sudo runqlat-bpfcc 10 1                      # Debian / Ubuntu
sudo /usr/share/bcc/tools/runqlat 10 1       # RHEL y derivados

# Context switches por proceso
# Cuenta los context switches por nombre de proceso hasta que presiones Ctrl+C
sudo bpftrace -e 'tracepoint:sched:sched_switch { @[comm] = count(); }'
```

### 17.5 Stacks por lenguaje

#### Java: del thread caliente al stack trace

`top -H` muestra el TID en **decimal**. El campo `nid` de `jstack` identifica ese mismo thread nativo, pero su representación puede variar según la implementación y la versión de la JVM. **Revisa el formato en tu thread dump antes de convertir.**

| Formato en el dump | Ejemplo para el TID 28473 |
|---|---|
| Hexadecimal, habitual en muchos dumps de HotSpot | `nid=0x6f39` |
| Decimal, observado por ejemplo en OpenJDK 21 | `nid=28473` |

Conversión: `printf '0x%x\n' 28473` devuelve `0x6f39`, y `printf '%d\n' 0x6f39` devuelve `28473`. El siguiente comando busca ambos formatos:

```bash
# === Título: Java: del thread caliente al stack trace ===

# PID de la JVM (reemplaza <PID>)
PID=<PID>
# Identifica el TID caliente (en decimal) con el thread más consumidor
top -H -p "$PID"
# Reemplaza por el TID observado
TID=28473
# Convierte el TID a hexadecimal con prefijo 0x (formato habitual de nid)
HEX=$(printf '0x%x' "$TID")

# jstack debe ejecutarse con el mismo usuario que la JVM
# Vuelca los stacks y busca el thread por nid en hexadecimal o decimal; 30 líneas de contexto
sudo -u <usuario_jvm> jstack "$PID" | grep -E -A 30 "nid=($HEX|$TID)([^0-9a-fx]|$)"
```

> Si la JVM corre en un contenedor, el TID del host y el del contenedor son distintos. La equivalencia está en la línea `NSpid` de `/proc/<PID>/task/<TID_host>/status`.

> `jstack` requiere que la JVM llegue a un punto donde pueda volcar los stacks. Toma 3 o más dumps separados por unos segundos: uno solo no demuestra que un thread esté en loop.

#### Python (requiere py-spy)

```bash
# === Título: Python: perfilar un proceso con py-spy ===

# Vista tipo top de las funciones Python que más CPU usan
sudo py-spy top --pid <PID>
# Imprime el stack actual de cada thread, una sola vez
sudo py-spy dump --pid <PID>
```

### 17.6 Cuándo usar perf, strace o eBPF

| Pregunta | Herramienta | Cómo observa | Impacto en producción |
|---|---|---|---|
| ¿En qué funciones se va el CPU? | `perf record`, `perf top` | Muestreo | Generalmente bajo a 49-99 Hz. Sube con la frecuencia, los stacks y el número de CPUs |
| ¿Qué syscalls hace y cuáles fallan? | `strace` | ptrace: detiene al proceso en cada syscall | **Alto.** Puede frenar la app de forma drástica. Último recurso y con ventana corta |
| ¿Quién crea procesos efímeros? | `execsnoop` (eBPF) | Evento por cada `exec` | Bajo, salvo tasas de eventos muy altas |
| ¿Cuánto esperan las tasks por CPU? | `runqlat` (eBPF) | Eventos del scheduler | Bajo a medio. Puede ser notable con muchos context switches |

Regla práctica: empieza por contadores (`pidstat`, PSI), sigue con muestreo (`perf`), usa eBPF para una pregunta concreta y deja `strace` para cuando lo anterior no alcance.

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
# === Título: Recetario de sar ===

# CPU de hoy
sar -u
# CPU por cada CPU lógico
sar -P ALL
# Load average y longitud de la run queue
sar -q
# Creación de tasks y context switches por segundo
sar -w
# CPU del día 15, datos en RHEL
sar -u -f /var/log/sa/sa15
# CPU del día 15, datos en Debian / Ubuntu
sar -u -f /var/log/sysstat/sa15
# Por CPU, solo la ventana 02:30 a 03:30 del día 15
sar -P ALL -s 02:30:00 -e 03:30:00 -f /var/log/sa/sa15
```

### 18.3 Resolución

El intervalo de recolección suele ser de 10 minutos, así que un spike de 90 segundos se diluye en el promedio. Para un incidente recurrente, captura con mayor resolución:

```bash
# === Título: Captura de sar con mayor resolución ===

# 5 segundos por 1 hora
# Graba 720 muestras cada 5 s (1 hora) en un archivo binario, en segundo plano y sin ruido en pantalla
nohup sar -o "$HOME/incidente_$(date +%F_%H%M).sar" 5 720 >/dev/null 2>&1 &
```

---

## 19. Árbol de decisión

```mermaid
flowchart TD
    A[El servidor o la app están lentos] --> B{¿Load mayor que la capacidad efectiva?}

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
# === Título: Playbook: un proceso consume todo el CPU ===

# Procesos con más CPU durante 5 s, con command line completa
pidstat -u -l 1 5
# Quién es, quién lo lanzó, desde cuándo y a qué unidad pertenece
ps -p <PID> -o pid,ppid,user,lstart,etime,unit,args
# Qué threads lo consumen
pidstat -t -p <PID> 1 5
# En qué funciones se va el CPU, en vivo
sudo perf top -p <PID>
```

Preguntas: ¿es esperado?, ¿desde cuándo?, ¿coincide con un deploy, cron o timer?

### 20.2 Load alto con CPU libre

```bash
# === Título: Playbook: load alto con CPU libre ===

# Procesos en estado D y la función del kernel donde esperan
ps -eo state,pid,user,wchan:32,args | awk '$1 ~ /^D/'
# Presión de I/O del sistema
cat /proc/pressure/io
# Tasks bloqueadas (columna b) y actividad de I/O durante 5 s
vmstat 1 5
# Latencia y cola de los discos durante 5 s
iostat -xz 1 5
# Montajes NFS que podrían estar colgados
findmnt -t nfs,nfs4
# Mensajes de tasks bloqueadas por más de N segundos
sudo dmesg -T | grep -i 'blocked for more than'
```

Causas típicas: NFS colgado, disco degradado, path de SAN caído. Matar el proceso en `D` no resuelve nada: hay que arreglar el I/O.

### 20.3 `sy` alto y ningún PID culpable

```bash
# === Título: Playbook: medir forks por segundo y ver quién los lanza ===

# Lee el contador acumulado de procesos creados y espera 5 s
a=$(awk '$1=="processes"{print $2}' /proc/stat); sleep 5
# Lee de nuevo y calcula la tasa de creación por segundo
b=$(awk '$1=="processes"{print $2}' /proc/stat); echo "$(((b-a)/5)) forks/s"
# Muestra cada exec nuevo y quién lo lanza (en RHEL usa la ruta de bcc-tools)
sudo execsnoop-bpfcc            # o la ruta de bcc-tools en RHEL
```

Causas típicas: script en loop, healthcheck agresivo, servicio en crash loop.

```bash
# === Título: Playbook: servicios en crash loop ===

# Unidades de systemd que fallaron
systemctl --failed
# Busca en el journal los reinicios automáticos de los últimos 15 min
sudo journalctl --since "15 min ago" | grep -i 'scheduled restart job'
```

### 20.4 Un solo core saturado

```bash
# === Título: Playbook: un solo core saturado ===

# Uso por CPU: ¿hay uno al 100%?
mpstat -P ALL 1 5
# Threads con más CPU y en qué CPU corren (psr)
ps -eLo pid,tid,psr,%cpu,comm --sort=-%cpu | head
# Affinity del proceso: ¿está fijado a ciertos CPUs?
taskset -cp <PID>
```

Causas típicas: aplicación single-threaded, lock global, affinity mal configurada.

### 20.5 `ksoftirqd` alto

```bash
# === Título: Playbook: ksoftirqd alto ===

# Qué softirqs dominan y en qué CPU
mpstat -I SCPU -P ALL 1 5
# Contadores de softirqs en vivo, resaltando cambios
watch -d -n 1 cat /proc/softirqs
# Tráfico de red por interfaz durante 5 s
sar -n DEV 1 5
# Estado del servicio que reparte IRQs entre CPUs
systemctl status irqbalance
```

Causas típicas: tormenta de paquetes, DDoS, IRQs de la NIC fijadas a un solo CPU.

### 20.6 `%steal` alto

```bash
# === Título: Playbook: %steal alto ===

# Confirma si corre en una VM y bajo qué hypervisor
systemd-detect-virt
# %steal por CPU durante 10 s
mpstat -P ALL 1 10
# Histórico del día para ver si el steal es sostenido
sar -u
```

Causas típicas: overcommit en el hypervisor, noisy neighbor, créditos de CPU agotados en instancias burstable. La solución está fuera del guest: migrar, redimensionar o escalar el caso.

### 20.7 App lenta con el host libre

```bash
# === Título: Playbook: app lenta con el host libre ===

# cgroup al que pertenece el proceso
cat /proc/<PID>/cgroup
# Quota de CPU configurada en la unidad de systemd
systemctl show <servicio> -p CPUQuotaPerSecUSec
# medir Δnr_throttled / Δnr_periods: ver sección 14.3
```

Causas típicas: `CPUQuota` o `limits.cpu` demasiado bajos.

### 20.8 Zombies acumulándose

```bash
# === Título: Playbook: zombies acumulándose ===

# Lista los zombies y su PPID
ps -eo pid,ppid,stat,user,args | awk '$3 ~ /^Z/'
# Datos del padre: quién es y desde cuándo corre
ps -p <PPID> -o pid,user,lstart,args
# Árbol del padre para entender qué lo lanzó
pstree -aps <PPID>
```

Un zombie ya está muerto, no se puede matar. Se corrige o reinicia al **padre**.

### 20.9 Picos a la misma hora

```bash
# === Título: Playbook: picos a la misma hora ===

# Todos los timers de systemd, activos o no
systemctl list-timers --all
# Crontab de cada usuario del sistema, prefijado con su nombre
for u in $(cut -d: -f1 /etc/passwd); do sudo crontab -l -u "$u" 2>/dev/null | sed "s/^/$u: /"; done
# Cron del sistema (/etc/cron.* y /etc/crontab)
ls -la /etc/cron.* /etc/crontab
# CPU del día en la ventana del pico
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
# === Título: Seguridad: revisar un proceso sospechoso ===

# PID a investigar
PID=<PID>
# Ruta real del ejecutable
sudo readlink -f "/proc/$PID/exe"
# Enlaces simbólicos del ejecutable y del directorio de trabajo
sudo ls -la "/proc/$PID/exe" "/proc/$PID/cwd"
# Command line completa (separada por NUL, se convierte a espacios)
sudo tr '\0' ' ' < "/proc/$PID/cmdline"; echo
# Conexiones de red del proceso
sudo ss -tunap | grep "pid=$PID,"
# Ancestros del proceso
pstree -aps "$PID"

# Procesos cuyo ejecutable fue borrado
# Busca ejecutables marcados como (deleted)
sudo ls -l /proc/[0-9]*/exe 2>/dev/null | grep '(deleted)'
```

Verificación de integridad del binario contra el package manager:

```bash
# === Título: Seguridad: verificar la integridad del binario ===

# RHEL y derivados
# Qué paquete instaló ese archivo
rpm -qf <ruta>
# Verifica el paquete contra su base de datos (archivos modificados)
rpm -V <paquete>

# Debian y derivados
# Qué paquete instaló ese archivo
dpkg -S <ruta>
# Instala la herramienta de verificación
sudo apt install debsums
# Verifica los archivos del paquete y muestra solo los que cambiaron
sudo debsums -s <paquete>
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
# === Título: Crear un override persistente del servicio ===

# Abre un editor para el drop-in (override.conf) de la unidad
sudo systemctl edit <servicio>
```

```ini
# === Título: Límites persistentes de CPU para el servicio (drop-in de systemd) ===
[Service]
# Tope de 200% = hasta 2 CPUs completos
CPUQuota=200%
# Peso relativo cuando hay competencia (el default es 100)
CPUWeight=80
# Nice por defecto del proceso (5 = prioridad algo menor)
Nice=5
```

```bash
# === Título: Aplicar el override del servicio ===

# Recarga la configuración de systemd
sudo systemctl daemon-reload
# Reinicia el servicio para que tome los límites nuevos
sudo systemctl restart <servicio>
```

**TuneD y tuna, documentados por Red Hat:**

```bash
# === Título: TuneD: perfiles persistentes ===

# Perfil activo
tuned-adm active
# Perfil que TuneD recomienda para este sistema
tuned-adm recommend
# Perfiles disponibles
tuned-adm list
# Cambia al perfil indicado (solo con change aprobado)
sudo tuned-adm profile throughput-performance
```

TuneD administra perfiles persistentes. `tuna` permite ajustar prioridad de threads, affinity de IRQs y aislamiento de cores. Ambos deben pasar por change management en producción.

---

## 23. Script de triage

Captura de evidencia en alrededor de 45 segundos. Guardar como `cpu-triage.sh`.

```bash
# === Título: Cómo ejecutar el script de triage ===

# Ejecución normal: ps muestra solo el nombre del comando (default)
sudo bash cpu-triage.sh
# Incluye la command line completa de cada proceso (puede contener credenciales)
sudo SHOW_ARGS=1 bash cpu-triage.sh
# Acota la medición de throttling al subárbol system.slice
sudo CGROUP_SCOPE=/sys/fs/cgroup/system.slice bash cpu-triage.sh
```

**Alcance y límites**

- No modifica la configuración del sistema. Sí escribe un log en `/tmp`, legible solo por quien lo ejecuta, y genera una carga pequeña mientras muestrea.
- Hay límites por comando (20 s), por snapshot de cgroups (8 s, incluye recorrido y lectura) y un presupuesto para la captura (120 s), ajustables con `MAX_SECS`, `SNAP_SECS` y `TOTAL_SECS`. Aun así, en un host con I/O colgado un proceso en estado `D` puede no responder a señales.
- El recorrido de `cpu.stat` está **orientado a cgroup v2**. En v1 o en modo híbrido es best-effort y no debe considerarse cobertura completa: que no reporte throttling no lo descarta.
- El throttling se mide en una ventana de 10 segundos, hasta 6 niveles de profundidad por default. "No se detectaron incrementos" **no equivale** a "no hay throttling": el freno puede ser intermitente, el grupo puede haber desaparecido o no haber sido legible.
- El output puede contener información sensible (hostname, usuarios, `dmesg` y, con `SHOW_ARGS=1`, credenciales en command lines). Revísalo antes de adjuntarlo a un ticket, en especial en entornos bajo PCI DSS.
- **No está validado para producción.** Antes de incorporarlo a un runbook, ejecútalo en RHEL y Debian, con cgroup v1 y v2, y compara sus resultados.

```bash
#!/usr/bin/env bash
# === Título: cpu-triage.sh v4, captura de evidencia de CPU ===
# cpu-triage.sh v4 - captura de evidencia de CPU (~45 s)
# No modifica la configuracion del sistema. Solo escribe su log en /tmp (modo 600).
#
# Uso: sudo bash cpu-triage.sh                # ps sin argumentos (default)
#      sudo SHOW_ARGS=1 bash cpu-triage.sh    # ps con command lines completas
#      sudo CGROUP_SCOPE=/sys/fs/cgroup/system.slice bash cpu-triage.sh
# Fuerza el locale C: salida sin traducir y parseable igual en cualquier sistema
export LC_ALL=C
# El log que se cree solo será legible por quien ejecuta el script
umask 077
# Archivo de log único en /tmp; si mktemp falla, el script termina
OUT="$(mktemp "/tmp/cpu-triage_$(date +%F_%H%M%S).XXXXXX")" || exit 1

# Los argumentos pueden contener credenciales: se incluyen solo si se piden.
CMD_COL='comm'
[[ ${SHOW_ARGS:-0} == 1 ]] && CMD_COL=args

# --- Parámetros ajustables con variables de entorno ---
CGROUP_ROOT="${CGROUP_ROOT:-/sys/fs/cgroup}"
CGROUP_SCOPE="${CGROUP_SCOPE:-$CGROUP_ROOT}"   # acota a un subarbol si no necesitas todo
CGROUP_DEPTH="${CGROUP_DEPTH:-6}"              # profundidad maxima del recorrido
MAX_SECS="${MAX_SECS:-20}"     # limite por comando
SNAP_SECS="${SNAP_SECS:-8}"    # limite por snapshot de cgroups (find + lectura de archivos)
TOTAL_SECS="${TOTAL_SECS:-120}" # presupuesto de toda la captura

# Segundos que puede usar el siguiente paso: min(limite pedido, presupuesto restante).
budget() {
  local left=$(( TOTAL_SECS - SECONDS ))
  (( left > $1 )) && left=$1
  echo "$left"
}

# Imprime el encabezado de cada sección del reporte
section() { printf '\n===== %s =====\n' "$1"; }
# Ejecuta un comando con timeout y presupuesto de tiempo; avisa si se omitió, expiró o falló
run() {
  section "$1"
  local t; t=$(budget "$MAX_SECS")
  if (( t <= 0 )); then echo "[omitido: se agoto el presupuesto de ${TOTAL_SECS}s]"; return; fi
  timeout -k 5 "$t" bash -o pipefail -c "$1" 2>&1
  local rc=$?
  case $rc in
    0)       ;;
    124|137) echo "[timeout: el comando supero ${t}s o fue terminado]" ;;
    *)       echo "[exit $rc: sin datos, sin permisos o comando no disponible]" ;;
  esac
}

# Elige la variante de vmstat: -y omite la línea acumulada desde el boot; sin -y la descarta con awk
vmstat_cmd() {
  if vmstat -y 1 1 >/dev/null 2>&1; then
    echo 'vmstat -y 1 5'
  else
    # sin -y: la linea 3 es el promedio desde el boot, se descarta
    echo "vmstat 1 6 | awk 'NR!=3'"
  fi
}

# Foto de nr_periods y nr_throttled de cada cpu.stat bajo CGROUP_SCOPE, con timeout
throttle_snapshot() {
  # El timeout cubre el pipeline completo: recorrido y lectura de cada cpu.stat.
  local t; t=$(budget "$SNAP_SECS")
  (( t > 0 )) || return 124
  timeout -k 2 "$t" bash -c '
    find "$1/" -maxdepth "$2" -name cpu.stat -type f 2>/dev/null |
    while read -r f; do
      awk -v f="$f" '\''$1=="nr_periods"{p=$2} $1=="nr_throttled"{t=$2}
        END{if (p!="") print f, p, t+0}'\'' "$f" 2>/dev/null
    done
    exit 0
  ' _ "$CGROUP_SCOPE" "$CGROUP_DEPTH"
}

# Toma dos fotos con 10 s de diferencia y reporta qué cgroups aumentaron su throttling
throttle_delta() {
  section 'cgroups con throttling (ventana de 10 s)'
  if [[ -f $CGROUP_ROOT/cgroup.controllers ]]; then
    echo 'alcance: cgroup v2'
  else
    echo 'AVISO: no se detecto cgroup v2 unificado (posible v1 o modo hibrido).'
    echo 'Esta seccion esta orientada a v2; lo siguiente es best-effort.'
  fi
  echo "ruta: $CGROUP_SCOPE (profundidad maxima: $CGROUP_DEPTH)"
  if (( $(budget 999) < 12 )); then
    echo "[omitido: no queda presupuesto suficiente de los ${TOTAL_SECS}s]"
    return
  fi
  local before after incomplete=0
  before="$(throttle_snapshot)" || incomplete=1
  sleep 10
  after="$(throttle_snapshot)" || incomplete=1
  if (( incomplete )); then
    echo '[captura incompleta: se alcanzo el limite de tiempo. Sin conclusion sobre throttling.'
    echo ' Acota el recorrido con CGROUP_SCOPE o CGROUP_DEPTH.]'
    return
  fi
  awk 'NF!=3 {next}
       NR==FNR {p[$1]=$2; t[$1]=$3; next}
       ($1 in p) {
         seen++
         if ($3>t[$1] && $2>p[$1]) {
           printf "%6.1f%% de periodos frenados  %s\n", 100*($3-t[$1])/($2-p[$1]), $1; n++
         }
       }
       END {
         if (!seen) print "No hubo cgroups legibles para comparar. Sin conclusion sobre throttling."
         else if (!n) print "No se detectaron incrementos de throttling en los cgroups legibles durante esta muestra."
       }' \
      <(printf '%s\n' "$before") <(printf '%s\n' "$after")
}

# Mide procesos/threads creados por segundo con el contador "processes" de /proc/stat
forks_rate() {
  section 'procesos/threads creados por segundo'
  local a b
  a=$(awk '$1=="processes"{print $2}' /proc/stat)
  sleep 5
  b=$(awk '$1=="processes"{print $2}' /proc/stat)
  echo "$(( (b - a) / 5 )) forks/s"
}

# Lee los contadores de thermal throttling del CPU (Intel en bare metal)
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

# --- Ejecución: cada sección sale por pantalla y se guarda en el log (tee) ---
{
  # Contexto: fecha, host, kernel y CPUs lógicos
  run 'date; hostname; uname -r; nproc'
  # Load average (1, 5, 15 min) y su versión cruda
  run 'uptime; cat /proc/loadavg'
  # PSI de CPU: ¿hubo tasks esperando CPU? (saturación)
  run 'cat /proc/pressure/cpu'
  # PSI de I/O: confirma o descarta espera de disco
  run 'cat /proc/pressure/io'
  # Últimos 30 mensajes del kernel: errores, lockups, thermal, OOM
  run 'dmesg -T | tail -30'
  # Run queue (r), tasks bloqueadas (b), context switches (cs) y reparto de CPU
  run "$(vmstat_cmd)"
  # Segunda muestra de top (la primera no es confiable), primeras 35 líneas
  run "top -b -d 2 -n 2 -w 200 | awk '/^top -/{n++} n==2' | awk 'NR<=35'"
  # Uso por CPU lógico durante 5 s: detecta un core saturado
  run 'mpstat -P ALL 1 5'
  # Softirqs por tipo y por CPU durante 2 s
  run 'mpstat -I SCPU -P ALL 1 2'
  # CPU por proceso durante 5 s (incluye %wait)
  run 'pidstat -u 1 5'
  # Context switches voluntarios e involuntarios por proceso
  run 'pidstat -w 1 3'
  # Top 20 por %CPU; con SHOW_ARGS=1 incluye la command line completa
  run "ps -eo pid,ppid,user,stat,ni,psr,%cpu,%mem,etime,time,$CMD_COL --sort=-%cpu | awk 'NR<=20'"
  # Procesos en estado D (espera no interrumpible) y dónde esperan (wchan)
  run "ps -eo state,pid,user,wchan:32,$CMD_COL | awk '\$1 ~ /^D/'"
  # Creación de procesos por segundo
  forks_rate
  # Throttling por cgroup en una ventana de 10 s
  throttle_delta
  # Thermal throttling del CPU
  thermal
} | tee "$OUT"

# Indica dónde quedó el log
printf '\nEvidencia: %s\n' "$OUT"
```

---

## 24. Laboratorios

> Solo en una VM de pruebas. Provoca la falla en una terminal, diagnostica en otra y abre la solución hasta tener tu respuesta.

**Antes de empezar**

- Usa una VM desechable con límites de CPU, memoria y disco, idealmente 2 a 4 vCPU y un snapshot previo.
- Ten una segunda sesión abierta para poder detener la prueba: `pkill stress-ng`.
- Una VM sin límites puede degradar al host físico o a otras VMs. Nunca en infraestructura compartida o productiva.
- El lab 5 escribe en disco: confirma el espacio libre y acota el tamaño con `--hdd-bytes` (por ejemplo, `--hdd-bytes 256M`).

### Lab 1: un core saturado

```bash
# === Título: Lab 1: un core saturado ===

# 1 worker de CPU fijado (--taskset) al CPU 0 durante 120 s: satura un solo core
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
# === Título: Lab 2: saturación total ===

# Lanza 3 workers de CPU por cada CPU lógico durante 120 s: más trabajo que capacidad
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
# === Título: Lab 3: context switches ===

# 4 workers que provocan context switches continuos durante 120 s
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
# === Título: Lab 4: fork storm ===

# 4 workers que crean y terminan procesos sin parar durante 120 s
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
# === Título: Lab 5: presión de I/O ===

# 4 workers que escriben y leen disco durante 120 s (opcional: agrega --hdd-bytes 256M para acotar el tamaño)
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
# === Título: Lab 6: throttling por cgroup (paso 1) ===

# Lanza stress-ng como unidad transitoria "lab-throttle" con tope de 20% de un CPU
sudo systemd-run --unit=lab-throttle -p CPUQuota=20% stress-ng --cpu 1 -t 120s
```

En otra terminal (cgroup v2):

```bash
# === Título: Lab 6: throttling por cgroup (paso 2) ===

# Observa cómo crecen nr_periods y nr_throttled del cgroup (cgroup v2), cada 1 s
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
# === Título: Lab 7: zombie controlado ===

# Crea un hijo que termina al instante mientras el padre no hace wait(): queda zombie 60 s
python3 -c '
import os, time
# fork() devuelve 0 en el proceso hijo
if os.fork() == 0:
    # El hijo termina de inmediato y queda como zombie hasta que el padre lo recoja
    os._exit(0)
# El padre duerme 60 s sin recoger al hijo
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
# === Título: Cheatsheet de comandos por pregunta de diagnóstico ===

# --- ¿Hay problema? ---
# Load average
uptime
# CPUs lógicos (denominador)
nproc
# Presión de CPU del sistema
cat /proc/pressure/cpu

# --- ¿Es CPU? ¿De qué tipo? ---
# Reparto us/sy/wa/si/st y procesos principales
top
# Run queue, context switches y reparto de CPU
vmstat 1 5

# --- ¿Qué core? ---
# Uso por CPU lógico, 5 muestras de 1 s
mpstat -P ALL 1 5

# --- ¿Qué proceso? ---
# CPU por proceso con command line completa
pidstat -u -l 1 5
# Top por %CPU (promedio de vida del proceso)
ps -eo pid,user,stat,%cpu,time,args --sort=-%cpu | head

# --- ¿Qué thread? ---
# Threads de un proceso en vivo
top -H -p <PID>
# CPU por thread durante 5 s
pidstat -t -p <PID> 1 5

# --- ¿Está esperando CPU? ---
# Columna %wait: tiempo listo para correr sin CPU
pidstat -u -p <PID> 1                 # columna %wait
# nvcswch/s: lo desalojan por competencia de CPU
pidstat -w -p <PID> 1                 # nvcswch/s

# --- ¿Es I/O disfrazado? ---
# Tasks en estado D y dónde esperan
ps -eo state,pid,wchan:32,args | awk '$1 ~ /^D/'
# Presión de I/O
cat /proc/pressure/io
# Latencia y cola de los discos
iostat -xz 1 5

# --- ¿Es throttling? ---
# cgroup del proceso
cat /proc/<PID>/cgroup
# Contadores de periodos y de periodos frenados
grep -E 'nr_periods|nr_throttled' /sys/fs/cgroup/<ruta>/cpu.stat

# --- ¿Son interrupciones? ---
# Softirqs por tipo y por CPU
mpstat -I SCPU -P ALL 1 5

# --- ¿Qué función? ---
# Funciones más calientes del proceso, en vivo
sudo perf top -p <PID>

# --- ¿Qué pasó antes? ---
# CPU histórico del día
sar -u
# Load y run queue histórico del día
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
