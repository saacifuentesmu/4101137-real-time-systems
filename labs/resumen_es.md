# Resumen en español de cada laboratorio

Un párrafo por semana: qué se hace y qué se entrega. La guía completa de cada
laboratorio está en inglés ([índice](README.md)); los términos están en el
[glosario](../GLOSSARY.md). El RET se puede escribir en español o en inglés.

| Semana | Qué se hace | Qué se entrega |
|---|---|---|
| 1 | Formar el equipo, verificar el entorno de cada integrante y correr código en la NUCLEO y en `native_sim`. Elegir el proyecto y pedir las primeras partes. | Ciclo compilar, grabar y monitorear en menos de un minuto; equipo y tarjetas en el RET. |
| 2 | Correr el superlazo entregado, leerlo y medir su *jitter* con el analizador lógico, con la caché encendida y apagada. | Requisitos en formato EARS, tabla de *jitter* por tarea y la propuesta de una página. |
| 3 | Pasar el superlazo a la ESP32-S3 con un solo *overlay* y mover el muestreo a un hilo. **Etapa 0:** revisión del kit, con el sensor y el actuador del proyecto. | Comparación entre los dos chips, la tabla de tres columnas y la evidencia del kit. |
| 4 | Migrar todo el nodo al kernel (colas, hilos, *workqueues*) y compararlo con el superlazo. **Etapa 1:** la misma comparación en la planta propia. | ADR-001, la tabla A/B, el costo del kernel, las pilas y los requisitos del producto. |
| 5 | Activar el trazado y capturar una expropiación completa. Medir cuánto cuesta el trazado. | La traza anotada y qué instrumento se usa para cada `C_i`. |
| 6 | Reproducir en la tarjeta el caso que RM pierde y EDF cumple; provocar y corregir una inversión de prioridad; corregir `calib` y la parada de emergencia. | U, las pruebas, el RTA con bloqueo como script, ADR-002 y ADR-005. Tarea: el conjunto de tareas del producto. |
| 7 | **Taller:** quiz individual y revisión de diseño del producto (**etapa 2**). | RET v1 con la etiqueta `stage-2` y el taller de problemas. |
| 8 | Taller guiado: el lazo duro solo en el segundo núcleo de la S3 (AMP). | Tabla de colas de la distribución, el salto entre núcleos y el borrador de ADR-003. |
| 9 | Poner en marcha la Raspberry Pi prestada y comparar `cyclictest` con el kernel normal y con PREEMPT_RT. | Histogramas de latencia y el conjunto de tareas en Linux. |
| 10 | Tarea periódica en un núcleo aislado; FIFO contra `SCHED_DEADLINE` con un proceso que acapara la CPU; el banco de interferencia. | El presupuesto CBS y la receta de despliegue en ADR-004. |
| 11 | Inicio de la extensión: hoy no se programa, se decide por escrito. | ADR-P1 a P5, las metas numéricas de las etapas 3 y 4 y la especificación para el agente. |
| 12 | **Etapa 3:** la extensión funciona y cumple su meta dura bajo carga. | La tabla medida y ADR-P5 cerrado. |
| 13 | **Etapa 4:** la parte hecha por el agente medida contra su especificación; el plazo de extremo a extremo; el *watchdog* actúa en vivo. | El presupuesto de extremo a extremo, medido. |
| 14 | **Día de demostración.** | Demo en vivo, RET final con partes, costo y consumo, y el análisis de lo que falló. |
