# Glossary — English and Spanish

The terms the course uses, with the Spanish word and one plain sentence each.

| Term | En español | What it means |
|---|---|---|
| Actuator | Actuador | The part that acts on the world: a valve, a motor, a buzzer |
| ADR (architecture decision record) | Registro de decisión de arquitectura | A short note: context, decision, reason with numbers, status |
| Blocking | Bloqueo | Time a task waits because a lower-priority task holds a resource it needs |
| Budget | Presupuesto (de tiempo) | The share of a deadline given to each step of a path |
| Context switch | Cambio de contexto | The kernel saves one thread and resumes another |
| Critical section | Sección crítica | Code that must not be interrupted while it uses shared data |
| Deadline | Plazo | The latest time a response is still correct |
| Design review | Revisión de diseño | A meeting where the team defends its design with evidence |
| Devicetree overlay | *Overlay* de devicetree | A file that describes the hardware of one board for Zephyr |
| EDF (earliest deadline first) | Primero el plazo más cercano | Scheduling: the task with the nearest deadline runs first |
| End to end | De extremo a extremo | From the event at the sensor to the action at the actuator |
| Evidence | Evidencia | A capture, trace or log that someone else can check |
| Firm task | Tarea firme | A late result is useless, but nothing breaks |
| Gate | Punto de control | A review the project must pass before the next stage |
| Hard task | Tarea dura (crítica) | A late result is a failure of the system |
| Interrupt (ISR) | Interrupción (rutina de servicio) | Code the hardware starts, ahead of every thread |
| Jitter | *Jitter* (variación) | How much the period or the response time changes from one run to the next |
| Latency | Latencia | Time from an event to the start of its response |
| Logic analyzer | Analizador lógico | The instrument that records digital signals over time |
| Message queue | Cola de mensajes | A kernel object that passes data between an ISR and threads |
| Mutex | Mutex (exclusión mutua) | A lock that only one thread holds at a time |
| Period | Período | Time between two releases of a periodic task |
| Plant | Planta | The physical process under control: your sensor and your actuator |
| Preemption | Expropiación (apropiación) | A higher-priority thread takes the CPU from a running one |
| Priority inversion | Inversión de prioridad | A high-priority task waits for a low one, while a medium one runs |
| Requirement | Requisito | One sentence that a test can fail |
| Response time (R) | Tiempo de respuesta | Time from a task's release to its end, interference included |
| RM (rate monotonic) | Tasa monótona | Scheduling: the shorter the period, the higher the priority |
| RTA (response-time analysis) | Análisis de tiempo de respuesta | The calculation of the worst response time of each task |
| Safe state | Estado seguro | Where the actuator goes when something fails |
| Schedulability | Planificabilidad | Whether every task meets its deadline, proved by a test |
| Scheduler | Planificador | The part of the kernel that picks which thread runs |
| Soft task | Tarea blanda | A late result is worse, but still useful |
| Superloop | Superlazo (bucle principal) | One endless loop that calls every task in turn, with no kernel |
| Tail | Cola (de la distribución) | The rare, slowest cases of a measurement |
| Thread | Hilo | A piece of code with its own stack that the scheduler runs |
| Trace | Traza | A time-ordered record of what the scheduler did |
| Utilization (U) | Utilización | The share of CPU time a task set needs: the sum of C/T |
| Watchdog | Perro guardián (*watchdog*) | A timer that resets or stops the system if the software stops kicking it |
| WCET (C) | Tiempo de ejecución en el peor caso | The longest time a task's code can take to run |
| Workqueue | Cola de trabajo | A thread that runs work an ISR handed off |
